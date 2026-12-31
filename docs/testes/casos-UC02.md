# GymFlow — E3: Casos de teste do UC02 (Inscrever-se numa sessão)

Cobrem RF06, RF07 e RF08, com as regras RN01, RN02, RN03, RN04, RN08 e RN16. Seguem o modelo de `plano-de-testes.md`: um valor normal, o valor no limite e o valor logo a seguir. O segundo exato conta (decisão 13 de 28/12).

**Dados fixos** (todos fictícios, fuso Europe/Lisbon, relógio fixo em cada caso):

| Elemento | Valor |
| --- | --- |
| Hoje, salvo indicação | quinta-feira, 07/01/2027, 09:00:00 |
| Aula Cycling | Ana Teste, terça-feira 10:00–11:00, lotação 12 |
| Sessão S1 | terça-feira, 12/01/2027, 10:00 (semana de 11/01 a 17/01) |
| Aluno Bruno Teste | assinatura em dia, plano de 2 aulas por semana |
| Aluno Carla Teste | assinatura em dia, plano ilimitado |
| Aluno Dário Teste | assinatura em atraso |

## RF06 — Consultar sessões da semana

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF06-01 | RF06 | Válida: lugares livres | S1 com 9 inscritos | Mostra "3 lugares livres" |
| CT-RF06-02 | RF06 | Limite: último lugar | S1 com 11 inscritos | Mostra "1 lugar livre" |
| CT-RF06-03 | RF06 | Limite: sem lugares | S1 com 12 inscritos | Mostra "Cheia" e a opção de entrar na lista de espera |
| CT-RF06-04 | RF06, RN03 | Limite: oferta pendente reserva a vaga | S1 com 11 inscritos e 1 oferta pendente | Mostra "Cheia" |
| CT-RF06-05 | RF06 | Inválida: sessão cancelada | S1 cancelada | S1 não aparece no horário |
| CT-RF06-06 | RF06, RN08 | Válida: semana atual | Hoje 07/01/2027, abre o horário | Mostra a semana de 04/01 a 10/01 |
| CT-RF06-07 | RF06, RN08 | Limite: 4.ª semana | Avança 3 semanas | Mostra a semana de 25/01 a 31/01 |
| CT-RF06-08 | RF06, RN08 | Inválida: 5.ª semana | Tenta avançar para a semana de 01/02 a 07/02 | Não mostra a semana |

