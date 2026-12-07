# Status do Projeto

## Estado conferido em 06/12/2026

| Camada | Evid?ncia |
| --- | --- |
| C?digo incorporado | `main` em `5646987`. O [#852](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/852) corrigiu a manuten??o de caches. A simula??o do workflow incorporado passou. |
| Release publicada | [v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.6.1), com imagens AMD64 e ARM64 e atesta??es verificadas. |
| Homologa??o p?blica | A VM est? na v0.6.1 desde 01h08 de 06/12 (Fortaleza). A promo??o preservou PostgreSQL e as 25 migrations. Passaram 55 verifica??es HTTPS, incluindo prontid?o, login local, sess?o e o contrato revisado de erros. [Acompanhamento da opera??o](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382) |
| Seguran?a | Na consulta da noite de 06/12, o Dependabot tinha um alerta baixo de depend?ncia de desenvolvimento e o Code Scanning tinha zero alertas abertos. A corre??o do minimatch est? no [#854](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/854). As verifica??es HTTPS de CAV-16 e CAV-25 passaram na v0.6.1. |
| Segunda Unidade | 19 atendidos, 14 parciais e 2 pendentes em 35 itens. Na r?gua que d? meio ponto a cada item parcial, o ?ndice ? 74,3%. [Checklist datado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/226244ef992ae9c9e5d77dd0563107852bd9de72/docs/validation/unit-2-checklist-2026-12-01.md) |

## Frentes em andamento

- **Homologa??o dos perfis** ? A restri??o de entrada geral para Transporte faz parte da v0.6.0. O ensaio integrado local dos quatro perfis foi registrado na [#823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823). A homologa??o acompanhada no ambiente p?blico continua na [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162).
- **Corre??es e conting?ncia** ? Os backends est?o na release. A interface auditada de corre??es e a integra??o da confer?ncia de papel seguem nas issues [#610](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/610) e [#712](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/712).
- **Recupera??o em at? 60 minutos** ? A equipe verificou a restaura??o local de Git e Wiki e do dump cifrado de corte. A abertura independente da c?pia pela segunda operadora e a medi??o de recupera??o integral continuam na [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815).
- **Visibilidade da opera??o** ? Traces, recebimento dos logs da aplica??o, painel protegido e medi??o pelo caminho p?blico seguem nas issues [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500), [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501) e [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).
- **Recupera??o e renova??o cont?nuas** ? Armazenamento protegido com acesso independente, PITR e renova??o automatizada de TLS seguem nas issues [#311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311), [#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312) e [#509](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509).

## Fontes

- [Histórico completo do status até 30/11](Historico-do-Status-ate-2026-11-30)
- [Changelog](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/CHANGELOG.md)
- [PRs abertos e respectivos checks](https://github.com/ifpebj-ti/controle-acesso-veiculos/pulls)
- [Roteiro operacional e evidências](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/backend-mvp-homologation.md)
