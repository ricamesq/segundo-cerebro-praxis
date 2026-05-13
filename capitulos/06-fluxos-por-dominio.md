# Capítulo 6 — Fluxos por domínio ⭐ (NÚCLEO DO LIVRO)

> Este é o coração do livrinho. Os cinco fluxos abaixo cobrem o uso real de um Segundo Cérebro pessoal. Você não precisa adotar todos de uma vez — comece pelo domínio mais doloroso da sua vida hoje.

## 6.1 Vida pessoal

### O problema

Você esqueceu o nome do dentista que sua amiga indicou. Tomou decisão sobre dieta em janeiro e em junho não lembra do porquê. Sabe que existe uma rotina de meditação que funcionou para você por 3 meses, mas não acha onde anotou.

### Estrutura sugerida no vault

```
20 - Areas/
├── Saude/
│   ├── _saude.md                       ← MOC da área
│   ├── medicos-confiavies.md           ← lista evergreen
│   ├── medicamentos-em-uso.md          ← lista atual
│   └── rotina-fisica-2026.md           ← versionada (rotina-fisica-2025.md no Arquivo)
├── Financas/
│   ├── _financas.md
│   ├── orcamento-mensal.md
│   └── grandes-decisoes.md             ← compra de casa, mudança, investimento
├── Familia/
│   ├── _familia.md
│   ├── aniversarios.md                 ← com lembrete via Dataview
│   └── tradicoes-anuais.md
└── Habitos/
    ├── _habitos.md
    ├── habitos-ativos.md
    └── habitos-abandonados.md          ← e o porquê
```

### Fluxo concreto

**Quando você vai ao médico:**
1. Pega o relatório. Tira foto ou recebe PDF.
2. Cria nota em `20 - Areas/Saude/consultas/aaaa-mm-dd-<medico>.md`
3. Frontmatter: `tipo: consulta, medico: [[Dr X]], especialidade: cardiologia, data: 2026-05-15`
4. Body: 3 bullets do que foi dito, próximos passos, exames pedidos
5. Wikilink para `[[medicamentos-em-uso]]` se houver mudança
6. Daily commita automático em 30s

**Quando você tem reflexão sobre hábito que está mudando:**
1. Abre a daily note de hoje (atalho `Ctrl+Shift+D`)
2. Escreve a reflexão em prosa
3. Termina com **wikilink** para `[[Habitos/_habitos]]` ou nota específica
4. Trimestralmente, abre a área e destila as reflexões soltas em nota evergreen `padroes-de-vida-q2-2026.md`

### Indicador de saúde do fluxo

- ✅ Você consegue responder em 1 minuto: "qual o nome do oftalmologista que me atendeu em fevereiro?"
- ✅ Você consegue responder em 5 minutos: "como meu sono mudou nos últimos 3 meses?" (via daily notes + Dataview)
- ❌ Se você ainda procura no WhatsApp para essas perguntas, o fluxo não pegou.

## 6.2 Trabalho profissional

### O problema

Você participa de 30 reuniões por mês e lembra de talvez 3. Decisões tomadas em janeiro precisam ser justificadas em junho. Você compromete com prazos sem ter mapa de capacidade.

### Estrutura sugerida no vault

```
10 - Projetos/
├── _projetos-ativos.md                 ← MOC + Dataview de projetos
├── projeto-X-cliente-A/
│   ├── _projeto-X.md                   ← nota-índice do projeto
│   ├── briefing.md                     ← objetivos e escopo
│   ├── decisoes/
│   │   ├── 2026-04-15-escolha-stack.md
│   │   └── 2026-05-02-mudanca-escopo.md
│   ├── reunioes/
│   │   ├── 2026-04-10-kickoff.md
│   │   └── 2026-04-24-revisao-1.md
│   └── entregas/
└── projeto-Y/
    └── ...

20 - Areas/
└── Carreira/
    ├── _carreira.md
    ├── objetivos-2026.md
    ├── habilidades-desenvolvendo.md
    └── feedback-recebido.md
```

### Fluxo concreto

**Quando você entra em uma reunião:**
1. Cria nota a partir do template `reuniao.md` (você cria esse template adicional)
2. Frontmatter: `tipo: reuniao, projeto: [[projeto-X]], data: 2026-05-15, participantes: [...]`
3. Body durante a reunião: bullets crus, decisões em destaque
4. Termina com seção "**Próximos passos**" (checklist `- [ ]`)
5. Cada decisão importante vira nota separada em `decisoes/` (atomic note)

**Quando você toma decisão importante:**
1. Abre nota em `decisoes/aaaa-mm-dd-<titulo-decisao>.md`
2. Estrutura: **Contexto** (por quê), **Opções consideradas**, **Decisão**, **Justificativa**, **Como saberei se erramos**
3. Wikilink no projeto-mãe (`_projeto-X.md`)

🎯 **Decisão sem justificativa não vira evergreen** — vira fardo. A justificativa é o que faz a decisão revisitar-se.

### Fluxo de revisão

