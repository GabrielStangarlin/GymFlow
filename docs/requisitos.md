# GymFlow — E2: Requisitos

**Projeto de Engenharia de Software Assistida por IA**

|             |                                                                                              |
| ----------- | -------------------------------------------------------------------------------------------- |
| Grupo       | GymFlow - Turma A PL                                                                         |
| Elementos   | Duarte Hilário Caramelo (2024061)<br>Gabriel Stangarlin (2024219)<br>Miguel Duarte (2024534) |
| Domínio     | Gestão de ginásio                                                                            |
| Repositório | [https://github.com/GabrielStangarlin/GymFlow](https://github.com/GabrielStangarlin/GymFlow) |
| Entrega     | E2 — 06/12/2026                                                                              |

Documentos da E2: [Requisitos](requisitos.md) · [Casos de uso](casos-de-uso.md) · [Rastreabilidade](rastreabilidade.md) · [Requisitos rejeitados](requisitos-rejeitados.md) · [Diário de engenharia](diario-engenharia.md)

---

## 1. Introdução

Este documento especifica os requisitos do GymFlow, que evolui o protótipo existente, a partir da visão, do âmbito e das histórias de utilizador (US-xx) do E1.
A descrição geral do produto (contexto, problema, utilizadores, âmbito e o que fica fora dele) e os stakeholders estão nas secções 1 e 2 do [E1](E1-visao-e-plano.md) e não se repetem aqui.
Cada requisito funcional (RF), não funcional (RNF) e regra de negócio (RN) tem identificador e critério de verificação, e liga-se a uma fonte (US do E1 ou stakeholder) e, quando se aplica, a um caso de uso (UC) na [matriz de rastreabilidade](rastreabilidade.md).
As prioridades seguem o MoSCoW (Must, Should, Could, Won't), como no E1.
Todas as datas e horas usam o fuso Europe/Lisbon, e "semana" é de segunda-feira a domingo.
Os exemplos usam apenas dados fictícios.

---

## 2. Requisitos funcionais

RF01 a RF18, RF28 e RF29 cobrem a parte nova (aulas, sessões, inscrições, lista de espera, presenças, lotação da sala). RF19 a RF27 descrevem o que o protótipo já faz e ficam sob testes de regressão. Valores usados: oferta de vaga válida 2 h; cancelamento de inscrição até 2 h antes do início; faltas contam para o limite semanal; semana de segunda a domingo; fuso Europe/Lisbon.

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
- Dado uma sessão com 1 lugar livre e um aluno com assinatura em dia, quando se inscreve, então fica inscrito e a sessão passa a "0 lugares livres". Se dois alunos pedem a inscrição em simultâneo, só um fica inscrito e o outro vê "Sessão cheia". (caso-limite: última vaga)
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
O sistema deve, quando uma vaga fica livre numa sessão com lista de espera, enviar ao 1.º da lista, em até 1 minuto, um email com a oferta e o prazo (hora do envio mais 2 h, ou o início da sessão, se for antes), reservando a vaga durante esse prazo. Depois do início da sessão não se fazem ofertas.
- Dado uma sessão cheia com 2 alunos na lista, quando uma inscrição é cancelada às 10:00, então o 1.º recebe até às 10:01 um email com prazo "até às 12:00" e a sessão continua a mostrar "0 lugares livres".
- Dado uma sessão cheia com a lista vazia, quando uma inscrição é cancelada, então a sessão passa a "1 lugar livre".
- Dado o 1.º da lista com a assinatura em atraso no momento da oferta, quando a vaga fica livre, então esse aluno é saltado e a oferta vai para o 2.º. (erro)

### RF11 — Passar a oferta ao seguinte (Must · US-10)
O sistema deve expirar uma oferta não aceite no fim do prazo (RF10), retirar o aluno da lista de espera e oferecer a vaga ao seguinte, em até 1 minuto, se a sessão ainda não tiver começado.
- Dado uma oferta enviada às 10:00 sem resposta, quando chegam as 12:00:00, então a oferta fica "Expirada" e o seguinte da lista recebe a oferta até às 12:01.
- Dado uma oferta enviada às 10:00, quando o aluno tenta aceitar às 11:59:59, então é aceite; às 12:00:00 é recusado com "A oferta expirou". (caso-limite)
- Dado uma oferta expirada sem mais ninguém na lista, quando expira, então a sessão passa a "1 lugar livre".
- Dado uma sessão às 18:00 e uma oferta enviada às 17:00 (depois de uma recusa), quando chegam as 18:00 sem resposta, então a oferta fica "Expirada" e não é feita nenhuma oferta nova, mesmo com alunos na lista. (caso-limite)

### RF12 — Aceitar ou recusar oferta de vaga (Must · US-09)
O sistema deve permitir que o aluno aceite ou recuse uma oferta válida na sua área.
- Dado uma oferta válida, quando o aluno aceita, então fica inscrito e a oferta fica "Aceite".
- Dado uma oferta válida, quando o aluno recusa, então sai da lista de espera e o seguinte da lista recebe a oferta até 1 minuto depois.
- Dado um aluno que atingiu o limite semanal entre a oferta e a resposta, quando aceita, então é recusado com "Limite semanal atingido" e a oferta passa ao seguinte. (erro)

### RF13 — Ler QR e marcar presença (Must · US-11)
O sistema deve, quando o funcionário lê o QR de um aluno com a assinatura em dia, registar a entrada (ou a saída) e marcar "Presente" na sessão em que o aluno está inscrito e que decorre, isto é, entre 15 min antes do início e o fim.
- Dado um aluno inscrito na sessão das 10:00–11:00, quando o funcionário lê o QR às 09:45:00, então a entrada fica registada e a presença fica "Presente".
- Dado o mesmo aluno, quando o QR é lido às 09:44:59, então a entrada fica registada mas a presença não é marcada. (caso-limite)
- Dado um QR desconhecido ou um aluno com a assinatura em atraso, quando o funcionário lê o QR, então a entrada é recusada com o motivo ("QR desconhecido" ou "Em atraso") e a recusa fica registada. (erro)

### RF14 — Consultar sessões como instrutor (Should · US-12)
O sistema deve mostrar ao instrutor as suas sessões, de 7 dias antes de hoje até 4 semanas depois, por ordem de data e hora, e, em cada sessão, o nome de cada inscrito com o estado de presença ("Presente", "Por marcar" ou "Falta"). As sessões canceladas aparecem como "Cancelada", sem inscritos.
- Dado a instrutora Ana Teste com 2 sessões esta semana e o instrutor Rui Teste com 1, quando Ana abre a sua área, então vê só as suas 2 sessões, por ordem de data.
- Dado uma sessão de Ana de há 7 dias e outra de há 8 dias, quando Ana abre a sua área, então vê a de há 7 dias e não vê a de há 8. (caso-limite)
- Dado uma sessão das 10:00 às 11:00 com 3 inscritos e o QR do Bruno Teste lido às 09:50, quando Ana abre a sessão às 10:05, então vê o Bruno "Presente" e os outros 2 "Por marcar"; às 11:15, sem mais presenças, os 2 aparecem com "Falta" (RF16). (caso-limite)
- Dado uma sessão de Ana cancelada pelo funcionário (RF04), quando Ana abre a sua área, então a sessão aparece com "Cancelada" e sem inscritos.
- Dado a página de uma sessão, quando o instrutor a abre, então a página contém o nome dos inscritos e não contém o email, o telefone nem o NIF (RNF16).
- Dado um instrutor, quando tenta abrir a sessão de outro instrutor ou o CRM, então recebe o erro 403. (erro)

### RF15 — Marcar presença manualmente (Should · US-13)
O sistema deve permitir que o instrutor marque "Presente" num inscrito da sua sessão, entre 15 min antes do início e o fim da sessão.
- Dado um inscrito sem presença numa sessão a decorrer, quando o instrutor marca presença, então fica "Presente" com a indicação "Manual".
- Dado uma sessão que começa em 16 min, quando o instrutor tenta marcar presença, então é recusado com "Só é possível marcar a partir de 15 min antes do início". (caso-limite)
- Dado uma sessão das 10:00 às 11:00, quando o instrutor marca presença às 11:00:00, então é aceite; às 11:00:01 é recusado com "A sessão já terminou". (caso-limite)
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
O sistema deve mostrar ao funcionário e ao administrador, no dashboard, o número de assinaturas ativas, em atraso e pendentes, os alunos dentro agora, as recusas, os alunos por plano, as mudanças de plano (novas, upgrades, downgrades, laterais e renovações) e as horas de pico (média de alunos presentes por dia da semana e hora) do período (por omissão, os últimos 30 dias incluindo hoje).
- Dado 2 assinaturas ativas, 1 em atraso e 1 pendente, quando o funcionário abre o dashboard, então vê 2, 1 e 1.
- Dado uma recusa há 31 dias, quando o funcionário abre o dashboard sem filtro, então essa recusa não conta. (caso-limite)
- Dado 1 aluno que passou do plano de 2 aulas por semana para o ilimitado e 1 que renovou o mesmo plano no período, quando o funcionário abre o dashboard, então vê 1 upgrade e 1 renovação.
- Dado 2 segundas-feiras no período, com 4 alunos presentes às 18h numa e 2 na outra, quando o funcionário abre o dashboard, então as horas de pico mostram 3 na segunda-feira às 18h.

### RF28 — Recusar entrada por lotação máxima da sala (Must · US-11)
O sistema deve recusar a entrada de um aluno quando já há 15 alunos dentro do ginásio (entradas registadas sem saída), e registar a recusa com o motivo "Lotação máxima".
- Dado 14 alunos dentro, quando o funcionário lê o QR de um aluno com a assinatura em dia, então a entrada é aceite e passam a estar 15 dentro. (caso-limite)
- Dado 15 alunos dentro, quando o funcionário lê o QR de outro aluno com a assinatura em dia, então a entrada é recusada com "Lotação máxima" e a recusa fica registada. (erro)
- Dado 15 alunos dentro, quando um deles sai (leitura do QR de saída) e o funcionário lê o QR de outro aluno, então a entrada é aceite.

### RF29 — Ver ocupação e lista de espera de uma sessão (Should · US-12)
O sistema deve mostrar, em cada sessão do instrutor, o número de inscritos face à lotação e o número de alunos na lista de espera, sem os nomes destes alunos.
- Dado uma sessão com lotação 12, 10 inscritos e 3 alunos na lista de espera, quando Ana abre a sessão, então vê "10/12" e "3 em lista de espera", e nenhum nome da lista de espera.

---

## 3. Requisitos não funcionais

Categorias segundo Sommerville: produto, organizacionais e externos. O RNF06 (disponibilidade) foi retirado na revisão, porque não há ambiente de produção onde o medir (ver IA-03 nos [requisitos rejeitados](requisitos-rejeitados.md)); os identificadores não são reutilizados.

| ID | Categoria | Requisito | Critério de aceitação |
| --- | --- | --- | --- |
| RNF01 | Produto · Desempenho | O horário (RF06), a inscrição (RF07), a área do instrutor e a página de uma sessão (RF14, RF29) respondem em ≤ 1,0 s no percentil 95, com 50 utilizadores em simultâneo, 500 alunos, 4 semanas de sessões (cerca de 400) e sessões com até 15 inscritos. | Teste de carga com dados fictícios do seeder; o relatório mostra o percentil 95 ≤ 1,0 s. |
| RNF02 | Produto · Desempenho | A leitura de um QR (RF13, RF28) é registada em ≤ 500 ms no percentil 95, medido no servidor. | Medição dos tempos em teste de carga ou no registo da aplicação. |
| RNF03 | Produto · Desempenho | O email de oferta (RF10) é entregue ao serviço de email em ≤ 60 s após o lugar ficar livre, em 95 % dos casos. | Diferença entre a hora de criação da oferta e a hora de envio, em 20 ofertas de teste. |
| RNF04 | Produto · Fiabilidade | Uma oferta vencida é processada (RF11) em ≤ 60 s após o fim do prazo (RN05), e 0 aceitações (RF12) são aceites depois do prazo. | Teste com relógio fixo no segundo exato do prazo; agendador a correr de minuto a minuto. |
| RNF05 | Produto · Integridade | Há 0 sessões acima da lotação quando 20 pedidos disputam em simultâneo o último lugar (RF07 e RF12): exatamente 1 pedido é aceite e os outros 19 são recusados. | Teste automatizado de concorrência; passa só se exatamente 1 pedido for aceite e os outros 19 forem recusados, e a sessão ficar com lotação ≤ máxima. |
| RNF07 | Produto · Segurança | As ligações enviadas por email para ativação de conta (RF05 e RF19) usam um token aleatório com ≥ 128 bits, de uso único, que deixa de funcionar ao fim de 48 h. | Testes automatizados: reutilizar o token e usá-lo após o prazo são recusados. |
| RNF08 | Produto · Segurança | 100 % das rotas novas recusam com HTTP 403 cada papel não autorizado. | Lista de `php artisan route:list` confrontada com os testes; revisão no PR. |
| RNF09 | Produto · Usabilidade | A partir do horário, o aluno inscreve-se numa sessão com ≤ 2 interações (um clique e uma confirmação); depois de iniciar sessão, o instrutor chega à página da sua próxima sessão com ≤ 2 interações; as páginas do aluno e do instrutor não têm scroll horizontal a 360 px de largura. | Roteiro manual com contagem de interações; verificação nas ferramentas de programador do browser a 360 px. |
| RNF10 | Produto · Acessibilidade | As páginas do aluno têm contraste ≥ 4,5:1 (WCAG 2.1 AA) e todos os campos de formulário têm `label` associado. | Auditoria com a ferramenta de acessibilidade do browser, sem falhas nessas duas verificações. |
| RNF11 | Produto · Correção temporal | Todas as regras temporais usam o fuso Europe/Lisbon, incluindo nos dois dias de mudança de hora (último domingo de março e de outubro; ver RF03). | Testes de valor-limite com datas fixas nesses dois dias. |
| RNF12 | Organizacional · Implementação | O sistema é implementado sobre o protótipo existente (PHP 8.4, Laravel, MySQL), sem dependências novas sem acordo registado no grupo. | Revisão das alterações a `composer.json` e `package.json` em cada PR. |
| RNF13 | Organizacional · Verificação | 100 % dos RF Must e Should têm pelo menos um teste automatizado que verifica os seus critérios, e a suite passa em todos os PR. | [Matriz de rastreabilidade](rastreabilidade.md) confrontada com a lista de testes. |
| RNF14 | Organizacional · Processo | 0 commits diretos na `main`; todo o código entra por PR aprovado por outro elemento. | Histórico do Git da `main`: todos os commits vêm de merges de PR. |
| RNF15 | Organizacional · Processo | 100 % dos PR com código gerado por IA indicam a ferramenta e o pedido feito. | O revisor confirma a indicação na descrição do PR antes de aprovar. |
| RNF16 | Externo · RGPD | O instrutor vê (RF14), dos inscritos nas suas sessões, apenas o nome e o estado de presença, e da lista de espera só o número de alunos (RF29); nunca o NIF, email, telefone ou data de nascimento (RGPD, art. 5.º, n.º 1, al. c). | Teste que confirma a ausência desses campos na página e na resposta do servidor. |
| RNF17 | Externo · RGPD | Os registos de entrada, presença e lista de espera com mais de 12 meses são apagados ou anonimizados (RGPD, art. 5.º, n.º 1, al. e). | Teste com registos de 12 meses e 1 dia e de 11 meses: só o primeiro é removido ou anonimizado. |
| RNF18 | Externo · RGPD | O QR contém só um token opaco, sem dados pessoais legíveis. Em desenvolvimento e nos pedidos à IA usam-se apenas dados fictícios. | Descodificar um QR de teste e confirmar que só tem o token; revisão de dados nos PR. |
| RNF19 | Produto · Segurança | O início de sessão (RF25) recusa a 6.ª tentativa falhada no mesmo minuto (comportamento já existente no protótipo). | Teste automatizado com 6 tentativas falhadas em 60 s. |

### 3.1 Regras de negócio

Valores decididos pelo grupo e usados nos requisitos funcionais da secção 2.

| ID | Regra | Valor | Usada em |
| --- | --- | --- | --- |
| RN01 | **Limite semanal.** Cada sessão em que o aluno tem inscrição ativa, presente ou falta conta uma vez para o limite do plano, na semana (segunda a domingo) em que a sessão se realiza. Inscrições canceladas, pelo aluno ou pelo ginásio, não contam. Aplica-se também ao oferecer e ao aceitar uma vaga; quem é saltado por ter atingido o limite mantém o lugar na lista. | Limite do plano: 1 a 7, ou ilimitado | RF07, RF08, RF10, RF12 |
| RN02 | **Elegibilidade.** Só alunos com assinatura em dia se inscrevem ou entram na lista de espera; na oferta de vaga, quem estiver em atraso ou tiver atingido o limite semanal (RN01) é saltado e mantém o lugar na lista. As duas verificações repetem-se quando alguém aceita a oferta. | Em atraso, Pendente ou Terminada: recusa | RF07, RF08, RF10, RF12 |
| RN03 | **Lotação.** Inscrições ativas e presentes mais ofertas pendentes não excedem a lotação da aula. | Lotação da aula | RF06, RF07, RF10 |
| RN04 | **Ordem da fila.** Por data e hora de entrada na lista de espera. | Primeiro a entrar, primeiro a ser servido | RF08, RF10, RF11 |
| RN05 | **Prazo da oferta.** A oferta é válida durante 2 h a partir da criação da oferta, ou até ao início da sessão, se for antes, e reserva a vaga nesse período. Depois do início da sessão não se fazem ofertas. | 2 h, até ao início da sessão | RF10, RF11, RF12 |
| RN06 | **Recusa ou expiração.** O aluno sai da lista de espera dessa sessão e a oferta passa ao seguinte. | Sai da fila | RF11, RF12 |
| RN07 | **Cancelamento.** O aluno cancela a inscrição até 2 h antes do início; depois disso é recusado. | 2 h | RF09, RF17 |
| RN08 | **Horário do aluno.** O aluno vê as sessões não canceladas das 4 semanas seguintes, uma semana de cada vez, de segunda a domingo. | 4 semanas, uma de cada vez | RF06 |
| RN09 | **Presença pelo QR.** A entrada marca presença na sessão em que o aluno está inscrito, se a leitura ocorrer entre 15 min antes do início e o fim da sessão. Em duas sessões seguidas, a leitura marca a primeira; a segunda é marcada à mão pelo instrutor (RF15). | -15 min até ao fim | RF13, RF15 |
| RN10 | **Falta.** Até 15 min depois do fim da sessão, o inscrito sem presença fica com falta. A falta conta para o limite semanal (RN01). | 15 min | RF16, RF07 |
| RN11 | **Atraso de pagamento.** A assinatura paga até uma data anterior a 2 dias antes de hoje é terminada com o motivo "Em atraso". | 2 dias | RF21 |
| RN12 | **Horizonte de sessões.** Geram-se sessões para as 4 semanas seguintes, sem duplicados. | 4 semanas | RF02, RF03 |
| RN13 | **Lotação máxima do ginásio.** A entrada é recusada quando já há 15 alunos dentro (alunos que entraram hoje e ainda não saíram). | 15 alunos | RF28 |
| RN14 | **Leitura repetida.** Ler o mesmo QR outra vez em menos de 60 s não cria outro registo. | 60 s | RF28 |
| RN15 | **Entrada e saída.** Se a última leitura do aluno nesse dia foi uma entrada, a seguinte é uma saída. | Entrada seguida de saída | RF28 |
| RN16 | **Limite para inscrever.** A inscrição e a entrada na lista de espera são aceites até a sessão começar. | Até ao início da sessão | RF07, RF08, RF17 |
| RN17 | **Limites da aula.** A aula tem lotação de 1 a 15 e dura de 15 a 180 min. | 1 a 15 · 15 a 180 min | RF02 |

---

## 4. Inventário do protótipo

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

## 5. Declaração de uso de IA

Usámos o Claude Code (modelos Claude da Anthropic) para o protótipo e para rascunhar e rever documentos e código do projeto; os commits com essa colaboração têm a linha "Co-Authored-By".
Na E2, a IA propôs requisitos e textos-base, e cada elemento reviu e reescreveu o que ia para o documento.
Os requisitos que rejeitámos ou reescrevemos estão em [requisitos rejeitados](requisitos-rejeitados.md), com o texto original, a ferramenta, a data e a razão.
Cada secção foi revista por outro elemento do grupo através de PR, e só o que foi revisto entra na `main`.
Todos os dados usados com a IA são fictícios.
