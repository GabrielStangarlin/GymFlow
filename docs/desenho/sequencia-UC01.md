# GymFlow — E3: Sequência do UC01 (Gerir aulas e sessões)

Mostra quem fala com quem, passo a passo, para os fluxos do [UC01](../casos-de-uso.md). Os participantes são os atores, o `Portal` (a página da receção, que só recebe pedidos e mostra respostas) e as classes de [classes.md](classes.md). As operações usadas estão no fim e entram no diagrama de classes até 05/01.

## 1. Criar a aula e gerar as sessões (passos 1 a 4 e fluxos 2a, 2b, 2c, 3a)

```mermaid
sequenceDiagram
    actor Funcionario as Funcionário
    participant Portal
    participant Aula
    participant Sessao

    Funcionario->>Portal: pedirCriarAula(dados)
    Portal->>Aula: validar(dados)
    Note over Aula: lotação de 1 a 15 (RN17), duração de 15 a 180 min (RN17),<br/>instrutor com conta ativa
    alt dados inválidos (2a, 2b, 2c)
        Aula-->>Portal: erros
        Portal-->>Funcionario: "A lotação tem de ser de 1 a 15" ou outro erro
    else dados válidos
        Portal->>Aula: criar(dados)
        Portal->>Aula: gerarSessoes(hoje)
        loop cada ocorrência do dia da semana nas 4 semanas seguintes
            Aula->>Sessao: existe(inicio)
            alt já existe (3a)
                Sessao-->>Aula: sim, não cria
            else não existe
                Aula->>Sessao: criar(inicio, fim)
                Note over Sessao: inicio = dia e hora da aula em Europe/Lisbon (RNF11)
            end
        end
        Portal-->>Funcionario: aula com as suas sessões
    end
```

A geração diária faz o mesmo, pedida pelo Agendador:

```mermaid
sequenceDiagram
    participant Agendador
    participant Aula
    participant Sessao

    Agendador->>Aula: gerarSessoes(hoje)
    Note over Agendador,Aula: todos os dias às 00:10 (RF03), para todas as aulas
    Aula->>Sessao: criar(inicio, fim) só se ainda não existir
```

## 2. Cancelar uma sessão (passos 5 a 7 e fluxo 6a)

A sessão é bloqueada durante o pedido (ADR-004). Cancela inscrições, termina a fila, cancela as ofertas pendentes e envia um email a cada aluno afetado (decisão 3 de 28/12).

```mermaid
sequenceDiagram
    actor Funcionario as Funcionário
    participant Portal
    participant Sessao
    participant Inscricao
    participant LugarNaFila
    participant Oferta
    participant ServicoEmail as Serviço de email

    Funcionario->>Portal: pedirCancelarSessao(sessao)
    Portal->>Sessao: bloquear()
    Portal->>Sessao: jaComecou(agora)
    alt já começou (6a)
        Portal-->>Funcionario: recusa "A sessão já começou"
    else ainda não começou
        Portal->>Sessao: cancelar()
        Note over Sessao: estado Cancelada
        loop cada inscrição Ativa ou Presente
            Portal->>Inscricao: cancelar()
            Portal->>ServicoEmail: enviarAvisoCancelamento(aluno, sessao)
        end
        loop cada lugar em espera
            Portal->>LugarNaFila: terminar()
            Portal->>ServicoEmail: enviarAvisoCancelamento(aluno, sessao)
        end
        Portal->>Oferta: cancelarPendentes(sessao)
        Portal-->>Funcionario: "Sessão cancelada"
    end
    Portal->>Sessao: libertarBloqueio()
```

Um aluno com oferta pendente é um dos alunos em lista de espera e recebe um só email. Os emails chegam ao Serviço de email em até 1 minuto (RF04).

## 3. Trocar o instrutor de uma aula (fluxo 4a)

```mermaid
sequenceDiagram
    actor Funcionario as Funcionário
    participant Portal
    participant Aula
    participant Sessao

    Funcionario->>Portal: pedirTrocarInstrutor(aula, novoInstrutor)
    Portal->>Aula: trocarInstrutor(novoInstrutor)
    Aula->>Sessao: passarParaInstrutor(novoInstrutor) só nas que não começaram
    Portal-->>Funcionario: "Instrutor trocado"
```

## Operações usadas

| Classe | Operação | Para que serve | Requisitos |
| --- | --- | --- | --- |
| Aula | `validar(dados)` | Verifica lotação, duração e instrutor ativo | RF02, RN17 |
| Aula | `criar(dados)` | Guarda a aula | RF02 |
| Aula | `gerarSessoes(hoje)` | Cria as sessões das 4 semanas seguintes, sem duplicados | RF03, RN12 |
| Aula | `trocarInstrutor(novoInstrutor)` | Muda o instrutor para as sessões que não começaram | RF02 |
| Sessao | `existe(inicio)` | Evita sessões duplicadas | RF03 |
| Sessao | `criar(inicio, fim)` | Cria uma sessão Agendada | RF03 |
| Sessao | `passarParaInstrutor(instrutor)` | Troca o instrutor da sessão | RF02 |
| Sessao | `bloquear()` e `libertarBloqueio()` | Serializa pedidos para a mesma sessão | RF04, RNF05 |
| Sessao | `jaComecou(agora)` | Verdadeiro a partir do segundo exato do início | RF04 |
| Sessao | `cancelar()` | Passa a estado Cancelada | RF04 |
| Inscricao | `cancelar()` | Passa a estado Cancelada e deixa de contar para o limite semanal | RF04, RN01 |
| LugarNaFila | `terminar()` | Tira o aluno da fila | RF04 |
| Oferta | `cancelarPendentes(sessao)` | Passa as ofertas pendentes a Cancelada | RF04 |
| ServicoEmail | `enviarAvisoCancelamento(aluno, sessao)` | Pede o envio do aviso | RF04 |
