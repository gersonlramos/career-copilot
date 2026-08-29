# Exemplo — briefing de entrevista (Parte 2)

Output real do workflow `interview-briefing`. A vaga da **BairesDev** foi marcada com
`status = vou entrevistar` na planilha `vagas`; o workflow disparou, o node `Tavily`
pesquisou notícias + stack da empresa, e o `Basic LLM Chain` (Claude) sintetizou o
briefing abaixo — entregue por Telegram (alerta) e Gmail (texto completo).

Tempo total da execução: ~15s.

---

# Briefing de Entrevista — BairesDev

## O que a empresa faz

- Empresa de outsourcing de software e staff augmentation fundada em 2009, com mais de 4.000 engenheiros e profissionais de tecnologia distribuídos pela América Latina.
- Atende empresas de todos os portes (startups a Fortune 500) em mais de 130 setores, com mais de 1.480 projetos entregues.
- Modelo de negócio baseado em alocar "top 1% de talentos tech" para projetos dos clientes, cobrindo mais de 100 tecnologias, incluindo stacks de nicho e sistemas legados.
- Clientes notáveis incluem Rolls-Royce, Urban Outfitters e IQVIA.

---

## Notícias recentes relevantes

- O Chairman Nacho De Marco participou do Fórum Econômico Mundial em Davos 2025, sinalizando posicionamento estratégico de alto nível da empresa (bairesdev.com/blog).
- A empresa está investindo em desenvolvimento com IA, integrando ferramentas como GitHub Copilot, Cursor, Claude Code, Replit e Windsurf nos fluxos de engenharia (bairesdev.com/software-development-services).
- Não encontrado nas fontes: notícias sobre rodadas de investimento, layoffs ou reestruturações recentes.

---

## Stack técnica mencionada

- **Linguagens e frameworks mais solicitados:** React, JavaScript, TypeScript, Node.js, Python, Java, .NET/C#, Angular.
- **Cloud e infraestrutura:** AWS, Google Cloud, Kubernetes, Kafka.
- **Ferramentas de AI-assisted development:** GitHub Copilot, Cursor, Claude Code, Codex, Replit, Gemini, Ollama, Windsurf.
- Stack varia conforme o cliente; a empresa se posiciona como capaz de cobrir qualquer stack, incluindo sistemas legados.

---

## Pontos de atenção

- **⚠️ Modelo de staff augmentation:** profissionais são alocados em projetos de terceiros, o que pode significar mudanças frequentes de contexto, cliente e equipe — vale entender como funciona a progressão de carreira nesse modelo.
- **⚠️ Avaliações em plataformas como Glassdoor:** não encontrado nas fontes; recomenda-se pesquisar externamente antes da entrevista.
- **✅ A favor:** presença no Fórum de Davos e adoção ativa de ferramentas de IA indicam empresa em movimento de crescimento e modernização — bom argumento para demonstrar alinhamento com essa visão.
- **✅ A favor:** portfólio diversificado (130+ setores) oferece exposição a projetos variados, o que pode ser atraente para desenvolvimento técnico acelerado.

---

## Perguntas que eu deveria fazer

- "Como funciona a alocação de profissionais nos projetos dos clientes? Existe escolha ou preferência do profissional na hora da alocação, ou o processo é totalmente gerenciado pela empresa?"
- "Com a adoção de ferramentas de AI-assisted development como Cursor e Copilot, como a BairesDev está estruturando o treinamento e a expectativa de produtividade dos engenheiros nesse novo fluxo?"
- "Qual é o caminho típico de crescimento de carreira para alguém que entra agora, considerando que o modelo é de alocação por projeto?"
- "Considerando a participação no Fórum de Davos e a expansão em IA, quais são as apostas estratégicas da empresa para os próximos 12 a 24 meses?"
