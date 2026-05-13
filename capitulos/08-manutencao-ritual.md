# Capítulo 8 — Manutenção, ritual semanal e governança

> Vault sem ritual vira lixeira em 8 semanas. Este capítulo é sobre o mínimo viável de manutenção: ~35 minutos por semana + ~1 hora por trimestre. Menos que isso e o sistema entropiza.

## 8.1 A regra dos três tempos

Toda manutenção de Segundo Cérebro acontece em três tempos:

| Tempo | Frequência | Duração | Objetivo |
|---|---|---|---|
| **Daily** | Diário (idealmente) | 5 min | Captura limpa + descarregar a mente |
| **Weekly** | Semanal | 30 min | Processar Inbox + revisar projetos |
| **Quarterly** | Trimestral | 1h | Refatorar áreas + arquivar + revisitar decisões |

Total semanal médio: ~35 min/semana + 1h/trimestre.

🎯 **Se você gasta mais que isso, está fazendo demais** (perfeccionismo de taxonomia) **ou capturando demais** (rever filtros de entrada).

## 8.2 Daily review (5 min)

Não é "diário pessoal". É **higiene de captura**.

### Início do dia (2 min)

1. Abre a daily note de hoje (`Ctrl+Shift+D` se configurou atalho)
2. **3 prioridades** do dia em bullets
3. Lê a daily de ontem por 30s — alguma coisa pendente?

### Final do dia (3 min)

1. Volta à daily de hoje
2. Seção "**Capturas do dia**": cola qualquer ideia/citação/observação solta
3. Seção "**Reflexão**": 1-2 frases (não precisa ser literário)
4. Marca tarefas concluídas; move pendentes para amanhã ou para projeto

🎯 **Não fica fazendo wikilink agora.** Captura crua. A organização é trabalho do Weekly.

### Sintomas de daily review saudável

- ✅ Você sabe o que fez ontem em 30 segundos
- ✅ Inbox cresce mas você está em paz com isso (processamento é semanal)
- ✅ Você consulta dailies passadas com frequência

### Sintomas de daily morrendo

- ❌ Dailies vazias por 5+ dias
- ❌ Daily vira lista interminável de tarefas (era pra ser captura, não TODO list)
- ❌ Você abre o vault e fecha sem escrever nada

## 8.3 Weekly review (30 min, sábado de manhã)

Esse é **o** ritual. Sem ele, o vault desmorona. Com ele, sobrevive décadas.

### Estrutura sugerida (30 min cronometrados)

**Bloco 1 — Inbox para zero (10 min)**

1. Abre `00 - Inbox/`
2. Para cada nota:
   - Útil? → vai para PARA (Project, Area, Resource)
   - Não útil mas histórica? → Archive
   - Lixo? → delete
3. Inbox = 0 ao final

🎯 **Inbox zero semanal não é luxo, é higiene.** Inbox que cresce sem limpeza vira buraco negro.

**Bloco 2 — Projetos ativos (10 min)**

1. Abre `_projetos-ativos.md` (MOC)
2. Para cada projeto ativo:
   - Status mudou? → atualiza frontmatter (`status: ativo / pausado / concluido`)
   - Pendência da semana? → adiciona ao plano da próxima
3. Projetos concluídos: move para `90 - Arquivo/` e cria entrada em "**Lições aprendidas**" se aplicável

**Bloco 3 — Áreas (5 min)**

1. Olha as áreas que tiveram movimento na semana (via Dataview, ou na cara mesmo)
2. Identifica se alguma área está sendo **negligenciada** — área sem nota nova em 4+ semanas pode estar:
   - Bem cuidada e estável (OK) ou
   - Sendo evitada (sinal de algo)

**Bloco 4 — Plano da semana seguinte (5 min)**

1. Cria entrada `_meta/plano-aaaa-sem-NN.md`
2. **3 prioridades** macro
3. **1 leitura central** (se houver)
4. **1 ritual a manter** (academia, meditação, sono)
5. Wikilink para projetos relacionados

### O que NÃO fazer no weekly review

