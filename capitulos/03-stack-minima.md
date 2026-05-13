# Capítulo 3 — Stack mínima e por que essa

> Quatro ferramentas obrigatórias, duas opcionais. Sem pesquisa exaustiva, sem ansiedade de migração futura. Stack escolhida para durar 10 anos.

## 3.1 As 4 obrigatórias

### Obsidian — o vault

**O que é:** editor Markdown local que trata uma pasta de arquivos `.md` como sistema único de notas, com wikilinks bidirecionais, graph view, e ecossistema de plugins maduro.

**Por que essa:**
- ✅ Arquivos são **Markdown puro** — você lê com `cat`, edita com `vim`, abre em qualquer editor
- ✅ Vault é **uma pasta local** — você controla onde, faz backup como qualquer pasta
- ✅ **Wikilinks bidirecionais nativos** — `[[Nota]]` cria backlink automático
- ✅ **Graph view** — visualização em rede do vault
- ✅ **Plugins ricos** — mais de 1.500 da comunidade
- ✅ **Gratuito** para uso pessoal (Sync e Publish opcionais, pagos)
- ✅ **Multiplataforma** — Windows, Mac, Linux, iOS, Android

**Limitações:**
- ❌ Não tem colaboração em tempo real (não é Notion)
- ❌ Não tem features sociais (não é Roam)
- ❌ Aplicativo é proprietário (mas seu conteúdo, não)

🎯 **Por que não Logseq, Foam, Dendron?** Logseq é excelente para outliners, mas tem ecossistema de plugin menor. Foam vive dentro do VS Code (acopla vault ao editor de código). Dendron exige hierarquia em prefixo de nome (`vida.saude.cardio`) — viola wikilink-first.

### Git — versionamento

**O que é:** sistema de controle de versão distribuído, padrão de fato em software.

**Por que essa:**
- ✅ Padrão universal — toda ferramenta de hospedagem suporta (GitHub, GitLab, Bitbucket, Codeberg)
- ✅ **History completo do vault** — você consegue ver o que era a nota em qualquer ponto do passado
- ✅ **Rollback fácil** — apagou nota sem querer? `git checkout HEAD~1 nota.md` traz de volta
- ✅ **Sincronização entre máquinas** — vault no GitHub privado, clonado em desktop + laptop + celular
- ✅ **Auditoria** — você sabe exatamente o que mudou em cada momento

**Limitações:**
- ❌ Curva de aprendizado inicial (5 comandos: `init`, `add`, `commit`, `push`, `pull`)
- ❌ Não substitui backup off-site (Git é versionamento, não backup)
- ❌ Conflitos podem ocorrer em sync multi-máquina (raros se você for o único usuário)

🎯 **Por que não OneDrive/Dropbox/iCloud?** Eles sincronizam, não versionam. Apagou uma nota há três semanas? Boa sorte recuperando. Git mantém histórico permanente.

### Graphify — knowledge graph

**O que é:** ferramenta open-source que processa qualquer pasta de arquivos (Markdown, código, PDF, vídeo) e gera um **knowledge graph** navegável, com extração via LLM e detecção de comunidades.

**Por que essa:**
- ✅ **Lê o vault inteiro** e extrai conceitos + relações
- ✅ Distingue **EXTRACTED** (relação explícita), **INFERRED** (inferida), **AMBIGUOUS** (incerta) — auditável
- ✅ **Detecção de comunidades** — agrupa notas em clusters temáticos automaticamente
- ✅ **GraphRAG-ready** — saída JSON que o Claude Code consulta
- ✅ **Open-source** (MIT) — sem lock-in
- ✅ **Funciona offline** (após indexação)

**Limitações:**
- ❌ Indexação custa tokens de LLM (proporcional ao tamanho do vault)
- ❌ Re-indexação semanal ou após mudanças grandes (não em tempo real)
- ❌ Curva de configuração inicial

🎯 **Por que graphify e não graph view do Obsidian?** Graph view do Obsidian mostra **links explícitos** (wikilinks). Graphify extrai **conceitos** — relações semânticas que você não criou explicitamente mas que existem no conteúdo. É a diferença entre "o que você ligou" e "o que está conectado".

### Claude Code — o agente

**O que é:** CLI agêntica da Anthropic. Você abre o terminal no diretório do vault e conversa com um modelo de linguagem que pode ler arquivos, escrever, rodar comandos, e — crucialmente — **lembra entre sessões** via auto-memory.

**Por que essa:**
- ✅ **Acesso ao vault inteiro** (não só ao snippet que você cola num chat)
- ✅ **Auto-memory persistente** — lembra de quem você é, dos seus padrões, das suas decisões
- ✅ **Skills + plugins** (incluindo Graphify nativo via `/graphify`)
- ✅ **Subagents** para tarefas paralelas
- ✅ **Modelos de fronteira** (Claude Opus 4.7)
- ✅ **Custo controlado** — Pro $20/mês com cap generoso

**Limitações:**
- ❌ Proprietário (Anthropic) — depende de empresa privada
- ❌ Requer internet
- ❌ Custo recorrente (mas o vault funciona sem ele)

