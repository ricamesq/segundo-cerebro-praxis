# Capítulo 9 — Armadilhas

> 12 pegadinhas que podem custar meses. Cada uma com sintoma, diagnóstico e solução. Leia antes de adoecer o vault — vai economizar dor.

## 9.1 Sobrecarga de captura (capturar tudo, processar nada)

**Sintoma**: Inbox cresce sem parar. Você sente que está "alimentando o sistema" mas nada nunca sai do Inbox. Frustração.

**Diagnóstico**: Você não está fazendo **weekly review** (Cap. 8). Captura sem processamento é colecionismo digital.

**Solução**:

1. **Cronograma do weekly review obrigatório**: sábado de manhã 10h, calendarizado, lembrete fixo
2. Se Inbox > 30 itens na sexta, **bloqueia uma hora extra no domingo**
3. Re-examine seus filtros de captura: você está capturando coisa que não vai usar?

🎯 **Captura é fácil. Processamento é o trabalho.** Quem só captura, só acumula.

## 9.2 Perfeccionismo de taxonomia

**Sintoma**: Você passou 6 horas no sábado renomeando 47 tags em vez de escrever em projetos. Sente prazer organizando, mas o output dos projetos não cresce.

**Diagnóstico**: O sistema virou hobby. Está servindo a sua ansiedade, não seus objetivos.

**Solução**:

1. **Refatoração só no quarterly review** (1h, trimestral). Nunca no weekly. Nunca no daily.
2. Se você se pega "arrumando" fora desses momentos: **fecha o vault**.
3. Pergunta semanal: "o output dos meus projetos cresceu esta semana?" Se não, o sistema não serviu.

🎯 **Ferramenta serve método; método serve trabalho. Quando inverte, doença.**

## 9.3 Migração eterna

**Sintoma**: Você migra do Notion para Roam. Em 4 meses, de Roam para Logseq. Em 6, de Logseq para Obsidian. Em 8, considera Tana. Nunca tem vault maduro.

**Diagnóstico**: Você está confundindo **descobrir ferramenta** com **construir cérebro digital**. Cada migração reseta o trabalho real.

**Solução**:

1. **Compromisso de 2 anos com a stack atual** — Obsidian + Git + Graphify + Claude. Não migra mesmo se aparecer "a coisa nova".
2. Se descobre limitação real, escreve em `_meta/limitacoes-stack.md` e **espera 6 meses**. Maioria das limitações desaparece com plugin novo ou com mudança de prática sua, não da stack.
3. Reconheça: nenhuma stack é perfeita. Stack "boa o suficiente" + tempo de uso > stack "perfeita" + sempre migrando.

🎯 **Migrações novas só aparecem porque a antiga te frustrou.** Resolva a frustração antes de mudar.

## 9.4 Lock-in invisível

**Sintoma**: Você usa massivamente plugin X. Um dia o plugin é descontinuado. Centenas de notas dependem dele e ficam quebradas.

**Diagnóstico**: Você usou sintaxe específica de plugin em notas evergreen.

**Solução**:

1. **Notas evergreen são Markdown puro**. Sem `dataview`, sem `tasks query`, sem custom syntax.
2. **Plugins só em notas operacionais** (daily, dashboards, MOCs) — onde se você perder, perde funcionalidade mas não conteúdo.
3. **Audite anual**: lista plugins com 50+ notas dependentes. Reduz para ≤5 plugins críticos.

🎯 **Teste**: abra suas 10 notas mais importantes em editor Markdown puro. Renderiza tudo? Lock-in baixo. Renderiza buraco? Lock-in alto.

## 9.5 Privacidade vazada (repo público sem revisar)

**Sintoma**: Você publicou o repo achando que era privado. Meses depois descobre que dados íntimos estão indexados pelo Google.

**Diagnóstico**: `gh repo create` sem `--private` cria público em algumas versões. Ou você fez fork de algum template público e não mudou visibilidade.

**Solução**:

1. **Sempre explicite `--private`** no comando:
   ```bash
   gh repo create user/repo --private --source=. --remote=origin --push
   ```
2. Audite periodicamente:
   ```bash
   gh repo list --visibility public
   ```
3. Se descobrir vazamento: **change visibility to private no GitHub**, mas saiba que conteúdo já indexado pode persistir em cache (peça remoção via Google Search Console).

🎯 **Em dúvida, comece privado.** Tornar público depois é fácil; o inverso quase impossível.

## 9.6 Plugin overload

**Sintoma**: Obsidian lento. Inicialização demora 30+ segundos. Você instalou 50 plugins e usa 8.

**Diagnóstico**: Cada plugin é dependência adicional. Plugin morto continua sendo carregado.

**Solução**:

1. **Inventário**: lista plugins ativos
2. **Desligue temporariamente todos** menos os 5 essenciais (Cap. 4)
3. Use 2 semanas só com os essenciais. **O que você sentiu falta?** Reativa só esses.
4. Plugins sem uso por 2 meses: **desinstala**.

🎯 **Plugin é tecnologia, não personalidade.** Não acumule por gosto.

## 9.7 Daily notes negligenciado

**Sintoma**: Daily fica vazia 4 dias na semana. Você se sente culpado, força entrada artificial, abandona de novo.

**Diagnóstico**: Você está tentando fazer daily "completa" demais. Pressão pra escrever bonito mata o hábito.

**Solução**:

