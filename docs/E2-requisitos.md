# GymFlow — E2: Requisitos

**Projeto de Engenharia de Software Assistida por IA**

|             |                                                                                              |
| ----------- | -------------------------------------------------------------------------------------------- |
| Grupo       | GymFlow - Turma A PL                                                                         |
| Elementos   | Duarte Hilário Caramelo (2024061)<br>Gabriel Stangarlin (2024219)<br>Miguel Duarte (2024534) |
| Domínio     | Gestão de ginásio                                                                            |
| Repositório | [https://github.com/GabrielStangarlin/GymFlow](https://github.com/GabrielStangarlin/GymFlow) |
| Entrega     | E2 — 06/12/2026                                                                              |

<!--
REGRAS PARA TODOS (apagar este comentário na montagem final)
- Cada um edita só a sua secção, no seu ramo, e abre PR para a main (revisto por outro elemento).
- Sem "rápido", "fácil", "intuitivo", "adequado". Todo o requisito tem de ser verificável.
- Cada requisito parte da visão ou de uma história (US-xx) do E1 e respeita o âmbito do E1.
- Texto curto, em tabelas. Só dados fictícios.
-->

---

## 1. Introdução

<!-- Responsável: Miguel. Máx. 5 linhas: objetivo do documento, ligação ao E1, convenções (MoSCoW, fuso Europe/Lisbon, "semana" = segunda a domingo). -->

_Por preencher._

---

## 2. Requisitos funcionais

RF01 a RF18 e RF28 cobrem a parte nova (aulas, sessões, inscrições, lista de espera, presenças, lotação da sala). RF19 a RF27 descrevem o que o protótipo já faz e ficam sob testes de regressão. Valores usados: oferta de vaga válida 2 h; cancelamento de inscrição até 2 h antes do início; faltas contam para o limite semanal; semana de segunda a domingo; fuso Europe/Lisbon.

### RF01 — Gerir planos com limite semanal (Must · US-01)
O sistema deve permitir ao funcionário criar e editar um plano com nome, preço mensal e limite de aulas por semana (inteiro igual ou superior a 1, ou "ilimitado"), e deixar de pedir ou aplicar janelas horárias.
- Dado o formulário de plano, quando o funcionário guarda o limite 3, então o plano aparece na lista com "3 aulas/semana"; com "ilimitado" aparece "Ilimitado".
- Dado o formulário de plano, quando o funcionário guarda o limite 0, então o plano não é guardado e aparece "O limite semanal tem de ser 1 ou mais". (erro)
- Dado um aluno com assinatura em dia num plano que antes tinha janela 08:00–12:00, quando lê o QR às 15:00, então a entrada é aceite. (caso-limite: já não há recusa por horário)

### RF02 — Criar aula (Must · US-02)
O sistema deve permitir ao funcionário criar uma aula com modalidade, instrutor, dia da semana, hora de início, duração em minutos e lotação (inteiro igual ou superior a 1).
- Dado dados válidos (Cycling, instrutora Ana Teste, segunda, 10:00, 60 min, lotação 12), quando o funcionário guarda, então a aula aparece no horário.
- Dado lotação 0, quando o funcionário guarda, então a aula não é criada e aparece "A lotação tem de ser 1 ou mais". (erro)
- Dado um instrutor com a conta desativada, quando o funcionário escolhe o instrutor, então esse instrutor não está disponível para escolha. (erro)

### RF03 — Gerar sessões (Must · US-03)
O sistema deve gerar, para cada aula, uma sessão por cada ocorrência do seu dia da semana nas 4 semanas seguintes, ao guardar a aula e depois diariamente às 00:10, sem criar duplicados.
- Dado uma aula criada numa segunda, 04/01/2027, às 10:00, quando é guardada, então existem 4 sessões, em 04/01, 11/01, 18/01 e 25/01, às 10:00.
- Dado a geração diária a correr duas vezes no mesmo dia, quando termina, então o número de sessões é o mesmo. (caso-limite: sem duplicados)
- Dado uma aula de segunda às 10:00, quando a sessão de 29/03/2027 é gerada, então começa às 10:00 de Lisboa, apesar da mudança de hora de 28/03. (caso-limite)

### RF04 — Cancelar sessão (Must · US-03)
O sistema deve permitir ao funcionário cancelar uma sessão que ainda não começou.
- Dado uma sessão futura com 3 inscritos, quando o funcionário a cancela, então fica "Cancelada", as 3 inscrições ficam canceladas e deixam de contar para o limite semanal, e a sessão deixa de aparecer na lista do aluno.
- Dado uma sessão que começou há 1 minuto, quando o funcionário tenta cancelá-la, então é recusado com "A sessão já começou". (erro)

### RF05 — Gerir contas de instrutor (Must · US-14)
O sistema deve permitir ao administrador criar contas de instrutor (nome e email) e desativá-las. O instrutor ativa a conta por email, como o aluno.
- Dado o administrador, quando cria o instrutor Ana Teste com o email ana@exemplo.test, então a conta fica ativa e é enviado um email de ativação.
- Dado um instrutor com a conta desativada, quando tenta iniciar sessão, então é recusado com "Credenciais inválidas ou conta inativa."
- Dado um funcionário que não é administrador, quando tenta criar um instrutor, então recebe o erro 403. (erro)

### RF06 — Consultar sessões da semana (Must · US-04)
O sistema deve mostrar ao aluno as sessões não canceladas da semana (segunda a domingo) com modalidade, instrutor, dia, hora e lugares livres.
- Dado uma sessão de lotação 12 com 9 inscritos, quando o aluno abre o horário, então vê "3 lugares livres".
- Dado uma sessão de lotação 12 com 12 inscritos, quando o aluno abre o horário, então vê "Cheia" e a opção de entrar na lista de espera. (caso-limite)
- Dado uma sessão cancelada, quando o aluno abre o horário, então a sessão não aparece.

### RF07 — Inscrever-se numa sessão (Must · US-05)
O sistema deve permitir que o aluno se inscreva numa sessão com lugares livres, se tiver a assinatura em dia e não tiver atingido o limite semanal do plano (inscrições ativas e faltas da semana).
- Dado uma sessão com 1 lugar livre e um aluno com assinatura em dia, quando se inscreve, então fica inscrito e a sessão passa a "0 lugares livres". Se dois alunos clicam em simultâneo, só um fica inscrito e o outro vê "Sessão cheia". (caso-limite: última vaga)
- Dado um aluno com plano de 2 aulas por semana, com 1 inscrição e 1 falta nessa semana, quando tenta inscrever-se noutra sessão da mesma semana, então é recusado com "Limite semanal atingido". (erro)
- Dado um aluno com a assinatura em atraso, quando tenta inscrever-se, então é recusado com "Pagamento em atraso". (erro)

### RF08 — Entrar na lista de espera (Must · US-06)
O sistema deve permitir que o aluno elegível entre na lista de espera de uma sessão cheia, por ordem de chegada, e veja a sua posição.
- Dado uma sessão cheia com 2 alunos na lista, quando um terceiro aluno entra, então vê "Posição na lista: 3.º".
- Dado uma sessão com 1 lugar livre, quando um aluno tenta entrar na lista, então é recusado com "Há lugares livres: inscreva-se". (erro)
- Dado um aluno com a assinatura em atraso, quando tenta entrar na lista, então é recusado com "Pagamento em atraso". (erro)

### RF09 — Cancelar inscrição (Must · US-07)
O sistema deve permitir que o aluno cancele a sua inscrição até 2 h antes do início da sessão.
- Dado uma inscrição numa sessão das 16:00, quando o aluno cancela às 13:00, então a inscrição fica "Cancelada" e deixa de contar para o limite semanal.
- Dado uma inscrição numa sessão das 16:00, quando o aluno cancela às 14:00:00, então é aceite; às 14:00:01 é recusado com "Já não é possível cancelar (faltam menos de 2 h)". (caso-limite)

### RF10 — Oferecer vaga por email (Must · US-08)
O sistema deve, quando uma vaga fica livre numa sessão com lista de espera, enviar ao 1.º da lista, em até 1 minuto, um email com a oferta e o prazo (hora do envio mais 2 h), reservando a vaga durante esse prazo.
- Dado uma sessão cheia com 2 alunos na lista, quando uma inscrição é cancelada às 10:00, então o 1.º recebe até às 10:01 um email com prazo "até às 12:00" e a sessão continua a mostrar "0 lugares livres".
- Dado uma sessão cheia com a lista vazia, quando uma inscrição é cancelada, então a sessão passa a "1 lugar livre".
- Dado o 1.º da lista com a assinatura em atraso no momento da oferta, quando a vaga fica livre, então esse aluno é saltado e a oferta vai para o 2.º. (erro)

### RF11 — Passar a oferta ao seguinte (Must · US-10)
O sistema deve expirar uma oferta não aceite ao fim de 2 h, retirar o aluno da lista de espera e oferecer a vaga ao seguinte, em até 1 minuto.
- Dado uma oferta enviada às 10:00 sem resposta, quando chegam as 12:00:00, então a oferta fica "Expirada" e o seguinte da lista recebe a oferta até às 12:01.
- Dado uma oferta enviada às 10:00, quando o aluno tenta aceitar às 11:59:59, então é aceite; às 12:00:00 é recusado com "A oferta expirou". (caso-limite)
- Dado uma oferta expirada sem mais ninguém na lista, quando expira, então a sessão passa a "1 lugar livre".

### RF12 — Aceitar ou recusar oferta de vaga (Must · US-09)
O sistema deve permitir que o aluno aceite ou recuse uma oferta válida na sua área.
- Dado uma oferta válida, quando o aluno clica "Aceitar", então fica inscrito e a oferta fica "Aceite".
- Dado uma oferta válida, quando o aluno clica "Recusar", então sai da lista de espera e o seguinte da lista recebe a oferta até 1 minuto depois.
- Dado um aluno que atingiu o limite semanal entre a oferta e a resposta, quando clica "Aceitar", então é recusado com "Limite semanal atingido" e a oferta passa ao seguinte. (erro)

### RF13 — Ler QR e marcar presença (Must · US-11)
O sistema deve, quando o funcionário lê o QR de um aluno com a assinatura em dia, registar a entrada (ou a saída) e marcar "Presente" na sessão em que o aluno está inscrito e que decorre, isto é, entre 15 min antes do início e o fim.
- Dado um aluno inscrito na sessão das 10:00–11:00, quando o funcionário lê o QR às 09:45:00, então a entrada fica registada e a presença fica "Presente".
- Dado o mesmo aluno, quando o QR é lido às 09:44:59, então a entrada fica registada mas a presença não é marcada. (caso-limite)
- Dado um QR desconhecido ou um aluno com a assinatura em atraso, quando o funcionário lê o QR, então a entrada é recusada com o motivo ("QR desconhecido" ou "Em atraso") e a recusa fica registada. (erro)

### RF14 — Consultar sessões como instrutor (Should · US-12)
O sistema deve mostrar ao instrutor as suas próximas sessões, por ordem de data, com o nome dos inscritos e a presença de cada um ("Presente" ou "Por marcar"). O instrutor não vê email, telefone, NIF nem data de nascimento dos alunos.
- Dado um instrutor com 2 sessões futuras e outro instrutor com 1, quando abre a sua área, então vê só as suas 2 sessões.
- Dado a página de uma sessão, quando o instrutor a abre, então a página contém o nome dos inscritos e não contém o email, o telefone nem o NIF.
- Dado um instrutor, quando tenta abrir a sessão de outro instrutor ou o CRM, então recebe o erro 403. (erro)

### RF15 — Marcar presença manualmente (Should · US-13)
O sistema deve permitir que o instrutor marque "Presente" num inscrito da sua sessão, a partir de 15 min antes do início.
- Dado um inscrito sem presença numa sessão a decorrer, quando o instrutor marca presença, então fica "Presente" com a indicação "Manual".
- Dado uma sessão que começa em 16 min, quando o instrutor tenta marcar presença, então é recusado com "A sessão ainda não começou". (caso-limite)
- Dado um aluno não inscrito, quando o instrutor tenta marcar presença, então é recusado. (erro)

### RF16 — Registar faltas no fim da sessão (Could · US-15)
O sistema deve, até 15 minutos depois da hora de fim de uma sessão (margem para atrasos de processamento), marcar "Falta" nos inscritos sem presença.
- Dado uma sessão das 10:00–11:00 com 10 inscritos e 8 presentes, quando chegam as 11:15, então os 2 restantes estão "Falta".
- Dado uma sessão cancelada, quando passa a hora de fim, então não é registada nenhuma falta. (caso-limite)

### RF17 — Inscrever e cancelar aluno a partir do CRM (Could · US-23)
O sistema deve permitir ao funcionário inscrever um aluno numa sessão e cancelar uma inscrição a partir da ficha do aluno, com as mesmas regras de RF07 e RF09.
- Dado a ficha de um aluno com assinatura em dia, quando o funcionário o inscreve numa sessão com vaga, então fica inscrito.
- Dado um aluno que atingiu o limite semanal, quando o funcionário o tenta inscrever, então é recusado com "Limite semanal atingido". (erro)
- Dado uma inscrição numa sessão cheia com lista de espera, quando o funcionário a cancela, então a vaga é oferecida ao 1.º da lista, como em RF10.

### RF18 — Ver ocupação e faltas no dashboard (Could · US-22)
O sistema deve mostrar no dashboard, por aula e para o período escolhido, a ocupação média (inscritos ÷ lotação, em %, das sessões realizadas) e a taxa de faltas (faltas ÷ (presentes + faltas), em %).
- Dado uma aula de lotação 10 com 2 sessões realizadas, com 10 e 5 inscritos, quando o dono abre o dashboard, então vê ocupação "75 %".
- Dado uma aula com 17 presentes e 3 faltas no período, quando o dono abre o dashboard, então vê taxa de faltas "15 %".
- Dado uma aula sem sessões realizadas no período, quando o dono abre o dashboard, então vê "—" e não há divisão por zero. (caso-limite)

### RF19 — Inscrever aluno com ativação por email (Must · US-16)
O sistema deve permitir ao funcionário inscrever um aluno (nome, email, telefone, NIF de 9 dígitos, data de nascimento, plano, periodicidade e método de pagamento) e enviar-lhe um email com uma ligação para definir a palavra-passe, válida 48 h.
- Dado dados válidos, quando o funcionário inscreve o aluno, então a conta e a assinatura ficam criadas e é enviado o email de ativação.
- Dado um email ou NIF já registado, quando o funcionário inscreve o aluno, então a inscrição é recusada e nada é criado. (erro)
- Dado uma ligação de ativação com mais de 48 h, quando o aluno a abre e submete, então aparece "A ligação de ativação é inválida ou expirou. Contacte a receção." (caso-limite)

### RF20 — Registar pagamentos e ver estado da assinatura (Must · US-17)
O sistema deve permitir ao funcionário registar o pagamento de um período de uma assinatura, regularizar a dívida de uma assinatura terminada por atraso, cancelar uma assinatura pendente e mostrar o estado (Pendente, Ativa, Em atraso, Terminada). O valor do período é o preço mensal × meses da periodicidade × (1 − desconto).
- Dado uma assinatura pendente de um plano de 30 € por mês, com periodicidade trimestral e desconto de 10 %, quando o funcionário regista o pagamento, então o valor é 81,00 € e o estado passa a "Ativa".
- Dado uma assinatura terminada, quando o funcionário tenta registar pagamento, então é recusado. (erro)
- Dado um aluno com dívida por regularizar, quando o funcionário tenta criar nova assinatura, então é recusado com "O aluno tem uma dívida por regularizar." (erro)

### RF21 — Terminar assinaturas em atraso (Must · US-18)
O sistema deve terminar, diariamente às 00:05, as assinaturas pagas até uma data anterior a 2 dias antes de hoje, com o motivo "Em atraso".
- Dado uma assinatura paga até há 3 dias, quando corre a terminação, então fica "Terminada" com o motivo "Em atraso".
- Dado uma assinatura paga até há exatamente 2 dias, quando corre a terminação, então continua sem terminar. (caso-limite)

### RF22 — Aluno vê o seu QR (Must · US-20)
O sistema deve mostrar ao aluno com a sessão iniciada o seu QR na sua área, e só o dele.
- Dado um aluno com conta ativa, quando inicia sessão, então vê o seu QR.
- Dado um aluno, quando tenta abrir o CRM, então recebe o erro 403. (erro)
- Dado um visitante sem sessão, quando abre a área do aluno, então é redirecionado para o login.

### RF23 — Gerir funcionários (Should · US-19)
O sistema deve permitir ao administrador criar, desativar e reativar funcionários.
- Dado o administrador, quando cria um funcionário com nome, email e palavra-passe, então a conta fica ativa.
- Dado o administrador, quando tenta desativar a sua própria conta, então é recusado com "Não pode desativar a sua própria conta." (erro)
- Dado um funcionário que não é administrador, quando abre a gestão de funcionários, então recebe o erro 403. (erro)

### RF24 — Consultar o registo de entradas e recusas (Should · US-21)
O sistema deve mostrar ao funcionário o registo de entradas, saídas e recusas, do mais recente para o mais antigo, 25 por página, filtrável por data, tipo e aluno (nome ou NIF).
- Dado 30 registos, quando o funcionário abre o registo, então vê 25 na primeira página, o mais recente primeiro.
- Dado o filtro tipo "Recusa" e a data 04/01/2027, quando aplica o filtro, então vê só as recusas desse dia.
- Dado um filtro sem resultados, quando é aplicado, então aparece uma lista vazia sem erro. (caso-limite)

### RF25 — Iniciar sessão e controlo por papel (Must · Visão 1.3)
O sistema deve autenticar por email e palavra-passe, só aceitar contas ativas e limitar cada área ao seu papel: aluno, instrutor, funcionário, administrador.
- Dado um funcionário com credenciais corretas, quando inicia sessão, então vai para o dashboard; um aluno vai para a sua área.
- Dado 5 tentativas falhadas em 1 minuto, quando faz a 6.ª, então recebe o erro 429. (caso-limite)
- Dado um aluno com a sessão iniciada, quando abre uma página do CRM, então recebe o erro 403. (erro)

### RF26 — Gerir alunos (Should · Visão 1.3)
O sistema deve permitir ao funcionário pesquisar alunos (nome, email ou NIF), editar os seus dados, desativá-los e reativá-los.
- Dado 20 alunos, quando o funcionário pesquisa pelo NIF de um, então vê só esse aluno.
- Dado um aluno desativado, quando lê o seu QR, então a entrada é recusada com "QR desconhecido". (caso-limite)
- Dado um aluno desativado, quando o funcionário pede o reenvio do email de ativação, então é recusado com "Não é possível reenviar o email de ativação a um aluno inativo." (erro)

### RF27 — Ver o estado do ginásio no dashboard (Should · Visão 1.3)
O sistema deve mostrar ao funcionário e ao administrador, no dashboard, o número de assinaturas ativas, em atraso e pendentes, os alunos dentro agora e as recusas do período (por omissão, os últimos 30 dias incluindo hoje).
- Dado 2 assinaturas ativas, 1 em atraso e 1 pendente, quando o funcionário abre o dashboard, então vê 2, 1 e 1.
- Dado uma recusa há 31 dias, quando o funcionário abre o dashboard sem filtro, então essa recusa não conta. (caso-limite)

### RF28 — Recusar entrada por lotação máxima da sala (Must · US-11)
O sistema deve recusar a entrada de um aluno quando já há 15 alunos dentro do ginásio (entradas registadas sem saída), e registar a recusa com o motivo "Lotação máxima".
- Dado 14 alunos dentro, quando o funcionário lê o QR de um aluno com a assinatura em dia, então a entrada é aceite e passam a estar 15 dentro. (caso-limite)
- Dado 15 alunos dentro, quando o funcionário lê o QR de outro aluno com a assinatura em dia, então a entrada é recusada com "Lotação máxima" e a recusa fica registada. (erro)
- Dado 15 alunos dentro, quando um deles sai (leitura do QR de saída) e o funcionário lê o QR de outro aluno, então a entrada é aceite.

---

## 3. Requisitos não funcionais

<!-- Responsável: Miguel. Cada RNF com número e unidade, e um critério de aceitação que diga como se verifica. -->

| ID | Categoria | Requisito | Critério de aceitação |
| --- | --- | --- | --- |
| RNF01 | | | |

### 3.1 Regras de negócio (opcional)

<!-- Responsável: Miguel. Só se ajudar a ler os RF; senão, apagar esta subsecção. -->

| ID | Regra | Valor | Usada em |
| --- | --- | --- | --- |
| RN01 | | | |

---

## 4. Casos de uso

### 4.1 Atores

<!-- Responsável: Gabriel. -->

| Ator | Descrição |
| --- | --- |
| | |

### 4.2 Diagrama de casos de uso

<!-- Responsável: Gabriel. Notação dada na aula. O GitHub não mostra PlantUML: guardar o código e a imagem exportada em docs/e2/ e referenciá-la aqui. -->

_Por preencher._

### 4.3 Descrição dos casos de uso

<!-- Formato igual para os cinco:

#### UCxx — Nome
| | |
| --- | --- |
| Atores | |
| Objetivo | |
| Pré-condições | |
| Pós-condições | |
| Requisitos | RFxx, RNFxx |

**Fluxo principal**
1. ...

**Fluxos alternativos**
- 2a. ... 
-->

#### UC01 — Gerir aulas e sessões

| | |
| --- | --- |
| Atores | Funcionário |
| Objetivo | Criar uma aula, ter as sessões geradas e cancelar uma sessão. |
| Pré-condições | Funcionário com sessão iniciada; pelo menos um instrutor com conta ativa. |
| Pós-condições | Aula guardada com as sessões das 4 semanas seguintes; uma sessão cancelada fica "Cancelada" e as suas inscrições ficam canceladas. |
| Requisitos | RF02, RF03, RF04 |

**Fluxo principal**
1. O funcionário abre as aulas e escolhe "Nova aula".
2. Indica modalidade, instrutor, dia da semana, hora de início, duração e lotação.
3. O sistema valida os dados, guarda a aula e gera as sessões das 4 semanas seguintes.
4. O sistema mostra a aula com a lista das suas sessões e datas.
5. O funcionário escolhe uma sessão e "Cancelar sessão".
6. O sistema marca a sessão "Cancelada", cancela as inscrições e deixa de a mostrar aos alunos.

**Fluxos alternativos**
- 2a. A lotação é inferior a 1: o sistema recusa e mostra "A lotação tem de ser 1 ou mais".
- 2b. O instrutor tem a conta desativada: o sistema não o oferece na escolha.
- 3a. A geração corre outra vez para a mesma aula: o sistema não cria sessões duplicadas.
- 6a. A sessão já começou: o sistema recusa e mostra "A sessão já começou".

#### UC02 — Inscrever-se numa sessão

| | |
| --- | --- |
| Atores | Aluno |
| Objetivo | Ver as sessões da semana e inscrever-se numa sessão com lugares livres, ou entrar na lista de espera de uma sessão cheia. |
| Pré-condições | Aluno com sessão iniciada e assinatura em dia. |
| Pós-condições | Aluno inscrito e a sessão com menos um lugar livre; ou aluno na lista de espera com a sua posição. |
| Requisitos | RF06, RF07, RF08 |

**Fluxo principal**
1. O aluno abre o horário da semana.
2. O sistema mostra as sessões não canceladas, de segunda a domingo, com os lugares livres.
3. O aluno escolhe uma sessão com lugares livres e clica "Inscrever".
4. O sistema verifica a assinatura e o limite semanal, regista a inscrição e mostra "Inscrito" e menos um lugar livre.

**Fluxos alternativos**
- 3a. A sessão está cheia: o aluno clica "Entrar na lista de espera" e o sistema mostra a posição (ex.: "Posição na lista: 3.º").
- 4a. Outro aluno ocupou a última vaga em simultâneo: o sistema mostra "Sessão cheia" e oferece a lista de espera (3a).
- 4b. O aluno atingiu o limite semanal do plano: o sistema recusa e mostra "Limite semanal atingido".
- 4c. A assinatura está em atraso: o sistema recusa e mostra "Pagamento em atraso".

#### UC03 — Cancelar inscrição e reatribuir vaga

<!-- Responsável: Miguel. -->

_Por preencher._

#### UC04 — Registar entrada por QR e marcar presença

<!-- Responsável: Miguel. -->

_Por preencher._

#### UC05 — Acompanhar sessão (instrutor)

<!-- Responsável: Gabriel. -->

_Por preencher._

---

## 5. Matriz de rastreabilidade

<!-- Responsável: Gabriel. Cada requisito ligado a uma US do E1 e a um caso de uso. Requisitos do protótipo fora dos UC: marcar "regressão". -->

| Requisito | US (E1) | UC01 | UC02 | UC03 | UC04 | UC05 |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| | | | | | | |

---

## 6. Requisitos propostos pela IA rejeitados ou reescritos

<!-- Todos: Duarte 2, Miguel 2, Gabriel 1 (mínimo 5). Propostas REAIS das vossas sessões de IA.
Razão: ambíguo | não verificável | fora do âmbito | errado. -->

| # | Proposta da IA (texto original) | Ferramenta e data | Razão | Decisão | Justificação / versão final | Autor |
| --- | --- | --- | --- | --- | --- | --- |
| IA-01 | "O sistema deve gerir a lista de espera de forma justa e eficiente, notificando os alunos assim que surja uma vaga." | Claude Code (Sonnet 5.5), 05/12/2026 | Não verificável | Reescrito | "Justa" e "eficiente" não se testam, e "assim que" não tem tempo. Versão final (RF10 e RF11): quando uma vaga fica livre, o sistema envia email ao 1.º da lista, por ordem de chegada, em até 1 minuto, com prazo de 2 h; se não aceitar, passa ao seguinte, até alguém aceitar ou a lista acabar. | Duarte |
| IA-02 | "O sistema deve permitir ao aluno cancelar a inscrição com uma antecedência razoável antes da aula." | Claude Code (Sonnet 5.5), 05/12/2026 | Ambíguo | Reescrito | "Antecedência razoável" tem leituras diferentes para o aluno, a receção e o dono. Versão final (RF09): o aluno cancela até 2 h antes do início; numa sessão das 16:00, às 14:00:00 é aceite e às 14:00:01 é recusado. | Duarte |

---

## 7. Inventário do protótipo

Cada parte do protótipo existente fica ligada a um requisito ou marcada "Descartar".

| Parte do protótipo | Requisito | Decisão |
| --- | --- | --- |
| Login e papéis (aluno, funcionário, administrador) | RF25 | Alterar: passa a existir o papel instrutor (RF05, RF14) |
| Ativação de conta por email (ligação válida 48 h) | RF19 | Manter |
| Inscrição de aluno pelo funcionário | RF19 | Manter |
| Gestão de alunos (pesquisa, edição, desativar, reativar, reenviar ativação) | RF26 | Manter |
| Gestão de funcionários (só administrador) | RF23 | Manter |
| Planos: nome, preço mensal, ativo | RF01 | Alterar: acrescenta o limite de aulas por semana |
| Janelas horárias dos planos | — | Descartar (substituídas pelo limite de aulas por semana, US-01) |
| Recusa "Fora do horário do plano" no leitor de QR | — | Descartar (deixa de existir com as janelas, US-01) |
| Periodicidades e descontos | RF20 | Manter |
| Assinaturas e estados (Pendente, Ativa, Em atraso, Terminada) | RF20 | Manter |
| Pagamentos, regularização de dívida e cancelamento de assinatura pendente | RF20 | Manter |
| Terminação automática de assinaturas (mais de 2 dias em atraso) | RF21 (US-18) | Manter |
| Área do aluno (QR) | RF22 | Alterar: passa também a mostrar sessões, inscrição, lista de espera e ofertas (RF06 a RF09, RF12) |
| Leitor de QR na entrada | RF13 e RF28 (US-11) | Alterar: tem de passar a marcar presença na sessão e a recusar acima de 15 alunos dentro |
| Registo de entradas, saídas e recusas | RF24 | Manter |
| Dashboard (assinaturas, dentro agora, recusas, alunos por plano, mudanças de plano, horas de pico) | RF27 | Alterar: acrescenta ocupação por aula e taxa de faltas (RF18) |

---

## 8. Declaração de uso de IA

<!-- Responsável: Miguel. Ferramentas usadas, para quê, e como foi revisto o que a IA produziu. Máx. 5 linhas. -->

_Por preencher._
