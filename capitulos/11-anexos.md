# Capítulo 11 — Anexos

## 11.1 Templates Obsidian completos

Os 5 templates básicos estão no Cap. 4. Aqui ficam templates **extras** úteis em fluxos específicos.

### `reuniao.md`

```markdown
---
tipo: reuniao
projeto: [[]]
data: {{date:YYYY-MM-DD}}
hora: {{time:HH:mm}}
duracao: 
participantes:
  - 
---

# Reunião — {{title}}

## Pauta
- 

## Discussão
- 

## **Decisões tomadas**
- 

## Próximos passos
- [ ] 

## Conexões
- [[]]
```

### `decisao.md`

```markdown
---
tipo: decisao
data: {{date:YYYY-MM-DD}}
tema: 
revisitar-em: 
status: tomada / em-revisao / revertida
---

# Decisão: {{title}}

## Contexto
<!-- Onde eu estava / o que sabia quando decidi? -->

## Opções consideradas
- **Opção A:** 
- **Opção B:** 
- **Opção C:** 

## O que escolhi
- 

## Por que escolhi (justificativa)
- 

## O que me preocupa
- 

## Como saberei se errei
<!-- Que sinal me faria reconsiderar? Quando vou revisar? -->

## Conexões
- [[]]
```

### `livro.md` (especialização de recurso)

```markdown
---
tipo: livro
titulo: 
autor: 
ano-publicacao: 
li-em: {{date:YYYY-MM}}
nota: 0/5
status: lendo / lido / abandonado
tags: []
---

# @<slug-do-livro>

## 1 frase sobre o livro

## Por que li

## 3 ideias principais
1. 
2. 
3. 

## Citações marcantes
> 

## Conexões com o que já sei
- [[]]

## O que mudou para mim
<!-- Como minha prática vai ser diferente? -->

## Para retomar quando
<!-- Em que contexto futuro essa leitura volta a importar? -->
```

### `1-on-1.md`

```markdown
---
tipo: 1-on-1
pessoa: [[]]
data: {{date:YYYY-MM-DD}}
---

# 1:1 com {{pessoa}}

## Como ela está
- 

## O que ela está trabalhando
- 

## Bloqueios / preocupações
- 

## Feedback que dei
- 

## Feedback que recebi
- 

## Próximos passos
- [ ] 

## Próxima reunião
- 
```

### `dashboard.md` (com Dataview)

```markdown
# Dashboard

## Projetos ativos

```dataview
TABLE status, prazo
FROM "10 - Projetos"
WHERE status = "ativo"
SORT prazo ASC
```

## Daily notes da semana

```dataview
LIST
FROM "50 - Daily"
WHERE date(file.name) >= date(today) - dur(7 days)
SORT file.name DESC
```

## Inbox

```dataview
LIST
FROM "00 - Inbox"
SORT file.ctime DESC
```

## Decisões revisitadas no próximo trimestre

```dataview
TABLE tema, revisitar-em
FROM ""
WHERE tipo = "decisao" AND revisitar-em >= date(today) AND revisitar-em <= date(today) + dur(90 days)
SORT revisitar-em ASC
```
```

## 11.2 Scripts úteis

Em `scripts/` do repositório do livrinho. Editar `CONFIG` no topo antes de usar.

### `importar_evernote.py`

Converte export `.enex` do Evernote em notas Markdown no vault. Esqueleto:

```python
"""Importa export Evernote (.enex) para vault Obsidian.

EDITE CONFIG abaixo antes de rodar.
"""
from pathlib import Path
import xml.etree.ElementTree as ET
import html
import re

# ============================== CONFIG ==============================
ENEX_PATH = Path(r'C:\Users\SEU_USUARIO\Documents\export-evernote.enex')
VAULT_INBOX = Path(r'C:\Users\SEU_USUARIO\Documents\meu-cerebro\00 - Inbox\_evernote-import')
# ====================================================================


def slugify(s):
    s = re.sub(r'[^a-z0-9\-]+', '-', s.lower())
    return re.sub(r'-+', '-', s).strip('-')[:60]


def main():
    tree = ET.parse(ENEX_PATH)
    root = tree.getroot()
    VAULT_INBOX.mkdir(parents=True, exist_ok=True)

    count = 0
    for note in root.findall('note'):
        title = note.findtext('title', 'sem-titulo')
        content_raw = note.findtext('content', '')
        # Remove tags <en-note>, normaliza
        content = re.sub(r'<[^>]+>', '\n', content_raw)
        content = html.unescape(content)
        created = note.findtext('created', '')

        filename = f"{slugify(title)}.md"
        out = VAULT_INBOX / filename

        body = f"""---
tipo: importado
origem: evernote
titulo-original: {title}
data-import: {created}
---

# {title}

{content.strip()}
"""
        out.write_text(body, encoding='utf-8')
        count += 1

    print(f'OK — {count} notas importadas para {VAULT_INBOX}')


if __name__ == '__main__':
    main()
```

