# Capítulo 7 — O agente lendo seu vault

> Este capítulo é onde Segundo Cérebro 2026 diverge de Forte (2022) e Ahrens (2017). Eles não tinham agente que lê o vault inteiro. Você tem.

## 7.1 O que muda quando o agente lê tudo

A maioria dos usuários de IA cola texto pequeno no chat. O agente responde com o que cabe naquele snippet.

Claude Code com **auto-memory** + **Graphify** muda o jogo: o agente tem acesso ao **vault inteiro** mais o **grafo de conceitos extraídos** dele. Consultas que antes eram impossíveis viram comuns:

- "O que eu decidi sobre X em 2025?" — busca em decisões e justifica
- "Quais notas dialogam com o conceito Y mesmo sem wikilink explícito?" — Graphify acha relações inferidas
- "Como meu pensamento sobre tema Z evoluiu nos últimos 6 meses?" — varre daily notes + áreas

🎯 **Não é busca textual.** É **busca semântica em grafo de conhecimento próprio**.

## 7.2 Auto-memory persistente entre sessões

O Claude Code mantém um sistema de memória em `~/.claude/projects/<hash>/memory/`. Tipos:

| Tipo | Conteúdo | Exemplo |
|---|---|---|
| **user** | Quem você é | "Profissional em transição de carreira, perfil analítico" |
| **feedback** | Como você quer trabalhar | "Sempre confirmar antes de fazer push em repo público" |
| **project** | Estado de iniciativas | "Vault está em <caminho>, ritual semanal aos sábados 10h" |
| **reference** | Recursos externos | "Notas do trabalho ficam no vault corporativo X" |

### Como ler memórias

Em nova sessão, o Claude lê **automaticamente** a memória ao iniciar. Você pode disparar manualmente:

```
Você: "o que você sabe sobre mim e este vault?"

Claude: lista as memórias salvas
```

### Como salvar memórias deliberadamente

```
Você: "salva na memória: minha convenção pra dailies é começar com
       'manhã/tarde/noite' como bullets, depois 'capturas do dia',
       depois 'reflexão'. Não inverter."
```

🎯 **Salve no momento da decisão**, não depois. Memória registrada uma semana depois já está distorcida.

### Como apagar/atualizar memórias

```
Você: "esquece a memória sobre meu antigo ritual semanal — agora é
       sábado de manhã, não domingo."
```

## 7.3 Graphify — o grafo do seu cérebro

O Graphify processa seu vault e gera três artefatos em `<vault>/graphify-out/`:

| Artefato | Conteúdo | Uso |
|---|---|---|
| `graph.json` | Grafo completo (nós + arestas) | Consumido pelo Claude para queries |
| `graph.html` | Visualização interativa | Você abre no navegador para explorar |
| `GRAPH_REPORT.md` | Relatório em linguagem natural | Você lê com café |

### O que o Graphify extrai

- **Nós**: conceitos, pessoas, projetos, decisões, livros mencionados, ideias
- **Arestas**: relações entre nós, classificadas como:
  - **EXTRACTED** — está literalmente escrito ("X cita Y", "X é projeto de Z")
  - **INFERRED** — inferido pelo modelo ("X provavelmente relacionado a Y pelo conteúdo")
  - **AMBIGUOUS** — incerto, marcado para revisão

🎯 **Confidence score** em cada aresta INFERRED permite filtragem ("me mostra só relações com confidence ≥ 0.85").

### Quando rodar

| Tamanho do vault | Frequência sugerida |
|---|---|
| <50 notas | Quando você sentir vontade |
| 50-200 | Semanal |
| 200-1000 | Semanal ou após mudança grande |
| >1000 | Bi-semanal, modo incremental (`--update`) |

### Como rodar

```bash
# Pipeline completo via skill Claude Code
/graphify "<caminho do vault>"

# Ou via CLI direto
graphify <caminho do vault>

# Incremental (re-extrair apenas o que mudou)
graphify update <caminho do vault>
```

## 7.4 Queries úteis para o vault via Claude Code

Cole no Claude Code dentro da pasta do vault:

### Recuperação semântica

```
Procure no vault todas as menções a [conceito X]. Liste:
1. Notas onde aparece explicitamente
2. Notas relacionadas conceitualmente (via graphify, marca como INFERRED)
3. Quando aparece pela primeira vez (data da nota mais antiga)
```

### Linha do tempo de pensamento

```
Como minha posição sobre [tema Y] evoluiu? Varre:
1. Daily notes (procura menções)
2. Areas/[area relacionada]
3. Decisões registradas

Monta linha do tempo: data + posição naquele momento.
Identifica mudanças de rumo (e quando aconteceram).
```

### Detecção de gaps

```
Olhando para minha [Area de X], onde estão as lacunas?
Procura no graphify-out por nós isolados (sem conexão forte) e
sub-temas que aparecem mencionados mas sem nota dedicada.
```

### Caminho entre conceitos

```
Existe caminho de [conceito A] até [conceito B] no meu vault?
Mostra os nós intermediários — me ajuda a entender se já fiz essa
conexão ou se ela é nova.
```

### Identificação de "god nodes"

```
Quais são os 5 conceitos mais centrais do meu vault hoje (pelo grafo)?
Esses são os pilares do meu pensamento — quero conferir se ainda
representam o que importa.
```

## 7.5 Subagents — paralelismo para tarefas grandes

