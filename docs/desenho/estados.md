# GymFlow — E3: Estados da Inscrição

```mermaid
stateDiagram-v2
    [*] --> Ativa : criar() por inscrição<br/>[lugar livre, elegível, antes do início]
    [*] --> Ativa : criar() por oferta aceite<br/>[dentro do prazo, elegível]

    Ativa --> Cancelada : cancelar() pelo aluno ou funcionário<br/>[até 2 h antes, RN07]
    Ativa --> Cancelada : cancelar() por sessão cancelada<br/>[antes do início]
    Ativa --> Cancelada : cancelar() por fim da assinatura<br/>ou aluno desativado
    Ativa --> Presente : marcarPresenca() por QR ou instrutor<br/>[de 15 min antes até ao fim]
    Ativa --> Falta : marcarFalta()<br/>[depois do fim, sem presença, RN10]

    Cancelada --> [*]
    Presente --> [*]
    Falta --> [*]
```

## Estados

| Estado | Significado | Conta para o limite semanal (RN01) | Ocupa lugar (RN03) |
| --- | --- | --- | --- |
| Ativa | Inscrito, ainda sem presença nem falta | Sim | Sim |
| Presente | Presença marcada pelo QR ou à mão | Sim | Sim |
| Falta | A sessão acabou sem presença | Sim | Não se aplica (a sessão já acabou) |
| Cancelada | Anulada pelo aluno ou pelo ginásio | Não | Não |

## Transições

| De → Para | Acontecimento | Condição | Origem |
| --- | --- | --- | --- |
| início → Ativa | Aluno ou funcionário inscreve | Lugar livre, assinatura em dia, limite não atingido, antes do início | RF07, RF17; RN01, RN02, RN03, RN16 |
| início → Ativa | Aluno aceita uma oferta | Dentro do prazo, assinatura em dia, limite não atingido | RF12; RN01, RN02, RN05 |
| Ativa → Cancelada | Aluno ou funcionário cancela | Até 2 h antes do início, inclusive | RF09, RF17; RN07 |
| Ativa → Cancelada | Funcionário cancela a sessão | Antes do início | RF04 |
| Ativa → Cancelada | Assinatura termina ou aluno é desativado | Sessão marcada (decisão 4 de 28/12) | RF21, RF26 |
| Ativa → Presente | Leitura do QR ou marcação do instrutor | De 15 min antes do início até ao fim, inclusive | RF13, RF15; RN09 |
| Ativa → Falta | Fim da sessão | Sem presença, até 15 min depois do fim | RF16; RN10 |

A lista de espera e a oferta não são estados da inscrição: só existe inscrição quando o aluno ocupa um lugar.

## Perguntas para o grupo

| Pergunta | Proposta do Miguel (30/12), por confirmar pelo grupo |
| --- | --- |
| Uma inscrição "Presente" passa a "Cancelada" se a sessão for cancelada entre os 15 min antes e o início? | Sim, para não contar para o limite semanal. Muda o diagrama, o RF04 e o UC01. |
| Depois de cancelar, o aluno pode voltar a inscrever-se na mesma sessão? | Sim, como novo registo; a inscrição cancelada mantém-se. |
| Uma presença marcada por engano pode ser anulada? | Não se acrescenta: nenhum requisito o pede. |