### `audita_vault.py`

Roda no vault e gera relatório de saúde (notas órfãs, tags pouco usadas, links quebrados).

```python
"""Auditoria de saúde do vault Obsidian.

Gera relatório em _meta/audit-aaaa-mm-dd.md
"""
from pathlib import Path
from collections import Counter
import re
from datetime import date

# CONFIG
VAULT = Path(r'C:\Users\SEU_USUARIO\Documents\meu-cerebro')


def main():
    notes = list(VAULT.rglob('*.md'))
    notes = [n for n in notes if not any(p.startswith('_') for p in n.parts[len(VAULT.parts):])]

    all_links = Counter()
    all_tags = Counter()
    orphans = []

    # Coleta wikilinks e tags
    for n in notes:
        try:
            content = n.read_text(encoding='utf-8')
        except Exception:
            continue
        links = re.findall(r'\[\[([^\]|]+)\]\]', content)
        tags = re.findall(r'#([a-zA-Z0-9_/-]+)', content)
        for l in links:
            all_links[l] += 1
        for t in tags:
            all_tags[t] += 1

    # Identifica órfãs (sem wikilink de entrada)
    note_stems = {n.stem for n in notes}
    linked_stems = set(all_links.keys())
    orphans = note_stems - linked_stems

    # Relatório
    report = [
        f'# Auditoria do vault — {date.today()}',
        '',
        f'## Sumário',
        f'- Total de notas: **{len(notes)}**',
        f'- Total de wikilinks: **{sum(all_links.values())}**',
        f'- Tags únicas: **{len(all_tags)}**',
        f'- Notas órfãs (sem backlink): **{len(orphans)}**',
        '',
        f'## Top 10 notas mais linkadas (god nodes)',
    ]
    for note, count in all_links.most_common(10):
        report.append(f'- [[{note}]] — {count} backlinks')

    report += ['', '## Tags com 1 uso só (candidatas a podar)']
    for tag, count in all_tags.items():
        if count == 1:
            report.append(f'- `#{tag}`')

    report += ['', '## Top 30 notas órfãs (revisar)']
    for orphan in sorted(orphans)[:30]:
        report.append(f'- {orphan}')

    out = VAULT / '_meta' / f'audit-{date.today()}.md'
    out.parent.mkdir(parents=True, exist_ok=True)
    out.write_text('\n'.join(report), encoding='utf-8')
    print(f'OK — relatório em {out}')


if __name__ == '__main__':
    main()
