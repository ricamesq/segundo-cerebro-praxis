# Capítulo 4 — Setup manual

> Este capítulo é o caminho passo a passo. Se você prefere setup orquestrado pelo Claude Code, pule para o [Cap. 5](05-setup-via-claude-code.md) — mas leia este antes para saber o que está sendo feito.

## 4.1 Pré-requisitos

Antes de começar:

- [ ] **Windows 10/11**, **macOS 11+** ou **Linux** moderno
- [ ] **6 GB livre** em disco para vault + softwares
- [ ] **Conta GitHub** (gratuita) para hospedar repo privado
- [ ] **Git** instalado e configurado (`git config --global user.email "seu@email"`)
- [ ] **Python 3.10+** instalado (necessário para Graphify e plugins)
- [ ] **Node.js 18+** instalado (necessário para Claude Code, se for usar)

🎯 Se algum desses falta, **instale agora**. Os próximos passos assumem que estão prontos.

## 4.2 Instalar Obsidian

1. Baixe em https://obsidian.md/download (Windows / Mac / Linux)
2. Instale. Abra. Pula a tela de login (não precisa de conta).
3. Não escolha vault ainda — vamos criar do zero.

## 4.3 Criar o vault central

### Escolha o local

🎯 **Recomendação**: coloque o vault em uma pasta que **não está sincronizada por OneDrive/Dropbox/iCloud**. Em vez disso, use Git para sincronização (mais robusto, sem conflitos de arquivo aberto).

Exemplos de locais bons:

- Windows: `C:\Users\<seu-usuario>\Documents\meu-cerebro\`
- Mac: `~/Documents/meu-cerebro/`
- Linux: `~/cerebro/`

### Crie estrutura PARA

Dentro da pasta do vault, crie esta estrutura:

```
meu-cerebro/
├── 00 - Inbox/              ← captura crua (entrada de tudo)
├── 10 - Projetos/           ← Projects (com prazo)
├── 20 - Areas/              ← Areas (responsabilidades contínuas)
├── 30 - Recursos/           ← Resources (referência por tema)
├── 40 - Pessoas/            ← Pessoas relevantes (com notas atemporais)
├── 50 - Daily/              ← Daily notes (uma nota por dia)
├── 90 - Arquivo/            ← Archive (concluído ou abandonado)
└── _meta/                   ← Templates, scripts, configurações
    ├── templates/
    └── scripts/
```

🎯 **Por que `40 - Pessoas` separado das outras?** Pessoas atravessam todas as outras pastas (mesmo João pode aparecer em projeto, área e recurso). Manter como categoria primária facilita backlinks.

⚠️ **Não crie subpastas profundas dentro de cada pasta.** Use tags e wikilinks para sub-classificação. Profundidade máxima: 2 níveis.

## 4.4 Abrir o vault no Obsidian

1. No Obsidian, escolha **Abrir pasta como vault**
2. Aponte para `meu-cerebro/`
3. Configurações iniciais recomendadas:
   - **Editor → Modo padrão**: Live Preview
   - **Editor → Show line numbers**: ligado
   - **Aparência → Tema**: o que preferir (Minimal é popular)

## 4.5 Plugins essenciais

Vá em **Configurações → Plugins da comunidade → Procurar**.

Plugins **obrigatórios**:

| Plugin | Função |
|---|---|
| **Obsidian Git** | Auto-commit a cada 30s, auto-push a cada 60s |
| **Dataview** | Consultas dinâmicas no vault (opcional, mas muito útil) |
| **Templater** | Templates dinâmicos com lógica JavaScript |
| **Calendar** | Visualização de daily notes em calendário |
| **Outline** | Sumário lateral por nota |

Plugins **fortemente recomendados**:

| Plugin | Função |
|---|---|
| **Tasks** | Sistema de tarefas com checkbox e queries |
| **Tag Wrangler** | Renomear/mesclar tags facilmente |
| **Various Complements** | Auto-complete inteligente de wikilinks |

Plugins **opcionais** (se necessário):

| Plugin | Função |
|---|---|
| **Excalidraw** | Diagramas dentro do vault |
| **Periodic Notes** | Notas semanais/mensais/anuais |
| **Style Settings** | Customização visual fina |

🎯 **Regra de ouro de plugins**: nunca instale mais do que pode justificar. Cada plugin é dependência futura.

## 4.6 Criar 5 templates essenciais

Em `_meta/templates/`, crie:

### `daily.md`

```markdown
---
data: {{date:YYYY-MM-DD}}
tipo: daily
---

# {{date:dddd, DD de MMMM de YYYY}}

## Manhã
- 

## Tarde
- 

## Capturas do dia
- 

## Reflexão
- 

## Próximos passos
- [ ] 
```

### `projeto.md`

```markdown
---
tipo: projeto
status: ativo
prazo: 
criado: {{date:YYYY-MM-DD}}
---

# {{title}}

## Objetivo
<!-- O que vai estar pronto quando este projeto terminar? -->

## Stakeholders
- 

## Próximos passos
- [ ] 