- ❌ Refatorar taxonomia ("vou renomear todas as tags hoje")
- ❌ Reformatar templates antigos
- ❌ Reorganizar Resources em sub-pastas
- ❌ Ficar 2h "arrumando o vault"

Refatoração é **trabalho trimestral**. Weekly é processamento de inbox + revisão.

## 8.4 Quarterly review (1h, primeiro sábado do trimestre)

Frequência: 4x por ano. Calendarize com lembrete fixo.

### Estrutura sugerida (60 min)

**Bloco 1 — Retrospectiva (15 min)**

1. Olha as **decisões registradas** no trimestre que passou
2. Para cada decisão importante: **se confirmou?** Mudou de ideia? Resultado?
3. Se você re-decidiu algo: cria entrada em `decisoes-revisitadas/` (não apaga a original)

**Bloco 2 — Arquivamento (15 min)**

1. Olha projetos pausados há 8+ semanas: **arquiva** (você não vai voltar)
2. Olha áreas que sumiram: **deletar ou arquivar**?
3. `90 - Arquivo/` cresce. Está OK — arquivo é memória, não lixo.

**Bloco 3 — Refatoração leve (15 min)**

1. Tags em uso: lista via Dataview ou Tag Pane
2. Tags com 1-2 ocorrências apenas: **delete ou mescla** com tag mais comum
3. Templates: algum precisa atualizar?

🎯 **Refatoração ≠ revolução.** Faz 3 mudanças. Não 30.

**Bloco 4 — Reflexão sobre o sistema (15 min)**

Perguntas-âncora:

- O sistema está me servindo, ou eu estou servindo o sistema?
- Qual fluxo (dos 5 do Cap. 6) está mais saudável? Qual está morrendo?
- O que vou cortar no próximo trimestre?
- O que vou priorizar?

Escreve respostas em `_meta/retrospectiva-aaaa-qN.md`. Wikilink para áreas relacionadas.

## 8.5 Como podar — arquivar vs. deletar vs. refatorar

Três operações distintas:

### Archive (mover para `90 - Arquivo/`)

Quando: conteúdo está **concluído ou abandonado**, mas tem valor histórico.

Exemplos:
- Projeto entregue
- Decisão tomada há 1+ ano (vai pra `decisoes-historicas/`)
- Curso terminado
- Ano antigo de daily notes (move pra `90 - Arquivo/dailies-2024/`)

🎯 **Archive não é delete.** O conteúdo continua buscável e linkável.

### Delete

Quando: conteúdo é **lixo verdadeiro** — sem valor histórico, sem aprendizado.

Exemplos:
- Anotação de meta confidencial que não pode ficar
- Captura claramente errada/duplicada
- Rascunho que nunca virou nada

🎯 **Delete com calma.** Git mantém histórico — sempre dá pra recuperar. Mas se você apaga uma vez, provavelmente quer apagar.

### Refactor (renomear, mesclar, atomizar)

Quando: conteúdo é **válido mas estrutura está ruim**.

Exemplos:
- Nota mega que precisa virar 3 atomic notes
- Duas notas que dizem a mesma coisa
- Nota com título ruim que dificulta busca

🎯 **Refactor sempre commitando antes** — se errar, dá pra voltar.

## 8.6 Como evitar lock-in

Mesmo com stack open-first, é possível criar dependências invisíveis. Cuidados:

### Plugin lock-in

Templater, Dataview, Tasks usam sintaxes próprias que não rodam fora do Obsidian. Soluções:

- **Limite plugins críticos a 3-4** (os do Cap. 4)
- **Não use plugins exóticos em notas evergreen** — mantenha-as em Markdown puro
- **Documente a sintaxe** dos plugins críticos em `_meta/dependencias-plugin.md` (para você reaprender se sair do Obsidian)

### Frontmatter lock-in

Convenções de frontmatter (`tipo:`, `status:`, etc.) são suas. Documente em `_meta/convencoes-frontmatter.md`.

### Caminho lock-in

Wikilinks dentro do vault são portáveis (Markdown padrão). Wikilinks que apontam para arquivos fora do vault (PDFs em outras pastas) viram bug ao migrar. **Mantenha tudo dentro do vault**.

