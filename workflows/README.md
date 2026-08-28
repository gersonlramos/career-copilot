# workflows/

Exports (JSON) dos workflows do N8N. Ainda não gerados — serão criados assim que os
workflows forem montados na UI (`http://localhost:5678`) e exportados via
**menu ⋯ → Download**.

- `interview-briefing.json` — Parte 2 (fazer primeiro)
- `job-monitoring.json` — Parte 1

**Antes de commitar um export:** abrir o JSON e confirmar que nenhum node `HTTP Request`
tem API key hardcoded em header/body ou em Sticky Note. Credenciais nativas aparecem
apenas como referência (`id` + `name`), sem segredo — isso é seguro.