- Diário (5 min): listar decisões pendentes nos projetos ativos
- Semanal (20 min): atualizar `_projetos-ativos.md`; mover concluídos para `90 - Arquivo`
- Trimestral (1h): retrospectiva dos projetos do trimestre

## 6.3 Leituras (livros, papers, posts, podcasts, vídeos)

### O problema

Você leu 5 livros este ano. Cita 2. Os outros 3 escorreram. Anotou em 4 lugares diferentes (Kindle highlights, Notion, papel, nada). Sente que está "lendo para esquecer".

### Estrutura sugerida no vault

```
30 - Recursos/
├── Livros/
│   ├── _livros.md                      ← MOC
│   ├── 2026/
│   │   ├── @sapiens.md
│   │   ├── @smart-notes.md
│   │   └── @basb.md
│   └── 2025/
│       └── ...
├── Artigos/
│   ├── _artigos.md
│   └── (organizados por ano ou tema)
├── Podcasts/
│   └── (similar)
└── Videos/
    └── (similar)
```

🎯 **Convenção**: notas de leitura começam com `@` no nome — fica visualmente distinto e ordena junto na listagem.

### Fluxo concreto

**Captura (durante a leitura):**

1. Vai destacando no Kindle / fazendo marginalia
2. Periodicamente (cada capítulo, ou cada 30 min), exporta destaques para `00 - Inbox/`
3. Não tenta destilar agora — só captura

**Destilação (após terminar):**

1. Abre nota nova em `30 - Recursos/Livros/aaaa/@<slug-do-livro>.md`
2. Usa o template `recurso.md` adaptado:

```markdown
---
tipo: livro
titulo: 
autor: 
ano: 
li-em: 2026-05
status: lido / em-leitura / abandonado
nota: 4 / 5
---

# @<slug>

## 1 frase sobre o livro
<!-- O que esse livro é em 1 frase? -->

## Por que li
<!-- O que esperava encontrar? -->

## 3 ideias principais
1. 
2. 
3. 

## Citações marcantes
> 

## Conexões com o que já sei
- [[]]

## O que mudou para mim
<!-- Como minha prática vai ser diferente após ler? -->

## Para retomar quando
<!-- Em que contexto futuro essa leitura volta a importar? -->
```

3. Destila os destaques crus em poucas ideias atômicas
4. Cada ideia central importante **pode virar atomic note separada** em `30 - Recursos/conceitos/`

### Indicador de saúde

- ✅ Você consegue responder: "qual a tese de Sapiens em uma frase?" 6 meses depois de ler
- ✅ Você consegue listar 3 livros que conectam com tema X
- ❌ Se você precisa pesquisar de novo cada vez que vai citar, a leitura passou sem deixar rastro

🎯 **Regra de aderência**: se 6 semanas depois do destilamento você não revisitou nenhuma vez, o livro provavelmente não pegou. Está OK — nem todo livro merece evergreen.

## 6.4 Projetos e decisões pessoais

### O problema

Você está pensando em mudar de cidade, abrir um negócio, voltar a estudar. Pensamentos voltam toda semana sem registro. Quando decide algo, esquece o porquê. Quando muda de ideia, parece "ter caído de paraquedas".

### Estrutura sugerida no vault

```
10 - Projetos/
└── pessoais/
    ├── _projetos-pessoais.md
    ├── mudanca-cidade-2026/
    │   ├── _projeto.md
    │   ├── pros-contras.md
    │   ├── pesquisa-cidades.md
    │   └── decisoes/
    └── retornar-estudos/
        └── ...

20 - Areas/
└── Decisoes-de-vida/
    ├── _decisoes.md
    ├── 2026-pacto-anual.md             ← decisões anuais que valem o ano todo
    └── decisoes-revisitadas/           ← decisões que você re-tomou
```

### Fluxo concreto

**Para um projeto pessoal em incubação** (você está pensando, ainda não decidiu):

1. Cria pasta `10 - Projetos/pessoais/<slug>/` mesmo se for "talvez"
2. Cria `_projeto.md` com seção "**Por que estou considerando isso**"
3. Daily notes: quando o tema voltar à mente, escreve na daily + wikilink ao projeto
4. Mensal: revisa o projeto e decide: **avança / pausa / arquiva**

**Quando você toma decisão pessoal importante:**

```markdown
---
tipo: decisao-pessoal
data: 2026-05-15
tema: 
revisitar-em: 2027-05-15
---

# Decisão: <título>

## Contexto
<!-- Onde eu estava na vida quando decidi? -->

## Opções consideradas
- 
- 
- 

## O que escolhi
- 

## Por que escolhi
- 

## O que me preocupa
- 

## Como saberei se errei
<!-- Que sinal me faria reconsiderar? Quando vou revisar? -->

## Conexões
- [[]]
```

🎯 **"Como saberei se errei?"** é a pergunta mais importante. Decisão sem critério de revisão fica zumbi — nem viva nem morta.

### Versionamento de decisões re-tomadas

Quando você re-decide algo (digamos, em maio decidiu mudar de cidade; em outubro mudou de ideia):

