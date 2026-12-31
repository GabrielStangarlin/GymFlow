# GymFlow — E3: Casos de teste do UC01 (Gerir aulas e sessões)

Cobrem RF02, RF03 e RF04, mais RF01 e RF05, com as regras RN12 e RN17 e o RNF11. Seguem o modelo de `plano-de-testes.md`: um valor normal, o valor no limite e o valor logo a seguir. O segundo exato conta (decisão 13 de 28/12).

**Dados fixos** (todos fictícios, fuso Europe/Lisbon, relógio fixo em cada caso):

| Elemento | Valor |
| --- | --- |
| Hoje, salvo indicação | segunda-feira, 04/01/2027, 08:00:00 |
| Instrutora | Ana Teste (conta ativa) |
| Instrutor | Rui Teste (conta ativa) |
| Aula base | Cycling, segunda-feira 10:00, 60 min, lotação 12 |

## RF01 — Gerir planos com limite semanal

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF01-01 | RF01 | Válida: valor normal | Guarda um plano com limite 3 | Aparece "3 aulas/semana" |
| CT-RF01-02 | RF01 | Inválida: abaixo do mínimo | Guarda um plano com limite 0 | Não guarda; "O limite semanal tem de ser de 1 a 7, ou ilimitado" |
| CT-RF01-03 | RF01 | Limite: mínimo | Guarda um plano com limite 1 | Guarda; aparece "1 aula/semana" |
| CT-RF01-04 | RF01 | Limite: máximo | Guarda um plano com limite 7 | Guarda; aparece "7 aulas/semana" |
| CT-RF01-05 | RF01 | Inválida: acima do máximo | Guarda um plano com limite 8 | Não guarda; "O limite semanal tem de ser de 1 a 7, ou ilimitado" |
| CT-RF01-06 | RF01 | Válida: ilimitado | Guarda um plano "ilimitado" | Aparece "Ilimitado" |
| CT-RF01-07 | RF01 | Inválida: valor não inteiro | Guarda um plano com limite 2,5 | Não guarda |
| CT-RF01-08 | RF01 | Limite: já não há janelas | Aluno com assinatura em dia, num plano que antes tinha a janela 08:00 a 12:00, lê o QR às 15:00 | Entrada aceite (sem recusa por horário) |

## RF02 — Criar aula

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF02-01 | RF02 | Válida: aula base | Cycling, Ana, segunda, 10:00, 60 min, lotação 12 | Aula criada e visível no horário |
| CT-RF02-02 | RF02, RN17 | Inválida: lotação abaixo | Lotação 0 | Não cria; "A lotação tem de ser de 1 a 15" |
| CT-RF02-03 | RF02, RN17 | Limite: lotação mínima | Lotação 1 | Cria |
| CT-RF02-04 | RF02, RN17 | Limite: lotação máxima | Lotação 15 | Cria |
| CT-RF02-05 | RF02, RN17 | Inválida: lotação acima | Lotação 16 | Não cria; "A lotação tem de ser de 1 a 15" |
| CT-RF02-06 | RF02, RN17 | Inválida: duração abaixo | Duração 14 min | Não cria; "A duração tem de ser de 15 a 180 minutos" |
| CT-RF02-07 | RF02, RN17 | Limite: duração mínima | Duração 15 min | Cria |
| CT-RF02-08 | RF02, RN17 | Limite: duração máxima | Duração 180 min | Cria |
| CT-RF02-09 | RF02, RN17 | Inválida: duração acima | Duração 181 min | Não cria; "A duração tem de ser de 15 a 180 minutos" |
| CT-RF02-10 | RF02 | Inválida: instrutor desativado | Escolhe um instrutor com a conta desativada | O instrutor não está disponível na escolha |
| CT-RF02-11 | RF02 | Válida: trocar o instrutor | Aula da Ana com 4 sessões, a 1.ª já começou; troca para o Rui | As 3 sessões que não começaram ficam com o Rui; a que começou fica com a Ana |
| CT-RF02-12 | RF02 | Limite: nenhuma sessão começou | Aula da Ana com 4 sessões, nenhuma começou; troca para o Rui | As 4 sessões ficam com o Rui |

