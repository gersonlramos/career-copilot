# Arquitetura

Fonte do diagrama. Renderizado em [`../assets/structure_flow_chart.png`](../assets/structure_flow_chart.png)
(re-exportar via mermaid.live sempre que este arquivo mudar).

```mermaid
flowchart TD
    subgraph P1["Parte 1 — job-monitoring (Schedule Trigger, 08:00)"]
        A[Schedule Trigger] --> B1[JSearch: Data Engineer]
        A --> B2[JSearch: Data Scientist]
        B1 --> C1[Split Out + Edit Fields\nnormaliza schema]
        B2 --> C2[Split Out + Edit Fields\nnormaliza schema]
        C1 --> D[Merge - append]
        C2 --> D
        D --> E[Filter: keyword barato]
        E --> F[Remove Duplicates por url\nseen in previous executions]
        F --> G[Basic LLM Chain + Anthropic\n+ Structured Output Parser\ncurrículo como contexto]
        G --> H[Filter: relevante && score >= 7]
        H --> I[(Google Sheets\nappend, status = nova)]
        I --> J[Code: monta resumo] --> K[Telegram: resumo do dia]
    end

    I -.->|marco status = 'vou entrevistar'| L

    subgraph P2["Parte 2 — interview-briefing (Google Sheets Trigger)"]
        L[Sheets Trigger: row updated] --> M[Filter: status = vou entrevistar]
        M --> N[Edit Fields: empresa, vaga, url]
        N --> O[HTTP Request: Tavily - notícias]
        N --> P[HTTP Request: Tavily - stack técnica]
        O --> Q[Merge - combine]
        P --> Q
        Q --> R[Basic LLM Chain + Anthropic\nsíntese do briefing]
        R --> S[Telegram: alerta curto]
        R --> T[Gmail: briefing completo]
        R --> U[(Google Sheets\nupdate, briefing_enviado)]
    end
```
