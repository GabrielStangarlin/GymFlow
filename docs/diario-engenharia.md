# GymFlow — Diário de engenharia

Registo das interações relevantes com ferramentas de IA: o prompt, um resumo da resposta e o que o grupo decidiu. Cada elemento regista as suas próprias sessões.

---

## 03/12/2026 — Gabriel — Rascunho de planeamento da E2

**Ferramenta:** Claude Code (Opus 5.5).

**Prompt** (resumo; o pedido completo tinha seis secções): "Não deves gerar a E2 final nesta fase [...]. Deves elaborar um documento de planeamento e preparação da E2 [...] com: 1. diagnóstico e aprendizagens da E1; 2. proposta de requisitos (IEEE 830 / ISO 29148), verificáveis, RF com critérios Dado / Quando / Então, RNF com métricas, regras de negócio; 3. antevisão de 3 a 5 casos de uso; 4. simulação de 5 requisitos rejeitados; 5. esboço da matriz de rastreabilidade; 6. decisões pendentes para o grupo."

**Resumo da resposta:** documento interno `e2_planeamento.md` (não entregue) com 25 RF, 18 RNF, 12 regras de negócio, 5 casos de uso candidatos, uma matriz inicial e 8 decisões em aberto (prazo da oferta, cancelamento, janela de presença, faltas, conteúdo do QR, RGPD, E1, dashboard). Os 5 requisitos rejeitados eram exemplos simulados.

**Decisão:**
- O grupo fechou as decisões em reunião e usou o documento só como base; cada elemento reescreveu a sua parte.
- Os exemplos simulados de requisitos rejeitados não foram usados na entrega.
- O Miguel encontrou dois requisitos do rascunho que não passavam na lista de verificação: a disponibilidade (IA-03, não verificável, depois retirada) e o limite semanal (IA-04, errado: contava duas vezes o aluno que se inscreve e comparece).
- O Duarte e o Miguel mudaram dois valores propostos: o cancelamento passou a "até 2 h antes, depois recusado", e a presença pelo QR passou a valer até ao fim da sessão.

---

## 06/12/2026 — Gabriel — Requisitos do UC05 (Acompanhar sessão)

**Ferramenta:** Claude Code (Opus 5.5).

**Prompt** (modelo de seis blocos da Aula 6, slide 53):

```
## Contexto
GymFlow: gestão de um ginásio com sala livre e aulas de grupo (cycling, pilates, funcional).
Problema: aulas sobrelotadas, lista de espera gerida à mão, planos vendidos por n.º de aulas
sem controlo, instrutor não sabe quem vem. Âmbito: aulas e sessões, inscrições com limite
semanal do plano, lista de espera com oferta de vaga por email com prazo, entrada por QR com
presença, área do instrutor. Fora: pagamentos online, app nativa, SMS/push, vários ginásios.
## Stakeholders
Aluno, Funcionário (receção), Instrutor, Administrador, dono do ginásio, RGPD.
Sistemas externos: serviço de email, agendador.
## Regras de negócio
Oferta de vaga: 2 h ou até 30 min antes da sessão; quem recusa sai da fila. Cancelamento
sem penalização até 1 h antes; depois conta para o limite semanal. Presença pelo QR de 15 min
antes a 10 min depois do início. Só alunos com assinatura ativa se inscrevem.
## Tarefa
Propõe requisitos funcionais e não funcionais para o caso de uso "Acompanhar sessão
(instrutor)": ver as suas sessões, os inscritos e as presenças, marcar presença manual.
## Formato
ID | «O sistema deve…» | RF ou RNF | fonte | critério: Dado… Quando… Então…
## Restrições
Sem palavras vagas. RNF sempre com métrica. Sem tecnologia, salvo restrição real.
Antes de responder, faz-me até 5 perguntas.
```