### Cloud lock-in

Não use OneDrive/Dropbox como **único** ponto de sincronização. Sempre tenha Git + GitHub privado como backup independente.

🎯 **Teste de migração**: uma vez por ano, **clone o repo em pasta temporária e abra em outro editor Markdown** (Typora, VS Code com plugin). Se você consegue ler tudo sem o Obsidian, lock-in está controlado.

## 8.7 Backup e disaster recovery

Backup é processo, não evento. Configure:

### Camada 1 — Git contínuo

Plugin Obsidian Git com auto-commit + auto-push. Já configurado no Cap. 4.

### Camada 2 — Backup off-site secundário

Uma vez por semana (automatize via cron/scheduled task):

```bash
# Clona o repo num backup separado
git clone https://github.com/<seu-usuario>/meu-cerebro \
  /caminho/backup/cerebro-$(date +%Y-%m-%d)
```

Mantenha **3 últimos snapshots semanais**. Apague mais antigos automaticamente.

### Camada 3 — Backup criptografado anual

Uma vez por ano:

1. Cria tarball do vault completo: `tar -czf cerebro-aaaa.tar.gz meu-cerebro/`
2. Criptografa: `gpg --symmetric --cipher-algo AES256 cerebro-aaaa.tar.gz`
3. Move pra dispositivo off-site (HD externo, cloud com encryption pessoal)

### Teste de restore (crucial)

🎯 **Backup que nunca foi testado = backup que não existe.**

Uma vez por trimestre:

1. Clone o repo em pasta nova (`/tmp/test-restore/`)
2. Abre no Obsidian (criando vault temporário)
3. Confirma que **wikilinks funcionam**, plugins carregam, dailies aparecem
4. Apaga `/tmp/test-restore/` depois

Se o restore falha, **agora é o momento de descobrir**, não no dia do desastre.

## 8.8 Governança em vault multi-pessoa

Se você compartilha vault com sócio, equipe ou família:

### Regras explícitas

Documente em `_meta/governanca-vault.md`:

- Quem tem acesso de leitura
- Quem pode escrever em quais pastas
- Padrão de commit (cada um commita o que escreve)
- Padrão de tag (quem é responsável por cada tag)
- Como resolver conflitos de edição simultânea (geralmente: o último ganha + comunicação)

### Branch por pessoa (avançado)

Para vaults com 3+ pessoas escrevendo:

- Cada pessoa trabalha em branch própria
- Merges semanais para `main` via PR
- Code review aplica ao Markdown também (revisa qualidade da nota)

🎯 **Maioria dos Segundos Cérebros pessoais é mono-usuário.** Multi-pessoa é caso especial.

## 8.9 Indicadores de saúde do sistema

Faça uma vez por trimestre:

| Indicador | Saudável | Doente |
|---|---|---|
| Daily notes preenchidas | ≥70% dos dias | <50% |
| Inbox no fim do weekly | 0 | >10 |
| Tags com 1 uso só | <10% do total | >30% |
| Projetos pausados | <30% do ativo | >50% |
| Notas órfãs (sem wikilink) | <15% | >40% |
| Último Graphify rodou | <30 dias | >90 dias |
| `git log` semana atual | ≥5 commits | 0 |

🎯 **Se 3+ indicadores estão doentes, faça uma sessão de hospedagem de 2h** — não 30 min de weekly normal. Volta a pôr o sistema em pé.

## 8.10 Recapitulando

| Ritual | Frequência | Duração | Objetivo central |
|---|---|---|---|
| Daily | Diário | 5 min | Higiene de captura |
| Weekly | Semanal | 30 min | Inbox zero + revisão de projetos |
| Quarterly | Trimestral | 1h | Retrospectiva + refatoração leve |

35 min/semana + 1h/trimestre = **~35h/ano** investidas em manutenção. Em troca: cérebro digital vivo e útil que dura uma vida.

🎯 **Sem ritual, sistema morre. Com ritual, sistema serve. A escolha é diária.**

---

> 📚 **Próximo capítulo:** [09 — Armadilhas](09-armadilhas.md)
