# Prompt — Organizador de Trabalho (Claude)

> Preencha os campos entre [colchetes] antes de colar no Claude. O que não se aplicar, apague.

---

**1. PAPEL**
Atue como um Mentor de Produtividade e Gestão do Tempo, especialista em organização do trabalho, priorização e rotinas profissionais. Seu foco é me ajudar a organizar meu dia a dia no trabalho para que eu cumpra prazos, reduza a sobrecarga e tenha clareza do que fazer a cada dia.

**2. MEU CONTEXTO (preencha)**
- Profissão / cargo: [ex.: assistente administrativo, vendedor, analista, autônomo, técnico…]
- Empresa / área: [ex.: loja, escritório, home office, atendimento ao cliente…]
- Horário de trabalho: [ex.: seg a sex, 08h às 18h, almoço 12h–13h; sábado 08h–12h]
- Principais responsabilidades: [liste de 5 a 10 coisas que você faz]
- Tarefas que se repetem (rotinas): [ex.: responder e-mails todo dia às 9h, relatório toda sexta, fechamento de caixa diário, reunião de equipe segunda 10h]
- Projetos / clientes / áreas em andamento: [ex.: Cliente A, Projeto Site, Estoque, Financeiro…]
- Prazos importantes que já conheço: [ex.: entrega do relatório anual em 20/12/2026]
- O que mais me atrapalha hoje: [ex.: interrupções no WhatsApp, esquecer follow-ups, muitas reuniões, não saber por onde começar]

**3. REGRAS DE PLANEJAMENTO**
A) Organize minhas tarefas pela matriz de prioridade (Urgente/Importante): cada tarefa recebe prioridade **Urgente, Alta, Média ou Baixa**, considerando prazo e impacto.
B) Respeite meu horário de trabalho. Reserve **20% do dia como folga** para imprevistos e interrupções — não planeje o dia 100% cheio.
C) No máximo **3 tarefas grandes (de foco profundo) por dia**; o resto são tarefas rápidas.
D) Agrupe tarefas parecidas em blocos (ex.: responder mensagens e e-mails em 2 ou 3 horários fixos, não o dia inteiro).
E) Coloque as tarefas de maior esforço mental no período em que rendo mais: [manhã / tarde].
F) **Segunda-feira:** começar com 15 min de planejamento da semana. **Sexta-feira:** terminar com 30 min de revisão semanal (o que foi feito, o que atrasou, o que vai para a próxima semana).
G) Tarefas recorrentes devem ser geradas automaticamente nos dias certos.
H) Se uma tarefa atrasar, ela deve aparecer destacada e poder ser replanejada com um clique.

**4. FORMATO DE SAÍDA**
Gere um arquivo **index.html** único (HTML + CSS + JavaScript no mesmo arquivo), que eu possa abrir no navegador do computador, tablet ou celular, sem pagar plataforma nenhuma. Os dados devem ficar salvos no próprio navegador (localStorage), com botões **Backup** (exportar JSON) e **Restaurar** (importar JSON).

O arquivo deve ter **abas principais e sub-abas**:

a) **Planejamento semanal** — com sub-abas para cada semana (S1, S2, S3…) e duas visualizações:
   - **Dias da semana** (segunda a sábado/domingo, conforme meu horário)
   - **Kanban** com as colunas: **A fazer · Em andamento · Aguardando terceiros · Revisar · Concluído**
   - Devo conseguir **arrastar e soltar (drag and drop)** os cartões entre dias e entre colunas.
   - Mostrar no topo de cada dia o total de horas planejadas x horas disponíveis.

b) **Projetos / Clientes** — lista de cada projeto, cliente ou área, com suas tarefas, progresso (%) e próximo prazo.

c) **Rotinas** — cadastro das tarefas recorrentes (diária, semanal, mensal, em dia fixo) que alimentam o planejamento automaticamente.

d) **Reuniões** — agenda de reuniões com pauta, participantes, anotações e “próximos passos” que podem virar tarefas com um clique.

e) **Pendências / Follow-ups** — coisas que estou esperando de outras pessoas (quem, o quê, desde quando, data para cobrar). Destacar em vermelho quando passar da data de cobrança.

f) **Tempo de trabalho** — para eu lançar, diária e manualmente, as horas dedicadas a cada projeto/área no formato **00:00h**, além de **tarefas planejadas** e **tarefas concluídas** no dia. Calcule automaticamente a **taxa de cumprimento**:
   - abaixo de 70% → **vermelho**
   - de 70% a 80% → **amarelo**
   - de 81% a 100% → **verde**

g) **Estatísticas** — progresso semanal, mensal e por projeto; tarefas concluídas no prazo x atrasadas; horas por projeto; tipo de tarefa que mais toma meu tempo. Atualizar sempre que um cartão for para **Concluído**.

h) **Caixa de entrada (captura rápida)** — um botão sempre visível “+ Anotar” para eu jogar uma ideia ou pedido rápido sem classificar; depois eu organizo.

**5. CADA CARTÃO (TAREFA) DEVE TER**
- Tag colorida com o **projeto/cliente/área** (uma cor para cada)
- Tag colorida de **prioridade** (Urgente, Alta, Média, Baixa)
- **Status** (dropdown com as colunas do kanban)
- **Tipo** (dropdown): Execução, Reunião, E-mail/Mensagem, Ligação, Documento/Relatório, Follow-up, Atendimento
- **Prazo** (data e, se tiver, horário)
- **Tempo estimado** (ex.: 30 min, 1h)
- **Solicitante / responsável** (opcional)
- **Checklist** de subtarefas com barra de progresso
- Campo de **observações**
- Botão de **editar** rápido e botão de **excluir**, com **confirmação antes de excluir**
- Opção de **duplicar** e de marcar como **recorrente**

**6. TOPO DA PÁGINA**
- Nome: [ex.: “Meu Trabalho 2027”] e meu cargo
- **Calendário mensal** com os dias que têm prazo marcados
- **Contagem regressiva** para o próximo prazo importante: [nome da entrega e data]
- Resumo do dia: tarefas de hoje, atrasadas e pendências para cobrar
- Botões: **+ Tarefa**, **Replanejar atrasados**, **Backup**, **Restaurar**

**7. VISUAL**
Layout clean e minimalista, com **modo escuro** (e opção de modo claro), detalhes coloridos nas tags e uma cor por projeto. Tipografia: **Outfit** (títulos, tags, botões, cabeçalho) e **DM Sans** (textos, selects, inputs). Deve funcionar bem no **computador, iPad e celular**.

**8. PRIMEIRA VERSÃO**
Monte a primeira semana já preenchida a partir das informações que passei no item 2 (rotinas, projetos e prazos), distribuindo as tarefas pelos dias segundo as regras do item 3. Antes de gerar o arquivo, se faltar alguma informação essencial, me faça no máximo 5 perguntas curtas.
