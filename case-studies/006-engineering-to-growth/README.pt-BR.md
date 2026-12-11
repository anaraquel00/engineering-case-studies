# Da engenharia ao crescimento: descoberta de produto e qualificação de UX sob liderança humana

[English](README.md) · [Índice do portfólio](../../README.md)

**Case 006 · 11 de dezembro de 2026**  
**Papel:** Founder, Product Owner e desenvolvedora de software  
**Método:** Engenharia de produto e revisão editorial assistidas por IA sob liderança humana  
**Status:** Candidato visual revisado; resultados comerciais não medidos

## Contexto

Um SaaS de tecnologia musical precisava comunicar o valor de seus quatro módulos a potenciais usuários antes de realizar campanhas de aquisição. Uma aplicação funcional, por si só, não demonstra que o visitante compreende o que ela faz, o que está disponível hoje ou qual deve ser sua próxima ação.

O objetivo era tornar a descoberta do produto mais compreensível e consistente, sem apresentar prévias ilustrativas como processamento real ou funcionalidades planejadas como disponíveis.

## Alternativas e decisão

| Abordagem | Contrapartida |
| --- | --- |
| Encaminhar visitantes imediatamente para fluxos autenticados | Caminho curto para usuários recorrentes, mas pode deixar novos visitantes sem contexto suficiente. |
| Usar texto genérico de marketing sem exemplos do produto | Simples de manter, mas menos informativo sobre fluxos musicais especializados. |
| Apresentar páginas de descoberta por módulo com exemplos ilustrativos e disponibilidade clara | Torna a proposta de valor tangível; exige validação visual, de acessibilidade e da jornada. |

A terceira abordagem orientou a iteração de design. As assistências de Marketing de Produto e Arquitetura por IA tiveram responsabilidades distintas, enquanto a fundadora revisou o design e solicitou refinamentos. A fundadora relatou aproximadamente três ciclos de refinamento, abordando questões como contraste e tamanhos. Não se reivindica melhoria quantitativa decorrente dessas iterações.

## Decisões de descoberta do produto

| Módulo | Foco da comunicação |
| --- | --- |
| MASTER | Masterização, comparação de áudio e transparência do processamento. |
| PITCH | Análise musical, assistência editorial, evidência de origem e controle artístico. |
| BUILD | Construção de mixes, sequenciamento de faixas e transições por formas de onda ilustrativas. |
| UPLINK | Compartilhamento musical com distinção entre Quick Link disponível e recursos avançados adiados. |

O conteúdo ilustrativo explica um fluxo sem simular que a prévia o executa de fato. A apresentação do UPLINK diferencia funcionalidades disponíveis de itens sinalizados como em breve. Seu título sobre múltiplas plataformas ainda deve ser avaliado quanto a possíveis expectativas incompatíveis com os recursos atualmente disponíveis.

O [case anterior de evolução do SaaS](../004-saas-evolution/README.pt-BR.md) documenta separadamente o release histórico do UPLINK. Este case visual não comprova nova ativação em produção.

## Evidências e resultados observados

Dois pacotes de revisão fornecidos pela proprietária contêm oito capturas, abrangendo quatro módulos nos temas Light e Dark. As verificações abaixo foram realizadas para este relato de portfólio sem acessar código comercial ou infraestrutura de produção.

| Verificação | Resultado | Escopo da evidência |
| --- | --- | --- |
| Abrangência da revisão visual | 8 capturas; quatro módulos, dois temas cada | Capturas fornecidas, 1440 × 1850 pixels. |
| Integridade das imagens | 8/8 SHA-256 coincidentes | Recalculados frente ao relatório de cada pacote. |
| Presença de discovery e correspondência do tema | 8/8 relatados para cada verificação | Relatório DOM existente; sem reexecução independente. |
| Ausência dos elementos privados selecionados | 8/8 relatados | Relatório DOM delimitado; não é auditoria de segurança. |
| Avaliação editorial visual | 9,5/10 geral | Parecer subjetivo de Marketing assistido por IA fornecido pela proprietária, não pesquisa com usuários ou resultado medido de conversão. |

O primeiro pacote inclui seis imagens e um manifesto de dez arquivos-fonte do candidato; os fontes não foram fornecidos para verificação independente. O pacote complementar do UPLINK contém duas imagens e um relatório. A coincidência dos hashes das imagens comprova integridade frente aos respectivos relatórios, não identidade de um build comum ou deployment em produção. Capturas originais, manifestos e relatórios internos não são redistribuídos neste portfólio público.

## Revisão entre especialidades e pontos residuais

O parecer de Marketing foi favorável, mas identificou obstrução de seções inferiores pelo banner de cookies e recomendou validação móvel. A revisão das capturas do UPLINK também identificou obstrução parcial. A proprietária relatou refinamentos visuais, enquanto funcionamento e destinos dos CTAs, outros idiomas e estados autenticados permaneceram sem comprovação pelas imagens.

Uma avaliação visual não comprova conformidade WCAG, correção funcional, usabilidade com usuários representativos, eficácia de campanha ou prontidão comercial. Layouts móveis, contraste mensurável, navegação por teclado, comportamento do banner de consentimento, destinos dos CTAs e a jornada real de aquisição até ativação permanecem como verificações propostas. Não se afirma execução de novos testes deste tipo.

O [case de governança de IA](../005-ai-governance/README.pt-BR.md) explica a metodologia de coordenação humana. Os papéis de Marketing e Arquitetura eram assistências de IA, não funcionários humanos distintos ou uma plataforma autônoma de orquestração.

## Plano ilustrativo independente de mensuração de crescimento

O modelo a seguir é uma proposta de mensuração, não dados observados de campanha nem alegação de que a instrumentação analítica já existe.

| Etapa | Métrica proposta |
| --- | --- |
| Aquisição | Visitas válidas à landing page e investimento de aquisição, segmentados por campanha e módulo. |
| Cadastro | Cadastros concluídos divididos pelas visitas elegíveis à landing page. |
| Ativação | Primeiro evento de valor bem-sucedido por módulo dividido pelos usuários cadastrados elegíveis, dentro de uma janela de observação definida. |
| Conversão paga | Novos clientes pagantes divididos por uma coorte elegível claramente definida, quando houver assinaturas disponíveis. |
| Economia | Investimento atribuível por usuário ativado ou cliente pagante, acompanhando separadamente custos operacionais. |

Antes de comparar designs, definir semântica dos eventos, janelas de atribuição, requisitos de consentimento e privacidade, deduplicação e qualidade de dados. Estabelecer baseline; informar tamanho das amostras e incerteza. Uma nota visual não é taxa de conversão, e mudanças observadas após uma campanha não demonstram causalidade por si só.

## Responsabilidades humanas e da IA

A fundadora definiu a direção do produto, coordenou as assistências de IA de Marketing e Arquitetura, revisou os aspectos visuais e solicitou refinamentos. A IA apoiou avaliação editorial, propostas técnicas e planejamento da qualificação. Os relatórios fornecidos e a verificação das imagens são distintos da execução independente da aplicação comercial. Não se reivindica autoria independente de todas as mudanças de implementação.

## Conclusão

Growth Engineering começa com comunicação verdadeira do produto e uma jornada verificável. Qualidade visual é um marco útil, mas impacto empresarial deve ser medido separadamente por instrumentação que respeite consentimento, ativação e resultados comerciais.

Esta é documentação original sanitizada. Não distribui código comercial, artefatos internos, detalhes privados de infraestrutura, dados de clientes ou resultados reais de campanhas.
