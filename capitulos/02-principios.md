# Capítulo 2 — Princípios em uma página

> Os clássicos do PKM (Forte, Ahrens, Matuschak) cabem em **cinco ideias**. Este capítulo as lista, cita as fontes, e marca o que você precisa saber para o resto do livro.

## 2.1 CODE — Capture, Organize, Distill, Express (Forte)

O ciclo proposto por Tiago Forte em *Building a Second Brain* (2022) tem quatro fases:

| Fase | Ação | Onde aparece no vault |
|---|---|---|
| **Capture** | Você puxa para dentro do vault tudo que ressoa | Inbox |
| **Organize** | Você classifica por **utilidade** (para qual projeto/área serve), não por **categoria** | PARA |
| **Distill** | Você destila as notas centrais em versões progressivamente mais curtas e portáteis | Progressive summarization |
| **Express** | Você usa o destilado para escrever, decidir, criar | Saídas: posts, docs, decisões |

🎯 **A ordem importa.** Tentar destilar sem ter capturado o suficiente gera análises rasas. Tentar expressar sem ter destilado gera texto inflado.

A maioria das pessoas trava em **Capture** (anota tudo, processa nada) ou em **Organize** (passa fim de semana refatorando taxonomia). Os fluxos do Cap. 6 são desenhados para fazer você chegar até **Express**.

## 2.2 PARA — Projects, Areas, Resources, Archives (Forte)

A organização proposta por Forte tem **quatro pastas** no topo do vault, classificadas por **horizonte de ação**:

| Pasta | Conteúdo | Horizonte |
|---|---|---|
| **Projects** | Coisas com **prazo** e **resultado esperado** | Semanas a meses |
| **Areas** | Responsabilidades contínuas sem prazo (saúde, finanças, carreira) | Anos |
| **Resources** | Material de referência por tema (livros, artigos, código) | Indefinido |
| **Archives** | Concluído ou abandonado | Memória passada |

🎯 **Critério decisivo**: a nota tem prazo? → Project. Não tem mas é responsabilidade tua? → Area. Sem prazo, sem responsabilidade, só interessa? → Resource. Está pronto/encerrado? → Archive.

⚠️ **Não crie subpastas profundas dentro de cada uma.** O sistema fura se você criar `Areas/Saude/Cardio/Exames/`. Use tags e wikilinks para sub-classificação.

## 2.3 Atomic notes (Ahrens / Zettelkasten)

Sönke Ahrens em *How to Take Smart Notes* (2017) recupera o método de **Niklas Luhmann** (sociólogo alemão que produziu 70 livros em 30 anos usando um sistema de fichas com 90.000 notas conectadas).

A regra central é **atomicidade**:

> Cada nota expressa **uma e apenas uma ideia**.

Exemplo de nota **NÃO atômica** (ruim):
```
# Leitura de Forte
- Ele propõe PARA
- Critério é horizonte de ação
- Diferente de hierarquia tradicional
- Atomic notes também são importantes
- Recomenda capture em ferramenta diferente da organize
```

5 ideias em uma nota. Qual delas você vai conseguir reusar três meses depois? Nenhuma — a nota só existe no contexto da leitura específica.

A mesma informação **atomizada** (boa):
```
# PARA — organização por horizonte de ação
PARA usa horizonte de ação (não tema) como critério de pasta...
Relacionado: [[Atomic notes — uma ideia por nota]]
[[Capture e Organize são fases distintas]]
```

```
# Atomic notes — uma ideia por nota
Cada nota expressa uma e apenas uma ideia...
Origem: [[Niklas Luhmann]] via [[Sönke Ahrens]]
```

```
# Capture e Organize são fases distintas
Capture (puxar pra dentro) e Organize (classificar) não devem misturar...
```

Cada nota agora vira **componente reusável**. Daqui a 6 meses, escrevendo sobre PARA, você puxa exatamente uma. Em 2 anos, escrevendo sobre Luhmann, puxa a outra.

🎯 **Sintoma de não-atomicidade**: você não consegue dar título descritivo à nota. Se o título tem que ser "Leitura do livro X", a nota provavelmente cobre temas demais.

