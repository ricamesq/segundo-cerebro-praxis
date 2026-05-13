# Capítulo 10 — Como replicar do zero

> Checklist consolidado. Se você leu os capítulos anteriores, isto é resumo. Se está com pressa, pode começar por aqui — mas volte aos capítulos de fundamentação depois.

## 10.1 Tempo estimado total

| Estágio | Tempo |
|---|---|
| Setup (uma vez) | 1-2 horas |
| Captura inicial (semana 1) | ~30 min/dia |
| Primeira indexação Graphify (após 50+ notas) | 5-10 minutos |
| Primeiro weekly review | 30 minutos |
| Primeiro quarterly review | 60 minutos |
| **Total até sistema rodando** | **~10 dias de uso leve** |
| Manutenção contínua | ~35 min/semana + 1h/trimestre |

## 10.2 Checklist do zero ao operacional

### Etapa 0 — Pré-requisitos (10 min)

- [ ] Python 3.10+ (`python --version`)
- [ ] Git configurado (`git config --global user.email "..."`)
- [ ] Conta GitHub criada
- [ ] 6 GB livre em disco
- [ ] Node.js 18+ (se for usar Claude Code)
- [ ] Conta Anthropic (se for usar Claude Code Pro)

### Etapa 1 — Instalar ferramentas (40 min)

- [ ] **Obsidian** instalado
- [ ] **Plugins essenciais**: Dataview, Templater, Calendar, Tasks, Obsidian Git
- [ ] **Plugin Obsidian Git** configurado (auto-commit 30s, auto-push 60s)
- [ ] **Graphify** instalado (`uv tool install graphifyy`)
- [ ] **Claude Code** instalado (opcional)
- [ ] Skill `/graphify` instalada no Claude Code (`graphify claude install`)

### Etapa 2 — Criar vault (15 min)

- [ ] Pasta do vault criada **fora** de OneDrive/Dropbox/iCloud
- [ ] Estrutura PARA criada (00-Inbox, 10-Projetos, 20-Areas, 30-Recursos, 40-Pessoas, 50-Daily, 90-Arquivo, _meta)
- [ ] 5 templates em `_meta/templates/` (daily, projeto, area, recurso, pessoa)
- [ ] Templater configurado para apontar pra `_meta/templates/`
- [ ] Daily notes habilitadas (pasta `50 - Daily`, formato `YYYY-MM-DD`)

### Etapa 3 — Versionar (10 min)

- [ ] `git init -b main` no vault
- [ ] `.gitignore` apropriado
- [ ] **Repo PRIVADO** no GitHub criado: `gh repo create <user>/meu-cerebro --private --source=. --remote=origin --push`
- [ ] Plugin Obsidian Git fez pelo menos 1 commit automático
- [ ] Verificado: `gh repo view <user>/meu-cerebro --json visibility` → `"PRIVATE"`

### Etapa 4 — Primeiro uso (semana 1)

- [ ] Daily note criada todo dia (mesmo curtinha)
- [ ] Inbox tem ≥10 capturas crus ao final da semana
- [ ] Primeira nota em uma das áreas (Saúde, Carreira, Leituras, etc.)
- [ ] **Primeiro weekly review** no sábado: Inbox → 0

### Etapa 5 — Primeiro mês

- [ ] Vault tem ≥50 notas
- [ ] Pelo menos uma das 5 áreas (Cap. 6) está operacional
- [ ] **Primeira indexação Graphify**: `/graphify "<caminho do vault>"`
- [ ] Abre `graph.html` e explora visualmente
- [ ] Faz **3 queries no Claude Code** com auto-memory ativa

### Etapa 6 — Primeiro trimestre

- [ ] **Quarterly review** completo (1h)
- [ ] **Teste de restore** do backup
- [ ] Audit de tags (deletar tags com 1 uso só)
- [ ] Audit de plugins (desinstalar não-usados)
- [ ] Vault tem ≥150 notas, ≥4 áreas ativas

🎯 **Se você chegou aqui, o sistema pegou.** A partir daqui, é continuidade.

## 10.3 ROI vs. setup tradicional (sem método)

| Tarefa | Sem Segundo Cérebro | Com Segundo Cérebro |
|---|---|---|
| Achar nota sobre tema X | 10-30 min (busca em 4 lugares) | 30s (Cmd+O ou wikilink) |
| Lembrar decisão de 6 meses atrás | Impossível ou 1h escavando | 2 min (decisão registrada) |
| Conectar 2 leituras distantes | Sorte | 5 min (Graphify) |
| Preparar apresentação sobre área que você domina | 1 dia (re-pesquisar tudo) | 2h (você já fichou) |
| Retomar projeto pausado | 1h relendo tudo | 10 min (frontmatter + decisões) |

🎯 ROI prático: o sistema paga seu setup (~10h investidas no primeiro mês) **no primeiro projeto sério** que você executar com ele.

## 10.4 Adaptação por perfil

