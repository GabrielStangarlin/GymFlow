# GymFlow — E3: Casos de teste de regressão do RF27

Estes casos foram escritos só a partir do texto do RF27 e das regras que ele cita (RN13, RNF11), sem consultar o código.

**Data de referência:** hoje = quarta-feira, 13/01/2027, 15:00, Europe/Lisbon. Período por omissão: de 15/12/2026 a 13/01/2027 (30 dias, hoje incluído). "Há 29 dias" = 15/12/2026; "há 30 dias" = 14/12/2026; "há 15 dias" = 29/12/2026. Os eventos fora do dia de hoje ocorrem às 12:00, salvo indicação. Planos fictícios, indicados como aulas por semana e preço mensal: Básico (2 aulas, 30 €), Médio (3 aulas, 28 €), Plus (4 aulas, 25 €), Plus Max (4 aulas, 35 €), Total (ilimitado, 40 €). Todos os casos usam o período por omissão, exceto os que indicam outro.

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF27-01 | RF27 | Limite: zero assinaturas em cada estado. | 0 assinaturas ativas, 0 em atraso, 0 pendentes. | Dashboard mostra 0 ativas, 0 em atraso, 0 pendentes. |
| CT-RF27-02 | RF27 | Limite: uma assinatura em cada estado. | 1 assinatura ativa, 1 em atraso, 1 pendente. | Dashboard mostra 1 ativa, 1 em atraso, 1 pendente. |
| CT-RF27-03 | RF27 | Válida: várias assinaturas, exemplo do requisito. | 2 assinaturas ativas, 1 em atraso, 1 pendente. | Dashboard mostra 2, 1 e 1. |
| CT-RF27-04 | RF27 | Válida: valores diferentes entre si em cada estado. | 5 assinaturas ativas, 3 em atraso, 4 pendentes. | Dashboard mostra 5, 3 e 4. |
| CT-RF27-05 | RF27 | Válida: recusa a meio do período. | 1 recusa em 29/12/2026 às 12:00 (há 15 dias), sem filtro. | Recusas = 1. |
| CT-RF27-06 | RF27 | Limite: último dia dentro do período. | 1 recusa em 15/12/2026 às 12:00 (há 29 dias), sem filtro. | Recusas = 1. |
| CT-RF27-07 | RF27 | Inválida: primeiro dia fora do período. | 1 recusa em 14/12/2026 às 12:00 (há 30 dias), sem filtro. | Recusas = 0. |
| CT-RF27-08 | RF27, RN13 | Válida: vários alunos que entraram hoje e não saíram. | 3 alunos entraram hoje às 09:00, 10:30 e 14:59, nenhum saiu. | "Dentro agora" = 3. |
| CT-RF27-09 | RF27, RN13 | Limite: primeiro instante de hoje. | 1 aluno entrou hoje às 00:00:00 e não saiu. | "Dentro agora" = 1. |
| CT-RF27-10 | RF27, RN13 | Inválida: último instante de ontem. | 1 aluno entrou em 12/01/2027 às 23:59:59 e não saiu. | "Dentro agora" = 0. |
| CT-RF27-11 | RF27, RN13 | Inválida: entrou e saiu hoje. | 1 aluno entrou hoje às 09:00 e saiu hoje às 10:00. | "Dentro agora" = 0. |
| CT-RF27-12 | RF27, RN13 | Válida: exemplo do requisito, hoje contra ontem. | 1 aluno entrou hoje às 09:00 e não saiu; 1 aluno entrou em 12/01/2027 às 12:00 e não saiu. | "Dentro agora" = 1. |
| CT-RF27-13 | RF27 | Válida: alunos agrupados por plano. | 3 alunos no Básico (2 aulas, 30 €) e 1 aluno no Plus (4 aulas, 25 €), todos com assinatura ativa. | Alunos por plano: Básico = 3, Plus = 1. |
| CT-RF27-14 | RF27 | Válida: aluno sem assinatura anterior. | 1 aluno subscreve o Básico (2 aulas, 30 €) em 05/01/2027, sem assinatura anterior. | Mudanças de plano: 1 nova, 0 upgrades, 0 downgrades, 0 laterais, 0 renovações. |
| CT-RF27-15 | RF27 | Válida: passagem para plano com mais aulas. | 1 aluno passa do Básico (2 aulas, 30 €) para o Plus (4 aulas, 25 €) em 05/01/2027, e outro do Básico (2 aulas, 30 €) para o Plus Max (4 aulas, 35 €) em 06/01/2027. | 2 upgrades, 0 downgrades, 0 laterais. |
| CT-RF27-16 | RF27 | Limite: "ilimitado" conta como o máximo. | 1 aluno passa do Básico (2 aulas, 30 €) para o Total (ilimitado, 40 €) em 05/01/2027. | 1 upgrade, 0 downgrades. |
| CT-RF27-17 | RF27 | Válida: passagem de "ilimitado" para plano com menos aulas. | 1 aluno passa do Total (ilimitado, 40 €) para o Plus (4 aulas, 25 €) em 05/01/2027. | 1 downgrade, 0 upgrades. |
| CT-RF27-18 | RF27 | Limite: preço e aulas por semana em sentidos contrários. | 1 aluno passa do Básico (2 aulas, 30 €) para o Plus (4 aulas, 25 €); 1 aluno passa do Plus (4 aulas, 25 €) para o Básico (2 aulas, 30 €); ambos em 05/01/2027. | 1 upgrade e 1 downgrade (conta o número de aulas, não o preço). |
| CT-RF27-19 | RF27 | Válida: mesmo número de aulas por semana, plano diferente. | 1 aluno passa do Plus (4 aulas, 25 €) para o Plus Max (4 aulas, 35 €) em 05/01/2027. | 1 lateral, 0 upgrades, 0 downgrades. |
| CT-RF27-20 | RF27 | Limite: mesmo plano. | 1 aluno renova o Básico (2 aulas, 30 €) em 05/01/2027, sem mudar de plano. | 1 renovação, 0 novas, 0 upgrades, 0 downgrades, 0 laterais. |
| CT-RF27-21 | RF27 | Limite: janela de 30 dias aplicada às mudanças de plano. | Aluno A passa do Básico (2 aulas) para o Plus (4 aulas) em 15/12/2026 (há 29 dias); aluno B faz a mesma passagem em 14/12/2026 (há 30 dias). | 1 upgrade (só o do aluno A). |
| CT-RF27-22 | RF27 | Válida: período escolhido pelo utilizador, de 01/01/2027 a 07/01/2027. | Recusas em 31/12/2026, 03/01/2027 e 08/01/2027, todas às 12:00. | Recusas = 1 (a de 03/01/2027). |
| CT-RF27-23 | RF27 | Válida: média de duas semanas diferentes no mesmo dia e hora. Período de 28/12/2026 a 10/01/2027, que tem 2 segundas-feiras (28/12 e 04/01). | Em 28/12/2026, 4 alunos presentes das 17:30 às 19:30; em 04/01/2027, 2 alunos presentes das 17:30 às 19:30. | Horas de pico: segunda-feira às 18h = 3. |
| CT-RF27-24 | RF27 | Limite: período com uma única segunda-feira, de 01/01/2027 a 07/01/2027 (só 04/01). | Em 04/01/2027, 5 alunos presentes das 17:30 às 19:30. | Horas de pico: segunda-feira às 18h = 5. |
| CT-RF27-25 | RF27 | Limite: hora sem ninguém. Período de 28/12/2026 a 10/01/2027. | Em 28/12/2026 e 04/01/2027, 2 alunos presentes das 19:30 às 20:30 e nenhum às 18h. | Horas de pico: segunda-feira às 18h = 0. |
| CT-RF27-26 | RF27 | Inválida: nenhum dia da semana pedido no período (divisão por zero). Período de 01/01/2027 a 03/01/2027 (sexta a domingo). | 2 alunos presentes em 02/01/2027 das 17:30 às 19:30; nenhuma segunda-feira no período. | O dashboard abre sem erro e mostra 0 na segunda-feira às 18h. |
| CT-RF27-27 | RF27 | Limite: dashboard sem dados. | Nenhuma assinatura, entrada, recusa nem mudança de plano. | O dashboard abre sem erro; assinaturas ativas, em atraso e pendentes = 0; "dentro agora" = 0; recusas = 0; mudanças de plano (novas, upgrades, downgrades, laterais, renovações) = 0; horas de pico = 0. |