```

## 11.3 Cheatsheet de atalhos

### Obsidian (essenciais)

| Atalho | Função |
|---|---|
| `Ctrl+P` | Command palette (tudo via teclado) |
| `Ctrl+O` | Quick switcher (abrir nota por nome) |
| `Ctrl+Shift+F` | Busca global |
| `Ctrl+G` | Graph view local |
| `Ctrl+E` | Toggle entre source/preview |
| `Ctrl+B` | Toggle sidebar esquerda |
| `Ctrl+,` | Settings |
| `Ctrl+N` | Nova nota |
| `Ctrl+Shift+D` | Nova daily note (precisa atalho custom) |
| `[[` | Auto-complete de wikilink |
| `Tab` (no template) | Navegar pelos placeholders |

### Git (essenciais)

| Comando | Função |
|---|---|
| `git status` | Ver mudanças pendentes |
| `git add -A` | Stage tudo |
| `git commit -m "..."` | Criar commit |
| `git log --oneline -10` | Ver últimos 10 commits |
| `git diff HEAD~1` | Ver mudança do último commit |
| `git checkout HEAD~1 -- arquivo.md` | Recuperar arquivo do commit anterior |
| `git stash` | Guardar mudanças sem commit |
| `git pull --rebase` | Sincronizar com remote sem merge commit |

### Claude Code

| Comando | Função |
|---|---|
| `claude` | Iniciar sessão |
| `/graphify <path>` | Rodar Graphify (com skill instalada) |
| `/help` | Lista de comandos |
| `claude --bare` | Sessão sem hooks/auto-memory |
| `claude plugin list` | Ver plugins instalados |

### Graphify

| Comando | Função |
|---|---|
| `graphify <path>` | Pipeline completo |
| `graphify update <path>` | Re-extrair só modificados |
| `graphify update <path> --force` | Re-extrair tudo |
| `graphify query "..."` | Consulta semântica |
| `graphify path "A" "B"` | Caminho entre conceitos |
| `graphify explain "X"` | Explicação de um nó |
| `graphify merge-graphs ... --out merged.json` | Meta-grafo multi-vault |

## 11.4 Glossário

| Termo | Significado |
|---|---|
| **Atomic note** | Nota com uma e apenas uma ideia |
| **Backlink** | Link automático criado quando outra nota cita esta via `[[wikilink]]` |
| **CODE** | Capture/Organize/Distill/Express — ciclo proposto por Tiago Forte |
| **Daily note** | Nota diária por data, captura crua + reflexão |
| **Dataview** | Plugin do Obsidian para consultas tipo SQL em cima do vault |
| **Evergreen note** | Nota que cresce ao longo do tempo, contrastando com notas-de-momento |
| **Frontmatter** | Bloco YAML no topo da nota com metadados (`tipo:`, `data:`, `tags:`) |
| **God node** | Nó mais conectado no grafo — conceito central do vault |
| **Graph view** | Visualização em rede do vault no Obsidian |
| **MOC** | Map of Content — nota-índice que agrupa outras notas por tema |
| **PARA** | Projects/Areas/Resources/Archives — organização proposta por Forte |
| **PKM** | Personal Knowledge Management |
| **Slug** | Versão normalizada de string para URL/nome de arquivo (sem espaço, sem acento) |
| **Templater** | Plugin do Obsidian para templates com lógica JavaScript |
| **Vault** | Pasta de arquivos `.md` tratada pelo Obsidian como sistema único |
| **Wikilink** | `[[Nome da Nota]]` no Obsidian, link bidirecional |
| **Zettelkasten** | Método de notas conectadas inventado por Niklas Luhmann |

## 11.5 ⭐ Regras de ouro da colaboração com IA agêntica

Estas são **regras universais** para usar Claude Code (ou qualquer agente de IA) com seu Segundo Cérebro. Não são "best practices" abstratas — são restrições concretas que evitam dor real.

### Regra 1 — O vault é seu cérebro externo

**Consulte o vault ANTES de investigar fora.** Atualize o vault QUANDO tomar decisão, gerar artefato ou receber input externo importante.

**Why:** Se você consulta Google antes de consultar o vault, você não está construindo Segundo Cérebro — está construindo decoração. O vault só vira cérebro quando ele é o **primeiro lugar de consulta**.

**How to apply:** Ao iniciar tarefa: "o que meu vault já sabe sobre isto?" antes de "o que o Google sabe?".

### Regra 2 — Início de sessão: abrir o vault

Em **toda** sessão de trabalho, o vault deve estar aberto no Obsidian e (se for usar) o Claude Code deve estar na pasta correta.

**Why:** Sem o vault aberto, a IA não consegue acessar contexto. Você acaba dependendo de memória curta ou recolando coisa que já está no vault.

**How to apply:** Atalho de teclado para abrir vault. Ritual: ao começar trabalho intelectual, primeiro abre vault, depois qualquer outra coisa.

### Regra 3 — Fim de sessão: salvar e commitar

Ao terminar a sessão (ou quando o trabalho de hoje encerra), faça **git add + git commit + git push**.

**Why:** Sem commit, o trabalho da sessão fica sujeito a perda. Plugin Obsidian Git ajuda, mas tem latência. Commit manual no fim consolida.

**How to apply:** Hábito antes de fechar o laptop. 30 segundos. Salva semanas de retrabalho potencial.

### Regra 4 — Separação de domínios em vaults distintos

Vault **pessoal** (vida, trabalho, leituras, decisões) é separado de vault **institucional** (projetos com governança própria, dados de terceiros, equipes).

**Why:** Misturar viola privacidade (institucional vaza pessoal e vice-versa) e governança (regras de compartilhamento diferem). Não dá pra ter um único vault gigante.

**How to apply:** Decidir no setup. Se um projeto cresce a ponto de exigir governança própria (compartilhamento, prazos, dados sensíveis), spawn vault próprio. Use meta-grafo Graphify (Cap. 7.6) para busca cruzada.

### Regra 5 — Registro de uso de skill/agent

Quando usar skill/agent não-trivial (Graphify pipeline grande, importador batch, refatoração assistida), **documente** em uma nota dentro do vault.

**Why:** Sem registro, você esquece o que funcionou. Da próxima vez tenta a mesma coisa e se surpreende.

**How to apply:** Crie pasta `_meta/usos-ia/` com nota por uso: `aaaa-mm-dd-<descricao>.md`. Frontmatter mínimo: `skill:`, `objetivo:`, `resultado: sucesso/parcial/fracasso`, `aprendizado:`.

### Regra 6 — Memória deliberada

Salve memórias no Claude Code (`/remember` ou via instrução natural) ao tomar **decisão** sobre o sistema, **não** ao narrar progresso.

**Why:** Memória virou commodity no Claude Code, mas memória ruim (narração de ação) entulha. Memória boa (decisão consolidada) acelera retomada.

**How to apply:** Pergunta: "isto vale uma memória?" Se for fato com prazo de validade, não vale. Se for **decisão estável**, vale.

### Regra 7 — Não inventar dados

NUNCA permita que a IA fabrique fato real (nome, data, decisão, evento). Se ela não tem no vault, a resposta correta é **"não encontrei isso registrado"**.

**Why:** LLMs alucinam quando pressionadas a "lembrar". Você confia, acumula falsa memória, pesquisa baseada em pó.

**How to apply:** Em todos os prompts de retomada, force citação de fonte: "se a informação não está numa nota específica do vault, diga 'não encontrei' em vez de inferir".

### Regra 8 — Padrão de vault institucional

Cada projeto institucional sério tem **vault próprio**, irmão do código (se houver), com governança documentada.

**Why:** Projetos sérios duram anos, envolvem terceiros, têm dados sensíveis. Tentar acomodar tudo em vault pessoal vira pesadelo.

**How to apply:** Trigger para spawn vault: projeto vai durar >6 meses + envolve outras pessoas + tem dados que não podem misturar com pessoal. Spawn = nova pasta + novo repo Git + governança em `_meta/governanca.md`.

### Regra 9 — Acentuação obrigatória em PT-BR

Conteúdo visível ao usuário (suas notas, templates, mensagens) em português **deve usar acentos corretos** (á, é, í, ó, ú, ã, õ, â, ê, ô, ç).

**Why:** Texto sem acento dificulta busca (Obsidian faz busca exata), parece descuidado, e quebra leitura natural.

**How to apply:** No setup, configure teclado com layout PT-BR. Configure Obsidian para auto-correção se preferir. Templates: sempre revisar.

### Regra 10 — Meta-grafo entre vaults

Vaults separados fisicamente podem (e devem) ser conectados via **meta-grafo Graphify** para busca unificada.

**Why:** Você quer separação física (governança) MAS busca transversal (encontrar conceito X em qualquer vault). Meta-grafo resolve essa tensão.

**How to apply:** Comando trimestral:
```bash
graphify merge-graphs \
  <vault1>/graphify-out/graph.json \
  <vault2>/graphify-out/graph.json \
  --out ~/.graphify/meta-graph/merged.json
```
E configure Claude Code para apontar pra esse merge ao receber query cross-vault.

### Resumo executivo das 10 regras

| # | Regra | Frequência |
|---|---|---|
| 1 | Vault é cérebro externo (consulte antes de investigar) | Toda tarefa intelectual |
| 2 | Início de sessão: abrir vault | Toda sessão |
| 3 | Fim de sessão: salvar e commitar | Toda sessão |
| 4 | Separação de domínios em vaults distintos | Decisão de arquitetura |
| 5 | Registro de uso de skill/agent | Cada uso não-trivial |
| 6 | Memória deliberada (decisões, não narração) | Ao decidir |
| 7 | Não inventar dados | Toda query ao agente |
| 8 | Padrão de vault institucional | Ao spawnar projeto sério |
| 9 | Acentuação PT-BR obrigatória | Sempre |
| 10 | Meta-grafo entre vaults | Trimestralmente (junto do quarterly) |

## 11.6 Roadmap do livrinho

| Versão | Conteúdo | ETA |
|---|---|---|
| **0.1** (atual) | 12 capítulos + 5 regras de ouro + templates. PT-BR. | Maio/2026 |
| **0.2** | Screenshots em todos capítulos. Vídeo walkthrough. | Q3/2026 |
| **0.3** | Tradução EN. Capítulo extra: integração com mobile workflows. | Q4/2026 |
| **1.0** | Revisão por leitores beta. Capítulos por perfil expandidos. PDF impresso open access. | 2027 |

## 11.7 Como contribuir

Issues e pull requests em https://github.com/ricamesq/segundo-cerebro-praxis.

Áreas onde contribuição é especialmente bem-vinda:
- Templates para domínios específicos (saúde mental, criação artística, sala de aula)
- Scripts adaptados para Mac/Linux (este livrinho foca em Windows)
- Importadores para outras ferramentas (Notion, Roam, Logseq)
- Tradução para inglês ou espanhol
- Screenshots e walkthroughs em vídeo
- Armadilhas novas que você encontrar

## 11.8 Livrinho-irmão

Para pesquisa acadêmica intensiva (Zotero + bibliometria + VOSviewer), consulte [**Pesquisa IA Práxis**](https://github.com/ricamesq/pesquisa-ia-praxis) — segue a mesma DNA estrutural, mas com stack e fluxos específicos para corpus bibliográfico.

---

> 📚 **Próximo:** [99 — Referências](99-referencias.md)
