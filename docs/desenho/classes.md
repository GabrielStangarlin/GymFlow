# GymFlow — E3: Glossário e diagrama de classes

Versão 1 (31/12/2026): classes, atributos e ligações com multiplicidade. As operações entram depois dos diagramas de sequência (até 05/01).

## 1. Glossário

Nomes tirados de [requisitos.md](../requisitos.md) e [casos-de-uso.md](../casos-de-uso.md). A coluna "Decisão" diz se o termo é classe, atributo, papel ou fica fora do diagrama. "Protótipo" é o nome da tabela já existente (só para saber o que se mantém).

| Termo | Frase | Decisão | Protótipo |
| --- | --- | --- | --- |
| Utilizador | Pessoa com conta e palavra-passe, com um papel. | Classe | `User` |
| Papel | O que o utilizador pode fazer: aluno, instrutor, funcionário ou administrador. | Atributo de Utilizador (enumeração) | `Role` |
| Aluno | Utilizador que frequenta o ginásio, com NIF, contacto e um QR. | Classe | `Client` |
| Instrutor | Utilizador que dá aulas. Não tem dados próprios além dos de Utilizador. | Papel de Utilizador | — |
| Funcionário, Administrador | Utilizadores da receção; o administrador também gere contas. | Papéis de Utilizador | — |
| Plano | O que o aluno compra: preço mensal e limite de aulas por semana. | Classe | `Plan` |
| Limite semanal | Número de aulas por semana de um plano (1 a 7) ou ilimitado. | Atributo de Plano | (janelas horárias, descartadas) |
| Periodicidade | Duração do pagamento (meses) e o desconto. | Classe | `BillingPeriod` |
| Assinatura | A ligação de um aluno a um plano e a uma periodicidade, com o estado. | Classe | `Subscription` |
| Pagamento | Um valor pago por uma assinatura, ou uma dívida regularizada. | Classe | `Payment` |
| Aula | A atividade semanal: modalidade, instrutor, dia, hora, duração e lotação. | Classe | — |
| Modalidade | Cycling, pilates ou funcional. | Atributo de Aula (enumeração) | — |
| Lotação | Máximo de alunos numa aula (1 a 15). | Atributo de Aula | — |
| Sessão | Uma ocorrência da aula numa data e hora concretas. | Classe | — |
| Inscrição | O lugar que um aluno ocupa numa sessão, e o que lhe acontece (ativa, presente, falta, cancelada). | Classe | — |
| Presença, Falta | Estados da inscrição, com a origem (QR ou à mão). | Estado e atributo de Inscrição | — |
| Lista de espera | Os alunos à espera de vaga numa sessão cheia. | Não é classe: é o conjunto dos Lugares na fila de uma sessão | — |
| Lugar na fila | A posição de um aluno na lista de espera de uma sessão. | Classe | — |
| Oferta (de vaga) | O convite, com prazo, ao primeiro da fila para ocupar uma vaga. | Classe | — |
| Registo de acesso | Uma leitura do QR: entrada, saída ou recusa com motivo. | Classe | `AccessLog` |
| QR, token | Código opaco que identifica o aluno. | Atributo de Aluno | `qr_token` |
| Dashboard | Ecrã com números calculados a partir das outras classes. | Fora: consulta, não guarda dados | — |
| Email | Mensagem enviada pelo serviço de email. | Fora: sistema externo (ator no UC01 e UC03) | — |
| Agendador | Relógio que gera sessões e expira ofertas. | Fora: ator externo | — |

## 2. Diagrama de classes