### Estudante (graduação / mestrado / doutorado)

Ênfase em:
- **30 - Recursos/Leituras** (fichamentos com `@citekey`)
- **Cursos/** (uma pasta por disciplina)
- **Daily notes** com prioridades acadêmicas
- **Integração com Zotero** (ver livrinho-irmão Pesquisa IA Práxis)

Templates extras:
- `aula.md` (notas de aula)
- `prova.md` (revisão pra prova com flashcards via Tasks)
- `tcc.md` ou `dissertacao.md` (capítulo em construção)

### Profissional liberal

Ênfase em:
- **10 - Projetos** (cada cliente é um projeto-pasta)
- **40 - Pessoas** (CRM rudimentar via Obsidian)
- **Decisões** (justificativas para entrega ao cliente)
- **Financas/** (controle de recebíveis)

Templates extras:
- `cliente.md`
- `proposta.md`
- `entrega.md`

### Executivo / gerente

Ênfase em:
- **Reunioes/** dentro de cada projeto
- **Decisoes/** com critério de revisão (Cap. 6.4)
- **Pessoas** (equipe direta + stakeholders)
- **Quarterly review** rigoroso

Templates extras:
- `1-on-1.md` (rituais de 1:1 com diretos)
- `okr-trimestral.md`
- `decisao-estrategica.md`

### Criativo (escritor, designer, artista)

Ênfase em:
- **30 - Recursos** organizado por **inspirações** (não apenas leituras)
- **Atomic notes** muito ativas (ideias soltas viram material)
- **Excalidraw** plugin (sketches dentro do vault)
- **Graphify** especialmente útil (achar conexões inesperadas)

Templates extras:
- `inspiracao.md`
- `obra-em-andamento.md`
- `referencia-visual.md`

### Pesquisador (qualquer área)

Ênfase em:
- **Vault separado** para a pesquisa (não mistura com vault pessoal)
- Integração com **Zotero** + **VOSviewer** (ver livrinho-irmão)
- **Meta-grafo** Graphify entre vault pessoal e vault de pesquisa

Para pesquisa acadêmica intensiva, consulte o livrinho-irmão [**Pesquisa IA Práxis**](https://github.com/ricamesq/pesquisa-ia-praxis).

## 10.5 Custo total

| Item | Custo (USD/mês) | Alternativa |
|---|---|---|
| Obsidian | $0 | — |
| Git + GitHub privado | $0 | Codeberg, GitLab |
| Graphify | $0 + tokens LLM | — |
| Claude Code Pro | $20 | Aider open-source (zero custo de assinatura) |
| Plugins | $0 | — |
| **Total mínimo** | **$0** (sem Claude) | — |
| **Total recomendado** | **~$20/mês** | — |

## 10.6 O que você NÃO precisa fazer

Para evitar over-engineering:

- ❌ **Não migre vault antigo de uma vez.** Migra on-demand, conforme precisa
- ❌ **Não tag tudo manualmente.** Use convenções simples + ferramentas
- ❌ **Não rode Graphify diariamente.** Semanal basta
- ❌ **Não fique configurando plugin novo toda semana.** Trava versão estável
- ❌ **Não compare seu vault com vaults de outros.** Cada pessoa tem ritmo
- ❌ **Não tente o setup completo no dia 1.** Comece pequeno, expande conforme dor aparecer

## 10.7 Quando NÃO usar esse pipeline

Algumas situações em que esse pipeline é overkill:

- Você é estudante de ensino médio. Use caderno + Google Drive.
- Sua vida intelectual cabe em 50 notas. Use Apple Notes ou similar.
- Você trabalha em equipe densa com sistema próprio obrigatório. Use o sistema da equipe.
- Você tem aversão genuína a software (e está OK assim).

🎯 O pipeline é **mais útil para 2-30 anos de uso intenso** — quem tem volume crescente de leituras, decisões, projetos.

## 10.8 Próximos passos depois do setup

Uma vez que o sistema esteja rodando:

- **Treine outras pessoas** no fluxo (pode virar grupo de estudo)
- **Adapte este livrinho para sua área** e republique como fork
- **Contribua scripts/templates** para o repositório original
- **Combine com o livrinho-irmão** [Pesquisa IA Práxis](https://github.com/ricamesq/pesquisa-ia-praxis) se você é pesquisador

## 10.9 Recapitulando

| Em 1h | Vault montado, Git ativo, primeiro template em uso |
| Em 1 semana | Daily notes funcionando, Inbox processado, primeira área operacional |
| Em 1 mês | 50+ notas, Graphify indexado, queries no Claude funcionando |
| Em 1 trimestre | Sistema com identidade própria, ritual semanal automático |
| Em 1 ano | Cérebro digital maduro, dependência saudável dele |
| Em 5 anos | Memória estendida confiável, decisões versionadas, contribuição pública (fork ou tutorial) |

---

> 📚 **Próximo capítulo:** [11 — Anexos](11-anexos.md)