**Resumo da resposta:** 9 propostas (6 RF e 3 RNF). A IA apresentou como "decisão do grupo" retirar a marcação manual de presença (RF15: a presença só pelo QR), apesar de a tarefa a pedir. Propôs ainda mostrar as sessões de 7 dias antes até 4 semanas depois, as sessões canceladas, o nome e o estado de cada inscrito, a ocupação e o número de alunos em espera sem nomes, e dois RNF de desempenho e de usabilidade. Reutilizou números já atribuídos (RF14 a RF16, RNF16) com outro conteúdo. No fim, ela própria apontou o risco de um aluno cujo QR não foi lido ficar com falta.

**Decisão** (crítica feita com apoio do assistente de IA, contra a lista de verificação da Aula 6, slide 54; decisão final do Gabriel):

| Proposta | Decisão | Razão |
| --- | --- | --- |
| RF15: presença só pelo QR | Rejeitado (IA-05) | Contradiz a US-13 do E1 e a tarefa pedida; o risco apontado pela própria IA confirma que é preciso marcação manual. |
| RF29 e RF30: sessões canceladas; nome e estado dos inscritos | Reescrito (IA-06) | Repetiam o RF14; passaram a critérios do RF14. |
| RF14: sessões de 7 dias antes até 4 semanas depois | Aceite | Alteração do RF14: o instrutor passa a ver quem faltou. |
| RF16: faltas | Sem alteração | Igual ao RF16 existente. |
| RF31: ocupação e número de alunos em espera | Aceite | Novo RF29. |
| RNF16: lista de espera só com o número de alunos | Aceite | Junta-se ao RNF16 existente. |
| RNF20 e RNF21: desempenho e interações do instrutor | Reescrito | Alargam o RNF01 e o RNF09, em vez de criar requisitos novos. |

---

## 29/12/2026 — Miguel — Regras, RNF e UC03/UC04 com as decisões de 28/12

**Ferramenta:** Claude Code (Sonnet 5.5).

