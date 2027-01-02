# GymFlow — E3: Sequência do UC03 (Cancelar inscrição e reatribuir vaga)

Mostra quem fala com quem nos fluxos do [UC03](../casos-de-uso.md). Os participantes são os atores, o `Portal` (a página do aluno, que só recebe pedidos e mostra respostas) e as classes de [classes.md](classes.md). As operações usadas estão no fim e entram no diagrama de classes até 05/01. A sessão é bloqueada em todas as operações que mexem nos lugares ([ADR-004](../adr/ADR-004-ultima-vaga.md)).

## 1. Cancelar a inscrição (passos 1 e 2, fluxo 1a)

```mermaid
sequenceDiagram
    actor Aluno
    participant Portal
    participant Sessao
    participant Inscricao

    Aluno->>Portal: pedirCancelamento(inscricao)
    Portal->>Sessao: bloquear()
    Portal->>Inscricao: podeSerCancelada(agora)
    alt faltam menos de 2 h (1a, RN07)
        Inscricao-->>Portal: falso
        Portal-->>Aluno: recusa "Já não é possível cancelar (faltam menos de 2 h)"
    else faltam 2 h ou mais
        Inscricao-->>Portal: verdadeiro
        Portal->>Inscricao: cancelar()
        Portal->>Sessao: oferecerVaga()
        Note over Sessao: diagrama 2
        Portal-->>Aluno: "Inscrição cancelada"
    end
    Portal->>Sessao: libertarBloqueio()
```

## 2. Oferecer a vaga (passos 3 e 4, fluxos 3a e 3b)

É usado no cancelamento, na recusa, na expiração e quando a aceitação é recusada.

```mermaid
sequenceDiagram
    participant Sessao
    participant LugarNaFila
    participant AlunoC as Aluno (classe)
    participant Oferta
    actor Email as Serviço de email

    opt a sessão ainda não começou (RN05, RN16)
        Sessao->>LugarNaFila: listarEmEspera(sessao)
        LugarNaFila-->>Sessao: lugares por ordem de entrada (RN04)
        loop até haver uma oferta ou acabar a lista
            Sessao->>AlunoC: verificarElegibilidade(sessao)
            alt em atraso ou limite atingido (3b, RN01, RN02)
                AlunoC-->>Sessao: não elegível
                Note over Sessao,LugarNaFila: é saltado e mantém o lugar
            else elegível
                AlunoC-->>Sessao: elegível
                Sessao->>Oferta: criar(lugar, agora)
                Note over Oferta: expira 2 h depois da criação,<br/>ou no início da sessão se for antes (RN05)
                Oferta-)Email: enviar(oferta), em até 1 minuto (RNF03)
            end
        end
    end
    Note over Sessao: sem oferta, o lugar fica livre (3a)
```

## 3. Aceitar ou recusar (passos 5 e 6, fluxos 5a, 6a e 6b)

```mermaid
sequenceDiagram
    actor Aluno as Aluno em espera
    participant Portal
    participant Sessao
    participant Oferta
    participant AlunoC as Aluno (classe)
    participant LugarNaFila
    participant Inscricao

    Aluno->>Portal: responderOferta(oferta, resposta)
    Portal->>Sessao: bloquear()
    Portal->>Oferta: estaValida(agora)
    alt prazo terminado (6a, RN05)
        Oferta-->>Portal: falso
        Portal-->>Aluno: recusa "A oferta expirou"
    else dentro do prazo e recusa (5a)
        Portal->>Oferta: recusar()
        Oferta->>LugarNaFila: sair()
        Note over LugarNaFila: sai da lista (RN06)
        Portal->>Sessao: oferecerVaga()
        Portal-->>Aluno: "Oferta recusada"
    else dentro do prazo e aceita
        Portal->>AlunoC: verificarElegibilidade(sessao)
        alt assinatura em atraso ou limite atingido (6b, RN01, RN02)
            AlunoC-->>Portal: não elegível, com o motivo
            Portal->>Oferta: anular()
            Portal->>Sessao: oferecerVaga()
            Portal-->>Aluno: recusa "Pagamento em atraso" ou "Limite semanal atingido"
        else elegível
            AlunoC-->>Portal: elegível
            Portal->>Oferta: aceitar()
            Oferta->>Inscricao: criar(aluno, sessao)
            Oferta->>LugarNaFila: sair()
            Portal-->>Aluno: "Inscrito"
        end
    end
    Portal->>Sessao: libertarBloqueio()
```

## 4. Expirar a oferta (fluxos 5b e 5c)

Como o Agendador encontra as ofertas vencidas fica para o ADR-003.

```mermaid
sequenceDiagram
    actor Agendador
    participant Oferta
    participant Sessao
    participant LugarNaFila

    Agendador->>Oferta: listarVencidas(agora)
    loop por cada oferta vencida (RNF04)
        Agendador->>Sessao: bloquear()
        Agendador->>Oferta: expirar()
        Note over Oferta: só se ainda estiver Pendente
        Oferta->>LugarNaFila: sair()
        Note over LugarNaFila: sai da lista (RN06)
        Agendador->>Sessao: oferecerVaga()
        Note over Sessao: depois do início não há nova oferta (5c)
        Agendador->>Sessao: libertarBloqueio()
    end
```

## Operações usadas

| Classe | Operação | Para que serve | Requisitos |
| --- | --- | --- | --- |
| Sessao | `bloquear()` e `libertarBloqueio()` | Serializa pedidos para a mesma sessão | RNF05 |
| Sessao | `oferecerVaga()` | Cria a oferta para o primeiro elegível da lista | RF10, RN03 |
| Inscricao | `podeSerCancelada(agora)` e `cancelar()` | Aplica o prazo de 2 h e cancela | RF09, RN07 |
| Inscricao | `criar(aluno, sessao)` | Cria uma inscrição Ativa | RF12 |
| LugarNaFila | `listarEmEspera(sessao)` e `sair()` | Lê a fila por ordem e retira um lugar | RF10, RF11, RN04, RN06 |
| Aluno | `verificarElegibilidade(sessao)` | Assinatura em dia e limite semanal | RF10, RF12, RN01, RN02 |
| Oferta | `criar(lugar, agora)` | Nova oferta Pendente com prazo | RF10, RN05 |
| Oferta | `estaValida(agora)` | Falso a partir do segundo exato do fim do prazo | RF12, RNF04 |
| Oferta | `aceitar()`, `recusar()`, `expirar()` | Fecham a oferta | RF11, RF12 |
| Oferta | `anular()` | Fecha a oferta de quem deixou de ser elegível | RF12 |
| Oferta | `listarVencidas(agora)` | Ofertas Pendentes com o prazo terminado | RF11 |

## Perguntas em aberto

| Pergunta | Proposta do Miguel (29/12), por confirmar pelo grupo |
| --- | --- |
| Quem é recusado ao aceitar por ter atingido o limite continua na lista? (6b) | Sim, mantém o lugar e a oferta fica "Recusada por limite". |
| E quem é recusado por pagamento em atraso? | Sem proposta. |
| Se todos forem saltados, a vaga fica livre para qualquer aluno? | Sim. |
