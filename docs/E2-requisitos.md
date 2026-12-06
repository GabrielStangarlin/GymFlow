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

Este documento especifica os requisitos do GymFlow, que evolui o protótipo existente, a partir da visão, do âmbito e das histórias de utilizador (US-xx) do E1.
Cada requisito funcional (RF), não funcional (RNF) e regra de negócio (RN) tem identificador e critério de verificação, e liga-se a uma US e a um caso de uso (UC) na matriz da secção 5.
As prioridades seguem o MoSCoW (Must, Should, Could, Won't), como no E1.
Todas as datas e horas usam o fuso Europe/Lisbon, e "semana" é de segunda-feira a domingo.
Os exemplos usam apenas dados fictícios.

---

## 2. Requisitos funcionais

<!-- Responsável: Duarte.
Formato de cada requisito:

### RFxx — Nome curto (Prioridade · US-xx)
O sistema deve ...
- Dado ..., quando ..., então ...
- Dado ..., quando ..., então ...   (incluir pelo menos um caso-limite ou de erro)
-->

_Por preencher._

---

## 3. Requisitos não funcionais

Categorias segundo Sommerville: produto, organizacionais e externos. Os números de RF citados seguem a secção 2 e confirmam-se na montagem final.

| ID | Categoria | Requisito | Critério de aceitação |
| --- | --- | --- | --- |
| RNF01 | Produto · Desempenho | O horário (RF06) e a inscrição (RF07) respondem em ≤ 1,0 s no percentil 95, com 50 utilizadores em simultâneo, 500 alunos e 4 semanas de sessões (cerca de 400). | Teste de carga com dados fictícios do seeder; o relatório mostra o percentil 95 ≤ 1,0 s. |
| RNF02 | Produto · Desempenho | A leitura de um QR (RF13, RF28) é registada em ≤ 500 ms no percentil 95, medido no servidor. | Medição dos tempos em teste de carga ou no registo da aplicação. |
| RNF03 | Produto · Desempenho | O email de oferta (RF10) é entregue ao serviço de email em ≤ 60 s após o lugar ficar livre, em 95 % dos casos. | Diferença entre a hora de criação da oferta e a hora de envio, em 20 ofertas de teste. |
| RNF04 | Produto · Fiabilidade | Uma oferta vencida é processada (RF11) em ≤ 60 s após o prazo de 2 h, e 0 aceitações (RF12) são aceites depois do prazo. | Teste com relógio fixo no segundo exato do prazo; agendador a correr de minuto a minuto. |
| RNF05 | Produto · Integridade | Há 0 sessões acima da lotação quando 20 pedidos disputam em simultâneo o último lugar (RF07 e RF12). | Teste automatizado de concorrência; passa só se a sessão ficar com lotação ≤ máxima. |
| RNF06 | Produto · Disponibilidade | O sistema responde com sucesso a ≥ 99,0 % das verificações feitas de 5 em 5 minutos, entre as 06:00 e as 23:00, durante os 7 dias anteriores à defesa. | Registo das verificações automáticas de disponibilidade desses 7 dias. |
| RNF07 | Produto · Segurança | As ligações enviadas por email (ativação de conta, RF05 e RF19; oferta de vaga, RF10) usam um token aleatório com ≥ 128 bits, de uso único, que deixa de funcionar no fim do prazo (48 h na ativação, 2 h na oferta). | Testes automatizados: reutilizar o token e usá-lo após o prazo são recusados. |
| RNF08 | Produto · Segurança | 100 % das rotas novas recusam com HTTP 403 cada papel não autorizado. | Lista de `php artisan route:list` confrontada com os testes; revisão no PR. |
| RNF19 | Produto · Segurança | O início de sessão (RF25) recusa a 6.ª tentativa falhada no mesmo minuto (comportamento já existente no protótipo). | Teste automatizado com 6 tentativas falhadas em 60 s. |
| RNF09 | Produto · Usabilidade | A partir do horário, o aluno inscreve-se numa sessão com ≤ 2 interações (um clique e uma confirmação); as páginas do aluno e do instrutor não têm scroll horizontal a 360 px de largura. | Roteiro manual com contagem de interações; verificação nas ferramentas de programador do browser a 360 px. |
| RNF10 | Produto · Acessibilidade | As páginas do aluno têm contraste ≥ 4,5:1 (WCAG 2.1 AA) e todos os campos de formulário têm `label` associado. | Auditoria com a ferramenta de acessibilidade do browser, sem falhas nessas duas verificações. |
| RNF11 | Produto · Correção temporal | Todas as regras temporais usam o fuso Europe/Lisbon, incluindo nos dois dias de mudança de hora (último domingo de março e de outubro; ver RF03). | Testes de valor-limite com datas fixas nesses dois dias. |
| RNF12 | Organizacional · Implementação | O sistema é implementado sobre o protótipo existente (PHP 8.4, Laravel, MySQL), sem dependências novas sem acordo registado no grupo. | Revisão das alterações a `composer.json` e `package.json` em cada PR. |
| RNF13 | Organizacional · Verificação | 100 % dos RF Must e Should têm pelo menos um teste automatizado que verifica os seus critérios, e a suite passa em todos os PR. | Matriz de rastreabilidade (secção 5) confrontada com a lista de testes. |
| RNF14 | Organizacional · Processo | 0 commits diretos na `main`; todo o código entra por PR aprovado por outro elemento. | Histórico do Git da `main`: todos os commits vêm de merges de PR. |
| RNF15 | Organizacional · Processo | 100 % dos PR com código gerado por IA indicam a ferramenta e o pedido feito. | O revisor confirma a indicação na descrição do PR antes de aprovar. |
| RNF16 | Externo · RGPD | O instrutor vê (RF14), dos inscritos nas suas sessões, apenas o nome e o estado de presença; nunca o NIF, email, telefone ou data de nascimento (RGPD, art. 5.º, n.º 1, al. c). | Teste que confirma a ausência desses campos na página e na resposta do servidor. |
| RNF17 | Externo · RGPD | Os registos de entrada, presença e lista de espera com mais de 12 meses são apagados ou anonimizados (RGPD, art. 5.º, n.º 1, al. e). | Teste com registos de 12 meses e 1 dia e de 11 meses: só o primeiro é removido ou anonimizado. |
| RNF18 | Externo · RGPD | O QR contém só um token opaco, sem dados pessoais legíveis. Em desenvolvimento e nos pedidos à IA usam-se apenas dados fictícios. | Descodificar um QR de teste e confirmar que só tem o token; revisão de dados nos PR. |

### 3.1 Regras de negócio

Valores decididos pelo grupo (D1–D8) e usados nos requisitos funcionais da secção 2.

| ID | Regra | Valor | Usada em |
| --- | --- | --- | --- |
| RN01 | **Limite semanal.** Cada sessão da semana (segunda a domingo) em que o aluno tem inscrição ativa ou falta conta uma vez para o limite do plano. Inscrições canceladas, pelo aluno ou pelo ginásio, não contam. | Limite do plano: 1 ou mais, ou ilimitado | RF07, RF08, RF12 |
| RN02 | **Elegibilidade.** Só alunos com assinatura em dia se inscrevem ou entram na lista de espera; na oferta de vaga, quem estiver em atraso é saltado. | Em atraso, Pendente ou Terminada: recusa | RF07, RF08, RF10 |
| RN03 | **Lotação.** Inscrições ativas mais ofertas pendentes não excedem a lotação da aula. | Lotação da aula | RF06, RF07, RF10 |
| RN04 | **Ordem da fila.** Por data e hora de entrada na lista de espera. | Primeiro a entrar, primeiro a ser servido | RF08, RF10, RF11 |
| RN05 | **Prazo da oferta.** A oferta é válida durante 2 h a partir do envio e reserva a vaga nesse período. | 2 h (D1) | RF10, RF11, RF12 |
| RN06 | **Recusa ou expiração.** O aluno sai da lista de espera dessa sessão e a oferta passa ao seguinte. | Sai da fila (D1) | RF11, RF12 |
| RN07 | **Cancelamento.** O aluno cancela a inscrição até 2 h antes do início; depois disso é recusado. | 2 h | RF09, RF17 |
| RN08 | **Horário do aluno.** O aluno vê as sessões não canceladas da semana, de segunda a domingo. | 1 semana | RF06 |
| RN09 | **Presença pelo QR.** A entrada marca presença na sessão em que o aluno está inscrito, se a leitura ocorrer entre 15 min antes do início e o fim da sessão. | -15 min até ao fim | RF13 |
| RN10 | **Falta.** Até 15 min depois do fim da sessão, o inscrito sem presença fica com falta. A falta conta para o limite semanal (RN01). | 15 min (D4) | RF16, RF07 |
| RN11 | **Atraso de pagamento.** A assinatura paga até uma data anterior a 2 dias antes de hoje é terminada com o motivo "Em atraso". | 2 dias | RF21 |
| RN12 | **Horizonte de sessões.** Geram-se sessões para as 4 semanas seguintes, sem duplicados. | 4 semanas | RF02, RF03 |
| RN13 | **Lotação máxima do ginásio.** A entrada é recusada quando já há 15 alunos dentro (entradas sem saída). | 15 alunos | RF28 |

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

<!-- Responsável: Duarte. -->

_Por preencher._

#### UC02 — Inscrever-se numa sessão

<!-- Responsável: Duarte. -->

_Por preencher._

#### UC03 — Cancelar inscrição e reatribuir vaga

| | |
| --- | --- |
| Atores | Aluno (cancela e, depois, o primeiro da lista de espera); Agendador (expira as ofertas); Serviço de email |
| Objetivo | O aluno cancela a inscrição e a vaga libertada é oferecida, por email e com prazo, ao primeiro da lista de espera. |
| Pré-condições | O aluno tem sessão iniciada e uma inscrição numa sessão que começa daí a mais de 2 h. |
| Pós-condições | A inscrição fica "Cancelada" e deixa de contar para o limite semanal. Se havia lista de espera, o primeiro recebe uma oferta válida durante 2 h e a vaga fica reservada. Se não havia, a sessão passa a ter um lugar livre. |
| Requisitos | RF09, RF10, RF11, RF12; RN03 a RN07; RNF03, RNF04, RNF05, RNF07 |

**Fluxo principal**
1. O aluno abre as suas inscrições e escolhe "Cancelar" numa sessão.
2. O sistema cancela a inscrição e liberta o lugar, numa só transação com bloqueio da sessão.
3. O sistema escolhe o primeiro da lista de espera, por ordem de chegada, e cria uma oferta válida durante 2 h.
4. O Serviço de email envia ao aluno em espera, em até 1 minuto, o email com a oferta e o prazo.
5. O aluno em espera abre a oferta na sua área e clica "Aceitar".
6. O sistema verifica o prazo e o limite semanal, inscreve-o e fecha a oferta como "Aceite".

**Fluxos alternativos**
- 1a. A sessão começa daí a 2 h ou menos: o sistema recusa o cancelamento e mostra "Já não é possível cancelar (faltam menos de 2 h)".
- 3a. A lista de espera está vazia: o lugar fica livre e a sessão mostra "1 lugar livre".
- 3b. O primeiro da lista tem a assinatura em atraso: o sistema salta-o e faz a oferta ao seguinte.
- 5a. O aluno em espera clica "Recusar": sai da lista de espera e a oferta passa ao seguinte, em até 1 minuto.
- 5b. O prazo de 2 h termina sem resposta: o Agendador marca a oferta "Expirada", o aluno sai da lista e o seguinte recebe a oferta, em até 1 minuto. Se já não houver ninguém, a sessão passa a "1 lugar livre".
- 6a. O aluno tenta aceitar às 12:00:00 ou depois de uma oferta enviada às 10:00: o sistema recusa com "A oferta expirou", mesmo que o Agendador ainda não a tenha processado.
- 6b. O aluno atingiu o limite semanal entre a oferta e a resposta: o sistema recusa com "Limite semanal atingido" e a oferta passa ao seguinte.

#### UC04 — Registar entrada por QR e marcar presença

| | |
| --- | --- |
| Atores | Funcionário (lê o QR); Aluno (apresenta o QR) |
| Objetivo | O funcionário lê o QR do aluno e o sistema regista a entrada (ou a saída), ou recusa-a com o motivo, e marca a presença na sessão em que o aluno está inscrito. |
| Pré-condições | O funcionário tem sessão iniciada. O aluno tem conta ativa e um QR atribuído. |
| Pós-condições | Fica registada uma entrada, uma saída ou uma recusa com motivo. Numa entrada dentro da janela de presença, a sessão do aluno fica com "Presente". |
| Requisitos | RF13, RF28; RN09, RN13; RNF02, RNF18 |

**Fluxo principal**
1. O aluno mostra o QR e o funcionário lê-o no leitor.
2. O sistema identifica o aluno e verifica que a assinatura está em dia.
3. O sistema verifica que há menos de 15 alunos dentro do ginásio.
4. O sistema regista a entrada.
5. O sistema procura a sessão em que o aluno está inscrito e cuja leitura cai entre 15 min antes do início e o fim, e marca "Presente".
6. O sistema mostra o nome do aluno, "Entrada registada" e a sessão.

**Fluxos alternativos**
- 1a. A câmara não está disponível: o funcionário escreve o token do QR à mão e o fluxo segue no passo 2.
- 2a. O QR não corresponde a nenhum aluno ativo: o sistema recusa e regista "QR desconhecido".
- 2b. A assinatura está em atraso, pendente ou não existe: o sistema recusa e regista o motivo.
- 2c. A última leitura do aluno nesse dia foi uma entrada: o sistema regista a saída e termina. A saída não verifica pagamento nem lotação.
- 2d. O mesmo QR é lido outra vez em menos de 60 segundos: o sistema devolve o registo anterior e não cria outro.
- 3a. Já há 15 alunos dentro: o sistema recusa e regista "Lotação máxima". Quando um aluno sai, a entrada seguinte é aceite.
- 5a. A leitura é anterior a 15 min antes do início (por exemplo, às 09:44:59 para uma sessão das 10:00): a entrada fica registada e a presença não é marcada.
- 5b. O aluno não está inscrito em nenhuma sessão: a entrada fica registada, sem presença (sala livre).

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
| IA-03 | "Disponibilidade: ≥ 99,0 % por mês no horário de funcionamento (06:00–23:00). Verificação: monitor de disponibilidade em produção. Na demonstração não é verificável." | Claude Code, rascunho `e2_planeamento.md`; revisto e reescrito a 05/12/2026 | Não verificável | Reescrito | O requisito admite no próprio texto que não se consegue verificar na demonstração, e não há produção para medir. Versão final (RNF06): ≥ 99,0 % das verificações de 5 em 5 minutos, entre as 06:00 e as 23:00, nos 7 dias anteriores à defesa, com registo automático. | Miguel |
| IA-04 | "Limite semanal: inscrições ativas + cancelamentos tardios + presenças do aluno na semana não podem exceder o limite do plano." | Claude Code, rascunho `e2_planeamento.md`; revisto e reescrito a 05/12/2026 | Errado | Reescrito | Somar inscrições e presenças conta duas vezes o aluno que se inscreve e comparece, e fecha a semana mais cedo do que o plano permite. Versão final (RN01): cada sessão da semana com inscrição ativa ou falta conta uma vez; as canceladas não contam. | Miguel |

---

## 7. Inventário do protótipo

<!-- Responsável: Duarte. Resposta ao feedback da E1: cada parte do protótipo ligada a um requisito ou marcada "descartar". -->

| Parte do protótipo | Requisito | Decisão |
| --- | --- | --- |
| | | Manter / Alterar / Descartar |

---

## 8. Declaração de uso de IA

Usámos o Claude Code (modelos Claude da Anthropic) para o protótipo e para rascunhar e rever documentos e código do projeto; os commits com essa colaboração têm a linha "Co-Authored-By".
Na E2, a IA propôs requisitos e textos-base, e cada elemento reviu e reescreveu o que ia para o documento.
Os requisitos que rejeitámos ou reescrevemos estão na secção 6, com o texto original, a ferramenta, a data e a razão.
Cada secção foi revista por outro elemento do grupo através de PR, e só o que foi revisto entra na `main`.
Todos os dados usados com a IA são fictícios.
