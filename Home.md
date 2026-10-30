# 🚗 Controle de Acesso de Veículos

### 📍 Bem-vindo(a) à Wiki do Projeto Integrador — Controle de Acesso de Veículos

## Sobre o projeto

Sistema para registrar, acompanhar e auditar o acesso de veículos ao IFPE, apoiando:
- o setor de transporte,
- os porteiros,
- os guardas da instituição

na organização dos registros e na segurança do campus.

Esta wiki centraliza toda a documentação do projeto integrador: visão, requisitos, arquitetura, segurança, operação, testes e status das sprints.

> **Estado em 30/10/2026:** o MVP técnico está integrado na `main`, com frontend,
> API .NET 10, PostgreSQL, 16 migrations e fluxos autenticados para acesso geral,
> frota, motoristas, eventos, resumo diário, contas e auditoria. A autenticação
> possui access token curto, renovação por cookie protegido, rotação, revogação,
> CSRF e logout. O ciclo de contas agora gera credenciais temporárias aleatórias,
> expiráveis e de uso único, obriga o titular a criar sua senha permanente antes
> das operações e permite redefinição administrativa auditada com revogação das
> sessões anteriores. A matriz de perfis continua aplicada no servidor: somente
> o Administrador mantém autorizações de eventos, enquanto os quatro perfis
> preservam a consulta necessária. O encerramento excepcional permite regularizar
> uma saída não registrada sem inventar horário e mantém motivo, responsável e
> auditoria. A sessão do tablet é encerrada após 15 minutos sem atividade humana
> ou ao atingir o limite absoluto de 12 horas; eventos técnicos em segundo plano
> não prolongam o acesso. O key ring que protege cookies e tokens antifalsificação
> persiste em armazenamento compartilhável, é criptografado com certificado X.509
> externo e sobrevive à substituição da API; a gestão definitiva desse
> armazenamento e dos segredos permanece em evolução. A suíte validada na
> integração reúne 262 testes de
> backend e 562 de frontend em 54 arquivos, além das
> verificações de acessibilidade e dos checks de CI.
> O frontend possui um [contrato de tokens semânticos](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/development/frontend-design-tokens.md)
> com regressões automatizadas de contraste para valores claros e escuros. Os
> valores escuros são apenas uma fundação técnica: nenhum seletor de tema está
> ativo. As páginas autenticadas passaram a ser carregadas sob demanda, reduzindo
> o JavaScript inicial sem elevar o limite de aviso do Vite.
> A modernização visual foi incorporada nas superfícies de autenticação,
> navegação, operação, supervisão e administração pelos PRs #419, #420 e #426.
> Ela preserva contratos, permissões e fluxos existentes, utiliza componentes e
> tokens semânticos compartilhados e mantém acessibilidade automatizada. O tema
> escuro ainda não foi ativado e a aceitação institucional continua separada da
> integração técnica.
> O resumo administrativo usa apenas agregados reais fornecidos pela API: fluxo
> horário, categorias de acesso, tipos de veículo e série de 14 dias. Respostas
> vazias permanecem vazias, sem números fictícios, nomes, placas ou documentos.
> Para desenvolvimento e QA, a API também publica o contrato em
> `/openapi/v1.json` e a interface Swagger em `/swagger`, ambos restritos ao
> ambiente `Development`; essa exploração manual não substitui testes
> automatizados, autorização no servidor ou homologação institucional.
> O ensaio local de recuperação gera manifesto SHA-256 para cada dump, verifica
> sua integridade antes da restauração isolada e rejeita cópias adulteradas na
> CI. O PR #313 definiu cinco anos para registros e papel, 90 dias para logs,
> 35 dias para backups, RPO-alvo de uma hora e RTO-alvo de quatro horas. Object
> Storage privado, Vault, instance principal e separação IAM estão aprovados no
> desenho. O PR #381 incorporou uma baseline Terraform revisável para esses
> recursos; o provisionamento e o exercício de recuperação permanecem pendentes.
> A [ADR 0004](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/decisions/0004-oci-homologation-topology.md),
> incorporada pelo [PR #392](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/392),
> orientou a implantação reversível de homologação. O ambiente técnico está
> provisionado com VM Ubuntu privada, acesso público somente pelo OCI Load
> Balancer HTTPS protegido pelo WAF e administração temporária pelo OCI Bastion.
> PostgreSQL, backend, Docker e interfaces internas não estão publicados.
> O [preflight da homologação OCI](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/oci-homologation-preflight.md),
> incorporado pelo [PR #395](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/395),
> organizou a consulta somente leitura e separou essa verificação de `terraform
> plan` e `terraform apply`. Os gates foram respeitados no provisionamento; as
> evidências públicas não incluem endereços, OCIDs, credenciais ou dados da conta.
>
> A cadeia de entrega constrói e analisa imagens de backend e frontend para
> `linux/amd64` e `linux/arm64`, publica manifestos no GHCR e registra proveniência
> e SBOMs assinados no GitHub Artifact Attestations. A [release técnica `v0.4.0`](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.4.0)
> foi publicada a partir do commit `7c0619e`, com tags semânticas verificadas no
> GHCR, smoke test integrado e baseline passiva do OWASP ZAP aprovados na
> [execução `39887192955`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/39887192955).
> Pushes comuns na `main` continuam sendo validados, mas somente tags de release
> revisadas publicam novas imagens nos packages principais. Desde a Issue #325,
> as atestações não são duplicadas como versões OCI `sha256-...` no GHCR.
> Caches efêmeros de Pull Requests encerrados são removidos automaticamente, e
> os builds consultam as imagens-base atuais antes de reutilizar cache. O backend
> também aplica correções OpenSSL já publicadas quando a base oficial ainda não
> foi reconstruída, mantendo o bloqueio do Trivy para falhas altas corrigíveis.
> O ZAP cobre somente a superfície pública e não substitui teste
> autenticado ou pentest. Por decisão arquitetural registrada na Issue #219, o
> projeto usa GitHub Code Quality e os controles nativos existentes, sem depender
> do SonarQube Cloud.
>
> Integração técnica não significa aprovação institucional ou prontidão para
> produção. A recuperação de acesso do MVP foi definida na Issue #220: dois
> Administradores funcionais entregam diretamente ao titular a credencial
> temporária gerada pelo servidor. A homologação observada desse procedimento e
> dos quatro perfis permanece na Issue #162. A Issue #30 continua aberta para a
> revisão arquivística, backup externo, PITR e exercício de contingência; as
> implementações estão rastreadas nas Issues #311 e #312.
> O [protocolo de piloto acompanhado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/guided-operational-pilot.md),
> incorporado pelo PR #389, separa treinamento com usuários reais, observação em
> paralelo, piloto operacional controlado e produção. Ele não autoriza dados
> reais nem substituição das planilhas: o avanço depende dos gates das Issues
> #30, #162, #311, #382 e #388.
> A homologação responde por hostname temporário com certificado publicamente
> confiável, Load Balancer HTTPS e WAF. Renovação automática do certificado,
> backup externo, monitoramento operado, Google OIDC e o deploy institucional de
> produção continuam pendentes. A matriz consolidada da Unidade 2 registra
> **8 itens atendidos, 6 parciais e 3 pendentes**, equivalentes a **64,7% ±5
> pontos percentuais** na fotografia de 26/10/2026. Consulte o
> [Status do Projeto](Status-do-Projeto) para distinguir entregas concluídas,
> hipóteses em validação e itens planejados.
>
> Em 28/10/2026, `dat.ernandescosta.me` foi validado como hostname temporário
> da homologação. A API mantém `AllowedHosts` explícito, permanece sem porta
> pública e reconhece o HTTPS original somente através do proxy da rede privada.
> Readiness, login fictício, CSRF, renovação e logout responderam com sucesso;
> os cookies protegidos preservaram `Secure` e, no refresh, `HttpOnly`. A rota
> `/signin-google` possui encaminhamento implementado na `main`, ainda aguardando
> a próxima promoção da imagem; Google OIDC continua
> desabilitado no runtime atual. Em 30/10/2026, cliente OAuth web e consentimento
> externo foram cadastrados; a configuração externa pronta não substitui o
> ensaio real nem a promoção de uma imagem compatível. A base
> do WAF está provisionada; rate limiting de borda, logs operados, falsos
> positivos e testes autenticados continuam pendentes na Issue #468.
>
> O PR #527 diferencia a release `0.4.0` implantada dos commits posteriores da
> `main`. A homologação usa uma configuração temporária de proxy para o HTTPS;
> a próxima release deve incorporar essa correção, remover a montagem temporária
> e validar a migração dos segredos para arquivos protegidos. O
> [guia versionado de implantação](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/versioned-container-deployment.md#primeira-promoção-após-os-ajustes-de-https)
> descreve a promoção e o rollback. Merge e publicação de código não atualizam
> automaticamente a VM.

> A [matriz de evidências da Unidade 1](Status-do-Projeto#evidências-da-unidade-1)
> relaciona cada entrega acadêmica ao documento, código ou workflow que permite
> verificá-la.

---

## 👥 Equipe do projeto

| Nome | Função | Responsabilidades |
|------|--------|-------------------|
| **Raíssa Beatriz** | Front-end / UX/UI e DevOps / Infra / QA | Desenvolvimento da interface, organização da experiência do usuário, apoio na infraestrutura, automação de processos, testes e validação das entregas. |
| **José Ernandes** | Back-end / DB e DevOps / Infra / QA | Desenvolvimento da API, modelagem e integração com o banco de dados, apoio na infraestrutura, automação de processos, testes e validação das entregas. |

---

## 📄 Documentação

### Projeto

- [Visão do Projeto](Visao-do-Projeto)
- [Processo Atual da Portaria](Processo-Atual-da-Portaria)
- [Ata da Reunião com o Setor de Transporte](Ata-da-Reunião-com-o-Setor-de-Transporte)
- [Status do Projeto](Status-do-Projeto)
- [Requisitos e Backlog](Requisitos-e-Backlog)
- [MVP e Fluxo Digital](MVP-e-Fluxo-Digital)
- [Regras de Negócio](Regras-de-Negócio)
- [Instruções compartilhadas para agentes](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/AGENTS.md)
- [Instruções de frontend, UX e acessibilidade](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/src/frontend/AGENTS.md)


### Produto

- [Análise de Concorrência](Analise-de-Concorrencia)

### Arquitetura

- [Arquitetura de Software — arc42](Arquitetura-de-Software)
- [Modelo de Dados](Modelo-de-Dados)
- [Decisão de Stack Tecnológica](Decisão-de-Stack-Tecnológica)
- [Matriz de Ferramentas Técnicas](Matriz-de-Ferramentas-Técnicas)

### Segurança

- [Modelagem de Ameaças](Modelagem-de-Ameaças)
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro)
- [Segurança e Privacidade](Seguranca-e-Privacidade)

### Operação

- [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao)
- [Manual de Uso — produto em construção](Manual-de-Uso)
- [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade)
- [Observabilidade](Observabilidade)

### Qualidade

- [Estratégia de Testes](Estrategia-de-Testes)
- [Piloto operacional acompanhado — runbook versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/guided-operational-pilot.md)

### Incrementos de 30/10/2026

Os PRs #531, #533 e #535 removeram a demonstração sem uso do frontend, prepararam
a configuração opcional Google por arquivo e alinharam a contingência aos quatro
perfis. O cliente OAuth foi cadastrado; login real, frontend candidato e promoção
da próxima imagem continuam pendentes. A VM permanece na release `0.4.0`.
Consulte [Status do Projeto](Status-do-Projeto#atualização-de-30102026--prs-531-533-e-535).
Rastreabilidade: Issue #536; nenhum aceite institucional novo foi declarado.
