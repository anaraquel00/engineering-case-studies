# Evoluindo um SaaS em produção enquanto se preservam funcionalidades legadas

[English](README.md) · [Índice do portfólio](../../README.md)

**Case 004 · 10 de dezembro de 2026**  
**Papel:** Founder, Product Owner e desenvolvedora de software  
**Método:** Engenharia de software assistida por IA sob liderança humana

## Contexto

Um SaaS de tecnologia musical em beta público precisava evoluir seu módulo de gerenciamento de links (UPLINK), preservando a funcionalidade existente de Quick Link. A evolução envolveu modernização do frontend, compatibilidade de contratos de dados, garantia de qualidade e coordenação do release, com capacidade computacional local e orçamento limitados.

O objetivo era entregar um incremento utilizável, em vez de ativar todas as funcionalidades planejadas de uma só vez.

## Restrições e alternativas

| Alternativa | Contrapartida |
| --- | --- |
| Ativar todas as funcionalidades planejadas no mesmo release | Maior escopo funcional, porém com riscos de compatibilidade e operação ainda abertos. |
| Manter a interface existente até qualificar todos os recursos avançados | Menos mudanças imediatas, mas adiamento de um incremento útil. |
| Publicar a interface atualizada preservando o contrato legado | Entrega um incremento utilizável e adia a ativação avançada até qualificação separada. |

A terceira abordagem foi escolhida. As funcionalidades avançadas foram adiadas, sem serem tratadas como prontas para produção.

## Abordagem de engenharia

- Coordenação da modernização Angular/TypeScript SSR e da integração frontend/backend com assistência de IA.
- Revisão do comportamento transacional e concorrente em ambientes isolados de qualificação PostgreSQL.
- Uso de critérios explícitos de aceitação, verificações dirigidas de regressão e uma etapa separada de aceitação humana do produto.
- Rejeição de uma validação com interface sintética que não representava a aplicação real.
- Uso de builds isolados, reutilização de dependências verificadas e verificações dirigidas para administrar recursos computacionais limitados.
- Reconciliação de resultados incertos antes de novas tentativas, evitando operações de escrita ou deployments repetidos desnecessariamente.

## Evidências e resultados

Os resultados a seguir foram documentados no relatório interno de engenharia da proprietária. São apresentados como resumo sanitizado, não como resultados reproduzidos independentemente neste repositório.

| Evidência | Resultado relatado | Escopo |
| --- | --- | --- |
| Suíte de regressão Angular | 1.096/1.096 aprovados | Candidato integrado histórico, não CI hospedado final. |
| Qualificação SQL | 94/94 unidades aprovadas | Ambiente PostgreSQL descartável em CI, não produção. |
| Regressão dirigida final | 13/13 aprovados | Candidato local; não são testes E2E completos. |
| Aceitação funcional em produção | 5/5 verificações aprovadas | Smoke humano, relatado pela proprietária. |

Em 10 de dezembro de 2026, a interface atualizada foi publicada e a fundadora exercitou o fluxo legado de criação e redirecionamento de links em produção. Os recursos avançados permaneceram desabilitados ou adiados. As contagens acima possuem escopos distintos e não devem ser somadas nem interpretadas como percentuais de cobertura.

## Lições do release

Um deployment inesperado ocorreu após a integração dos fontes. A comparação de fontes e a aceitação funcional posterior foram documentadas, mas não estabeleceram equivalência binária com um artefato anteriormente qualificado. Isso reforçou a necessidade de qualificar controles no evento real que os aciona, verificar o deployment ativo e não presumir que testes funcionais aprovados encerram todos os riscos.

Não se reivindicam economia quantificada, aumento de receita ou conversão, certificação integral de segurança ou qualificação E2E hospedada completa.

## Responsabilidades humanas e da IA

A fundadora definiu o escopo do produto, aprovou decisões de risco e custo, executou etapas operacionais, revisou evidências e realizou a aceitação humana. Especialistas de IA contribuíram com design, propostas de implementação, planejamento de testes, scripts e revisão. Este case não implica que a fundadora tenha escrito todos os patches e testes independentemente, nem que as personas de IA fossem funcionários humanos.

## Exemplo ilustrativo independente

O exemplo abaixo foi criado conceitualmente para este portfólio. Não é código de produção nem descreve arquitetura privada:

| Estado hipotético | Comportamento esperado |
| --- | --- |
| Link existente antes da atualização | Permanece utilizável após a mudança de interface. |
| Funcionalidade avançada ainda não qualificada | Permanece indisponível. |
| Resposta ambígua a uma operação de escrita | Reconciliar o estado da operação antes de tentar novamente. |

Esses exemplos expressam apenas critérios de aceitação. Não são fornecidos testes executáveis nem se afirma que tenham sido executados neste repositório.

## Conclusão

A entrega assistida por IA vai além de gerar código. Exige julgamento fundamentado em evidências, compatibilidade, decisões de release orientadas por risco e responsabilidade humana.

Esta é documentação original de portfólio público. Não inclui código proprietário, dados de clientes, credenciais, artefatos internos nem detalhes privados de infraestrutura. As evidências internas não foram auditadas independentemente para esta publicação.
