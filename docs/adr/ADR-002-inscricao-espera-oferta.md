# ADR-002 — Como representar inscrição, lista de espera e oferta

| | |
| --- | --- |
| Data | 31/12/2026 |
| Autor | Duarte |
| Estado | Proposto. A escolha é do Duarte; o grupo confirma na revisão do PR. |
| Requisitos | RF07, RF08, RF10, RF11, RF12; RN01 a RN06; RNF04, RNF05 |

## Contexto

Um aluno pode estar em três situações em relação a uma sessão: **inscrito** (ocupa um lugar), **em lista de espera** (sem lugar, com ordem) ou com uma **oferta de vaga** (lugar reservado durante 2 h). O que condiciona a escolha:

- A lotação conta inscrições ativas e presentes mais ofertas pendentes (RN03).
- O limite semanal conta só inscrições ativas, presentes e faltas (RN01); quem espera ou tem oferta não conta.
- A ordem da fila é por data e hora de entrada (RN04). Quem recusa ou deixa expirar sai da fila (RN06); quem é saltado por atraso ou limite mantém o lugar (RN02).
- O prazo da oferta conta desde a sua criação (RN05) e mede-se ao segundo (RNF04).
- Dois pedidos para a última vaga não podem ultrapassar a lotação (RNF05, ADR-004).
- O diagrama de estados da Inscrição já tem quatro estados: Ativa, Presente, Falta e Cancelada ([estados.md](../desenho/estados.md)).

## Opções

| | A. Uma classe, todos os estados | B. Três classes | C. Duas classes, oferta dentro do lugar na fila |
| --- | --- | --- | --- |
| Descrição | `Reserva` com os estados Em espera, Oferecida, Ativa, Presente, Falta, Cancelada, Recusada e Expirada. | `Inscricao`, `LugarNaFila` e `Oferta`, cada uma com poucos estados. | `Inscricao` e `LugarNaFila`; a oferta é um estado e dois atributos (`ofertaCriadaEm`, `ofertaExpiraEm`) do lugar. |
| Prós | Uma só tabela. Passar de espera a inscrito é mudar o estado. | Cada classe tem uma responsabilidade. O limite semanal conta só `Inscricao`, como a RN01. O diagrama de estados da Inscrição fica com 4 estados. Fica o histórico das ofertas. | Menos ligações e menos classes. |
| Contras | 8 estados e campos que só servem a alguns (prazo, posição). Todas as consultas têm de filtrar estados (limite, lotação, fila). Diagrama de estados grande. | Mais ligações. Aceitar uma oferta mexe em três registos na mesma transação. | O lugar na fila passa a ter dois significados (espera e oferta). Não guarda o histórico de várias ofertas. Mistura RN02 (saltado) com o estado da oferta. |
| Risco de erro | Alto: esquecer um filtro conta uma espera como lugar ocupado. | Médio: manter os três registos coerentes. | Médio: estados do lugar e da oferta misturados. |

## Decisão

**Opção B: três classes.** `Inscricao` só existe quando o aluno ocupa um lugar; `LugarNaFila` guarda a ordem da espera; `Oferta` guarda o prazo e o resultado de cada convite. Escolhida porque as regras RN01 e RN03 passam a ser contagens simples sobre a classe certa, e o diagrama de estados do Miguel (quatro estados) continua válido.

## Consequências

- Aceitar uma oferta (RF12) cria a `Inscricao`, fecha a `Oferta` como "Aceite" e tira o `LugarNaFila` da espera, tudo na mesma transação e com a sessão bloqueada (ADR-004).
- A lotação livre de uma sessão é a lotação da aula menos as `Inscricao` ativas e presentes menos as `Oferta` pendentes (RN03).
- Os testes de RF10 a RF12 verificam as três classes; o relógio é fixo para testar o segundo exato do prazo (RNF04).
- Se um dia se permitir manter o lugar depois de recusar uma oferta, a estrutura já guarda várias ofertas por lugar sem mudar.
- Fica por desenhar o diagrama de estados da `Oferta` (opcional, a cargo do Miguel).

## Alternativas rejeitadas

A: obriga todas as consultas a filtrar estados e mistura campos que só servem a uma situação. C: junta oferta e espera num só registo e perde o histórico das ofertas.
