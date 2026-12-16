# Evidências da Unidade 2

Referência da Weekly 19, em 09/12/2026. O [checklist técnico de 08/12](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/unit-2-checklist-2026-12-01.md) registra **22 atendidos, 12 parciais e 1 pendente**. O índice interno é de **80%**, atribuindo meio ponto a cada item parcial. O [índice acadêmico](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/academic-delivery-index.md) reúne as fontes dos marcos.

## Fechamento operacional — 14/12/2026, noite

Executado na homologação OCI com a v0.7.4, depois dos ensaios isolados. Todas
as mudanças entraram na main pelos PRs [#1005](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1005), [#1006](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1006),
[#1007](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1007), [#1008](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1008) e [#1009](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1009).

| Ponto do parecer | Evidência | Situação |
| --- | --- | --- |
| Plataforma de gestão de contêineres | **Dockhand** em modo somente leitura, escutando apenas no loopback da VM. O acesso é por túnel SSH no Bastion, com identidade individual. O Docker só é alcançado por um proxy que nega escrita, `exec`, cópia de arquivos e inspeção. Login individual 200, acesso anônimo 401 e nenhuma porta pública. A aplicação não foi reiniciada. O reinício do frontend continua pela CLI restrita. [Evidência](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501#issuecomment-7716658256) · [ADR 0013](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/decisions/0013-read-only-container-panel.md) · [Runbook](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/container-management-panel.md) | Implantado |
| Observabilidade | Traces da API no APM, logs sanitizados no OCI Logging, métricas da VM e da API no Monitoring. Alarmes de CPU e memória. Uma notificação de teste identificada foi entregue (`DeliveredMessagesCount = 1`). O consumo de 24 h foi medido contra a franquia Always Free. [Evidência](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500#issuecomment-7717936860) | Operado |
| Recuperação pontual (PITR) | Arquivamento contínuo de WAL ativo no banco compartilhado: reinício de 8,1 s, dados idênticos, envio a cada 5 min e base física semanal. A restauração isolada a partir do bucket teve **RTO de 18,2 s** e resultado idêntico ao banco no ponto escolhido. RPO ≤ 20 min. Quatro alarmes: atraso, uploader parado, disco e base antiga. [Evidência](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312#issuecomment-7717341118) · [ADR 0014](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/decisions/0014-native-wal-archive-to-oci-object-storage.md) | Operado |
| Renovação TLS | Renovação automática por DNS-01 em operação desde 15/12/2026. Ensaio em staging com certificado de laboratório separado; certificado de staging recusado no listener. Em produção, o listener passou para a versão 3, que vence em 15/03/2027, e a troca apareceu no site em cerca de 3 min. O retorno ao certificado anterior e a volta à versão nova foram testados no site real. Timer diário e alarmes de validade e de falha ativos. [Evidência](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509#issuecomment-7720925909) · [PR #1014](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1014) | Concluído |

Achado de segurança tratado: a auditoria encontrou a senha do PostgreSQL como
valor literal no ambiente do contêiner, herdada de uma criação antiga. O painel
nega a inspeção até a migração para arquivo de segredo.

## Evidências operacionais de 14/12/2026

A homologação executou os ensaios abaixo com a v0.7.3. A configuração do exportador APM e da gestão restrita entrou na main pelos PRs [#951](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/951) e [#955](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/955). Os registros de 9 e 10/12 abaixo foram preservados como fotografias históricas.

| Ponto do parecer | Evidência atual | O que segue em validação |
| --- | --- | --- |
| Carga pública | k6 autenticado por HTTPS com 1, 3 e 5 VUs: 140 requisições com HTTP 200, todas correlacionadas com o WAF. p95 entre 81,51 e 82,50 ms. O máximo observado na VM foi 8,92% de CPU e 17,69% de memória. A fixture foi desativada, e sua sessão foi negada. [Resultados](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502#issuecomment-7711480287) | O ensaio mede uma linha de base controlada. Uma avaliação de capacidade máxima exigiria cenário próprio. |
| Gestão protegida | Política sudo instalada no host. O operador autorizado reiniciou somente o frontend, com recuperação do HTTPS em 6 s. Backend e PostgreSQL mantiveram seus horários de início. Leitor e conta sem grupo tiveram ações impróprias negadas. [Validação](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501#issuecomment-7711229264) | Aceite do acesso por CLI protegido como equivalente, atribuição operacional e rollback por release. |
| Observabilidade | Um evento real e sanitizado da API apareceu no OCI Logging. O domínio APM Always Free recebeu um span de sonda e o Trace Explorer o localizou. [Validação](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500#issuecomment-7711579683) | Ingestão automática do backend, painel e alertas operacionais. |
| Recuperação | Restauração pontual do PostgreSQL em 14 s com backup físico e WAL obtidos do OCI Object Storage. Recuperou os registros anteriores ao alvo e excluiu o posterior. [Validação](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312#issuecomment-7711579034) | Arquivamento contínuo, identidade de serviço permanente, alertas e medição operacional. |
| Backup | Agendamento, upload e entrega de notificação já foram observados. O arranjo com titular único foi registrado. [Agendamento e alerta](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311#issuecomment-7710236291) · [Aceite do arranjo](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311#issuecomment-7710765010) | Concluído. A sonda de QA foi descartada pelo ciclo de vida em 15/12 ([evidência](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311#issuecomment-7755995633)). A retenção real de 35 dias é observada em 18/01/2027 na [#1017](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/1017). |
| TLS | HTTPS público validado. Promoção e retorno ao certificado anterior testados em laboratório com cadeia, hostname, serial e HTTP conferidos. [Validação](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509#issuecomment-7711580425) | DNS-01 automatizado e promoção e rollback no listener OCI. |

### Ensaios complementares de 14/12/2026

- **10.000 requisições de prontidão.** k6 em stack v0.7.3 isolada, PostgreSQL
  fictício e nenhum tráfego público neste ensaio. Com 24 usuários virtuais, a
  etapa final atingiu 231,91 req/s, p95 de 4,39 ms e zero erros. O limite de
  capacidade da aplicação e dos fluxos operacionais ainda exige ensaio próprio.
  [Resultados dos três níveis](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502#issuecomment-7711912662).
- **Acesso de gestão.** Sessão Bastion direta com a identidade local de
  operação validou os comandos restritos e a negação de Docker e shell
  privilegiado. O aceite acadêmico da interface de terminal permanece em
  avaliação. [Identidade e escopo](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501#issuecomment-7712102067).
- **Descarte acelerado.** A sonda no bucket exclusivo de QA ficou elegível
  em 15/12 às 16h40 de Fortaleza. Às 21h15, a OCI já a tinha descartado.
  A retenção do backup real segue com sua verificação em 18/01/2027 (#1017). [Ensaio isolado](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311#issuecomment-7711635650).
### Homologação v0.7.4 e telemetria da aplicação

A [v0.7.4 publicada](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.4)
foi promovida na VM com imagens por digest. Prontidão HTTPS, provedor Google e
login local com refresh, logout e revogação foram verificados. O PostgreSQL
permaneceu no mesmo contêiner. O OCI APM confirmou spans reais da API e o
OCI Logging recebeu eventos da coleta automática sanitizada. Foram
configurados alarmes de CPU e memória. O aceite do canal de notificação
é acompanhado separadamente.
[Evidências operacionais](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500#issuecomment-7715044023).
## Conferência do parecer em 10/12/2026

- **Backlog e LGPD.** A equipe consultou o [quadro privado][project-u2] e atualizou as páginas [Requisitos e Backlog](Requisitos-e-Backlog) e [Segurança e Privacidade](Seguranca-e-Privacidade).
- **Qualidade.** A [análise da main][quality-run-u2] passou em `d7562d7`. A API oficial retornou zero achados abertos; a [régua do GitHub][quality-rule-u2] associa a ausência de achados a Excellent. Em 15/12, após o [#1016](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1016) (`5783e03`), o painel mostrou **Excellent** em Maintainability e Reliability, com 0 achados ([captura](images/code-quality-excellent-2026-12-15.jpg)). Os badges dos workflows foram incorporados pelo [#947](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/947).
- **Segurança.** A consulta autenticada retornou zero alertas abertos de Dependabot e Code Scanning. A auditoria NuGet identificou separadamente a CVE-2026-128145. O [#952](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/952) incorporou a correção na main. Os scans AMD64 e ARM64 passaram no PR. A publicação e a promoção seguem separadas.
- **Cobertura.** As branches de teste atingiram 90,75% de ramos em [autenticação e sessão](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/950) e 90,63% em [cadastro e eventos](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/954). Os demais recortes seguem na [#499](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/499).
- **Operação.** A OCI mostrou métricas da VM e log de serviço, sem domínio APM ou log customizado. Os candidatos [#951](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/951) e [#955](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/955) têm validação local e aguardam a operação protegida. A carga pública segue na [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).

[project-u2]: https://github.com/orgs/ifpebj-ti/projects/43
[quality-run-u2]: https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/48372620029
[quality-rule-u2]: https://docs.github.com/en/enterprise-cloud@latest/code-security/reference/code-quality/metrics-and-ratings

## Engenharia de software

| Marco | Evidência e estado |
| --- | --- |
| Estratégia de testes e manual | [Estratégia](Estrategia-de-Testes), [Manual de Uso](Manual-de-Uso) e [guia da homologação v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/validation/homologation-v061-quick-guide.md). Os roteiros individuais dos quatro perfis passaram na v0.6.1 segundo os relatos registrados. O aceite de operação em pico, passagem de turno e frota segue na [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162). |
| História, PR, testes, pipeline e homologação | A [história #823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823) vincula a regra de entrada de Transporte às mudanças no [frontend #838](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/838) e na [API #825](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/825). Os [checks do #838](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/838/checks) passaram. No [ensaio da v0.6.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162#issuecomment-7495083935), Transporte consultou e encerrou um acesso fictício e confirmou o bloqueio de nova entrada. |
| Maintainability e Reliability | Em 09/12, a API de Code Quality retornou zero achados abertos. Em 15/12, o [painel de qualidade](https://github.com/ifpebj-ti/controle-acesso-veiculos/security/quality) mostrou **Excellent** nas duas métricas, com 0 achados abertos, após o [#1016](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1016). [Captura](images/code-quality-excellent-2026-12-15.jpg). |
| Tags, releases e changelog | A automação de [tag](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/47548694211) e [publicação](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/47548709005) foi exercitada na v0.6.1. A [v0.7.2](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.2) é a última release publicada nesta conferência. A versão observada em homologação é a v0.6.1. |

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
| Aplicação implantada em VM e contêineres | A homologação usa uma VM OCI e contêineres por digest. Desde 14/12/2026 roda a [v0.7.4](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.4), a última release publicada. |
| Gestão de contêineres | Dockhand somente leitura via Bastion, em operação desde 14/12/2026, com a CLI restrita para o reinício do frontend. [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501#issuecomment-7716658256) |
| Métricas, logs e traces | Métricas da VM e da API, logs sanitizados e traces no APM, com alarmes e entrega de notificação comprovada em 14/12/2026. [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500#issuecomment-7717936860) |
| Carga básica | k6 pelo percurso público HTTPS (LB, WAF e TLS): 140 requisições 200, p95 de cerca de 82 ms. Ensaio isolado de 10.000 requisições: p95 de 4,39 ms e zero erros. [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502#issuecomment-7711480287) |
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
3. No GitHub, compare a [main de referência](https://github.com/ifpebj-ti/controle-acesso-veiculos/commit/b0e96a1)
   com a release [v0.7.2](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.2), fonte `29043cf`, e com a versão da demonstração.
   Mostre a [execução de publicação](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/48351807353). Os PRs #929, #930, #933, #934 e #936 entraram depois da tag.
4. Explique a recuperação independente de 6 min 11 s e mostre a
   [evidência do ensaio](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815#issuecomment-7497325895).
   A medição de perda de dados segue pendente.
5. Encerre com os próximos passos da
   [continuidade do projeto](Status-do-Projeto#continuidade-após-a-apresentação).
   A régua interna da Unidade 2 se mantém em 80,0%.

## Resposta ao parecer de dezembro

- A [v0.7.3](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.3) foi publicada em 12/12/2026 a partir de `2f72123`, com frontend e backend em AMD64 e ARM64. A revisão da release passou pelo [#957](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/957). O estado implantado é acompanhado na [#382](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382).
- As [seções de LGPD](Seguranca-e-Privacidade#lgpd-aplicada-ao-controle-de-acesso-veicular) estão na Wiki. O [Projects #43](https://github.com/orgs/ifpebj-ti/projects/43) foi confirmado ativo. Os badges de Code Quality e Code Scanning estão no README e registram o estado da execução.
- Dependabot e Code Scanning retornaram zero alertas abertos em 12/12. Em 15/12, Maintainability e Reliability foram confirmadas como **Excellent** no painel de Code Quality.
- Após os merges #970, #973 e #975, a [CI da main em b30297d](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/48971945659) confirmou **96,66% de linhas e 90,78% de ramificações** no frontend. As seis famílias críticas superaram 90% nas duas métricas: ramificações de 90,75% em autenticação, 90,62% em contas, 90,43% em acessos, 90,05% em frota, 90,62% em cadastro/eventos e 90,45% em relatórios/auditoria. O [#979](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/979) incorporou o gate de 90% por família. A [CI da main em e8bbb35](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/48996506873) executou o gate com sucesso e confirmou os mesmos números.
- O [#971](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/971) registra as consultas locais de logs, métricas e traces sintéticos pelo Grafana. A ingestão na OCI permanece na [#500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500). Gestão de contêineres e k6 público continuam em [#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501) e [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).
- Em PostgreSQL isolado, uma consulta e um dump que compartilharam o mesmo snapshot concordaram após a restauração. A validação do método é local e usa dados fictícios. A perda no exercício independente anterior permanece indeterminada na [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815).

### Verificações operacionais complementares em 12/12/2026

- A imagem publicada v0.7.3 do backend exportou um trace de `/auth/providers` e a métrica de duração da requisição. Os dois sinais foram consultados no Grafana em ambiente local com PostgreSQL fictício. O valor de query sintético não apareceu no trace. [Evidência da #500](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500#issuecomment-7655484913)
- Na VM, a referência do PostgreSQL e o dump usaram o mesmo snapshot. O restore isolado retornou os mesmos quatro campos em 4,04 s, sem perda dentro do ponto testado. O ensaio anterior em destino independente permanece registrado com 6 min 11 s e perda indeterminada. [Evidência da #815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815#issuecomment-7655473912)

### Recuperação fora da OCI em 12/12/2026

A [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815#issuecomment-7656326374)
foi concluída após o restore de um dump recente da VM em um PostgreSQL isolado
fora da OCI. Foram conferidos a integridade do arquivo e os quatro campos de
referência. O trecho de restore do banco levou **4,11 s**. Comparado com o corte
simulado, houve **zero registros faltantes** em acessos e auditoria, em uma
janela medida de **0,262 s**. O ensaio independente anterior preserva seu RTO
de 6 min 11 s e sua perda indeterminada. A recuperação pontual contínua
em produção permanece na [#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312).

### Preparação do backup protegido e do k6

O ensaio local de PITR, com recuperação em 2 s e rejeição de WAL ausente ou
corrompido, entrou na main pelo [#981](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/981).
O perfil baixo do k6 na v0.7.3 isolada passou com 59 requisições, p95 de 14,34 ms
e zero respostas 429 ou falhas HTTP. As métricas p50 e p99 passaram a ser
exportadas após o [#983](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/983).
Esse ensaio ficou restrito ao loopback com PostgreSQL fictício.

Os quatro incrementos abaixo já constam na main `87071a9`. As esteiras
correspondentes passaram em suas respectivas revisões da main:

- O [#985](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/985)
  entrega o download verificado pelo perfil individual de recuperação. O
  [#990](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/990)
  separa os grupos IAM de recuperação, custódia e auditoria. O
  [CI de backup em `ad76c91`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/49027426349)
  passou. Provisionamento e restore do bucket da OCI seguem na
  [#311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311).
- O [#989](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/989)
  automatiza o ensaio PITR. O
  [CI de recuperação em `3a0b493`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/49027458818)
  passou. Arquivamento WAL e alertas no ambiente hospedado seguem na
  [#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312).
- O [#991](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/991)
  verifica p50, p95 e p99 no
  [CI do k6 em `87071a9`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/49027488415).
  O ensaio HTTPS com telemetria de borda segue na
  [#502](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/502).

No candidato [#955](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/955),
um contêiner descartável sem rede utilizou sudo real e um cliente Docker
fictício. O leitor consultou estado e resumo. O operador também reiniciou o
frontend simulado. A política rejeitou uma conta sem grupo, argumentos,
preservação de ambiente, shell e uso direto de Docker. O aceite acadêmico
da alternativa e o ensaio com duas identidades pelo Bastion seguem na
[#501](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/501).

### Backup no Object Storage e laboratório PITR em 13/12/2026

- O [#992](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/992) entrou
  na main em `f7af6008`. O [CI de infraestrutura OCI](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/49123316834)
  passou. O estado Terraform está em um bucket separado, privado e versionado.
- A VM publicou um dump fictício e seu manifesto no bucket de backup com a
  própria identidade. A conta administrativa baixou os objetos, conferiu
  tamanho e SHA-256 e restaurou os dois registros esperados em PostgreSQL
  isolado. O trecho de download e restore levou **8,23 s**. A retenção de
  35 dias bloqueou a exclusão de um objeto fictício. O alarme de ausência
  disparou em um ensaio sintético sem assinantes e foi desativado ao final.
  Ainda faltam o agendamento, a entrega do alerta a um destinatário, a
  observação do descarte após 36 dias e o aceite da operação com um único
  titular da OCI. [Evidência da #311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311#issuecomment-7674185551)
- O [#994](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/994)
  corrigiu o digest no guia do laboratório. A execução com a imagem
  documentada alcançou o ponto de recuperação e rejeitou WAL ausente e
  corrompido. O arquivamento contínuo na hospedagem segue na
  [#312](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/312).