## RF07 — Inscrever-se numa sessão

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF07-01 | RF07, RN01 | Válida: abaixo do limite | Bruno (2 por semana) com 0 inscrições em 11/01 a 17/01; pede S1 | Fica inscrito |
| CT-RF07-02 | RF07, RN01 | Limite − 1 | Bruno com 1 inscrição Ativa em 11/01 a 17/01; pede S1 | Fica inscrito (passa a 2) |
| CT-RF07-03 | RF07, RN01 | Limite | Bruno com 2 inscrições Ativas em 11/01 a 17/01; pede S1 | Recusado: "Limite semanal atingido" |
| CT-RF07-04 | RF07, RN01 | Limite: a falta conta | Bruno com 1 inscrição Ativa e 1 Falta em 11/01 a 17/01; pede S1 | Recusado: "Limite semanal atingido" |
| CT-RF07-05 | RF07, RN01 | Limite: a presença conta | Bruno com 1 Presente e 1 Ativa em 11/01 a 17/01; pede S1 | Recusado: "Limite semanal atingido" |
| CT-RF07-06 | RF07, RN01 | Válida: a cancelada não conta | Bruno com 1 Ativa e 1 Cancelada em 11/01 a 17/01; pede S1 | Fica inscrito |
| CT-RF07-07 | RF07, RN01 | Limite: plano de 7 | Plano de 7 por semana com 6 inscrições na semana; pede S1 | Fica inscrito |
| CT-RF07-08 | RF07, RN01 | Limite: plano de 7 | Plano de 7 por semana com 7 inscrições na semana; pede S1 | Recusado: "Limite semanal atingido" |
| CT-RF07-09 | RF07, RN01 | Válida: ilimitado | Carla com 20 inscrições na semana; pede S1 | Fica inscrita |
| CT-RF07-10 | RF07, RN01 | Limite: domingo | Bruno com 2 inscrições em 11/01 a 17/01; pede uma sessão que começa a 17/01/2027 às 23:59:59 | Recusado: "Limite semanal atingido" |
| CT-RF07-11 | RF07, RN01 | Limite: segunda-feira | Bruno com as mesmas 2 inscrições; pede uma sessão que começa a 18/01/2027 às 00:00:00 | Fica inscrito (conta na semana de 18/01) |
| CT-RF07-12 | RF07, RN03 | Válida: vários lugares | S1 com 6 de 12 lugares ocupados; Bruno pede | Fica inscrito; S1 passa a "5 lugares livres" |
| CT-RF07-13 | RF07, RN03 | Limite: último lugar | S1 com 11 de 12 lugares ocupados; Bruno pede | Fica inscrito; S1 passa a "0 lugares livres" |
| CT-RF07-14 | RF07, RN03 | Limite: sem lugares | S1 com 12 de 12 lugares ocupados; Bruno pede | Recusado: "Sessão cheia" |
| CT-RF07-15 | RF07, RN03 | Limite: oferta pendente | S1 com 11 inscritos e 1 oferta pendente; Bruno pede | Recusado: "Sessão cheia" |
| CT-RF07-16 | RF07, RN16 | Válida: bem antes do início | Bruno pede S1 a 12/01/2027 às 09:00:00 | Fica inscrito |
| CT-RF07-17 | RF07, RN16 | Limite: último segundo | Bruno pede S1 a 12/01/2027 às 09:59:59 | Fica inscrito |
| CT-RF07-18 | RF07, RN16 | Limite: início | Bruno pede S1 a 12/01/2027 às 10:00:00 | Recusado: "A sessão já começou" |
| CT-RF07-19 | RF07, RN02 | Válida: em dia | Carla, assinatura em dia, pede S1 | Fica inscrita |
| CT-RF07-20 | RF07, RN02 | Inválida: em atraso | Dário pede S1 | Recusado: "Pagamento em atraso" |
| CT-RF07-21 | RF07, RN02 | Inválida: pendente | Aluno com assinatura Pendente pede S1 | Recusado |
| CT-RF07-22 | RF07, RN02 | Inválida: terminada | Aluno com assinatura Terminada pede S1 | Recusado |
| CT-RF07-23 | RF07, RNF05 | Limite: dois em simultâneo | S1 com 1 lugar livre; Bruno e Carla pedem ao mesmo tempo | Exatamente 1 fica inscrito; o outro vê "Sessão cheia" (prova em MySQL, ADR-004) |

## RF08 — Entrar na lista de espera

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF08-01 | RF08, RN04 | Limite: primeiro da fila | S1 cheia, lista vazia; Bruno entra | Vê "Posição na lista: 1.º" |
| CT-RF08-02 | RF08, RN04 | Válida: ordem de chegada | S1 cheia, 2 na lista; Bruno entra | Vê "Posição na lista: 3.º" |
| CT-RF08-03 | RF08 | Inválida: há lugar | S1 com 1 lugar livre; Bruno entra na lista | Recusado: "Há lugares livres: inscreva-se" |
| CT-RF08-04 | RF08, RN01 | Limite | S1 cheia; Bruno com 2 inscrições Ativas em 11/01 a 17/01 | Recusado: "Limite semanal atingido" |
| CT-RF08-05 | RF08, RN01 | Limite − 1 | S1 cheia; Bruno com 1 inscrição Ativa na semana | Entra na lista |
| CT-RF08-06 | RF08, RN02 | Inválida: em atraso | S1 cheia; Dário entra | Recusado: "Pagamento em atraso" |
| CT-RF08-07 | RF08, RN16 | Limite: último segundo | S1 cheia; Bruno entra a 12/01/2027 às 09:59:59 | Entra na lista |
| CT-RF08-08 | RF08, RN16 | Limite: início | S1 cheia; Bruno entra a 12/01/2027 às 10:00:00 | Recusado: "A sessão já começou" |

## Dúvidas sobre o requisito

| Pergunta | Porque importa |
| --- | --- |
| Quando a assinatura passa a "Em atraso" (no dia a seguir ao "paga até")? | Sem o dia exato não se pode escrever o limite de CT-RF07-20; a proposta do Miguel (#18, ponto 2) responde. |
| Um aluno já inscrito na S1 pode voltar a pedir a mesma sessão? | O RF07 não o diz; falta um caso de erro. |
| Um aluno já na lista da S1 pode entrar outra vez? | O RF08 não o diz; falta um caso de erro. |