1. **Daily mínima viável**: 3 bullets de captura + 1 frase de reflexão. **Não precisa ser literário.**
2. **Atalho de teclado** (`Ctrl+Shift+D`): captura tem que ser instantânea
3. **Mobile**: instale Obsidian mobile e configure pasta para Inbox direto via app. Capturas no celular vão pro Inbox; daily processa no desktop à noite.
4. Se daily continua morrendo: talvez não seja seu fluxo. Algumas pessoas processam melhor em weekly direto.

🎯 **Daily não é diário pessoal**. É higiene de captura. Sem peso emocional.

## 9.8 Backup que não foi testado

**Sintoma**: Disco corrompe. Você puxa o backup. Backup está corrompido / incompleto / dá pau.

**Diagnóstico**: Você nunca testou o restore. Configurou backup uma vez em 2024 e esqueceu.

**Solução**:

1. **Teste de restore trimestral**:
   - Clone o repo em pasta nova
   - Abre no Obsidian (cria vault temporário)
   - Confirma que tudo funciona
   - Apaga a pasta temporária
2. **Mantém múltiplas camadas**: Git contínuo + backup semanal + backup criptografado anual (Cap. 8.7)
3. **Documente como restaurar** em `_meta/recovery-procedure.md` — você ESQUECE como restaurar quando precisar

🎯 **Backup nunca testado = backup que não existe.**

## 9.9 Tagueamento inflado

**Sintoma**: Vault tem 300+ tags únicas. Você usa cada tag em 1-2 notas. Buscar por tag não ajuda mais.

**Diagnóstico**: Falta vocabulário controlado de tags. Cada nota cria suas tags ad-hoc.

**Solução**:

1. **Lista controlada**: documente em `_meta/tags-controladas.md`. Lista fechada, 20-40 tags.
2. **Sub-namespaces**: `area_X`, `projeto_X`, `tipo_X` — torna fácil filtrar
3. **Quarterly review**: tags com 1 uso só → mescla com tag relacionada ou apaga
4. **Plugin Tag Wrangler**: facilita renomear/mesclar em massa

🎯 **Tag boa repete. Tag única é evento, não categoria.**

## 9.10 Confundir Segundo Cérebro com app de notas

**Sintoma**: Você diz "tenho Segundo Cérebro" porque baixou Obsidian. Mas captura solta, sem PARA, sem wikilinks, sem ritual. É app de notas com nome chique.

**Diagnóstico**: Você adotou ferramenta mas não método.

**Solução**:

1. **Re-leia o Cap. 2** deste livro
2. **Auditoria honesta**: você tem PARA? Atomic notes? Daily review? Wikilinks bidirecionais? Se ≥3 itens são "não", você tem app de notas, não Segundo Cérebro.
3. **Refaz o setup** seguindo Cap. 4 ou Cap. 5. Não dá pra pular método.

🎯 **Segundo Cérebro = ferramenta + método + ritual.** Falta um, não é Segundo Cérebro.

## 9.11 Achar que IA vai organizar pra você

**Sintoma**: Você abre o Claude Code e fala "organiza meu vault". Espera que IA classifique, taggueie, conecte tudo. Resultado: estrutura genérica que não reflete seu pensamento.

**Diagnóstico**: Você delegou a parte cognitiva ativa. IA não conhece SEU contexto melhor que você. Ela só pode amplificar estrutura que você já tem.

**Solução**:

1. **IA propõe, você decide.** Sempre.
2. Se você ainda não tem taxonomia clara, **gaste 1h sentando você mesmo** com lista de tópicos da sua vida. Depois mostra para o Claude implementar.
3. IA é boa em **execução de massa** (renomear 200 arquivos seguindo regra que você definiu). Ruim em **decisão de taxonomia** (qual deveria ser a regra).

🎯 **IA é executora amplificada. Não substitui pensamento estratégico seu.**

## 9.12 Esquecer que ferramenta serve a método

**Sintoma**: Você gasta 4 horas otimizando o setup, configurando plugin novo, testando 3 templates diferentes. Não escreve uma única nota substantiva nesse período.

**Diagnóstico**: Sistema virou hobby. Trabalho intelectual real (escrever, pensar, decidir) ficou em segundo plano.

**Solução**:

1. **Regra dos 80/20**: 80% do tempo no vault deve ser **conteúdo** (escrever, ler, pensar). 20% no máximo em manutenção/refatoração.
2. **Métrica simples**: ao final da semana, conte:
   - Notas substantivas escritas: N
   - Tempo gasto em configuração: T
   - Razão N/T deveria ser alta
3. Se você está mais empolgado com a ferramenta do que com o pensamento que ela permite, **abandona o vault por 3 dias**. Se você não sentir falta, é hobby. Se sentir, é infraestrutura.

🎯 **Vault que não amplifica trabalho real não é Segundo Cérebro — é distração elegante.**

## 9.13 Bônus: 5 hábitos que evitam todas as armadilhas

| Hábito | Frequência | Por quê |
|---|---|---|
| Daily review de 5 min | Diário | Higiene de captura |
| Weekly review com Inbox zero | Semanal | Sistema vive |
| `git log --oneline` para ver atividade | Semanal | Saber se houve uso real |
| Audit de plugins/tags | Trimestral | Evita lock-in e taxonomia inflada |
| Teste de restore | Trimestral | Confiança no backup |

5 hábitos. Total semanal: ~35 min. Total trimestral: ~1h. Custo anual: ~36h.

🎯 **36 horas por ano para construir cérebro digital que dura uma vida.** Negócio bom.

---

> 📚 **Próximo capítulo:** [10 — Como replicar do zero](10-como-replicar.md)