Quando você precisa processar muitas notas, o Claude Code dispatch **subagents** em paralelo:

```
Você: "Processa todas as 200 notas do meu Inbox: extrai metadados
      (data implícita, temas mencionados), sugere PARA folder, e
      gera relatório com proposta. NÃO mova nada ainda — só relatório."
```

Claude dispara 5-10 subagents em paralelo, cada um cuidando de chunk de 20-30 notas. Output volta em ~2 minutos em vez de 30.

🎯 **Use subagents para batches**, não para pergunta-resposta.

## 7.6 Meta-grafo entre múltiplos vaults

Se você tem vaults separados (Cap. 6.6), use `graphify merge-graphs` para criar **índice unificado** sem misturar conteúdo:

```bash
graphify merge-graphs \
  "C:/.../vault_pessoal/graphify-out/graph.json" \
  "C:/.../vault_trabalho/graphify-out/graph.json" \
  --out ~/.graphify/meta-graph/merged.json
```

Agora você pode consultar **transversalmente**:

```
Você (no Claude Code do vault pessoal):
"Existe conceito X em algum dos meus outros vaults?
 Usa o meta-grafo em ~/.graphify/meta-graph/merged.json"

Claude: "Sim — conceito X aparece em vault_trabalho/notas/projeto-Y.
        Esse vault NÃO está aberto neste contexto; abra lá pra ver
        detalhes. Aqui no vault pessoal, conceito relacionado é Z."
```

🎯 **Separação física + busca unificada** = o melhor dos dois mundos.

## 7.7 Limites éticos — o que o agente NÃO deve fazer

Esse é o capítulo mais importante. Sem limites claros, o agente vira problema.

### Não decidir por você

❌ **Mau uso**: "Claude, organize meu Inbox e move pro PARA."
✅ **Bom uso**: "Claude, examine meu Inbox e PROPONHA classificação. Eu confirmo."

A decisão de **o que vai onde** é sua. O Claude implementa.

### Não inventar memórias

❌ **Mau uso**: "Claude, o que eu sempre senti sobre X?" (sem você ter escrito sobre X)
✅ **Bom uso**: "Claude, o que JÁ ESCREVI sobre X?" (busca no vault, retorna só o que existe)

LLMs alucinam quando pressionados a "lembrar" sem ter o conteúdo. **Sempre force o Claude a citar fonte** (qual nota, qual data).

🎯 **Regra de ouro**: **NUNCA permita o agente fabricar fato real**. Se você pergunta sobre histórico e o vault não tem registro, a resposta correta é "não encontrei nada no vault sobre isso", não inferência.

### Não destilar sem você ler

❌ **Mau uso**: "Claude, resume todas as minhas notas do mês"
✅ **Bom uso**: "Claude, lista as 10 notas que mais mudaram este mês. Vou ler eu."

Destilação é cognitivamente ativa. Se o Claude destila por você, você não internaliza nada — só vira leitor de IA em vez de criador.

### Não rodar batches sem dry-run

Antes de qualquer operação em massa:

```
Você: "antes de executar, me mostra exatamente que arquivos seriam
       afetados e que mudança seriam feitas. Não modifica nada
       ainda."

Claude: lista de arquivos + diffs propostos

Você: revisa, ajusta, aprova

Claude: agora roda
```

### Não fazer git push sem confirmação

Especialmente em repo público:

```
Claude: "Vou fazer push de N arquivos. Posso?"
Você: revisa `git status`, `git diff`, então "pode"
```

🎯 **read-only é livre, write requer confirmação, push requer revisão**.

## 7.8 Privacidade e LGPD

Seu vault pode conter:

- Dados de saúde (consultas, medicamentos) — categoria **especial** pela LGPD
- Informações financeiras
- Reflexões íntimas
- Decisões profissionais sensíveis
- Nomes e contatos de outras pessoas (dados de terceiros)

Cuidados práticos:

1. **Vault sempre em repo PRIVADO**. Repete: sempre privado.
2. **Não comite dados de outras pessoas sem consentimento** — se você anota detalhes íntimos de amigos, considere se quer mesmo registrar.
3. **Auto-memory do Claude Code é local** (sua máquina), mas conteúdo enviado em prompts vai para servidores Anthropic. Política deles: não treinam em conteúdo de plano pago (Pro). Verifique a versão atual da política.
4. **Cuidado com screenshots/exports** — se você gerar PDF do vault para apresentar, revise o que vai dentro.
5. **Backup criptografado** se sair do disco local (use rclone com encryption para cloud externo).

🎯 **Regra de paranoia útil**: imagine que cada nota do seu vault pode aparecer em um leak. Se ler isso te incomoda, ou a nota é privada demais (não escreve), ou seu sistema de privacidade é frágil demais (reforça).

## 7.9 Recapitulando

Você agora tem:

- ✅ Vault Obsidian organizado em PARA (Cap. 4-6)
- ✅ Git versionando tudo
- ✅ Graphify lendo o vault e construindo grafo conceitual
- ✅ Claude Code com auto-memory + acesso ao vault inteiro
- ✅ Vocabulário de queries úteis
- ✅ Limites éticos claros

A próxima pergunta é: **como manter isso vivo** sem virar curador full-time da própria vida? Ritual mínimo.

---

> 📚 **Próximo capítulo:** [08 — Manutenção e ritual](08-manutencao-ritual.md)