**Prompt** (resumo): "Quero começar a trabalhar nas issues #18 e #20 da E3. Lê-as e diz-me o que fazer hoje; depois faz as edições." O pedido foi aplicar a `docs/requisitos.md` e a `docs/casos-de-uso.md` as decisões do grupo de 28/12 (issue #18) e as tarefas do bloco de 29/12 da issue #20.

**Resumo da resposta:** a IA leu as duas issues e propôs o texto de 7 regras alteradas (RN01, RN02, RN03, RN05, RN08, RN09, RN13) e 4 regras novas (RN14 a RN17), a correção de 3 RNF (RNF01, RNF05, RNF07) e as alterações ao UC03 e ao UC04. Confirmou que as RN14 e RN15 coincidem com os fluxos 2d e 2c do UC04. Não decidiu a pergunta do RF12 (quem é recusado por limite continua na lista?): deixou o fluxo 6b do UC03 como estava.

**Decisão** (revisão do diff pelo Miguel, que aceitou o texto como está):

| Proposta | Decisão | Razão |
| --- | --- | --- |
| RN01, RN02, RN03, RN05, RN08, RN09, RN13 reescritas | Aceite | Aplicam as decisões 1, 2, 5, 7, 8, 9 e 14 de 28/12. |
| RN14 a RN17 novas | Aceite | RN14 e RN15 vinham só do UC04; RN16 e RN17 aplicam as decisões 10, 6 e 14. |
| RNF01: 30 para 15 inscritos | Aceite | Decisão 6 (lotação máxima 15). |
| RNF05: exatamente 1 dos 20 pedidos aceite | Aceite | Pedido do #20: o critério anterior passava com zero inscritos. |
| RNF07: token só na ativação de conta | Aceite | Decisão 11 (a oferta responde-se na área do aluno). |
| UC03 e UC04 alterados | Aceite | Decisões 1, 2, 5, 7 e 8. |
| Fluxo 6b do UC03 (RF12) | Por decidir | Pergunta em aberto da secção 5 do #18; escreve-se depois da resposta do grupo. |

---

## 29/12/2026 — Miguel — Estratégia de testes (rascunho)

**Ferramenta:** Claude Code (Sonnet 5.5).

**Prompt** (resumo): "Escreve tu o rascunho da estratégia de testes; eu aprovo e depois reviso." O pedido seguiu a tarefa do #20: tipos de teste, critérios de entrada e de saída, modelo da tabela de casos e onde corre cada tipo, em duas páginas no máximo.

**Resumo da resposta:** a IA leu o `phpunit.xml` e a lista de testes do protótipo (só testes de funcionalidade, SQLite em memória) e escreveu `docs/plano-de-testes.md` com seis secções: âmbito, cinco tipos de teste (unitário, funcionalidade, concorrência em MySQL, carga, manual), critérios de entrada e de saída, modelo da tabela de casos com o exemplo do RF09, regra de três valores por limite e perguntas em aberto. Não escolheu a ferramenta de carga nem a forma de simular a mudança de hora: ficaram como perguntas para o grupo.

**Decisão** (o Miguel aprovou o rascunho; a revisão final do texto é dele):

| Proposta | Decisão | Razão |
| --- | --- | --- |
| Estrutura do plano e tipos de teste | Aceite | Segue o pedido do #20 e o que o protótipo já tem. |
| Concorrência (RNF05) só em MySQL | Aceite | O SQLite em memória não tem bloqueio de sessão; a justificação completa fica no ADR-004. |
| Critério de saída: 100 % dos RF Must com casos | Aceite | Proposta da IA; o Miguel aprovou-a e pode ser ajustada na revisão. |
| Ferramenta de carga e simulação da mudança de hora | Por decidir | Perguntas em aberto para o grupo, no #18. |

---

## 30/12/2026 — Miguel — Diagrama de estados da Inscrição

**Ferramenta:** Claude Code (Sonnet 5.6).

**Prompt:** "Faz me o rascunho dos estados", a partir da tarefa de 30/12 da issue #20.

**Resumo da resposta:** a IA leu os requisitos e os casos de uso e escreveu `docs/desenho/estados.md`: diagrama em Mermaid com os estados Ativa, Cancelada, Presente e Falta, tabela de estados, tabela de transições ligadas a requisitos e regras, e três perguntas em aberto. Não fez o diagrama da Oferta, que é opcional.

**Decisão** (o Miguel aprovou o rascunho e depois as três sugestões da IA; as duas primeiras falta o grupo confirmar):

| Proposta | Decisão | Razão |
| --- | --- | --- |
| Diagrama com quatro estados e respetivas transições | Aceite | Segue o ponto de partida da issue #20 e os requisitos. |
| Lista de espera e oferta fora dos estados da Inscrição | Aceite | Só há inscrição quando o aluno ocupa um lugar. |
| "Presente" passa a "Cancelada" se a sessão for cancelada antes do início | Aceite | Uma aula que não se realizou não deve contar para o limite semanal. |
| Permitir nova inscrição depois de cancelar, como novo registo | Aceite | A inscrição cancelada mantém-se. |
| Não acrescentar a anulação de uma presença marcada por engano | Aceite | Nenhum requisito o pede. |

---

## 02/01/2027 — Miguel — Diagrama de sequência do UC03

**Ferramenta:** Claude Code (Sonnet 5.6).

**Prompt:** preparar o diagrama de sequência do UC03, a tarefa de 02/01 da issue #20.

**Resumo da resposta:** a IA leu o UC03 e os estados do ramo `miguel_branch` e, do ramo do Duarte (PR #23), as classes, a sequência do UC02, os ADR-002 e ADR-004 e o RF09 a RF12. Escreveu `docs/desenho/sequencia-UC03.md`: quatro diagramas (cancelar, oferecer a vaga, aceitar ou recusar, expirar), a tabela de operações e três perguntas em aberto. Não verificou se o Mermaid é desenhado sem erros.

**Decisão** (o Miguel disse "Aceito tudo"; as respostas às perguntas em aberto falta o grupo confirmar):

| Proposta | Decisão | Razão |
| --- | --- | --- |
| Quatro diagramas e tabela de operações | Aceite | Cobrem os fluxos pedidos na issue #20. |
| Quem é recusado ao aceitar (limite ou pagamento em atraso) mantém o lugar na lista | Aceite | No limite, segue a proposta de 29/12. No atraso, a IA aplicou o mesmo. |
| Usar as classes do PR #23, ainda fora da `main` | Aceite | Os diagramas de sequência dependem das classes. |
