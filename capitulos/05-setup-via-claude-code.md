# Capítulo 5 — Setup via Claude Code (modo agêntico)

> Este capítulo é alternativa ao Cap. 4. Você conversa com o Claude Code em linguagem natural; ele detecta seu sistema, instala, valida, e propõe o próximo passo. Leia o Cap. 4 antes mesmo se for usar o modo agêntico — para saber o que está acontecendo por baixo.

## 5.1 Por que setup via Claude Code

Setup manual exige decorar packages, flags, ordem dos passos, caminhos. Setup agêntico inverte: **você descreve o objetivo**, o agente propõe os passos, executa, valida, e narra o que fez.

| Aspecto | Manual (Cap. 4) | Via Claude Code (este cap.) |
|---|---|---|
| Tempo total | 1h45 | ~1h |
| Curva inicial | Alta | Suave — aprende fazendo |
| Erros | Você diagnostica | Claude propõe rollback |
| Documentação | Você anota | Claude escreve enquanto faz |
| Para quem | Quer entender cada linha | Quer chegar no resultado |

🎯 **Recomendação prática**: agêntico no primeiro setup, manual para ajustes pontuais.

## 5.2 Pré-requisitos

Você precisa de **duas coisas** previamente:

1. **Node.js 18+** (para rodar a CLI Claude Code)
2. **Conta Anthropic** com créditos ou plano (Pro $20/mês é o ponto-doce)

Todo o resto — Python, Git, Obsidian, Graphify — o próprio Claude Code instala (ou te orienta).

Instalação:

```bash
npm install -g @anthropic-ai/claude-code
claude login
```

Verifique:

```bash
claude --version
```

## 5.3 Anatomia da sessão agêntica

Antes dos prompts canônicos, entenda o ritmo:

```
Você abre o terminal na pasta onde quer o vault:
  $ cd ~/Documents
  $ claude

Claude Code:
  "Olá. Em que diretório estamos? O que você quer fazer aqui?"

Você:
  "Quero montar meu Segundo Cérebro com Obsidian + Git + Graphify + você
   como agente. Aqui é onde vai morar o vault."

Claude Code:
  "Detectei: Windows 11, PowerShell, Python 3.11, Git ok, sem Node.
   Vault ainda não existe. Proponho começar por:
   1. Criar pasta meu-cerebro/ com estrutura PARA
   2. Inicializar git
   3. Instalar Graphify
   4. Criar 5 templates essenciais
   Posso seguir?"

Você:
  "pode"

Claude Code roda comandos, mostra output, valida, e propõe próximo passo.
```

**Pontos críticos** desse ritmo:
- Claude **propõe** — você **aprova ou ajusta**
- Cada comando aparece na tela antes de rodar
- Erros disparam re-proposta, não pânico
- Sessão fica salva no histórico do projeto Claude

## 5.4 Os 6 prompts canônicos

Estes prompts foram testados. Cole-os adaptando ao seu contexto. Cobrem do zero ao vault operacional em ~5 turnos.

### Prompt 1 — Diagnóstico inicial

```
Vou montar meu Segundo Cérebro nesta pasta usando Obsidian + Git +
Graphify + você como agente. Antes de começar, faça um diagnóstico:

1. Qual meu sistema operacional e shell?
2. Tenho Python 3.10+ instalado?
3. Tenho Git configurado com nome e email?
4. Tenho Node.js?
5. Tenho espaço em disco (mínimo 6 GB livre)?
6. Tenho conta GitHub configurada (gh auth status)?

Liste o que falta e proponha ordem de instalação.
```

### Prompt 2 — Criar vault PARA

```
Crie estrutura PARA do vault Segundo Cérebro nesta pasta. Use:

- 00 - Inbox
- 10 - Projetos
- 20 - Areas
- 30 - Recursos
- 40 - Pessoas
- 50 - Daily
- 90 - Arquivo
- _meta/templates (templates)
- _meta/scripts (scripts auxiliares)

Crie um README.md na raiz explicando a estrutura (uso pessoal — pode
ser breve). Crie 5 templates em _meta/templates/:

- daily.md (daily note)
- projeto.md (projeto com prazo)
- area.md (responsabilidade contínua)
- recurso.md (referência por tema)
- pessoa.md (pessoa relevante)

Use frontmatter YAML em todos. Não invente templates de coisas
específicas (vida pessoal, trabalho, etc.) — vou pedir depois conforme
o domínio.
```

### Prompt 3 — Git + GitHub privado

```
Inicialize git no vault, crie .gitignore apropriado (excluir
.obsidian/workspace*, .trash, __pycache__), e crie repo PRIVADO no
GitHub chamado <seu-usuario>/meu-cerebro.

CRÍTICO: confirme o flag --private antes de criar. Se for público,
isso vaza dados pessoais.

Faça o primeiro commit "init: vault central" e push.
```

⚠️ **NUNCA pule a confirmação de privacidade** com Claude Code. Sempre verifique `gh repo view` antes de adicionar conteúdo real ao vault.

### Prompt 4 — Importar inbox legado

```
Tenho [X notas / Y arquivos] em [Notion / Evernote / OneNote / pastas
soltas] que quero trazer para o vault como Inbox para processar
manualmente depois.

Origem: <caminho ou export>
Destino: 00 - Inbox/_importado_<aaaa-mm-dd>/

Regras:
1. Cada arquivo vira UM .md (não consolidar)
2. Preservar título original (slugificado para nome de arquivo)
3. Frontmatter mínimo: type: importado, origem: <fonte>, data-import: hoje
4. Conteúdo cru, sem você "melhorar" — vou processar manualmente
5. Logar arquivos pulados (formatos não suportados) em _import_log.md
6. NÃO commitar ainda — quero revisar antes
```

