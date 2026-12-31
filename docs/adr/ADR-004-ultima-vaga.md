# ADR-004 — Dois alunos pedem a última vaga ao mesmo tempo

| | |
| --- | --- |
| Data | 31/12/2026 |
| Autor | Duarte (risco R08 do E1) |
| Estado | Proposto. A escolha é do Duarte; o grupo confirma na revisão do PR. |
| Requisitos | RF04, RF07, RF09, RF12, RF28; RN03, RN13; RNF05 |

## Contexto

Se dois pedidos leem "1 lugar livre" ao mesmo tempo e ambos inscrevem, a sessão passa da lotação. O mesmo pode acontecer quando uma oferta é aceite no segundo em que expira, ou quando o funcionário cancela a sessão enquanto um aluno se inscreve. O que condiciona a escolha:

- **RNF05:** com 20 pedidos para 1 lugar, exatamente 1 é aceite e os outros 19 são recusados, sempre com a lotação respeitada.
- A lotação livre é calculada (lotação menos inscrições ativas e presentes menos ofertas pendentes, RN03), não é um número guardado.
- A mesma verificação aplica-se à inscrição (RF07), à aceitação de uma oferta (RF12), ao cancelamento (RF09) e ao cancelamento da sessão (RF04).
- A lotação do ginásio (15 pessoas dentro, RN13) é partilhada por todas as sessões: não pertence a uma só sessão.
- O protótipo já bloqueia linhas dentro de transações (leitura do QR, assinaturas).
- Os testes automáticos do projeto correm em SQLite em memória (`phpunit.xml`).

## Opções

| | A. Bloquear a sessão | B. Detetar o conflito e repetir | C. Contador de lugares com condição |
| --- | --- | --- | --- |
| Descrição | Cada pedido começa uma transação e bloqueia a linha da sessão. O seguinte espera, lê os lugares já atualizados e decide. | A sessão tem um número de versão. O pedido grava só se a versão não mudou; se mudou, repete. | A sessão guarda os lugares livres. O pedido faz "retirar 1 lugar se houver mais de 0" numa só instrução. |
| Prós | Simples de explicar e de ler. Serve a inscrição, a oferta, o cancelamento e o cancelamento da sessão com o mesmo mecanismo. Já é o padrão do protótipo. | Sem bloqueios em espera. | Atómico e muito curto. |
| Contras | Os pedidos para a mesma sessão esperam uns pelos outros (poucos: no máximo 15 alunos por sessão). Exige cuidado com a ordem dos bloqueios. | O aluno pode ter de repetir e perde o pedido se falhar demasiadas vezes. Mais difícil de testar com valores exatos (quantas tentativas?). | Duplica o dado (lugares livres e inscrições) e pode ficar desfasado. Não conta ofertas pendentes sem mais lógica. Não cobre a lotação do ginásio. |
| Prova do RNF05 | Teste de concorrência em MySQL. | Teste de concorrência em MySQL. | Teste de concorrência em MySQL. |

## Decisão

**Opção A: bloquear a sessão.** Escolhida porque o mesmo bloqueio cobre as quatro operações que alteram os lugares (inscrever, aceitar oferta, cancelar inscrição, cancelar sessão), porque a espera é curta e limitada, e porque é o padrão que o protótipo já usa.

## Consequências

- **Os testes automáticos atuais não provam o RNF05.** O SQLite não tem bloqueio de linha (`SELECT ... FOR UPDATE`; o Laravel ignora o pedido) e em memória os pedidos de um teste correm no mesmo processo, por isso o teste passaria sem reproduzir a concorrência. O caso de concorrência (20 pedidos, 1 lugar, exatamente 1 aceite) corre em **MySQL** e fica à parte dos testes normais (estratégia de testes, `plano-de-testes.md`).
- **Ordem dos bloqueios:** quando uma operação afeta várias sessões (terminar uma assinatura ou desativar um aluno, RF21 e RF26), bloqueiam-se as sessões por ordem crescente de identificador, para dois pedidos não ficarem à espera um do outro.
- **A lotação do ginásio (RN13) precisa de um bloqueio próprio**, porque conta alunos de todas as sessões e não há uma sessão para bloquear. A leitura do QR bloqueia um registo único do ginásio antes de contar quem está dentro.
- **Tempo:** o bloqueio dura só uma transação curta; o RNF01 (≤ 1,0 s no percentil 95, 50 utilizadores) é verificado com o teste de carga.
- A sessão é a primeira coisa a bloquear em cada pedido, depois o aluno, e nunca ao contrário.

## Alternativas rejeitadas

B: repetir o pedido complica os testes com valores exatos e pode recusar quem chegou primeiro. C: guarda um número que pode desfasar-se das inscrições e das ofertas, e não resolve a lotação do ginásio.
