# Evidências da Unidade 2

Referência da Weekly 19, em 09/12/2026. O [checklist técnico de 08/12](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/unit-2-checklist-2026-12-01.md) registra **22 atendidos, 12 parciais e 1 pendente**. O índice interno é de **80%**, atribuindo meio ponto a cada item parcial. O [índice acadêmico](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/academic-delivery-index.md) reúne as fontes dos marcos.

## Engenharia de software

| Marco | Evidência e estado |
| --- | --- |
| Estratégia de testes e manual | [Estratégia](Estrategia-de-Testes), [Manual de Uso](Manual-de-Uso) e [guia da homologação v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/homologation-v061-quick-guide.md). Os roteiros individuais dos quatro perfis passaram na v0.6.1 segundo os relatos registrados. O aceite de operação em pico, passagem de turno e frota segue na [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162). |
| História, PR, testes, pipeline e homologação | A [história #823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823) vincula a regra de entrada de Transporte às mudanças no [frontend #838](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/838) e na [API #825](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/825). Os [checks do #838](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/838/checks) passaram. No [ensaio da v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162#issuecomment-7495083935), Transporte consultou e encerrou um acesso fictício e confirmou o bloqueio de nova entrada. |
| Maintainability e Reliability | Em 09/12, a API de Code Quality retornou zero achados abertos. A classificação **acima de Good** nas duas métricas ainda precisa ser confirmada no [painel de qualidade](https://github.com/ifpebj-ti/controle-acesso-veiculos/security/quality). |
| Tags, releases e changelog | A automação de [tag](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/47548694211) e [publicação](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/47548709005) foi exercitada na v0.6.1. A [v0.7.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.1) é a última release publicada nesta conferência. A versão observada em homologação é a v0.6.1. |

## Segurança

| Marco | Evidência e estado |
| --- | --- |
| Cobertura dos fluxos críticos | A [cobertura versionada](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/development/test-coverage.md) registra medições acima de 90% nos testes unitários de Domain e Application. A comprovação de 90% no recorte crítico completo continua parcial, sobretudo nas ramificações do frontend. [#499](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/499) |
| Vulnerabilidades e bugs críticos | Em 09/12, as consultas de [Dependabot](https://github.com/ifpebj-ti/controle-acesso-veiculos/security/dependabot) e [Code Scanning](https://github.com/ifpebj-ti/controle-acesso-veiculos/security/code-scanning) retornaram zero alertas abertos. A triagem de bugs críticos e o aceite dos fluxos usam evidências próprias. |
| Domínio, HTTPS e proxy reverso | O [login público](https://dat.ernandescosta.me/login) e a [prontidão da API](https://dat.ernandescosta.me/api/health/ready) responderam HTTP 200 em 09/12. A borda e sua configuração estão no [guia de implantação](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/operations/versioned-container-deployment.md). |
| Segurança e privacidade | [Guia de Segurança e Privacidade](Seguranca-e-Privacidade), [Modelagem de Ameaças](Modelagem-de-Ameaças) e [Guia de Desenvolvimento Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro). |

## Infraestrutura e operação

| Marco | Evidência e estado |
| --- | --- |
| Aplicação implantada em VM e contêineres | A homologação usa uma VM OCI e contêineres versionados. A [referência para demonstração](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/homologation-v061-quick-guide.md) é a v0.6.1, fonte `2d2cd0b`. |
| Gestão de contêineres | A disponibilidade da plataforma para operação na OCI segue pendente na [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501). |
| Métricas, logs e traces | Há métricas de VM e ensaio local de exportação OTLP. A ingestão de logs e traces da aplicação na OCI e a verificação dos alertas seguem na [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500). |
| Carga básica | O perfil baixo do k6 em pilha isolada na VM executou 63 requisições, com p95 de 42,32 ms e zero falhas. Restam o percurso público e os demais perfis de carga. [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502#issuecomment-7441332496) |
| Recuperação independente | Raíssa restaurou Git, Wiki, banco e aplicação em **6 min 11 s**, dentro da meta de 60 min. Foram confirmados prontidão, login, leitura, gravação fictícia e auditoria. A perda de dados permaneceu indeterminada. [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815#issuecomment-7497325895) |

Os ensaios hospedados de [correções](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/613), [auditoria](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/645) e [foto Google](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/859) aguardam URLs separadas e confirmação dos perfis autorizados.

## Roteiro da demonstração em 09/12/2026

1. Abra a [Home da Wiki](Home) e apresente o processo de portaria,
   a equipe e o recorte de veículos. Use a
   [Visão do Projeto](Visao-do-Projeto) para mostrar o contexto.
2. Na [homologação HTTPS](https://dat.ernandescosta.me/login), mostre a
   versão no rodapé após entrar em uma sessão de teste autorizada.
   Confira acessos em aberto e, com dados fictícios, demonstre entrada,
   saída e histórico. A gestão de contas é do Administrador.
3. No GitHub, compare a [main de referência](https://github.com/ifpebj-ti/controle-acesso-veiculos/commit/85f5ffde)
   com a [release publicada v0.7.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.1)
   e com a versão da demonstração. Os PRs #923, #918 e #920 entraram depois
   da v0.7.1. Mostre os checks do código e da imagem no
   [resumo da esteira](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/48342230371).
4. Explique a recuperação independente de 6 min 11 s e mostre a
   [evidência do ensaio](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815#issuecomment-7497325895).
   A medição de perda de dados segue pendente.
5. Encerre com os próximos passos da
   [continuidade do projeto](Status-do-Projeto#continuidade-após-a-apresentação).
   A régua interna da Unidade 2 se mantém em 80,0%.
