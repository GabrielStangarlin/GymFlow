# GymFlow — E3: Estratégia de testes

Define **como** se testa o GymFlow. Os casos concretos ficam em `docs/testes/` (um ficheiro por caso de uso e um para os RNF) e ligam-se aos requisitos na [matriz de rastreabilidade](rastreabilidade.md).

## 1. Âmbito

| Dentro | Fora |
| --- | --- |
| RF01 a RF29 e os RNF em vigor, com as regras RN01 a RN17 | RNF12 a RNF15: são regras de trabalho do grupo e passam para a Definition of Done (`docs/dod.md`) |
| Casos de RF19 a RF27 desenhados só a partir dos requisitos, sem abrir `app/` nem `tests/` | Os testes que o protótipo já tem não substituem estes casos |

## 2. Tipos de teste

| Tipo | O que cobre | Exemplos | Onde corre |
| --- | --- | --- | --- |
| Unitário | Uma regra de negócio isolada, com relógio fixo | RN01 (limite semanal), RN05 (prazo da oferta), RN07 (cancelar até 2 h) | SQLite em memória |
| Funcionalidade | Um fluxo de caso de uso, da ação do utilizador ao resultado | UC02 inscrever, UC03 cancelar e reatribuir, UC04 ler QR | SQLite em memória |
| Concorrência | Pedidos em simultâneo sobre o mesmo recurso | RNF05: 20 pedidos disputam o último lugar | **MySQL** |
| Carga | Tempos de resposta com muitos utilizadores | RNF01, RNF02 | MySQL, com dados fictícios do seeder |
| Manual | O que não se automatiza | RNF09 (interações), RNF10 (contraste e `label`) | Browser |

**Porque a concorrência só corre em MySQL:** os testes atuais usam SQLite em memória (`phpunit.xml`), onde o bloqueio da sessão não funciona. Sem bloqueio, o teste do RNF05 passaria sem provar nada. A justificação completa fica no ADR-004 (Duarte).

## 3. Critérios

| | Critério |
| --- | --- |
| **Entrada** (começar a testar um requisito) | Requisito e caso de uso na `main`; diagramas de classes e de sequência desse caso de uso na `main`; valores das regras confirmados na secção 3.1 de `requisitos.md` |
| **Saída** (parar de testar) | Todo o RF Must tem casos desenhados e com resultado; todos os testes passam na `main`; cada requisito aparece na matriz com o seu teste; os RNF de carga e concorrência têm o relatório anexado |

## 4. Modelo da tabela de casos

Os três usamos esta tabela, com estas colunas e esta ordem.

| ID | Requisito ou regra | Partição | Valor de entrada | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT-RF09-01 | RF09, RN07 | Válida: bem antes do limite | Aula às 16:00, cancela às 13:00:00 | Aceite |
| CT-RF09-02 | RF09, RN07 | Limite: último segundo permitido | Cancela às 14:00:00 | Aceite |
| CT-RF09-03 | RF09, RN07 | Inválida: logo depois do limite | Cancela às 14:00:01 | Recusado: "Já não é possível cancelar (faltam menos de 2 h)" |

- **ID:** `CT-<requisito>-<n.º>`, por exemplo `CT-RF09-02`. Não se reutilizam.
- **Partição:** válida, inválida ou limite, com uma frase curta.
- **Valor de entrada:** valores exatos (hora, contagem, estado), nunca "um valor alto".

## 5. Regra dos valores-limite

Para cada regra com um número, há pelo menos **três casos**: um valor normal, o valor no limite e o valor logo a seguir ao limite. O segundo exato conta (decisão 13 de 28/12).

| Regra | Valores a testar |
| --- | --- |
| RN07 (cancelar até 2 h) | 13:00:00 · 14:00:00 · 14:00:01 |
| RN05 (prazo da oferta, 2 h) | 11:59:59 · 12:00:00, com a oferta criada às 10:00 |
| RN16 (inscrever até a aula começar) | 09:59:59 · 10:00:00, com a aula às 10:00 |
| RN13 e RNF05 (lotação de 15 e de 1 vaga) | 14 · 15 · 16 pessoas; 20 pedidos para 1 lugar |
| RN01 (limite semanal) | limite − 1 · limite · limite + 1 |

## 6. Em aberto

| Pergunta | Quem decide |
| --- | --- |
| Que ferramenta mede a carga (RNF01 e RNF02) e como se obtém o percentil 95? | O grupo, depois de alguém propor uma opção no #18 |
| Como se simula a mudança de hora (RNF11)? Depende da resposta à pergunta do RNF11 | O grupo |
