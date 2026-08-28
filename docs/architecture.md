# Arquitetura

Fonte do diagrama. Exportar como `architecture.png` (ex: mermaid.live, Excalidraw) e
referenciar no README.

```mermaid
flowchart TD
    subgraph P1["Parte 1 — Monitoramento (Schedule Trigger, 08:00)"]
        A[Schedule Trigger] --> B[Fontes: RemoteOK / WeWorkRemotely / RSS]
        B --> C[Edit Fields: normaliza schema]
        C --> D[Merge]
        D --> E[Filter: keyword barato]
        E --> F[Remove Duplicates por url]
        F --> G[LLM Chain + Anthropic + Structured Output\ncurrículo como contexto]
        G --> H[Filter: score >= 7]
        H --> I[(Google Sheets\nappend, status = nova)]
        H --> J[Telegram: resumo do dia]
    end

    I -.->|marco status = 'vou entrevistar'| K

    subgraph P2["Parte 2 — Briefing (Google Sheets Trigger)"]
        K[Sheets Trigger: row updated] --> L[Filter: status = vou entrevistar]
        L --> M[Edit Fields: empresa, vaga, linha]
        M --> N[HTTP Request: Tavily - notícias]
        M --> O[HTTP Request: Tavily - stack técnica]
        N --> Q[Merge]
        O --> Q
        Q --> R[LLM Chain + Anthropic: síntese do briefing]
        R --> S[Telegram: alerta curto]
        R --> T[Gmail: briefing completo]
        R --> U[(Google Sheets\nupdate, briefing_enviado)]
    end
```
