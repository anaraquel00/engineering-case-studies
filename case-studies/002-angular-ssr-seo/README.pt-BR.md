# Quando SEO se torna um problema de engenharia

[English](README.md) · [Índice do portfólio](../../README.md)

**Case 002 · Novembro de 2026**  
**Papel:** Founder e desenvolvedora de software  
**Método:** Engenharia assistida por IA sob liderança humana

## Contexto

Um site editorial Angular SSR possuía conteúdo publicado, mas caminhos insuficientes de descoberta interna. Observações do Search Console motivaram uma investigação, não a conclusão de que toda página não indexada tinha um defeito técnico. Descoberta, rastreamento, indexação e tráfego orgânico são resultados distintos.

A tarefa de engenharia era melhorar a navegabilidade no HTML inicial renderizado pelo servidor, preservando URLs canônicas, regras de publicação e rotas públicas existentes.

## Alternativas e decisão

| Alternativa | Contrapartida |
| --- | --- |
| Reenviar o sitemap | Pode apoiar a descoberta, mas não melhora o grafo de links internos. |
| Adicionar todos os links em toda parte | Reduz alguns caminhos, mas pode gerar navegação ruidosa e acesso desnecessário a dados. |
| Melhorar paginação, cronologia e conteúdo relacionado | Cria caminhos relevantes com propriedades mensuráveis; exige validação SSR e de consultas. |

A terceira abordagem foi escolhida. A fundadora propôs tags editoriais e conteúdo relacionado como caminhos adicionais de descoberta, junto à paginação rastreável e à navegação cronológica.

## Abordagem de engenharia

- Modelagem das páginas publicadas como nós e dos links internos seguíveis como arestas.
- Adição de âncoras relevantes no SSR, taxonomia editorial controlada e seleção determinística de conteúdo relacionado.
- Preservação de canonicals e regras de publicação, com verificação da paginação, navegação e HTML SSR.
- Análise do acesso projetado a metadados do Firestore, da hidratação e de possível amplificação de leituras, sem presumir que mais links não teriam custo.
- Coordenação de testes dirigidos e de regressão antes da integração histórica, relatada como mesclada em 30 de novembro.

## Resultados documentados

A comparação histórica utilizou um baseline SSR público e um candidato renderizado localmente, sobre um inventário de 46 logs editoriais. Não representa rastreamento atual de produção nem medição do Googlebot.

| Métrica do grafo | Baseline | Candidato |
| --- | ---: | ---: |
| Profundidade média alcançável | 6,022 | 2,761 |
| Profundidade máxima alcançável | 11 | 3 |
| Elementos de links seguíveis no escopo | 182 | 556 |
| Logs com múltiplos links de entrada | 4 | 46 |

A profundidade média caiu aproximadamente 54,2% nessa comparação. O registro de release também relata 248/248 testes Angular históricos, 7/7 verificações automatizadas locais e 12/12 verificações visuais relatadas pela proprietária. São escopos separados, não percentuais de cobertura.

Uma análise amostral do acesso a dados no SSR identificou possível amplificação de leituras conforme o inventário cresce. A amostra não comprovou economia no faturamento, melhora de latência em relação ao baseline ou ausência de leituras redundantes. Melhora de indexação, posicionamento ou tráfego pelo Google não foi comprovada pelo grafo.

## Exemplo público do produto

A fundadora indicou este [log editorial público de 7 de dezembro de 2026](https://raquelsynths.com/log-reader/2026-12-07-log) como exemplo da experiência de leitura no site após a atualização de novembro. O leitor pode explorar a página e observar tags editoriais, artigos relacionados e navegação, quando disponíveis.

O link é uma referência pública, não uma fixture de teste nem um novo resultado de qualificação. O HTML atual, a disponibilidade e a indexação não foram verificados independentemente nesta atualização editorial. A referência não comprova as métricas históricas do grafo nem melhora de indexação nos mecanismos de busca. O exemplo independente abaixo continua sendo sintético.

## Exemplo ilustrativo independente

Considere um grafo sintético: Home aponta para Arquivo, Arquivo para Artigo A e Artigo A para Artigo B. Adicionar um link editorialmente relevante de Arquivo para Artigo B reduz o menor caminho de três para duas arestas. Uma busca em largura pode calcular essa métrica; outro teste deve verificar a presença do link no HTML SSR inicial.

O exemplo é independente; nenhum site, conjunto de dados de clientes ou teste executável está incluído neste repositório.

## Responsabilidades humanas e da IA

A fundadora propôs melhorias de descoberta, definiu escopo e restrições, coordenou análises e mudanças assistidas por IA e revisou evidências do grafo e da aceitação. A IA apoiou propostas de implementação, testes e investigação. Os resultados registrados não foram reexecutados independentemente para esta publicação.

## Conclusão

SEO pode ser um problema de engenharia quando a descoberta depende de renderização e arquitetura da informação. É preciso medir o grafo, preservar a navegação semântica e avaliar os custos do acesso a dados cloud. Melhorar o grafo interno não comprova resultados nos mecanismos de busca.

Este relato público original foi sanitizado; não distribui código privado, URLs internas, identificadores de infraestrutura ou credenciais.