## RF03 — Gerar sessões

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF03-01 | RF03, RN12 | Válida: 4 semanas | Aula de segunda às 10:00, criada a 04/01/2027 às 08:00:00 | 4 sessões: 04/01, 11/01, 18/01 e 25/01, todas às 10:00 |
| CT-RF03-02 | RF03, RN12 | Limite: nunca uma 5.ª | O mesmo caso | Não existe sessão a 01/02/2027 |
| CT-RF03-03 | RF03, RN12 | Limite: sem duplicados | A geração diária corre duas vezes a 04/01/2027 | Continuam 4 sessões |
| CT-RF03-04 | RF03, RN12 | Válida: a geração diária avança | Aula criada a 04/01/2027 com 4 sessões; a geração diária corre a 11/01/2027 às 00:10:00 | Passa a existir a sessão de 01/02/2027 às 10:00; as de 11/01, 18/01 e 25/01 mantêm-se; não se cria mais nenhuma |
| CT-RF03-05 | RF03, RNF11 | Limite: mudança de hora de março | Aula de domingo às 10:00, criada a 21/03/2027 | Sessões a 21/03, 28/03, 04/04 e 11/04, todas às 10:00 de Lisboa; a de 28/03 começa 1 h antes em UTC |
| CT-RF03-06 | RF03, RNF11 | Limite: mudança de hora de outubro | Aula de domingo às 10:00, criada a 17/10/2027 | Sessões a 17/10, 24/10, 31/10 e 07/11, todas às 10:00 de Lisboa; a de 31/10 começa 1 h depois em UTC |
| CT-RF03-07 | RF03, RNF11 | Válida: dia normal | Aula de segunda às 10:00, criada a 15/03/2027 | Sessões a 15/03, 22/03, 29/03 e 05/04, todas às 10:00 de Lisboa |

## RF04 — Cancelar sessão

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF04-01 | RF04 | Válida: bem antes | Sessão de 11/01/2027 às 10:00, sem inscritos, cancelada a 04/01 às 08:00 | Sessão "Cancelada"; não aparece ao aluno; nenhum email |
| CT-RF04-02 | RF04 | Limite: último segundo | Sessão às 10:00, cancelada às 09:59:59 | Aceite |
| CT-RF04-03 | RF04 | Limite: início | Sessão às 10:00, cancelada às 10:00:00 | Recusado: "A sessão já começou" |
| CT-RF04-04 | RF04 | Inválida: já terminou | Sessão das 10:00 às 11:00, cancelada às 11:30 | Recusado: "A sessão já começou" |
| CT-RF04-05 | RF04 | Válida: com inscritos e fila | 3 inscritos, 2 alunos na lista (um com oferta pendente), cancelada às 08:00 | As 3 inscrições ficam "Canceladas" e não contam para o limite semanal; a lista termina; a oferta fica "Cancelada" |
| CT-RF04-06 | RF04 | Válida: emails | O mesmo caso | 5 emails (3 inscritos e 2 da lista), cada um até 1 minuto depois |
| CT-RF04-07 | RF04 | Limite: um só inscrito | 1 inscrito e lista vazia | 1 email |
| CT-RF04-08 | RF04 | Limite: vazia | 0 inscritos e lista vazia | 0 emails |
| CT-RF04-09 | RF04, RN01 | Válida: o limite fica livre | Aluno com plano de 2 aulas por semana, 2 inscrições na semana; uma sessão é cancelada | Pode inscrever-se noutra sessão da semana (passa a ter 1) |

## RF05 — Gerir contas de instrutor

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF05-01 | RF05 | Válida: criar | Administrador cria a conta ana@exemplo.test | Conta ativa; email de ativação enviado |
| CT-RF05-02 | RF05, RNF07 | Limite: ativação às 47:59:59 | Ligação criada às 10:00 de 01/02/2027; ativa às 09:59:59 de 03/02/2027 | Conta ativada |
| CT-RF05-03 | RF05, RNF07 | Limite: ativação às 48:00:00 | Mesma ligação; ativa às 10:00:00 de 03/02/2027 | Recusado: ligação expirada |
| CT-RF05-04 | RF05 | Inválida: sem ser administrador | Funcionário tenta criar um instrutor | Erro 403 |
| CT-RF05-05 | RF05 | Inválida: sessão futura | Desativa um instrutor com 1 sessão futura não cancelada | Recusado: "O instrutor tem sessões futuras: troque o instrutor da aula (RF02) ou cancele as sessões (RF04) primeiro" |
| CT-RF05-06 | RF05 | Limite: sessão que começa agora | Instrutor com 1 sessão que começa às 10:00:00; desativa às 10:00:00 | Desativa (a sessão já começou) |
| CT-RF05-07 | RF05 | Limite: sessão futura cancelada | Instrutor só com sessões futuras canceladas | Desativa |
| CT-RF05-08 | RF05 | Válida: sem sessões futuras | Instrutor sem sessões futuras | Desativa |
| CT-RF05-09 | RF05 | Válida: depois de trocar | Instrutor com 1 sessão futura; a aula passa para o Rui; desativa | Desativa |
| CT-RF05-10 | RF05 | Inválida: iniciar sessão | Instrutor desativado inicia sessão | Recusado: "Credenciais inválidas ou conta inativa." |

## Dúvidas sobre o requisito

| Pergunta | Porque importa |
| --- | --- |
| As "4 semanas seguintes" incluem o dia em que a geração corre? | CT-RF03-01 e CT-RF03-04 assumem que sim: a sessão de hoje, se ainda não começou, conta como a 1.ª. |
| Uma aula criada às 10:00:01 de segunda para as 10:00 do mesmo dia gera a sessão de hoje, que já começou? | RF03 não o diz; o caso de 4 sessões parte de "criada às 08:00". |
| Cancelar um instrutor com sessão "que começa agora" conta como futura? | CT-RF05-06 assume que não (a sessão já começou). |
