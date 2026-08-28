# Job Watch & Interview Briefing Agent

Agente de IA multi-etapa, construído em **N8N**, que automatiza duas tarefas repetitivas da
busca por vaga:

1. **Monitoramento** — todo dia busca vagas novas em fontes públicas, filtra com um LLM usando
   meu currículo como contexto e registra as relevantes numa planilha.
2. **Briefing de entrevista** — quando marco uma vaga como "vou entrevistar", o agente pesquisa
   a empresa na web, sintetiza um briefing estruturado com um LLM e me entrega por Telegram
   (alerta) + e-mail (briefing completo).

## Problema que resolve

Buscar vaga manualmente é caçar num feed cheio de ruído e, a cada entrevista, refazer o mesmo
research sobre a empresa do zero. Este agente transforma esse trabalho manual num pipeline
contínuo: o filtro por LLM corta o ruído, e o briefing sob demanda me deixa preparado sem
esforço.

## Arquitetura

```
┌─────────────── Parte 1: Monitoramento (agendado, 8h) ───────────────┐
│  Schedule → Fontes (RSS/API) → Normaliza → Dedup → Filtro LLM       │
│  (currículo como contexto) → Google Sheets (status = "nova")        │
└────────────────────────────────────────────────────────────────────┘
                                │
                   Google Sheets  (estado compartilhado)
                                │   eu marco status = "vou entrevistar"
                                ▼
┌─────────────── Parte 2: Briefing (sob demanda) ─────────────────────┐
│  Sheets Trigger → Pesquisa empresa (Tavily) → Síntese LLM →         │
│  Telegram (alerta) + Gmail (briefing) → Sheets (status atualizado)  │
└────────────────────────────────────────────────────────────────────┘
```

Os dois workflows são **desacoplados**: a Parte 1 só escreve na planilha; a Parte 2 reage a
edições nela. Isso mantém cada parte simples e testável isoladamente.

## Decisões técnicas

- **Por que N8N (e não Flowise / Langflow):** o caso de uso é orquestração multi-app com ação
  no mundo real (buscar → filtrar → pesquisar → notificar em Telegram e e-mail), não RAG. N8N
  é o mais forte nisso e traz as integrações (Sheets, Gmail, Telegram, RSS) prontas, sem código
  de integração manual.
- **Filtro de relevância com currículo como contexto:** em vez de um match de palavra-chave
  ingênuo, o LLM recebe meu perfil real e classifica cada vaga com `score` + `motivo`. Um
  filtro de keyword barato roda **antes** do LLM para cortar custo.
- **LLM:** Anthropic Claude, via node nativo `Anthropic Chat Model`.
- **Self-hosted:** N8N é open-source; roda via Docker com um volume nomeado para persistir
  workflows e credenciais.

## Como rodar

```bash
docker compose up -d       # sobe o N8N em http://localhost:5678
```

Passo a passo completo (credenciais, planilha, import dos workflows): [`docs/setup-guide.md`](docs/setup-guide.md).

## Estrutura do repositório

```
├── docker-compose.yml           # N8N self-hosted
├── .env.example                 # checklist de chaves/credenciais
├── workflows/
│   ├── job-monitoring.json       # export do workflow de monitoramento
│   └── interview-briefing.json   # export do workflow de briefing
├── docs/
│   ├── architecture.png          # diagrama do fluxo completo
│   └── setup-guide.md
└── examples/
    ├── sample-job-filter-output.md   # vaga classificada pelo filtro
    └── sample-briefing.md            # briefing gerado
```

## Status

- [x] v1 — workflow de briefing (Parte 2)
- [x] v2 — workflow de monitoramento (Parte 1)
- [ ] Diagrama `architecture.png` e prints do canvas
- [ ] Exemplos reais em `examples/`