## Dúvidas sobre o requisito

| Pergunta | Porque importa |
| --- | --- |
| Uma assinatura "em atraso" conta também como "ativa"? | Muda o número mostrado em "ativas" quando há assinaturas em atraso. |
| O que acontece se o utilizador escolher um período com a data inicial depois da final? | O requisito não diz se há mensagem de erro, troca das datas ou resultado vazio. |
| Como se arredonda a média das horas de pico (por exemplo, 4 e 3 alunos em duas segundas-feiras)? | 3,5 pode aparecer como 3,5, 3 ou 4. |
| A data final do período escolhido está incluída? | Um evento nesse dia conta ou não conta. |
| O período escolhido também altera as assinaturas e "dentro agora"? | O requisito só diz que o período vale por omissão para o conjunto, mas "dentro agora" é definido por "hoje". |
| Os últimos 30 dias contam-se por dias de calendário ou por 30 × 24 horas a partir da hora atual? | Decide se um evento há 30 dias às 16:00 conta quando são 15:00. |
| O que é estar "presente" numa hora (por exemplo, quem entra às 18:30 ou sai às 18:10)? | Define se esse aluno entra na média da hora das 18h. |
| Um dia sem nenhum aluno conta como dia no cálculo da média? | Altera o divisor da média. |
| O que mostra a média quando não há nenhum dia desse tipo no período (0, traço ou mensagem)? | O resultado esperado do CT-RF27-26 mostra 0 por analogia com "hora sem ninguém"; o requisito não o confirma. |
| Passar do plano de 7 aulas por semana para "ilimitado" é um upgrade ou uma mudança lateral? | O requisito diz que "ilimitado" conta como o máximo, mas não se é maior do que 7. |
| Passar de "ilimitado" para outro plano "ilimitado" é uma mudança lateral? | A definição de lateral não está escrita no requisito. |
| Que alunos contam em "alunos por plano" (só assinatura ativa, ou também em atraso e pendente)? | Muda os totais por plano. |
| Um aluno com duas mudanças de plano no período conta as duas? | Muda os totais de upgrades, downgrades e laterais. |
| A passagem de uma assinatura que terminou para um plano novo é "nova" ou "mudança"? | Separa "novas" de upgrades, downgrades e laterais. |
