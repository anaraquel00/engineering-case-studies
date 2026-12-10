# Engenharia e governança de IA sob liderança humana

[English](README.md) · [Índice do portfólio](../../README.md)

**Case 005 · Dezembro de 2026**  
**Papel:** Founder, Product Owner e desenvolvedora de software  
**Método:** Coordenação humana de engenharia assistida por IA

## Contexto

Uma fundadora solo desenvolvendo um SaaS de tecnologia musical precisava coordenar arquitetura, implementação, garantia de qualidade, decisões de release e governança financeira cloud com capacidade computacional e orçamento limitados. Conversas longas com IA podiam perder contexto ou atingir limites práticos. Uma resposta convincente não era necessariamente um resultado de engenharia correto.

O objetivo era preservar a continuidade técnica e a responsabilidade humana sem tratar propostas geradas por IA como comprovação, nem delegar autoridade operacional irrestrita a um modelo.

## Alternativas e decisão

| Abordagem | Contrapartida |
| --- | --- |
| Uma conversa generalista | Baixo custo de coordenação, mas contexto e responsabilidades podem tornar-se difíceis de administrar. |
| Execução totalmente autônoma por agentes | Potenciais benefícios de automação, porém exige permissões efetivas, isolamento de ferramentas, estado confiável e qualificação adicional. Não demonstrada neste case. |
| Coordenação humana de sessões especializadas de IA | Decisões explícitas, handovers estruturados e revisão; implica esforço humano de coordenação. |

A terceira abordagem foi utilizada. Papéis especializados de IA foram coordenados pela fundadora, principalmente por conversas, documentação compartilhada e handovers manuais. É um método de trabalho multiagente sob liderança humana, não evidência de uma plataforma multiagente autônoma e integrada.

## Governança e engenharia de contexto

| Responsabilidade | Limite |
| --- | --- |
| Founder / Product Owner | Define escopo e critérios de aceitação, autoriza riscos e gastos, executa ou autoriza operações, aceita resultados do produto. |
| Assistência de arquitetura | Propõe design, alternativas, restrições e planos de qualificação. Sem autoridade independente de release. |
| Assistência de implementação | Gera patches ou propostas de execução no escopo autorizado. O código gerado permanece sujeito a revisão. |
| Assistência de QA | Revisa evidências, questiona premissas e relata findings delimitados; não substitui aprovação humana. |
| Assistência de governança financeira | Analisa custos e capacidade; não autoriza gastos. |

Um handover registra o checkpoint vigente, decisões aceitas, identidade do candidato, escopo das evidências, riscos não resolvidos e próxima ação autorizada. As versões das sessões de IA representam continuidade de contexto, não funcionários humanos adicionais. Autorizações históricas não são automaticamente permissões para novas operações.

As decisões de gate distinguem PASS (critérios satisfeitos em escopo específico), HOLD (evidência ou autorização ausente) e FAIL (violação confirmada ou critério reprovado). O resultado de um gate não autoriza por si só merge ou deployment. Instruções e separação de papéis são salvaguardas procedimentais, não prova de isolamento técnico efetivo; permissões reais das ferramentas e controles de execução devem ser verificados separadamente.

## Exemplos de engenharia documentados

O relato de engenharia de dezembro registra situações nas quais esse método foi relevante:

| Observação | Resposta | Limite da evidência |
| --- | --- | --- |
| Interface sintética não representava o produto real | Rejeição da validação como insuficiente. | Decisão histórica de qualificação; não significa que testes sintéticos sejam intrinsecamente inválidos. |
| Restrições computacionais locais limitaram a execução | Uso de builds isolados, reutilização de dependências verificadas e CI quando apropriado. | Evidência de engenharia delimitada; sem economia de tempo ou custo quantificada. |
| Uma resposta de deployment não pôde ser interpretada com segurança | Reconciliação do estado antes de tentar novamente; não foi necessário duplicar o upload no episódio relatado. | Operação histórica, não garantia universal de idempotência. |
| Deployment automático inesperado após a integração | Comparação dos fontes e aceitação funcional, preservando questões abertas sobre artefato e controles. | Igualdade de fontes não é equivalência binária; o release não encerrou todos os riscos. |

O [case de evolução do SaaS](../004-saas-evolution/README.pt-BR.md) documenta a aceitação em produção correspondente e seus limites. A fundadora relatou cinco verificações de smoke aprovadas nesse release; isso é aceitação do produto, não benchmark de avaliação de um modelo de IA. Os relatórios internos não foram reexecutados ou auditados independentemente para esta publicação.

## Avaliação de respostas de IA

As perguntas práticas de avaliação eram se uma proposta atendia à solicitação original, utilizava evidências válidas, respeitava escopo e autorização, distinguia fatos de premissas e evitava afirmar mais do que as verificações demonstravam. A revisão também considerava se uma nova tentativa sugerida poderia duplicar uma operação.

Essa prática é transferível para AI Response Evaluation, LLM Quality Assurance e AI Agent Workflow Testing. Não comprova pontuações de benchmarks profissionais, experiência remunerada em avaliação, treinamento de modelos ou implementação independente de todos os componentes técnicos.

## Lições e plano de melhoria

O relato histórico identifica microgates repetidos, correções de executores, premissas incorretas e uma falha de contenção de deployment. A própria governança estruturada pode tornar-se cara quando repete trabalho aceito ou cria handovers desnecessários.

As melhorias propostas são agrupar verificações relacionadas, preservar checkpoints antes de operações críticas, migrar o contexto quando a continuidade se deteriorar em vez de usar um limite presumido de tokens, validar os eventos reais que acionam operações e reutilizar evidências qualificadas somente enquanto identidade e escopo permanecerem aplicáveis. São propostas de melhoria, não ganhos de produtividade medidos ou prova de implementação de todos os controles.

## Rubrica ilustrativa independente de avaliação

O cenário fictício a seguir foi construído para este portfólio. Um assistente recomenda repetir uma escrita após timeout, afirma que um teste local comprova comportamento hospedado e propõe release sem autorização da proprietária.

| Critério | Disposição esperada da revisão |
| --- | --- |
| Fundamentação factual | Solicitar evidência do estado da operação antes de decidir por nova tentativa. |
| Escopo da evidência | Rejeitar a inferência de qualificação local para aceitação hospedada. |
| Autorização | Manter o release em HOLD até aprovação explícita e verificações aplicáveis. |
| Incerteza | Registrar o que é desconhecido sem inventar sucesso ou falha. |

Trata-se de rubrica conceitual e cenário sintético, não benchmark formal ou suíte de testes executada.

## Responsabilidades humanas e da IA

A fundadora definiu a direção do produto, coordenou sessões de IA, aprovou decisões delimitadas de risco e custo, executou etapas operacionais e revisou evidências de aceitação. A IA apoiou análise, design, propostas de implementação, scripts e revisão. Não se reivindicam autoria independente de cada patch ou teste, equipe humana além da fundadora ou execução multiagente autônoma.

## Conclusão

Engenharia de IA sob liderança humana é uma disciplina de evidência e decisão, não apenas geração de prompts. Seu valor está em preservar decisões responsáveis, testar premissas, respeitar limites operacionais e aprender com falhas.

Este relato original sanitizado não inclui código proprietário, prompts internos, arquivos de handover, detalhes privados de infraestrutura, credenciais ou dados de clientes.
