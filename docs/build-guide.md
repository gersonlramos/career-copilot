# Build Guide — montagem dos workflows no N8N

Passo a passo para construir os dois workflows na UI (`http://localhost:5678`).
Pré-requisitos (Docker, credenciais, planilha): [`setup-guide.md`](setup-guide.md).

Ordem recomendada: montar o **interview-briefing** primeiro (v1), depois o **job-monitoring** (v2).

---

## Parte 0 — Modelo mental do N8N (ler antes)

1. **Workflow = grafo de nodes.** Arrasta nodes no canvas, liga saída → entrada. Flui da esquerda para a direita.
2. **Todo node recebe e devolve uma lista de "items".** Um item é `{ "json": { ... }, "binary": { ... } }`. Busca com 20 vagas = 20 items.
3. **Nodes rodam "once per item" por padrão.** 20 items no node de LLM = 20 chamadas ao LLM (uma por vaga). Nodes como `Merge` / `Aggregate` / `Summarize` agregam.
4. **Expressions puxam dados de nodes anteriores.** Sintaxe `{{ ... }}`:
   - `{{ $json.title }}` — campo do item atual
   - `{{ $('Nome do Node').item.json.description }}` — campo de um node específico
   - `{{ $now }}`, `{{ $today }}` — data/hora
   - Cada campo tem toggle **Fixed** (literal) vs **Expression** (calculado).
5. **Trigger node inicia o workflow.** Um por workflow. Aqui: `Schedule Trigger`, `Google Sheets Trigger`, `Form Trigger`.
6. **Credentials são separadas dos nodes.** Cadastra uma vez (criptografado), nodes só referenciam. O **export JSON não leva segredos** — só o nome/id da credencial.
7. **Debug: aba "Executions" + "pin data".** Toda execução fica registrada. "Pin" congela a saída de um node lento (ex: busca de vagas) para iterar no próximo sem re-executar. `Sticky Note` documenta o canvas (aparece nos prints do README).

**Node coringa:** `HTTP Request` — qualquer API REST quando não há node nativo (ex: Tavily).

---

## Workflow 1 — `interview-briefing` (fazer primeiro)

Dispara quando você marca uma vaga como "vou entrevistar" na planilha. Pesquisa a empresa,
sintetiza o briefing com Claude e entrega por Telegram (alerta) + Gmail (briefing completo).

### Nodes em ordem

**1. Google Sheets Trigger**
- Event: `Row Updated`
- Document / Sheet: planilha `vagas`
- Poll Times: a cada minuto
- Saída: o item da linha editada

**2. Filter**
- `{{ $json.status }}` **equals** `vou entrevistar`
- E `{{ $json.briefing_enviado }}` **is empty** (não reprocessar)

**3. Edit Fields (Set)** — variáveis de trabalho
- `empresa` = `{{ $json.empresa }}`
- `vaga` = `{{ $json.titulo }}`
- `descricao` = `{{ $json.descricao }}`
- `linha` = `{{ $json.row_number }}`

**4. HTTP Request — Tavily (notícias)**
- Method: `POST` → `https://api.tavily.com/search`
- Auth: Header `Authorization: Bearer <TAVILY_API_KEY>` (ou credencial "Header Auth")
- Body (JSON):
  ```json
  {
    "query": "{{ $json.empresa }} notícias 2026 funding cultura",
    "search_depth": "advanced",
    "max_results": 6,
    "topic": "news"
  }
  ```

**5. HTTP Request — Tavily (stack técnica)** — node separado, mesma credencial
- Body query: `{{ $('Edit Fields').item.json.empresa }} engineering blog tech stack data platform`

**6. Merge**
- Mode: `Combine` → `Combine by All Possible Combinations` (ou `Append`) — junta os dois resultados num item para o LLM

**7. Basic LLM Chain** + sub-node **Anthropic Chat Model**
- Model: `claude-sonnet-4` (ou o disponível na sua conta)
- Prompt (system): pedir um briefing em **Markdown** com seções fixas:
  *O que a empresa faz · Notícias recentes relevantes · Stack técnica mencionada · Pontos de atenção · Perguntas que eu deveria fazer*
- Injetar no prompt: `{{ $('Edit Fields').item.json.empresa }}`, `.vaga`, `.descricao` e os resultados da busca (`{{ JSON.stringify($json) }}`)
- Saída: `{{ $json.text }}` (Markdown do briefing)