```mermaid
classDiagram
    direction LR

    class Utilizador {
        nome
        email
        papel : Papel
        ativo : boolean
    }
    class Aluno {
        telefone
        nif
        dataNascimento
        tokenQr
        ativo : boolean
    }
    class Plano {
        nome
        precoMensal
        limiteSemanal : int de 1 a 7, ou nulo se ilimitado
        ativo : boolean
    }
    class Periodicidade {
        meses
        descontoPercentagem
    }
    class Assinatura {
        estado : EstadoAssinatura
        iniciaEm : date
        pagaAte : date
        terminadaEm : date
        motivoFim : MotivoFim
    }
    class Pagamento {
        valor
        tipo : TipoPagamento
        pagoEm : datetime
        periodoInicio : date
        periodoFim : date
    }
    class Aula {
        modalidade : Modalidade
        diaSemana
        horaInicio
        duracaoMinutos : int de 15 a 180
        lotacao : int de 1 a 15
    }
    class Sessao {
        inicio : datetime
        fim : datetime
        estado : EstadoSessao
    }
    class Inscricao {
        estado : EstadoInscricao
        criadaEm : datetime
        origemPresenca : OrigemPresenca
    }
    class LugarNaFila {
        criadoEm : datetime
        estado : EstadoLugar
    }
    class Oferta {
        criadaEm : datetime
        expiraEm : datetime
        estado : EstadoOferta
    }
    class RegistoAcesso {
        tipo : TipoAcesso
        motivoRecusa : MotivoRecusa
        lidoEm : datetime
    }

    Utilizador "1" -- "0..1" Aluno : é
    Utilizador "1" -- "*" Aula : leciona como instrutor
    Aluno "1" -- "*" Assinatura : tem
    Plano "1" -- "*" Assinatura : define
    Periodicidade "1" -- "*" Assinatura : paga-se por
    Assinatura "1" -- "*" Pagamento : recebe
    Utilizador "1" -- "*" Pagamento : regista
    Aula "1" -- "1..*" Sessao : gera
    Aluno "1" -- "*" Inscricao : faz
    Sessao "1" -- "*" Inscricao : tem
    Aluno "1" -- "*" LugarNaFila : espera
    Sessao "1" -- "*" LugarNaFila : tem fila
    LugarNaFila "1" -- "0..1" Oferta : recebe
    Oferta "0..1" -- "0..1" Inscricao : origina
    Aluno "0..1" -- "*" RegistoAcesso : passa o QR
    Utilizador "1" -- "*" RegistoAcesso : lê
    RegistoAcesso "0..1" -- "*" Inscricao : marca presença
```

Estados e enumerações (valores):

| Enumeração | Valores | Origem |
| --- | --- | --- |
| Papel | Aluno, Instrutor, Funcionário, Administrador | RF05, RF25 |
| Modalidade | Cycling, Pilates, Funcional | E1 §1.1 |
| EstadoSessao | Agendada, Cancelada | RF04 |
| EstadoInscricao | Ativa, Presente, Falta, Cancelada | [estados.md](estados.md), RN01, RN10 |
| OrigemPresenca | QR, Manual | RF13, RF15 |
| EstadoLugar | Em espera, Saiu | RN06 |
| EstadoOferta | Pendente, Aceite, Recusada, Expirada, Cancelada | RF10 a RF12, RF04 |
| EstadoAssinatura | Pendente, Ativa, Em atraso, Terminada | RF20 |
| MotivoFim | Substituída, Cancelada, Em atraso | RF20, RF21 |
| TipoPagamento | Período, Dívida | RF20 |
| TipoAcesso | Entrada, Saída, Recusa | RF13, RF24 |
| MotivoRecusa | QR desconhecido, Sem assinatura, Pendente, Em atraso, Lotação máxima | RF13, RF28 |

O motivo "Fora do horário do plano" deixa de existir com as janelas horárias (RF01).

## 3. Escolhas e porquê

| Escolha | Porquê |
| --- | --- |
| Inscrição, Lugar na fila e Oferta são três classes | Ver o [ADR-002](../adr/ADR-002-inscricao-espera-oferta.md). Só há Inscrição quando o aluno ocupa um lugar (como em `estados.md`). |
| Instrutor, Funcionário e Administrador são papéis, não classes | Não têm atributos nem ligações próprias além de Utilizador, e a mesma pessoa pode ter mais de um papel. |
| A lista de espera não é uma classe | É o conjunto dos Lugares na fila de uma sessão, ordenados por `criadoEm` (RN04). |
| Presença e falta são estados da Inscrição | Uma presença ou falta só existe para quem tem inscrição (RN09, RN10); a origem fica em `origemPresenca`. |
| Um Lugar na fila tem no máximo uma Oferta | Quem recusa ou deixa expirar sai da fila (RN06). Quem é saltado (RN02) mantém o lugar, sem oferta. |
| O Registo de acesso liga-se à Inscrição que marcou | Prova qual leitura de QR deu a presença (RN09) e distingue-a da marcação à mão. |
| Nenhuma classe "Sistema" ou "Gestor" | A lógica de cada caso de uso fica nas operações das classes de domínio (a completar até 05/01). |

## 4. Que requisitos cada classe serve

| Classe | Requisitos |
| --- | --- |
| Utilizador | RF05, RF23, RF25 |
| Aluno | RF19, RF22, RF26 |
| Plano | RF01 |
| Periodicidade, Assinatura, Pagamento | RF20, RF21 |
| Aula | RF02, RF03 |
| Sessão | RF03, RF04, RF06, RF14, RF29 |
| Inscrição | RF07, RF09, RF13, RF15, RF16, RF17 |
| Lugar na fila | RF08, RF10, RF11 |
| Oferta | RF10, RF11, RF12 |
| Registo de acesso | RF13, RF24, RF27, RF28 |
