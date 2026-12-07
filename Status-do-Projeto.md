# Status do Projeto

## Estado conferido em 06/12/2026

| Camada | Evidência |
| --- | --- |
| Código incorporado | `main` em `5646987`. O [#852](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/852) corrigiu a manutenção de caches. A simulação do workflow incorporado passou. |
| Release publicada | [v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.6.1), com imagens AMD64 e ARM64 e atestações verificadas. |
| Homologação pública | A VM est? na v0.6.1 desde 01h08 de 06/12 (Fortaleza). A promoção preservou PostgreSQL e as 25 migrations. Passaram 55 verificações HTTPS, incluindo prontidão, login local, sessão e o contrato revisado de erros. [Acompanhamento da operação](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382) |
| Segurança | Na consulta da noite de 06/12, o Dependabot tinha um alerta baixo de dependência de desenvolvimento e o Code Scanning tinha zero alertas abertos. A correção do minimatch est? no [#854](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/854). As verificações HTTPS de CAV-16 e CAV-25 passaram na v0.6.1. |
| Segunda Unidade | 19 atendidos, 14 parciais e 2 pendentes em 35 itens. Na régua que dá meio ponto a cada item parcial, o índice é 74,3%. [Checklist datado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/226244ef992ae9c9e5d77dd0563107852bd9de72/docs/validation/unit-2-checklist-2026-12-01.md) |

## Frentes em andamento

- **Homologação dos perfis** — A restrição de entrada geral para Transporte faz parte da v0.6.0. O ensaio integrado local dos quatro perfis foi registrado na [#823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823). A homologação acompanhada no ambiente público continua na [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162).
- **Correções e contingência** — Os backends estão na release. A interface auditada de correções e a integração da conferência de papel seguem nas issues [#610](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/610) e [#712](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/712).
- **Recuperação em até 60 minutos** — A equipe verificou a restauração local de Git e Wiki e do dump cifrado de corte. A abertura independente da cópia pela segunda operadora e a medição de recuperação integral continuam na [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815).
- **Visibilidade da operação** — Traces, recebimento dos logs da aplicação, painel protegido e medição pelo caminho público seguem nas issues [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500), [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501) e [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).
- **Recuperação e renovação contínuas** — Armazenamento protegido com acesso independente, PITR e renovação automatizada de TLS seguem nas issues [#311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311), [#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312) e [#509](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509).

## Fontes

- [Histórico completo do status até 30/11](Historico-do-Status-ate-2026-11-30)
- [Changelog](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/CHANGELOG.md)
- [PRs abertos e respectivos checks](https://github.com/ifpebj-ti/controle-acesso-veiculos/pulls)
- [Roteiro operacional e evidências](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/backend-mvp-homologation.md)
