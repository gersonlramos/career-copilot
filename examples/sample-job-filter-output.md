# Exemplo — saída do filtro de relevância (Parte 1)

Execução real do workflow `job-monitoring`. A vaga bruta vem da JSearch (LinkedIn como
publisher), passa pela normalização (`Edit Fields`) e chega ao node `Basic LLM Chain`
+ `Structured Output Parser`, que classifica usando o perfil de
[`../workflows/perfil-filtro.md`](../workflows/perfil-filtro.md) como contexto.

---

## Entrada (vaga normalizada)

| Campo | Valor |
|---|---|
| titulo | Principal Data Engineer - Remote - Latin America |
| empresa | FullStack |
| fonte | LinkedIn |
| remota | true |
| url | https://br.linkedin.com/jobs/view/principal-data-engineer-remote-latin-america-at-fullstack-4436436198 |

**Trecho da descrição:**

> 7+ years of professional software or data engineering experience. (…) Extensive experience
> building, maintaining, and scaling large-scale distributed systems and data infrastructures
> in production. (…) Track record of designing, modeling, and optimizing complex backend data
> structures and pipelines (SQL and NoSQL). (…) Ability to create and maintain continuous
> integration and delivery of applications. (…) 100% remote work.

---

## Saída (estruturada, validada pelo Structured Output Parser)

```json
{
  "relevante": true,
  "score": 8,
  "motivo": "Vaga sênior (Principal) de Data Engineer 100% remota para América Latina, alinhada com a stack de pipelines distribuídos, cloud e CI/CD, exigindo 7+ anos — perfil atende com folga."
}
```

---

## Decisão do workflow

`relevante == true` **e** `score >= 7` → o node `Filter` deixa passar → `Google Sheets`
grava a linha com `status = nova`, `score = 8` e o `motivo` acima → entra no resumo do
Telegram do dia.

Vagas de estágio, júnior ou fora de dados/ML recebem `relevante: false` (ou `score` baixo)
e são descartadas antes de chegar na planilha.
