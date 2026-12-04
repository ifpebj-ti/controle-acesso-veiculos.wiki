# Status do Projeto

## Estado conferido em 04/12/2026

| Camada | Evidência |
| --- | --- |
| Código incorporado | `main` em `16b2b46`, incluindo #818 (nulidade) e #826 (`minimatch`). |
| Release estável publicada | [v0.5.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.5.1), com imagens AMD64 e ARM64. |
| Homologação pública | [Login](https://dat.ernandescosta.me/login) respondeu HTTP 200, a API estava saudável e o frontend apresentou o bundle identificado na 0.5.0. |
| Segurança de dependências | Os alertas #11, #13 e #14 foram baixados. As consultas de Dependabot e Code Scanning de 04/12 retornaram zero alertas abertos. |
| Segunda Unidade | Checklist detalhado em revisão no [#817](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/817): 18 atendidos, 14 parciais e 3 pendentes em 35 itens, ou 71,4% ponderados. |

## Frentes em andamento

- **Homologação dos perfis** — [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162). A [#823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823) separa o registro de entrada geral da consulta e da saída para Transporte. O backend candidato está no #825. A validação conjunta com o frontend ainda está pendente.
- **Recuperação em até 60 minutos** — [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815). Git, Wiki e a cópia do PostgreSQL foram restaurados isoladamente. O ensaio com a aplicação inteira levou 24,78 segundos em uma stack local com dados fictícios e imagens já disponíveis. As cópias de Git e Wiki foram renovadas em 04/12. A comprovação do cenário completo requer abertura em destino independente, segundo operador e medição da perda de dados.
- **Visibilidade da operação** — [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500), [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501) e [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502). A OCI tem métricas básicas recentes de CPU/memória. Traces da aplicação, painel protegido e ensaio de carga na OCI continuam pendentes.
- **Recuperação e renovação contínuas** — [#311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311), [#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312) e [#509](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509). Armazenamento protegido com acesso independente, PITR e automação da renovação TLS seguem acompanhados.

## Fontes

- [Histórico completo do status até 30/11](Historico-do-Status-ate-2026-11-30)
- [Changelog](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/CHANGELOG.md)
- [PRs abertos e respectivos checks](https://github.com/ifpebj-ti/controle-acesso-veiculos/pulls)
- [Roteiro operacional e evidências](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/backend-mvp-homologation.md)
