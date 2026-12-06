# GymFlow — E2: Matriz de rastreabilidade

Documentos da E2: [Requisitos](requisitos.md) · [Casos de uso](casos-de-uso.md) · [Rastreabilidade](rastreabilidade.md) · [Requisitos rejeitados](requisitos-rejeitados.md) · [Diário de engenharia](diario-engenharia.md)

---

Liga cada requisito à sua fonte no E1 (história US-xx ou stakeholder Sx) e aos casos de uso. **●** o caso de uso concretiza o requisito (está no seu fluxo principal ou alternativo). **○** o caso de uso depende do requisito (pré-condição ou regra aplicada). Requisitos sem caso de uso: os do protótipo ficam cobertos por testes de regressão; os transversais aplicam-se a todo o sistema. As colunas de componente e de caso de teste entram na E3.

| Requisito | Título | Fonte (E1) | UC01 | UC02 | UC03 | UC04 | UC05 | Observação |
| --- | --- | --- | :-: | :-: | :-: | :-: | :-: | --- |
| RF01 | Gerir planos com limite semanal | US-01 |  | ○ | ○ |  |  |  |
| RF02 | Criar aula | US-02 | ● |  |  |  |  |  |
| RF03 | Gerar sessões | US-03 | ● |  |  |  |  |  |
| RF04 | Cancelar sessão | US-03 | ● |  |  |  |  |  |
| RF05 | Gerir contas de instrutor | US-14 | ○ |  |  |  | ○ |  |
| RF06 | Consultar sessões da semana | US-04 |  | ● |  |  |  |  |
| RF07 | Inscrever-se numa sessão | US-05 |  | ● |  |  |  |  |
| RF08 | Entrar na lista de espera | US-06 |  | ● |  |  |  |  |
| RF09 | Cancelar inscrição | US-07 |  |  | ● |  |  |  |
| RF10 | Oferecer vaga por email | US-08 |  |  | ● |  |  |  |
| RF11 | Passar a oferta ao seguinte | US-10 |  |  | ● |  |  |  |
| RF12 | Aceitar ou recusar oferta de vaga | US-09 |  |  | ● |  |  |  |
| RF13 | Ler QR e marcar presença | US-11 |  |  |  | ● |  |  |
| RF14 | Consultar sessões como instrutor | US-12 |  |  |  |  | ● |  |
| RF15 | Marcar presença manualmente | US-13 |  |  |  |  | ● |  |
| RF16 | Registar faltas no fim da sessão | US-15 |  |  |  |  | ● |  |
| RF17 | Inscrever e cancelar aluno a partir do CRM | US-23 |  | ○ | ○ |  |  | Mesmas regras pelo CRM |
| RF18 | Ver ocupação e faltas no dashboard | US-22 |  |  |  |  |  | Fora dos UC (Could); usa dados do UC04 e do UC05 |
| RF19 | Inscrever aluno com ativação por email | US-16 |  | ○ |  |  |  | Protótipo · regressão |
| RF20 | Registar pagamentos e ver estado da assinatura | US-17 |  | ○ |  | ○ |  | Protótipo · regressão |
| RF21 | Terminar assinaturas em atraso | US-18 |  | ○ |  | ○ |  | Protótipo · regressão |
| RF22 | Aluno vê o seu QR | US-20 |  |  |  | ○ |  | Protótipo · regressão |
| RF23 | Gerir funcionários | US-19 |  |  |  |  |  | Protótipo · regressão |
| RF24 | Consultar o registo de entradas e recusas | US-21 |  |  |  | ○ |  | Protótipo · regressão |
| RF25 | Iniciar sessão e controlo por papel | Visão 1.3 | ○ | ○ | ○ | ○ | ○ | Protótipo · regressão |
| RF26 | Gerir alunos | Visão 1.3 |  |  |  | ○ |  | Protótipo · regressão |
| RF27 | Ver o estado do ginásio no dashboard | Visão 1.3 |  |  |  |  |  | Protótipo · regressão |
| RF28 | Recusar entrada por lotação máxima da sala | US-11 |  |  |  | ● |  |  |
| RF29 | Ver ocupação e lista de espera de uma sessão | US-12 |  |  |  |  | ● |  |
| RNF01 | Tempo de resposta do horário, inscrição e área do instrutor | S3 Aluno, S4 Instrutor |  | ● |  |  | ● |  |
| RNF02 | Tempo de registo da leitura do QR | S2 Funcionário |  |  |  | ● |  |  |
| RNF03 | Envio do email de oferta | S3 Aluno |  |  | ● |  |  |  |
| RNF04 | Expiração das ofertas no prazo | S1 Dono, S3 Aluno |  |  | ● |  |  |  |
| RNF05 | Sem sobrelotação em pedidos simultâneos | S1 Dono, S4 Instrutor |  | ● | ● |  |  |  |
| RNF07 | Tokens das ligações enviadas por email | S6 RGPD |  |  | ● |  |  | Também a ativação (RF19) |
| RNF08 | Autorização por papel | S5 Administrador | ○ | ○ | ○ | ○ | ○ | Transversal |
| RNF09 | Interações e ecrã de 360 px | S3 Aluno, S4 Instrutor |  | ● |  |  | ● |  |
| RNF10 | Contraste e etiquetas dos formulários | S3 Aluno |  | ● | ● |  |  |  |
| RNF11 | Fuso Europe/Lisbon | S1 Dono | ● | ● | ● | ● | ○ |  |
| RNF12 | Base tecnológica do protótipo | S8 Equipa |  |  |  |  |  | Transversal (processo) |
| RNF13 | Cobertura de testes | S7 Docente |  |  |  |  |  | Transversal (processo) |
| RNF14 | Integração por PR revisto | S7 Docente |  |  |  |  |  | Transversal (processo) |
| RNF15 | Declaração de IA nos PR | S7 Docente |  |  |  |  |  | Transversal (processo) |
| RNF16 | Minimização dos dados vistos pelo instrutor | S6 RGPD |  |  |  |  | ● |  |
| RNF17 | Conservação de 12 meses | S6 RGPD |  |  | ○ | ○ | ○ |  |
| RNF18 | QR sem dados pessoais | S6 RGPD |  |  |  | ● |  |  |
| RNF19 | Bloqueio de tentativas de início de sessão | S5 Administrador | ○ | ○ | ○ | ○ | ○ | Transversal |
| RN01 | Limite semanal | US-01 |  | ● | ● |  |  |  |
| RN02 | Elegibilidade | US-05 |  | ● | ● | ○ |  |  |
| RN03 | Lotação | US-02 |  | ● | ● |  |  |  |
| RN04 | Ordem da fila | US-06 |  | ● | ● |  |  |  |
| RN05 | Prazo da oferta | US-08 |  |  | ● |  |  |  |
| RN06 | Recusa ou expiração | US-10 |  |  | ● |  |  |  |
| RN07 | Cancelamento | US-07 |  |  | ● |  |  |  |
| RN08 | Horário do aluno | US-04 |  | ● |  |  |  |  |
| RN09 | Presença pelo QR | US-11 |  |  |  | ● | ○ |  |
| RN10 | Falta | US-15 |  |  |  |  | ● |  |
| RN11 | Atraso de pagamento | US-18 |  | ○ |  | ○ |  | Protótipo · regressão |
| RN12 | Horizonte de sessões | US-03 | ● |  |  |  |  |  |
| RN13 | Lotação máxima do ginásio | US-11 |  |  |  | ● |  |  |