**8. Telegram — Send Message**
- Chat ID: `TELEGRAM_CHAT_ID`
- Text: `🎯 Briefing pronto: {{ $('Edit Fields').item.json.vaga }} @ {{ $('Edit Fields').item.json.empresa }}. Enviado no e-mail.`

**9. Gmail — Send Message** (ou Send Email / SMTP)
- To: seu e-mail
- Subject: `Briefing — {{ $('Edit Fields').item.json.empresa }}`
- Message: `{{ $('Basic LLM Chain').item.json.text }}`

**10. Google Sheets — Update Row**
- Match on: `row_number` = `{{ $('Edit Fields').item.json.linha }}`
- Set: `briefing_enviado` = `{{ $now }}`, `status` = `briefing enviado`

### Como testar
- Na planilha, marque uma linha de teste com `status = vou entrevistar`.
- "Test workflow" — ou "Execute node" do node 4 em diante, um a um, conferindo o output.
- Ajuste o prompt do node 7 até o briefing sair bom. Salve um real em [`../examples/sample-briefing.md`](../examples/sample-briefing.md).

---

## Workflow 2 — `job-monitoring` (fazer depois)

Roda todo dia às 8h, alimenta a planilha que o `interview-briefing` observa.
**A conexão entre os dois é o Google Sheets** (event-driven, sem acoplamento direto).

### Planilha `vagas` — cabeçalho (linha 1)
```
data_encontrada | fonte | titulo | empresa | url | descricao | score | motivo | status | briefing_enviado
```

### Nodes em ordem

**1. Schedule Trigger** — Cron `0 8 * * *` (todo dia 08:00)

**2. Fontes de vaga** (comece com 1 só — RemoteOK — e adicione as outras depois)
- **HTTP Request** → `GET https://remoteok.com/api` (o primeiro elemento do array é metadata — descartar)
- **RSS Read** → `https://weworkremotely.com/categories/remote-programming-jobs.rss`
- **RSS Read** → feed do LinkedIn/Gupy via rss.app (opcional)

**3. Edit Fields (Set)** — um por fonte — normaliza para o schema comum:
`{ titulo, empresa, url, descricao, fonte }` (cada fonte tem nomes de campo diferentes)

**4. Merge** (mode `Append`) — junta todas as fontes numa lista só

**5. Filter (keyword barato — antes do LLM)**
- `titulo` ou `descricao` **matches regex** (case-insensitive):
  `data engineer|data scientist|genai|llm|python|aws|machine learning`

**6. Remove Duplicates** por `url`
- E/ou: node `Google Sheets` (get rows) + `Filter` para descartar URLs já na planilha

**7. Loop Over Items** (`Split in Batches`, opcional) — controla rate limit do LLM

**8. Basic LLM Chain** + **Anthropic Chat Model** + **Structured Output Parser**
- Contexto fixo: seu currículo em texto — colar num `Edit Fields` no início do workflow, ou ler de um Google Doc (node `Google Docs`)
- Prompt: *"Dado meu perfil abaixo e esta vaga, classifique."*
- Structured Output Parser (schema):
  ```json
  { "relevante": true, "score": 8, "motivo": "..." }
  ```

**9. Filter** — passa só `{{ $json.relevante }}` verdadeiro (ou `{{ $json.score >= 7 }}`)

**10. Google Sheets — Append Row**
- `data_encontrada` = `{{ $now }}`, `fonte`, `titulo`, `empresa`, `url`, `descricao`, `score`, `motivo`, `status` = `nova`

**11. Aggregate** + **Telegram — Send Message**
- Aggregate junta as vagas do dia num texto
- Text: `📋 {{ $json.count }} vagas novas hoje:` + lista com `titulo`, `empresa`, `score`, `url`

### Como testar
- "Test workflow" (não espere as 8h).
- Pin a saída das fontes para não bater nas APIs a cada ajuste de prompt.
- Confira: linhas na planilha, classificação coerente, Telegram chega, sem duplicatas numa 2ª execução.
- Ative (`Active`) só quando estiver estável.
- Salve um exemplo real em [`../examples/sample-job-filter-output.md`](../examples/sample-job-filter-output.md).

---

## Ao terminar

1. Exportar cada workflow: menu **⋯ → Download** → salvar em `workflows/*.json`
2. **Antes de commitar:** conferir que nenhum `HTTP Request` tem API key hardcoded no header/body ou em Sticky Note
3. Prints do canvas + exemplos reais no README
