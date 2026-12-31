# GymFlow — E3: Sequência do UC02 (Inscrever-se numa sessão)

Mostra quem fala com quem, passo a passo, para os fluxos do [UC02](../casos-de-uso.md). Os participantes são o ator, o `Portal` (a página do aluno, que só recebe pedidos e mostra respostas) e as classes de [classes.md](classes.md). As operações usadas estão listadas no fim e entram no diagrama de classes até 05/01.

## 1. Inscrever (fluxo principal e fluxos 3c, 4a, 4b e 4c)

A sessão é bloqueada durante todo o pedido (ADR-004), por isso dois pedidos para a mesma sessão são tratados um depois do outro.

```mermaid
sequenceDiagram
    actor Aluno
    participant Portal
    participant Sessao
    participant AlunoC as Aluno (classe)
    participant Assinatura
    participant Inscricao

    Aluno->>Portal: pedirInscricao(sessao)
    Portal->>Sessao: bloquear()
    Portal->>Sessao: jaComecou(agora)
    alt a sessão já começou (3c)
        Portal-->>Aluno: recusa "A sessão já começou"
    else ainda não começou
        Portal->>AlunoC: assinaturaAtual()
        AlunoC-->>Portal: assinatura
        Portal->>Assinatura: estaEmDia(agora)
        alt em atraso, pendente ou terminada (4c)
            Portal-->>Aluno: recusa "Pagamento em atraso"
        else em dia
            Portal->>AlunoC: atingiuLimiteSemanal(sessao)
            Note over AlunoC: conta inscrições Ativas, Presentes e Faltas<br/>na semana da sessão (RN01)
            alt limite atingido (4b)
                Portal-->>Aluno: recusa "Limite semanal atingido"
            else limite livre
                Portal->>Sessao: lugaresLivres()
                alt 0 lugares livres (4a)
                    Portal-->>Aluno: "Sessão cheia" e oferece a lista de espera
                else 1 ou mais lugares livres
                    Portal->>Inscricao: criar(aluno, sessao)
                    Inscricao-->>Portal: inscrição Ativa
                    Portal-->>Aluno: "Inscrito", lugares livres menos 1
                end
            end
        end
    end
    Portal->>Sessao: libertarBloqueio()
```

## 2. Entrar na lista de espera (fluxos 3a e 3b)

Só é possível com a sessão cheia. As verificações de início, assinatura e limite são as do diagrama 1.

```mermaid
sequenceDiagram
    actor Aluno
    participant Portal
    participant Sessao
    participant AlunoC as Aluno (classe)
    participant LugarNaFila

    Aluno->>Portal: pedirListaDeEspera(sessao)
    Portal->>Sessao: bloquear()
    Portal->>Sessao: jaComecou(agora)
    Portal->>AlunoC: verificarElegibilidade(sessao)
    Note over Portal,AlunoC: assinatura em dia e limite semanal não atingido (RN01, RN02)
    alt começou, em atraso ou limite atingido (3b e 3c)
        Portal-->>Aluno: recusa com o motivo
    else elegível
        Portal->>Sessao: lugaresLivres()
        alt 1 ou mais lugares livres
            Portal-->>Aluno: recusa "Há lugares livres: inscreva-se"
        else sessão cheia (3a)
            Portal->>LugarNaFila: criar(aluno, sessao)
            LugarNaFila-->>Portal: lugar criado
            Portal->>LugarNaFila: posicao()
            LugarNaFila-->>Portal: 3
            Portal-->>Aluno: "Posição na lista: 3.º"
        end
    end
    Portal->>Sessao: libertarBloqueio()
```

## 3. Última vaga pedida por dois alunos em simultâneo (fluxo 4a)

```mermaid
sequenceDiagram
    actor AlunoA as Aluno A
    actor AlunoB as Aluno B
    participant Portal
    participant Sessao
    participant Inscricao

    par pedido do Aluno A
        AlunoA->>Portal: pedirInscricao(sessao)
        Portal->>Sessao: bloquear()
        Note over Sessao: A fica com o bloqueio
        Portal->>Sessao: lugaresLivres()
        Sessao-->>Portal: 1
        Portal->>Inscricao: criar(alunoA, sessao)
        Portal->>Sessao: libertarBloqueio()
        Portal-->>AlunoA: "Inscrito"
    and pedido do Aluno B
        AlunoB->>Portal: pedirInscricao(sessao)
        Portal->>Sessao: bloquear()
        Note over Sessao: B espera até A libertar
        Portal->>Sessao: lugaresLivres()
        Sessao-->>Portal: 0
        Portal->>Sessao: libertarBloqueio()
        Portal-->>AlunoB: "Sessão cheia" e oferece a lista de espera
    end
```

Nos testes, este cenário é o RNF05: 20 pedidos para 1 lugar, exatamente 1 aceite. Só se prova em MySQL (ver [ADR-004](../adr/ADR-004-ultima-vaga.md)).

## 4. Ver o horário (passos 1 e 2 do fluxo principal)

```mermaid
sequenceDiagram
    actor Aluno
    participant Portal
    participant Sessao

    Aluno->>Portal: abrirHorario(semana)
    alt semana depois da 4.ª (1a)
        Portal-->>Aluno: não mostra a semana
    else semana atual ou uma das 3 seguintes
        Portal->>Sessao: listarDaSemana(semana)
        Sessao-->>Portal: sessões não canceladas com lugaresLivres()
        Portal-->>Aluno: horário da semana
    end
```

## Operações usadas

| Classe | Operação | Para que serve | Requisitos |
| --- | --- | --- | --- |
| Sessao | `listarDaSemana(semana)` | Sessões não canceladas de uma semana | RF06 |
| Sessao | `bloquear()` e `libertarBloqueio()` | Serializa pedidos para a mesma sessão | RF07, RNF05 |
| Sessao | `jaComecou(agora)` | Verdadeiro a partir do segundo exato do início | RF07, RF08, RN16 |
| Sessao | `lugaresLivres()` | Lotação menos inscrições ativas e presentes menos ofertas pendentes | RF06, RF07, RN03 |
| Aluno | `assinaturaAtual()` | Assinatura que não terminou | RF07 |
| Assinatura | `estaEmDia(agora)` | Falso se Pendente, Em atraso ou Terminada | RF07, RN02 |
| Aluno | `atingiuLimiteSemanal(sessao)` | Conta Ativas, Presentes e Faltas na semana da sessão | RF07, RF08, RN01 |
| Aluno | `verificarElegibilidade(sessao)` | Junta a assinatura e o limite | RF08, RN02 |
| Inscricao | `criar(aluno, sessao)` | Cria uma inscrição Ativa | RF07 |
| LugarNaFila | `criar(aluno, sessao)` e `posicao()` | Entra na fila e devolve a posição por data e hora de entrada | RF08, RN04 |