🎯 **Por que não ChatGPT, Cursor, Aider?**
- ChatGPT não lê seu vault local (sem custom GPT específico).
- Cursor é otimizado para código (não para Markdown narrativo).
- Aider é open-source mas tem ergonomia menos polida para PKM.

Você **pode** substituir Claude Code por outro CLI agêntico — a stack continua funcionando, só os exemplos de prompt mudam.

## 3.2 As 2 opcionais

### Dataview (plugin Obsidian)

**O que é:** plugin que adiciona consultas tipo SQL em cima do vault. Você escreve `dataview` em uma nota e obtém tabela dinâmica de outras notas filtradas.

**Quando vale:** quando você precisa de **dashboards** (revisões semanais, lista de projetos ativos, tarefas em aberto).

**Quando NÃO vale:** se você é iniciante absoluto em PKM. Dataview adiciona complexidade — aprenda primeiro o básico.

### Templater (plugin Obsidian)

**O que é:** templates dinâmicos com lógica JavaScript embutida. Você cria template uma vez, ele se ajusta a contexto.

**Quando vale:** quando você criar **muitas notas similares** (daily notes, atas de reunião, fichamentos).

**Quando NÃO vale:** se você cria notas variadas e não-repetitivas.

## 3.3 Por que NÃO outras stacks populares

### Notion

- Sem local-first (cloud only)
- Lock-in pesado (export para Markdown perde estrutura)
- IA própria cara ($10/mês extra)
- Sem Git nativo
- Sem plugin local
- **Veredito:** ótimo para times. Ruim para Segundo Cérebro pessoal de longo prazo.

### Roam Research

- Outliner-first (tudo é bullet aninhado) — não combina com escrita narrativa
- Caro ($15/mês, sem opção gratuita)
- Comunidade migrou em massa para Obsidian/Logseq (sinal ruim)
- **Veredito:** inovou o wikilink em 2020 mas perdeu tração.

### Logseq

- Outliner-first (mesmo problema do Roam)
- Mais novo, menor ecossistema
- Forte foco em block references (poderoso, mas curva alta)
- **Veredito:** boa alternativa se você prefere outliner. Para escrita narrativa, Obsidian ganha.

### Apple Notes / Google Keep / OneNote

- Sem Markdown
- Sem wikilinks bidirecionais
- Sem plugins
- Sem Git
- Sem IA agêntica acessando o vault
- **Veredito:** servem para captura rápida (eventualmente como **inbox externo**), não como Segundo Cérebro completo.

### Mem / Reflect / Tana

- Promissores, mas cloud only
- Lock-in invisível (formatos proprietários)
- Custo recorrente
- **Veredito:** vale acompanhar. Não vale apostar agora.

## 3.4 Custo total

| Item | Custo (USD/mês) | Alternativa gratuita |
|---|---|---|
| Obsidian | $0 (Sync/Publish opcionais) | — |
| Git (CLI + cliente) | $0 | — |
| GitHub (repos privados) | $0 | GitLab / Codeberg também grátis |
| Graphify | $0 (Python) + tokens LLM | — |
| Claude Code Pro | $20 | Aider (open-source); API pay-per-use |
| Plugins Obsidian | $0 | — |
| **Total mínimo** | **$0** (sem Claude) | — |
| **Total recomendado** | **~$20/mês** | — |

## 3.5 Comparação resumida

| Critério | Obsidian + Git + Graphify + Claude | Notion + AI | Roam |
|---|---|---|---|
| Local-first | ✅ | ❌ | ❌ |
| Markdown puro | ✅ | ❌ | ❌ |
| Wikilinks bidirecionais | ✅ | parcial | ✅ |
| Knowledge graph com IA | ✅ Graphify | parcial | ❌ |
| Versionamento Git | ✅ | ❌ | ❌ |
| IA lendo vault inteiro | ✅ Claude + Graphify | parcial (Notion AI) | ❌ |
| Custo | $0-20/mês | $10-25/mês | $15+/mês |
| Plugin ecosystem | ✅ 1.500+ | parcial | parcial |
| Lock-in | mínimo | alto | alto |
| Mobile | ✅ | ✅ | ✅ |

🎯 A combinação proposta domina nos critérios que mais importam para uso de longo prazo: **lock-in mínimo**, **custo previsível**, **IA acessando todo o vault**.

## 3.6 Quando começar com stack reduzida

Se você é **iniciante absoluto** e quer testar antes de investir, comece com:

1. **Obsidian** (grátis)
2. **Git + GitHub** (grátis, repo privado)
3. **Templater** (plugin grátis)

Custo zero. Vault funcional. Sem IA agêntica ainda.

Quando o vault tiver ≥200 notas e você sentir que precisa de busca semântica + grafo, **adicione Graphify** e **considere Claude Code**.

🎯 **Não compre a stack inteira no dia 1.** Adote em ondas: começo manual, automatize conforme aprende.

---

> 📚 **Próximo capítulo:** [04 — Setup manual](04-setup-manual.md)
