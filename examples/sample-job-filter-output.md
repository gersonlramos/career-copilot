# Exemplo — saída do filtro de relevância (Parte 1)

> Output do node `Basic LLM Chain` + `Structured Output Parser` do workflow `job-monitoring`.
> Substituir pelos dados de uma execução real antes de subir ao GitHub.

## Entrada (vaga bruta)

| Campo | Valor |
|---|---|
| titulo | Senior Data Engineer |
| empresa | Exemplo Corp |
| fonte | We Work Remotely |
| url | https://example.com/jobs/123 |
| descricao | (texto completo da vaga) |

## Contexto fornecido ao LLM

Currículo resumido: Data Engineer com foco em pipelines Python/AWS, experiência com
Spark, dbt e GenAI aplicada...

## Saída (estruturada)

```json
{
  "relevante": true,
  "score": 8,
  "motivo": "Stack alinhada (Python, AWS, dbt). Menciona projetos de GenAI, que é meu foco atual. Nível sênior compatível. Ponto fraco: exige on-call rotativo."
}
```

## Decisão do workflow

`score >= 7` → grava na planilha `vagas` com `status = nova` e dispara resumo no Telegram.