## Decisões tomadas
- 

## Recursos
- [[]]

## Notas
```

### `area.md`

```markdown
---
tipo: area
responsabilidade: 
status: ativa
---

# {{title}}

## O que esta área é
<!-- Sua responsabilidade contínua, sem prazo -->

## Padrão de qualidade
<!-- Como você sabe que está cuidando bem? -->

## Revisão
- Frequência: 
- Última: 

## Projetos relacionados
- [[]]
```

### `recurso.md`

```markdown
---
tipo: recurso
fonte: 
data-capture: {{date:YYYY-MM-DD}}
tags: []
---

# {{title}}

## Origem
<!-- De onde veio? Livro, artigo, palestra, conversa -->

## Ideias-chave
- 

## Citação direta
> 

## Como conecta
- [[]]

## Como usar
- 
```

### `pessoa.md`

```markdown
---
tipo: pessoa
relacao: 
contato: 
---

# {{title}}

## Quem é
- 

## Como nos conhecemos
- 

## Conversas registradas
<!-- Datas e tópicos -->

## Conexões
- [[]]
```

🧰 **Configurar Templater**: em **Configurações → Templater → Template folder location**, aponte para `_meta/templates/`. Configure atalho `Ctrl+Shift+T` para inserir template.

## 4.7 Git + repo privado no GitHub

No terminal, navegue até a pasta do vault:

```bash
cd "C:/Users/<seu-usuario>/Documents/meu-cerebro"
```

Inicialize Git:

```bash
git init -b main
```

Crie `.gitignore`:

```bash
# .gitignore do vault Obsidian
.obsidian/workspace*
.obsidian/cache
.trash/
_meta/scripts/__pycache__/

# Sistema
.DS_Store
Thumbs.db
```

Crie repo **PRIVADO** no GitHub (use a CLI `gh`):

```bash
gh repo create <seu-usuario>/meu-cerebro --private --source=. --remote=origin
```

⚠️ **CRÍTICO**: confirme o flag `--private`. Repo público com seu vault pessoal vaza informação privada na primeira indexação do Google.

Primeiro commit:

```bash
git add -A
git commit -m "init: vault central"
git push -u origin main
```

🎯 **Configure plugin Obsidian Git** para auto-commit a cada 30s + auto-push a cada 60s. Vai em **Configurações → Obsidian Git**.

## 4.8 Instalar Graphify (Python)

```bash
# Recomendado: instalar via uv (mais rápido)
pip install uv
uv tool install graphifyy
```

Ou via pip direto:

```bash
pip install graphifyy
```

Verifique:

```bash
graphify --version
```

🎯 **Não rode Graphify ainda.** Vamos rodar depois que o vault tiver conteúdo suficiente (≥20 notas).

## 4.9 Instalar Claude Code (opcional, se for usar)

Se você decidiu adotar o agente desde o início:

```bash
npm install -g @anthropic-ai/claude-code
claude login
```

Verifique:

```bash
claude --version
```

🎯 **Instale skill `/graphify`** dentro do Claude Code:

```bash
graphify claude install
```

Isso adiciona `/graphify` à CLI do Claude — útil para indexação posterior.

## 4.10 Configuração final do Obsidian

Em **Configurações → Sobre opções de plugins core**:

- **Daily notes**: ligado, formato `YYYY-MM-DD`, template `_meta/templates/daily.md`, pasta `50 - Daily`
- **Templates**: aponte para `_meta/templates/`
- **Backlinks**: ligado, mostrar como painel
- **Outgoing links**: ligado
- **Search**: configurar busca por arquivos `.md` apenas
- **Graph view**: ligado

## 4.11 Validação do setup

Antes de declarar pronto, valide:

- [ ] Vault aberto no Obsidian, estrutura PARA visível
- [ ] Plugins essenciais instalados e ativados
- [ ] Templates funcionando (`Ctrl+P` → "Insert template" abre lista)
- [ ] `git status` mostra repo limpo
- [ ] `git log --oneline` mostra commit inicial
- [ ] Plugin Obsidian Git fez **pelo menos um auto-commit** (espere 30s, verifique)
- [ ] Repo no GitHub é **privado** (`gh repo view` ou olhe no site)
- [ ] (Se instalou Claude) `claude --version` responde
- [ ] (Se instalou Graphify) `graphify --version` responde

Se tudo ✅, parta para o **Cap. 6 — Fluxos por domínio**, que é onde o vault ganha vida.

Se quiser testar o setup via agente primeiro, **Cap. 5**.

## 4.12 Tempo estimado total

| Etapa | Tempo |
|---|---|
| Instalar softwares | 30 min |
| Criar estrutura PARA + templates | 30 min |
| Configurar plugins | 20 min |
| Git + repo privado | 15 min |
| Validação | 10 min |
| **Total** | **~1h45min** |

🎯 Faça em uma sessão única. Setup interrompido leva o dobro do tempo.

---

> 📚 **Próximo capítulo:** [05 — Setup via Claude Code](05-setup-via-claude-code.md)
