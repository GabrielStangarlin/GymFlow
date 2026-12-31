# GymFlow — E2: Casos de uso

Documentos da E2: [Requisitos](requisitos.md) · [Casos de uso](casos-de-uso.md) · [Rastreabilidade](rastreabilidade.md) · [Requisitos rejeitados](requisitos-rejeitados.md) · [Diário de engenharia](diario-engenharia.md)

---

## 1. Atores

Os atores são papéis, não pessoas, e partem dos stakeholders do E1. Uma pessoa pode ter mais de um papel.

| Ator | Tipo | Descrição | Casos de uso |
| --- | --- | --- | --- |
| Aluno | Humano, principal | Consulta o horário, inscreve-se, cancela, entra na lista de espera, responde a ofertas de vaga e apresenta o QR na entrada. | UC02, UC03, UC04 |
| Funcionário | Humano, principal | Trabalha na receção: gere aulas e sessões e lê o QR dos alunos na entrada. | UC01, UC04 |
| Administrador | Humano, principal | Especialização do Funcionário: faz tudo o que ele faz e gere as contas de funcionários e instrutores (RF05, RF23). | Herda os do Funcionário |
| Instrutor | Humano, principal | Consulta as suas sessões, os inscritos e as presenças, e marca a presença à mão. | UC05 |
| Agendador | Sistema externo, principal | Relógio do sistema: gera as sessões todos os dias e expira as ofertas de vaga fora de prazo. | UC01, UC03 |
| Serviço de email | Sistema externo, secundário | Recebe do sistema as ofertas de vaga e os avisos de sessão cancelada e entrega-os ao aluno. | UC01, UC03 |

## 2. Diagrama de casos de uso

Em PlantUML, como pedido nas regras do repositório (Aula 5) e no modelo da Aula 6. Os detalhes que o diagrama não mostra, como a ordem dos passos, a lista de espera ou as recusas, estão nas descrições da secção 3. Não há «include» nem «extend»: nenhum comportamento se repete entre casos de uso, e as variantes (entrar na lista de espera, recusar a entrada) ficam como fluxos alternativos.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Aluno" as Aluno
actor "Funcionário" as Func
actor "Administrador" as Admin
actor "Instrutor" as Instr
actor "Agendador" as Agend <<sistema>>
actor "Serviço de email" as Email <<sistema>>

Admin --|> Func

rectangle "GymFlow" {
  usecase "UC01 · Gerir aulas e sessões" as UC01
  usecase "UC02 · Inscrever-se numa sessão" as UC02
  usecase "UC03 · Cancelar inscrição e reatribuir vaga" as UC03
  usecase "UC04 · Registar entrada por QR e marcar presença" as UC04
  usecase "UC05 · Acompanhar sessão" as UC05
}

Func -- UC01
Aluno -- UC02
Aluno -- UC03
Func -- UC04
Aluno -- UC04
Instr -- UC05