## 2.4 Evergreen notes (Matuschak)

Andy Matuschak (engenheiro, ex-Apple, pesquisador de aprendizagem) propôs em [seu site público](https://notes.andymatuschak.org) o conceito de **evergreen notes** — notas que evoluem ao longo do tempo, em contraste com notas-de-momento.

| Tipo | Vida útil | Exemplo |
|---|---|---|
| **Fleeting notes** | Horas | "Lembrar de chamar João" |
| **Literature notes** | Dias-semanas | "Resumo do livro X" |
| **Evergreen notes** | Anos | "Por que pasta hierárquica não funciona pra PKM" |

🎯 **Evergreen é o objetivo**: você captura fleeting (rapidinho), destila para literature (durante a leitura), e ao longo do tempo **alguns conceitos amadurecem em evergreen** — notas que você revisita, atualiza, conecta.

⚠️ **Erro comum**: tentar criar evergreens direto. Ninguém escreve nota durável no primeiro toque. Capture cru, destile depois, deixe amadurecer.

## 2.5 Wikilink-first: conexões antes de hierarquia

A inovação prática que **muda tudo** em PKM moderno é o **wikilink bidirecional**: `[[Nome da Nota]]` em uma nota cria automaticamente backlink na outra.

Implicação:

> Você não precisa decidir **onde** colocar a nota. Precisa decidir **com o que ela conecta**.

🧰 **Pratique**: ao escrever uma nota nova, antes de pensar em qual pasta vai, escreva **3 wikilinks** para notas existentes que se relacionam. Se você não consegue, ou a nota é nova demais (deixa em Inbox e amadurece), ou ela é fora do escopo do seu vault.

O **graph view** do Obsidian — visualização em rede do vault — é a manifestação visual desse princípio. Você vê seu pensamento como rede, não como árvore.

🎯 **Hierarquia (PARA) é para gerência**. **Wikilinks são para pensamento**. Os dois coexistem.

## 2.6 O que NÃO vai estar aqui

Para manter o foco e evitar paralisia de método, três coisas que **este livro não exige**:

### Zettelkasten ortodoxo

Luhmann numerava as notas com IDs `1.1.2a` etc. Isso é genial para um sociólogo de 70 livros, mas trava iniciantes. Este livro usa **título descritivo + wikilinks**, sem IDs numéricos.

Se você quiser fazer Zettelkasten ortodoxo depois, suas notas continuam servindo — só adiciona ID no frontmatter.

### MOCs (Maps of Content) excessivos

MOC é uma nota-índice que agrupa outras notas por tema. Útil em moderação. **Tóxica em excesso**: você passa mais tempo gerenciando MOCs do que escrevendo.

Este livro recomenda MOCs **só** para grandes áreas de vida (≤5 MOCs no vault total). Para sub-temas, use tags ou Dataview.

### Tagueamento profundo

Você pode taggear cada nota com 20 tags. **Não faça.** Use 0-3 tags por nota, com vocabulário **controlado** (lista fixa que você revisa trimestralmente).

⚠️ Sintomas de tagueamento doente: 300 tags únicas no vault; vários sinônimos da mesma coisa; tags hierárquicas profundas (`#trabalho/projetos/2026/q2`).

🎯 **Tags são para encontrar**, **wikilinks são para conectar**. Se você precisa do tag, é porque a busca textual não acharia.

## 2.7 Recapitulando os 5 princípios

| # | Princípio | O que faz |
|---|---|---|
| 1 | **CODE** | Quatro fases do trabalho intelectual |
| 2 | **PARA** | Quatro pastas no topo, classificadas por horizonte de ação |
| 3 | **Atomic notes** | Uma ideia por nota |
| 4 | **Evergreen notes** | Notas que crescem ao longo do tempo |
| 5 | **Wikilink-first** | Conexões antes de hierarquia |

Esses cinco princípios cabem em uma página. O resto do livro mostra **como implementar** sem virar curador full-time da própria vida.

---

> 📚 **Próximo capítulo:** [03 — Stack mínima](03-stack-minima.md)