1. **NÃO apaga a decisão original**
2. Cria nova nota em `decisoes-revisitadas/2026-10-XX-revisao-mudanca.md`
3. Linka para a original
4. Documenta: **o que mudou no contexto** que justifica re-decisão

Você está construindo histórico mental honesto, não currículo politicamente conveniente.

## 6.5 Estudos formais (cursos, certificações, palestras)

### O problema

Você fez curso de 40 horas em janeiro. Em junho lembra de 4. Pagou caro. Frustração.

### Estrutura sugerida no vault

```
30 - Recursos/
└── Cursos/
    ├── _cursos.md                      ← MOC
    ├── <slug-curso>-2026/
    │   ├── _curso.md                   ← índice
    │   ├── aulas/
    │   │   ├── aula-01-titulo.md
    │   │   ├── aula-02-titulo.md
    │   │   └── ...
    │   ├── exercicios/
    │   ├── projeto-final/
    │   └── certificado.pdf
    └── ...
```

### Fluxo concreto

**Durante uma aula:**
1. Cria `aulas/aula-NN-titulo.md` antes da aula começar
2. Frontmatter: `curso: [[<slug>]], aula: 1, data: 2026-05-15, duracao: 2h`
3. Body durante a aula: notas em bullets, sem se preocupar com elegância
4. **NOVO conceito** = wikilink para nota futura, mesmo que ainda não exista (`[[Cluster K-means]]` pode virar nota depois)

**Depois da aula (10 minutos):**
1. Lê o que escreveu
2. Marca em destaque as 1-3 ideias mais importantes
3. Se alguma virou atomic note potencial, cria a nota em `30 - Recursos/conceitos/`

**Ao final do curso:**
1. Abre `_curso.md` e escreve seção "**3 coisas que levo daqui**"
2. Cria checklist de práticas que vão entrar nas suas áreas (`20 - Areas/`)
3. Wikilinks dessas práticas nas áreas relevantes

🎯 **Curso sem prática subsequente é entretenimento.** O fluxo só fecha quando os conceitos do curso geraram **mudança de prática** em alguma área.

## 6.6 Como combinar os fluxos sem misturar

A regra de ouro do Segundo Cérebro pessoal:

> **Um vault, múltiplos domínios. Cada domínio respira no seu PARA. Os wikilinks atravessam livremente.**

Você **não** deve criar:
- Um vault de trabalho separado do vault pessoal
- Subpastas profundas tipo `Trabalho/Empresa/Equipe/Projeto/`
- Tags hierárquicas como `#vida/saude/cardio/exames`

Você **deve** ter:
- Um vault pessoal com 5-7 grandes áreas no PARA
- Wikilinks que cruzam áreas (a reunião de trabalho menciona um livro pessoal? wikilink. O hábito de leitura vem de uma reflexão? wikilink.)
- Tags chatas e poucas (`#urgente`, `#a-revisitar`, `#evergreen-em-construcao`)

### Casos onde separação de vaults faz sentido

Crie **vaults separados** quando:

1. **Privacidade legal/contratual** — projeto institucional onde dados não podem misturar com pessoal
2. **Pesquisa acadêmica intensiva** — quando o corpus bibliográfico é grande (≥ 1.000 refs) e você usa Zotero + bibliometria
3. **Colaboração com terceiros** — vault que você compartilha com sócios/parceiros

Para os casos 1 e 3, mantenha vault separado **fisicamente** (pasta + repo Git distintos), mas use **meta-grafo Graphify** para buscar transversalmente sem misturar conteúdo (ver Cap. 7).

🎯 **Regra**: separação física por **governança** (privacidade, compartilhamento), nunca por **tópico** (saúde × leituras × trabalho ficam no mesmo vault).

## 6.7 Como começar pequeno

Não tente implementar os 5 fluxos no dia 1. Recomendação:

| Semana | Fluxo a adotar |
|---|---|
| 1 | Daily notes + Inbox (captura crua) |
| 2 | Áreas básicas (Saúde, Finanças, Trabalho) — só MOC + 3-5 notas |
| 3 | Um projeto (qualquer um) |
| 4 | Notas de uma leitura |
| 5-8 | Os outros domínios conforme dor aparecer |

🎯 **Fluxo adotado < fluxo perfeito.** Vault com 30 notas mal organizadas vivo é melhor que vault com 300 notas perfeitamente organizadas que você não usa.

## 6.8 Recapitulando

| Domínio | Pergunta-chave | Output esperado |
|---|---|---|
| Vida pessoal | "Cuido bem da minha saúde, finanças, família?" | Áreas estáveis + reflexões trimestrais |
| Trabalho | "Que decisões tomei e por quê?" | Projetos + decisões versionadas |
| Leituras | "O que aprendi com X?" | Atomic notes que viram evergreen |
| Projetos pessoais | "Por que decidi (ou ainda não)?" | Decisões com critério de revisão |
| Estudos | "Como aplico o que estudei?" | Conexão entre cursos e mudança de prática |

E **todos atravessados por wikilinks** que conectam livremente.

---

> 📚 **Próximo capítulo:** [07 — O agente lendo seu vault](07-agente-lendo-seu-vault.md)