UC01 -- Agend
UC01 -- Email
UC03 -- Agend
UC03 -- Email
@enduml
```

Para ver o diagrama: extensão PlantUML do VS Code ou o servidor em plantuml.com.

## 3. Descrição dos casos de uso

### UC01 — Gerir aulas e sessões

| | |
| --- | --- |
| Atores | Funcionário; Agendador (gera as sessões todos os dias, RF03); Serviço de email (envia os avisos de sessão cancelada) |
| Objetivo | Criar uma aula, ter as sessões geradas e cancelar uma sessão. |
| Pré-condições | Funcionário com sessão iniciada; pelo menos um instrutor com conta ativa. |
| Pós-condições | Aula guardada com as sessões das 4 semanas seguintes. Uma sessão cancelada fica "Cancelada": as inscrições ficam canceladas, a lista de espera e as ofertas pendentes terminam, e os alunos inscritos e em lista de espera recebem um email. |
| Requisitos | RF02, RF03, RF04; RN12, RN17; RNF01, RNF11 |

**Fluxo principal**
1. O funcionário pede para criar uma aula.
2. Indica modalidade, instrutor, dia da semana, hora de início, duração e lotação.
3. O sistema valida os dados, guarda a aula e gera as sessões das 4 semanas seguintes.
4. O sistema mostra a aula com a lista das suas sessões e datas.
5. O funcionário pede para cancelar uma das sessões.
6. O sistema marca a sessão "Cancelada", cancela as inscrições, termina a lista de espera e as ofertas pendentes, e deixa de mostrar a sessão aos alunos.
7. O Serviço de email envia, em até 1 minuto, um email aos alunos inscritos e aos alunos em lista de espera a avisar que a sessão foi cancelada.

**Fluxos alternativos**
- 2a. A lotação está fora de 1 a 15: o sistema recusa e mostra "A lotação tem de ser de 1 a 15".
- 2b. O instrutor tem a conta desativada: o sistema não o oferece na escolha.
- 2c. A duração está fora de 15 a 180 minutos: o sistema recusa e mostra "A duração tem de ser de 15 a 180 minutos".
- 3a. A geração corre outra vez para a mesma aula: o sistema não cria sessões duplicadas.
- 4a. O funcionário troca o instrutor da aula: as sessões que ainda não começaram passam para o novo instrutor.
- 6a. A sessão já começou (a partir do segundo exato do início, por exemplo às 10:00:00 para uma sessão das 10:00): o sistema recusa e mostra "A sessão já começou".

### UC02 — Inscrever-se numa sessão

| | |
| --- | --- |
| Atores | Aluno |
| Objetivo | Ver as sessões das 4 semanas seguintes, uma semana de cada vez, e inscrever-se numa sessão com lugares livres, ou entrar na lista de espera de uma sessão cheia, até a sessão começar. |
| Pré-condições | Aluno com sessão iniciada e assinatura em dia. |
| Pós-condições | Aluno inscrito e a sessão com menos um lugar livre; ou aluno na lista de espera com a sua posição. O limite semanal conta na semana da sessão. |
| Requisitos | RF06, RF07, RF08; RN01, RN02, RN03, RN04, RN08, RN16; RNF01, RNF05, RNF09, RNF10, RNF11 |

**Fluxo principal**
1. O aluno abre o horário e escolhe uma das 4 semanas (a atual e as 3 seguintes).
2. O sistema mostra as sessões não canceladas dessa semana, de segunda a domingo, com os lugares livres.
3. O aluno escolhe uma sessão com lugares livres e pede a inscrição.
4. O sistema verifica a assinatura, que a sessão ainda não começou e o limite semanal da semana da sessão, regista a inscrição e mostra "Inscrito" e menos um lugar livre.

**Fluxos alternativos**
- 1a. O aluno tenta avançar para além da 4.ª semana: o sistema não mostra mais semanas.
- 3a. A sessão está cheia: o aluno pede para entrar na lista de espera e o sistema mostra a posição (ex.: "Posição na lista: 3.º").
- 3b. A sessão está cheia e o aluno já atingiu o limite semanal da semana da sessão, ou tem a assinatura em atraso: o sistema recusa a entrada na lista e mostra "Limite semanal atingido" ou "Pagamento em atraso" (RN01, RN02).
- 3c. A sessão já começou (a partir do segundo exato do início, por exemplo às 10:00:00 para uma sessão das 10:00): o sistema recusa a inscrição e a entrada na lista e mostra "A sessão já começou" (RN16).
- 4a. Outro aluno ocupou a última vaga em simultâneo: o sistema mostra "Sessão cheia" e oferece a lista de espera (3a).
- 4b. O aluno atingiu o limite semanal do plano na semana da sessão: o sistema recusa e mostra "Limite semanal atingido".
- 4c. A assinatura está em atraso: o sistema recusa e mostra "Pagamento em atraso".

### UC03 — Cancelar inscrição e reatribuir vaga

| | |
| --- | --- |
| Atores | Aluno (cancela e, depois, o primeiro da lista de espera); Agendador (expira as ofertas); Serviço de email |
| Objetivo | O aluno cancela a inscrição e a vaga libertada é oferecida, por email e com prazo, ao primeiro da lista de espera. |
| Pré-condições | O aluno tem sessão iniciada e uma inscrição numa sessão que começa daí a mais de 2 h. |
| Pós-condições | A inscrição fica "Cancelada" e deixa de contar para o limite semanal. Se havia lista de espera, o primeiro recebe uma oferta válida até ao fim do prazo (RN05) e a vaga fica reservada. Se não havia, a sessão passa a ter um lugar livre. |
| Requisitos | RF09, RF10, RF11, RF12; RN01, RN02, RN03, RN04, RN05, RN06, RN07; RNF03, RNF04, RNF05, RNF07, RNF10, RNF11 |

**Fluxo principal**
1. O aluno pede para cancelar a sua inscrição numa sessão.
2. O sistema cancela a inscrição e liberta o lugar, numa só transação com bloqueio da sessão.
3. O sistema escolhe o primeiro da lista de espera, por ordem de chegada, e cria uma oferta válida até ao fim do prazo: 2 h, ou o início da sessão, se for antes (RN05).
4. O Serviço de email envia ao aluno em espera, em até 1 minuto, o email com a oferta e o prazo.
5. O aluno em espera abre a oferta na sua área e aceita-a.
6. O sistema verifica o prazo e o limite semanal, inscreve-o e fecha a oferta como "Aceite".

**Fluxos alternativos**
- 1a. A sessão começa daí a 2 h ou menos: o sistema recusa o cancelamento e mostra "Já não é possível cancelar (faltam menos de 2 h)".
- 3a. A lista de espera está vazia: o lugar fica livre e a sessão mostra "1 lugar livre".
- 3b. O primeiro da lista tem a assinatura em atraso: o sistema salta-o e faz a oferta ao seguinte.
- 5a. O aluno em espera recusa a oferta: sai da lista de espera e a oferta passa ao seguinte, em até 1 minuto.
- 5b. O prazo de 2 h termina sem resposta: o Agendador marca a oferta "Expirada", o aluno sai da lista e o seguinte recebe a oferta, em até 1 minuto. Se já não houver ninguém, a sessão passa a "1 lugar livre".
- 5c. A sessão começa antes de o prazo terminar: a oferta expira no início da sessão e o sistema não faz mais ofertas (RF11).
- 6a. O prazo já terminou (por exemplo, às 12:00:00, numa oferta enviada às 10:00): o sistema recusa com "A oferta expirou", mesmo que o Agendador ainda não a tenha processado.
- 6b. O aluno atingiu o limite semanal entre a oferta e a resposta: o sistema recusa com "Limite semanal atingido" e a oferta passa ao seguinte.

### UC04 — Registar entrada por QR e marcar presença

| | |
| --- | --- |
| Atores | Funcionário (lê o QR); Aluno (apresenta o QR) |
| Objetivo | O funcionário lê o QR do aluno e o sistema regista a entrada (ou a saída), ou recusa-a com o motivo, e marca a presença na sessão em que o aluno está inscrito. |
| Pré-condições | O funcionário tem sessão iniciada. O aluno tem conta ativa e um QR atribuído. |
| Pós-condições | Fica registada uma entrada, uma saída ou uma recusa com motivo. Numa entrada dentro da janela de presença, a sessão do aluno fica com "Presente". |
| Requisitos | RF13, RF28; RN09, RN13; RNF02, RNF11, RNF18 |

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

### UC05 — Acompanhar sessão (instrutor)

| | |
| --- | --- |
| Atores | Instrutor |
| Objetivo | O instrutor consulta as suas sessões, os inscritos com o estado de presença, a ocupação e a lista de espera, e marca à mão a presença de quem não passou o QR. |
| Pré-condições | O instrutor tem a conta ativa e a sessão iniciada. |
| Pós-condições | Se o instrutor marcou presenças, esses inscritos ficam "Presente" com a indicação "Manual". |
| Requisitos | RF14, RF15, RF16, RF29; RN10; RNF01, RNF09, RNF16 |

**Fluxo principal**
1. O instrutor abre a sua área.
2. O sistema mostra as sessões do instrutor, de 7 dias antes de hoje até 4 semanas depois, por ordem de data e hora.
3. O instrutor escolhe uma sessão.
4. O sistema mostra a modalidade, a data e a hora, os inscritos face à lotação (por exemplo, "10/12") e o número de alunos na lista de espera, sem os nomes.
5. O sistema mostra o nome de cada inscrito e o seu estado: "Presente", "Por marcar" ou "Falta".
6. O instrutor marca a presença de um inscrito que está na aula mas cujo QR não foi lido.
7. O sistema regista "Presente" com a indicação "Manual".

**Fluxos alternativos**
- 3a. A sessão foi cancelada: aparece com "Cancelada" e o sistema não mostra inscritos.
- 3b. O instrutor tenta abrir uma sessão de outro instrutor: o sistema recusa com o erro 403.
- 5a. A sessão não tem inscritos: o sistema mostra "0/12" e a lista vazia.
- 5b. Passaram 15 min depois do fim: os inscritos sem presença aparecem com "Falta" (RF16).
- 6a. A sessão começa daqui a mais de 15 min: o sistema recusa com "Só é possível marcar a partir de 15 min antes do início".
- 6c. A sessão já terminou: o sistema recusa com "A sessão já terminou"; os inscritos sem presença ficam com "Falta" (RF16).
- 6b. O aluno não está inscrito na sessão: o sistema recusa a marcação.
