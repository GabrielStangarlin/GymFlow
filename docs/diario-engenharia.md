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
