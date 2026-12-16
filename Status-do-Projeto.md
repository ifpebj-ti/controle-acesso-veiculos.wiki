# Status do Projeto

## Estado conferido em 14/12/2026

- **Homologação:** VM OCI com a [v0.7.4](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.4), a última release publicada. Prontidão HTTPS em 200.
- **Infraestrutura da Unidade 2 em operação:**
  - painel Dockhand somente leitura pelo Bastion ([#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501));
  - métricas, logs, traces e alertas na OCI ([#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500));
  - arquivamento contínuo de WAL com PITR medido ([#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312));
  - backup diário com alerta ([#311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311));
  - renovação TLS automática por DNS-01, com retorno ao certificado anterior testado no site real ([#509](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509));
  - k6 pelo percurso público ([#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502), fechada).
- **Pendente com data:**
  - descarte observado da sonda de retenção (15/12 e 18/01/2027).
- Detalhes e links: [Evidências da Unidade 2](Evidencias-da-Unidade-2).

## Estado conferido em 12/12/2026

- Main em `384208c`, com incrementos de testes de autenticação, eventos, auditoria, contas, frota e acessos.
- Release [v0.7.3](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.3) publicada a partir de `2f72123`, com .NET 10.0.16 e imagens AMD64/ARM64. O estado efetivo da VM é validado na [#382](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382).
- A homologação foi promovida à v0.7.3 em 12/12. Conferidos os digests e o runtime ASP.NET Core 10.0.16, com PostgreSQL preservado, 25 migrations compatíveis e restauração isolada do backup recém-capturado. Login público e prontidão responderam HTTP 200. José confirmou entrada pelo Google e continuidade como Porteiro após uma recarga.
- **Segunda Unidade em 81,4%** na régua técnica de 35 itens, com 23 atendidos, 11 parciais e um pendente. A cobertura crítica passou a atendida após o gate da main.
- Os resultados do parecer, a cobertura nos candidatos e as evidências de Grafana e recuperação estão em [Evidências da Unidade 2](Evidencias-da-Unidade-2#resposta-ao-parecer-de-dezembro).

## Estado conferido em 09/12/2026

| Camada | Evidência |
| --- | --- |
| Código integrado | A main `b0e96a1` inclui [#929](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/929) e [#930](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/930), além da validação da restauração [#933](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/933), dos testes de relatórios [#934](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/934) e da atualização do README [#936](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/936). Esses PRs entraram depois da tag v0.7.2. |
| Release publicada | [v0.7.2](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.2), fonte `29043cf`, publicada em 09/12. A [execução de publicação](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/48351807353) terminou com sucesso. Os manifestos de frontend e backend incluem AMD64 e ARM64. |
| Homologação pública | A última implantação identificada é a v0.6.1, fonte `2d2cd0b`. A prontidão e o endpoint de provedores responderam HTTP 200 em 09/12; o provedor Google retornou habilitado. [Roteiro da versão](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/homologation-v061-quick-guide.md) |
| Segurança | A consulta de 09/12 retornou zero alertas abertos em Dependabot e Code Scanning. O [#923](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/923) corrigiu glibc no código integrado. A promoção da imagem e seu reteste na VM são etapas de operação. |
| Recuperação | Raíssa restaurou Git, Wiki, PostgreSQL e aplicação em **6 min 11 s**, com meta de 60 min. A perda de dados ficou indeterminada por falta de referência de corte comparável. [Evidência do exercício](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815#issuecomment-7497325895) |
| Segunda Unidade | **80,0%** na régua técnica de 35 itens, com 22 atendidos, 12 parciais e 1 pendente. [Evidências e critérios abertos](Evidencias-da-Unidade-2) |

## Correção de segurança incorporada

A main `f388317` inclui [.NET 10.0.16 e as dependências corrigidas](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/952) e os [indicadores de qualidade e segurança do README](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/947). Os scans do backend passaram nas duas arquiteturas. A [proposta v0.7.3](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/957) está em revisão. A v0.7.2 continua como a última publicação e a v0.6.1 como a última implantação confirmada.

## Ensaio local de atualização e retorno

No Docker Linux/AMD64, as imagens publicadas passaram na sequência **v0.6.1 →
v0.7.2 → v0.6.1**. Em cada etapa foram conferidos a página de login, o
arquivo do frontend, a prontidão da API e a resposta do endpoint de provedores.
O mesmo contêiner PostgreSQL e o registro sintético persistiram durante a troca.
O Compose de produção da release foi usado com um overlay local para arquivos
efêmeros protegidos em volumes Linux. A validação cobre infraestrutura local,
com Google desabilitado, sem login autenticado ou migrations. A promoção
e a confirmação na OCI seguem na [#382](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382).

## Continuidade após a apresentação

- **Frota e qualidade:** a composição local dos PRs #918 e #920 passou em
  1.061 testes do frontend e registrou 93,99% de linhas e 85,24% de ramificações.
  A meta do recorte crítico completo continua na
  [#499](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/499).
- **Correções e auditoria:** os PRs
  [#613](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/613) e
  [#645](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/645)
  aguardam o ensaio em candidato HTTPS identificado. A confirmação da foto
  Google requer candidato e callback separados na
  [#859](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/859).
- **Contingência em papel:** o [#921](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/921)
  prepara a consulta da fila, e o
  [#813](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/813)
  prepara o selo de situação. Cadastro de incidente, transcrição, decisão e
  aceite integrado seguem na
  [#712](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/712).
- **Operação da VM:** confirmar ingestão de logs e traces, gestão protegida
  dos contêineres e medição de carga pelo caminho público. Acompanhe
  [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500),
  [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501) e
  [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).
- **Aceite no campus:** os quatro roteiros individuais da v0.6.1 têm
  evidência. Ainda faltam a observação em horário de pico, a passagem de
  turno, o ciclo de frota e a validação com os responsáveis na
  [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162).

## Fotografia histórica de 06/12/2026

| Camada | Evidência |
| --- | --- |
| Código incorporado | `main` em `5646987`. O [#852](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/852) corrigiu a manutenção de caches. A simulação do workflow incorporado passou. |
| Release publicada | [v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.6.1), com imagens AMD64 e ARM64 e atestações verificadas. |
| Homologação pública | A VM está na v0.6.1 desde 01h08 de 06/12 (Fortaleza). A promoção preservou PostgreSQL e as 25 migrations. Passaram 55 verificações HTTPS, incluindo prontidão, login local, sessão e o contrato revisado de erros. [Acompanhamento da operação](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382) |
| Segurança | Na consulta da noite de 06/12, o Dependabot tinha um alerta baixo de dependência de desenvolvimento e o Code Scanning tinha zero alertas abertos. A correção do minimatch está no [#854](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/854). As verificações HTTPS de CAV-16 e CAV-25 passaram na v0.6.1. |
| Segunda Unidade | 19 atendidos, 14 parciais e 2 pendentes em 35 itens. Na régua que dá meio ponto a cada item parcial, o índice é 74,3%. [Checklist datado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/226244ef992ae9c9e5d77dd0563107852bd9de72/docs/validation/unit-2-checklist-2026-12-01.md) |

### Pendências registradas em 06/12/2026

- **Homologação dos perfis** — A restrição de entrada geral para Transporte faz parte da v0.6.0. O ensaio integrado local dos quatro perfis foi registrado na [#823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823). A homologação acompanhada no ambiente público continua na [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162).
- **Correções e contingência** — Os backends estão na release. A interface auditada de correções e a integração da conferência de papel seguem nas issues [#610](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/610) e [#712](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/712).
- **Recuperação em até 60 minutos** — A equipe verificou a restauração local de Git e Wiki e do dump cifrado de corte. A abertura independente da cópia pela segunda operadora e a medição de recuperação integral continuam na [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815).
- **Visibilidade da operação** — Traces, recebimento dos logs da aplicação, painel protegido e medição pelo caminho público seguem nas issues [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500), [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501) e [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).
- **Recuperação e renovação contínuas** — O armazenamento protegido ([#311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311)), o PITR ([#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312)) e a renovação automatizada de TLS ([#509](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509)) foram concluídos em dez/2026. A observação da retenção real de 35 dias segue na [#1017](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/1017), em 18/01/2027.

## Fontes

- [Histórico completo do status até 30/11](Historico-do-Status-ate-2026-11-30)
- [Changelog](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/CHANGELOG.md)
- [PRs abertos e respectivos checks](https://github.com/ifpebj-ti/controle-acesso-veiculos/pulls)
- [Roteiro operacional e evidências](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/backend-mvp-homologation.md)
