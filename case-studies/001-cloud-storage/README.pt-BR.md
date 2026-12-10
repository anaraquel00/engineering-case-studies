# Quando uma política de lifecycle do S3 compromete a persistência de um SaaS

[English](README.md) · [Índice do portfólio](../../README.md)

**Case 001 · Novembro de 2026**  
**Papel:** Founder, Product Owner e desenvolvedora de software  
**Método:** Engenharia assistida por IA sob liderança humana

## Contexto e falha

Um SaaS de tecnologia musical permitia salvar projetos de áudio e restaurá-los posteriormente. Uma falha de restauração revelou uma incompatibilidade entre a persistência da aplicação e a retenção no armazenamento de objetos: uma política de expiração de curta duração do S3, destinada ao processamento temporário, também afetava arquivos persistentes. Os metadados relacionais permaneciam após o desaparecimento dos objetos.

O sintoma era a falha de restore; a causa era um lifecycle incompatível com o contrato do produto. Corrigir apenas a resposta da API ou da interface não recuperaria os bytes ausentes.

## Alternativas e decisão

| Alternativa | Contrapartida |
| --- | --- |
| Alterar a resposta de erro | Melhora a comunicação, mas não resolve a integridade dos dados. |
| Remover globalmente a expiração | Preserva objetos, mas prejudica a limpeza do processamento temporário. |
| Separar workloads persistentes e temporários | Alinha retenção e finalidade do produto; exige planejamento de migração, autorização e reconciliação de quotas. |

A terceira abordagem foi adotada. Projetos persistentes utilizam armazenamento dedicado com exclusão controlada pela aplicação; o processamento temporário mantém expiração de curta duração. A limpeza deve respeitar referências, controle de revisão e contabilização de quotas.

## Abordagem de engenharia e release

- Investigação da relação entre metadados relacionais, existência física de objetos e restauração.
- Coordenação da separação do storage, permissões restritas e quotas por plano.
- Qualificação em staging antes da promoção em produção. O relato histórico descreve um overlay mínimo em artefato de container previamente validado e verificação de digest na promoção, evitando um rebuild completo desnecessário.
- Exercício do ciclo de upload, save, restore, download e exclusão.
- Reconciliação de um projeto legado cujos metadados ainda contabilizavam assets já expirados, utilizando o contrato de exclusão da aplicação em vez de remoção direta no banco.

## Resultados documentados

| Evidência | Resultado relatado | Escopo |
| --- | --- | --- |
| Ciclo save/restore | SHA-256 do áudio original e restaurado coincidentes | Teste histórico específico em produção. |
| Exclusão e limpeza | Sem assets pendentes; objeto testado removido | Ciclo do projeto exercitado. |
| Restore após exclusão | HTTP 410 Gone | Recurso excluído testado. |
| Reconciliação de quota legada | Slot de projeto e storage contabilizado correspondente liberados | Projeto histórico inconsistente específico. |

Os resultados foram registrados no relato de engenharia da fundadora em novembro. Não foram reproduzidos independentemente aqui. A correção não recuperou bytes expirados anteriormente, e um round trip bem-sucedido não garante durabilidade universal ou recuperação de desastres. Não se reivindicam economia ou percentual de disponibilidade.

## Modelo ilustrativo independente

O modelo de retenção abaixo é hipotético e não descreve nomes de recursos, configurações reais ou dados de clientes:

| Classe de objeto | Invariante esperada |
| --- | --- |
| Artefato de processamento temporário | Elegível à expiração após uma janela definida de retenção. |
| Asset de projeto referenciado | Preservado enquanto existir referência válida do projeto. |
| Asset de projeto excluído | Removido por limpeza autorizada e consciente das referências. |

Um exercício sintético de regressão poderia criar referência e objeto, simular expiração, verificar que a falha de restore é explícita e validar uma política que preserve assets persistentes. Não há teste executável fornecido ou alegado como executado neste portfólio.

## Responsabilidades humanas e da IA

A fundadora definiu requisitos de produto e retenção, coordenou investigação e implementação assistidas por IA, autorizou operações delimitadas e revisou evidências de integridade e release. A IA apoiou análise, propostas de implementação, scripts e revisão; não se afirma autoria independente de todo o código.

## Conclusão

Retenção de storage é parte do contrato de dados do produto, não apenas uma configuração de custo de infraestrutura. Persistência, autorização, limpeza e contabilização de quotas precisam permanecer consistentes entre camadas.

Este relato original sanitizado não contém código proprietário, identificadores privados de infraestrutura ou artefatos internos.