🎯 Cada ferramenta de origem tem peculiaridades de export. Cole o tipo no prompt e o Claude propõe o caminho.

### Prompt 5 — Configurar daily notes + workflow

```
Configure o vault para uso diário:

1. Verifique se o Obsidian está apontando para o template daily.md
2. Sugira atalhos de teclado essenciais (incluir Ctrl+Shift+D para
   abrir/criar daily note de hoje)
3. Crie a daily note de hoje a partir do template
4. Adicione na daily um lembrete sobre weekly review (próximo sábado)
5. Commit como "feat: workflow diário configurado"
```

### Prompt 6 — Primeira indexação Graphify

```
Instale a skill /graphify no Claude Code (graphify claude install) e
rode no vault.

Quando o pipeline terminar (subagents rodando em paralelo, ~10 min):

1. Abra graph.html no navegador
2. Leia o GRAPH_REPORT.md
3. Me explique os 3 god nodes principais (conceitos centrais)
4. Liste 5 conexões "surpreendentes" — relações que existem no vault
   mas que eu não conectei manualmente

Se o vault tem poucas notas (<20), avise que é cedo demais para
Graphify e sugira esperar até ter mais conteúdo.
```

## 5.5 Limites — o que o Claude Code NÃO deve fazer

Para uma colaboração saudável, imponha:

1. **Não decidir taxonomia por você.** Quais tags usar, como nomear áreas, qual classificação semântica — decisão sua.

2. **Não fichar/destilar sem você ler.** O Claude pode resumir para triagem, mas a destilação (Cap. 7) precisa do seu engajamento. Caso contrário, você vira curador de output de LLM, não pensador.

3. **Não rodar batches sem dry-run.** Sempre peça: "antes de escrever, me mostra o que vai gerar". Especialmente em scripts que tocam massa de notas.

4. **Não fazer push sem você confirmar.** Sempre `git status` + diff visível antes do push.

5. **Não usar `--no-verify` em commits.** Hooks existem por razão.

6. **Não decidir privacidade.** Sempre te perguntar antes de tornar algo público.

🎯 **Regra geral**: read-only é livre, write requer confirmação, push requer revisão, share requer alarme.

## 5.6 Auto-memory — a vantagem da retomada

O Claude Code mantém memória persistente em `~/.claude/projects/<hash>/memory/`. Memórias têm tipos:

- **user** — quem você é (perfil profissional, preferências)
- **feedback** — guidance que você deu ("não rode batches sem dry-run")
- **project** — estado do vault e iniciativas em curso
- **reference** — onde estão recursos externos (caminhos de outros vaults, etc.)

Em nova sessão semanas depois, o Claude lê essa memória e **retoma onde parou** — você não precisa re-explicar o vault inteiro.

Use palavras-chave para acionar memórias. Exemplo:

```
Você: "retomar meu cérebro"

Claude lê: project_cerebro_estado.md
           + feedback_taxonomia_pessoal.md
           + reference_vaults_outros.md

Claude: "Continuando de onde paramos: vault tem [N] notas, último
        Graphify rodou em <data>, você estava processando inbox de
        Notion (X arquivos pendentes). Quer seguir por aí?"
```

🎯 **Salve memórias deliberadamente.** Ao tomar decisão sobre o sistema, fale: "salva isso na memória — minha convenção pra X é Y porque Z". Você está construindo seu cérebro externo permanente também na ferramenta agêntica.

## 5.7 Checklist mínimo de validação

Após o setup via Claude Code:

- [ ] Abrir o vault no Obsidian e ver estrutura PARA + templates
- [ ] `git log --oneline` mostrar pelo menos 2 commits
- [ ] Verificar `gh repo view <seu-usuario>/meu-cerebro --json visibility` mostrar `"PRIVATE"`
- [ ] Plugin Obsidian Git funcionando (auto-commit ativo)
- [ ] Daily note de hoje criada
- [ ] (Se rodou Graphify) `graphify-out/graph.html` abre no navegador
- [ ] Claude memorizou pelo menos uma característica sua (teste perguntando "o que você sabe sobre mim e este vault?")

Se algum item falha, **abra nova sessão Claude e relate a falha** — ele propõe diagnóstico. Não tente consertar na mão antes de relatar.

## 5.8 Quando NÃO usar o modo agêntico

Algumas situações em que o setup manual é melhor:

- **Você precisa entender o stack profundamente** (vai precisar manter)
- **Sua organização proíbe LLM** em fluxo intelectual privado
- **Internet ruim ou intermitente** (Claude precisa de conexão por turno)
- **Você já tem experiência forte com PKM** e o overhead da conversa custa mais que a execução manual

Para todos os outros casos, modo agêntico ganha.

## 5.9 Próximo passo

Vault montado, agora **o que colocar dentro**.

O Cap. 6 é o coração do livro: **5 fluxos por domínio de vida** (pessoal, trabalho, leituras, projetos, estudos) + a regra de ouro para combinar sem misturar.

---

> 📚 **Próximo capítulo:** [06 — Fluxos por domínio](06-fluxos-por-dominio.md)
