# Guia de Execução, Configuração, Deploy e Operação

## Atalhos de operação

| Tarefa | Procedimento |
| --- | --- |
| Subir e configurar | Siga o [início rápido com Docker](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/README.md#início-rápido-com-docker) para o ambiente local. Na homologação, siga o [guia de implantação versionada](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/operations/versioned-container-deployment.md) e confira a versão e os digests. |
| Popular para demonstração | Use o [guia de dados fictícios](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/infrastructure/demo/README.md) no ambiente indicado pelo guia. |
| Verificar e consultar logs | Use `docker compose ps` e `docker compose logs --tail=100` com os mesmos arquivos da stack. Confira o [login](https://dat.ernandescosta.me/login) e a [prontidão](https://dat.ernandescosta.me/api/health/ready) na homologação. |
| Reiniciar um serviço | Na stack e no ambiente autorizados, use `docker compose restart <serviço>`. Confira novamente `docker compose ps` e a prontidão. Se precisar trocar imagem ou configuração, siga o procedimento de implantação. |
| Diagnosticar e reverter | Se um serviço estiver indisponível, confirme containers, logs e prontidão antes de concluir a causa. Para reverter uma promoção, siga [Atualização e rollback](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/0d610f6/docs/operations/versioned-container-deployment.md#atualização-e-rollback). Para restauração, consulte [Backup e continuidade](Retencao-Backup-e-Continuidade). |
| Painel de contêineres (homologação) | Abra uma sessão individual no Bastion e um túnel para `127.0.0.1:3900`. Entre no Dockhand com a sua conta. O painel é somente leitura. Para reiniciar o frontend, use `cav-container-restart-frontend`. [Runbook do painel](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/container-management-panel.md) · [CLI restrita](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/container-management.md) |
| Métricas, logs, traces e alertas | OCI Console › Management Dashboards: painel **DAT homologação - sinais operacionais**, APM Trace Explorer e Logging (`cav_hml_api_http`). [Guia de observabilidade](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/observability.md) |
| Backup e recuperação pontual | O backup lógico roda diariamente e o WAL é enviado a cada 5 minutos. Para restaurar até um ponto, siga o [runbook do WAL](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/postgresql-wal-archive.md). Em banco ocioso, prefira o alvo por LSN. |
| Renovação do certificado | [Renovação DNS-01](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/tls-certificate-renewal.md), com staging primeiro e rollback por versão do certificado. |

## Ponto de partida em 02/12/2026

A [v0.5.1 publicada](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.5.1)
é a referência de instalação disponível no registro de releases. A versão
observada na VM e as pendências de promoção estão no [Estado do Projeto](Status-do-Projeto).
Para recuperar a homologação, use o [guia de deploy versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/versioned-container-deployment.md)
e acompanhe o ensaio na [#815](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/815).
Os procedimentos abaixo preservam snapshots anteriores.


## Estado de referência em 18/11/2026

A release 0.5.0 foi publicada e promovida em 18/11, fonte eaccd72, com imagens
GHCR fixadas por digest e 23 migrations. Backup restaurado, SQL transacional,
46 verificações HTTPS e controles HTTP do frontend passaram. PostgreSQL,
segredos e chaveiro foram preservados. A montagem Nginx antiga foi retirada;
a configuração publicada passou a valer. Acesso temporário Bastion encerrado.

Novos commits na main não atualizam automaticamente a VM. O fluxo revisado
prepara changelog e PR, depois cria tag imutável e publica imagens condicionadas
aos gates. Correções compatíveis seguintes podem usar 0.5.1, 0.5.2 e posteriores.

Consulte [Status do Projeto](Status-do-Projeto) e o
[registro da promoção](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/release-050-rollout-2026-11-18.md).

Os trechos datados abaixo conservam o levantamento e as evidências históricas.

> **Atualização de 10/11/2026 — #658:** backend `2689402` promovido pela #657,
> frontend `7dd02a6` preservado; não são imagens de uma nova release estável.
> Fonte, arquivo e ID da imagem foram conferidos, com scan/SBOM e rollback.
> Configuração efetiva de Google, segredo e chaveiro foi preservada. O backup
> foi restaurado em banco temporário no mesmo host; não é backup externo.
> Nenhuma migration foi aplicada. Instruções e fotografias antigas abaixo devem
> ser lidas com sua data. [Estado atual](Status-do-Projeto).

> **Revisão de 31/10/2026 — Issue #545:** Main ad54c41 e imagens implantadas 0.4.0 são estados distintos. Há 20 migrations no código; a auditoria não executou deploy nem migration na VM. Use os comandos canônicos do README e runbooks versionados; blocos explicitamente previstos/históricos não são receitas de produção.
> Estado consolidado e fontes: [Status do Projeto](Status-do-Projeto) e
> [Auditoria da Wiki](Auditoria-da-Wiki-2026-10-31).

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.32<br>
**Status:** Execução local, containers, release técnica no GHCR e homologação OCI documentados; produção institucional pendente<br>
**Data de referência:** 31 de outubro de 2026<br>
**Issue relacionada:** #13 — Criar guia de execução, configuração, deploy e operação  
**Documentos relacionados:** MVP e Fluxo Digital; Requisitos e Backlog; Modelo de Dados; Arquitetura de Software — arc42; Segurança e Privacidade; Estratégia de Testes; Decisão de Stack Tecnológica<br>

---

## Estado técnico conferido — 31 de outubro de 2026

A main possui 20 migrations e a CI backend 41217458021 aprovou 368 testes
no SHA a82c75e, incluindo integração PostgreSQL. Na main ad54c41, a suíte
frontend local sequencial aprovou 572 testes em 54 arquivos. A aplicação integrada possui frontend
funcional, API e PostgreSQL em containers no ambiente local e na homologação. O
endpoint demonstrativo `/weatherforecast` foi removido; validações técnicas
devem utilizar os health checks e endpoints reais do produto.

O backend implementa access token curto e sessão renovável no servidor por
refresh token opaco em cookie `HttpOnly`, com rotação, revogação, CSRF e logout.
O frontend integra esse ciclo sem persistir tokens no armazenamento do navegador,
restaura sessões válidas, limita cada repetição após renovação e coordena o
encerramento entre abas. A atividade humana renova o período local; após 15
minutos sem interação a interface encerra a sessão, enquanto o servidor mantém
o limite absoluto de 12 horas. Processos em segundo plano não reiniciam esses
limites. O Nginx aplica CSP e
cabeçalhos defensivos no ambiente local, mas isso não substitui HTTPS, gestão de
segredos e validação no ambiente institucional.

O key ring do ASP.NET Core Data Protection é persistido em volume durável
compartilhável e seus XML são protegidos por certificado X.509 externo. O
Compose local monta certificado e senha como segredos somente leitura; o Compose
de produção exige volume externo e falha de forma fechada sem a configuração. O
ensaio automatizado substitui o contêiner da API e confirma que um token
antifalsificação anterior continua válido. Na homologação OCI, o armazenamento
persistente e os segredos montados permitem operar a stack; a gestão definitiva
por serviço de segredos e o backup externo permanecem pendentes na Issue #311.

O PR #518 retirou a senha do PostgreSQL, a connection string, a chave JWT e o
segredo Google OIDC das variáveis de ambiente do Compose de produção. Backend e
PostgreSQL passam a consumir arquivos montados somente leitura; configuração
direta continua disponível apenas para desenvolvimento e testes explícitos. A
API falha de forma fechada quando o arquivo está ausente, vazio, excede o limite,
é link simbólico ou possui metadados Unix inseguros, sem registrar seu conteúdo.
Treze testes focados, a CI Linux e um ensaio descartável comprovaram precedência,
ausência de vazamento, rotação e rollback. Isso reduz exposição operacional, mas
não transforma arquivos do Compose em cofre gerenciado nem conclui a gestão
institucional de segredos.

O PR #491 habilitou a VM privada a consumir apenas suas próprias execuções do
OCI Run Command por Dynamic Group e política IAM restrita ao compartimento e à
instância alvo. O canal foi comprovado após a propagação da identidade, mas seu
usuário isolado `ocarun` não possui `sudo`, acesso ao Docker nem leitura dos
arquivos protegidos. Diagnósticos não privilegiados podem usar Run Command;
alterações da stack e dos segredos continuam exigindo operador individual em
sessão temporária do OCI Bastion. Não se deve ampliar o usuário do agente apenas
para tornar a manutenção mais conveniente.

Produção, backup externo protegido, collector, alertas, comprovação de RPO/RTO e
exercício de contingência continuam pendentes. As seções datadas abaixo preservam o histórico
dos incrementos e não devem ser interpretadas isoladamente como o estado atual.

## Baseline DAST passiva com OWASP ZAP — 16 de setembro de 2026

A Issue #227, concluída pelo PR #228, integrou o OWASP ZAP ao smoke test do
workflow `CI - Containers`. Depois de PostgreSQL, API e frontend ficarem
saudáveis, o scanner acessa somente `http://frontend:8080` dentro da rede
descartável do Compose, executa spider tradicional e análise passiva e preserva
relatórios HTML, JSON e Markdown por 14 dias.

Uma [amostra sanitizada e versionada dos relatórios](https://github.com/ifpebj-ti/controle-acesso-veiculos/tree/main/docs/security/evidence/zap-baseline-2026-09-16)
preserva a evidência histórica da execução bem-sucedida
[`35054736853`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/35054736853),
realizada em 16 de setembro de 2026 sobre o commit `e7d6f37`. Naquela execução,
o baseline registrou 0 alertas altos, 0 médios, 1 baixo e 3 informativos. Esses
resultados descrevem apenas aquela análise passiva, não autenticada e restrita à
superfície pública da stack descartável; não representam o estado atual, um
teste autenticado, um pentest ou aprovação para produção.

A imagem oficial ZAP 2.17.0 está fixada por digest e executa sem capacidades
Linux adicionais. A política versionada em
`infrastructure/security/zap-baseline.conf` reprova achados classificados como
`FAIL`, registra hipóteses e informações como `WARN` e também falha quando o
scanner ou seus relatórios não são confiáveis. `WARN` não significa aprovação
automática: precisa ser revisado no artefato do workflow.

O baseline atual é passivo e não autenticado. Ele verifica a superfície pública
e os cabeçalhos entregues pelo Nginx, mas não substitui revisão de código,
Dependency Review, Trivy, SBOM, testes autenticados, HTTPS nem pentest autorizado
no ambiente de destino. A Issue #219 registrou a decisão de utilizar GitHub Code
Quality e os controles nativos existentes, sem depender do SonarQube Cloud.

Fonte técnica: [`docs/security/dynamic-application-security-testing.md`](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/dynamic-application-security-testing.md).

## Validação automatizada dos dados de demonstração — 31 de agosto de 2026

A Issue #112, concluída pela PR #113, adicionou o workflow `CI - Demo data`.
Quando backend, Compose ou inicializador mudam, a CI cria credenciais efêmeras,
constrói a imagem backend, inicia PostgreSQL em porta aleatória, aplica todas as
migrations, provisiona o Administrador e executa duas vezes os cenários
fictícios. Resultados observáveis diferentes fazem o job falhar.

O job possui somente `contents: read`, não publica imagem ou banco e remove
containers, rede e volume mesmo após falha. Seu sucesso comprova repetibilidade
técnica no Linux; não comprova usabilidade nem aceitação pelo cliente.

## Conexão PostgreSQL local sem GSSAPI — 31 de agosto de 2026

A Issue #110, concluída pela PR #111, registrou que o Npgsql 10 tenta por padrão
negociar criptografia de sessão GSSAPI. Em ambientes Linux locais sem Kerberos,
o runtime podia escrever um aviso de biblioteca ausente antes de o Npgsql fazer
o fallback e conectar normalmente por usuário e senha.

O Compose e o `appsettings.Development.json` agora definem
`GSS Encryption Mode=Disable` exclusivamente nos exemplos locais. A decisão
remove o ruído sem instalar pacotes Kerberos desnecessários na imagem e sem
alterar a autenticação PostgreSQL existente.

Essa opção não fornece criptografia de transporte. Homologação e produção devem
escolher explicitamente `SSL Mode=VerifyFull`, com cadeia de certificados
confiável, ou GSSAPI/Kerberos quando houver infraestrutura institucional para
isso. A configuração local não deve ser copiada automaticamente para produção.

## Dados fictícios para demonstração — 31 de agosto de 2026

A Issue #108, concluída pela PR #109, adicionou um inicializador repetível para
demonstração local do MVP. Ele usa somente os endpoints autenticados da API,
aceita endereços de loopback e não contém credenciais nem dados pessoais reais.

Com a API saudável e o Administrador local provisionado:

```powershell
./infrastructure/demo/Initialize-DemoData.ps1
```

O operador informa a credencial administrativa e três senhas temporárias
distintas por prompts protegidos. O conjunto inclui contas de Porteiro,
Vigilante e Setor de Transporte, acessos gerais aberto e encerrado, frota e
motorista institucionais, usos aberto e concluído e autorização de evento. Uma
segunda execução com as mesmas senhas comprova que os cenários não são
duplicados. O banco deve ser exclusivamente local e descartável; o procedimento
não substitui homologação com usuários nem autoriza dados institucionais.

Consulte o
[`infrastructure/demo/README.md`](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/infrastructure/demo/README.md)
para pré-requisitos, proteções e limpeza.

## Atualização de registry — 31 de agosto de 2026

A Issue #90, concluída pela PR #91, adicionou publicação automática no GitHub
Container Registry. O workflow mantém build e scan sem publicação em Pull
Requests. A política foi endurecida pela Issue #318: pushes na `main` também são
apenas validação, e somente tags Git revisadas no formato `vMAJOR.MINOR.PATCH`
liberam um job com `packages: write`. Esse job reconstrói as imagens, executa
novamente o Trivy e autentica com o `GITHUB_TOKEN` efêmero para realizar o push.

Imagens disponíveis:

```text
ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend
ghcr.io/ifpebj-ti/controle-acesso-veiculos-frontend
```

### Manutenção de caches e imagens-base — 30 de setembro de 2026

Quando uma Pull Request é encerrada, o workflow de manutenção remove somente os
caches associados à referência efêmera `refs/pull/<número>/merge`. Os caches da
`main` e de outras referências não são atingidos. Isso reduz armazenamento
obsoleto sem transformar a limpeza em uma operação ampla sobre o repositório.

Os builds de validação e release consultam as tags atuais das imagens-base antes
de reutilizar o cache do BuildKit. Se uma correção Ubuntu já estiver disponível,
mas a imagem oficial do runtime .NET ainda não tiver sido reconstruída, a etapa
final do backend atualiza somente `openssl` e `libssl3t64` e remove os metadados
do APT. O Trivy continua bloqueando vulnerabilidades altas corrigíveis; nenhuma
exceção foi criada para contornar o scan. Essa política fortalece a cadeia de
entrega, mas não substitui atualização de versões, revisão nem monitoramento.

### Publicação multi-arquitetura verificada — 15 de setembro de 2026

A Issue #218, concluída pelo PR #224, passou a validar e publicar backend e
frontend para `linux/amd64` e `linux/arm64`. Cada variante é construída,
analisada e recebe um SBOM SPDX 2.3 antes do envio. O workflow rejeita toda
vulnerabilidade crítica, inclusive sem correção publicada; vulnerabilidades
altas são sempre reportadas e bloqueiam a publicação quando possuem correção.

Somente depois da aprovação das quatro variantes e do smoke test integrado, uma
tag de release publica referências imutáveis por arquitetura, cria um manifesto
com exatamente as duas plataformas, registra as atestações no GitHub Artifact
Attestations e aplica a versão semântica ao mesmo digest. Pull Requests e pushes
comuns na `main` continuam sem permissão de publicação.

Inspeção do manifesto:

```bash
docker buildx imagetools inspect \
  ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.4.0

docker buildx imagetools inspect \
  ghcr.io/ifpebj-ti/controle-acesso-veiculos-frontend:0.4.0
```

Na execução de release `39887192955`, associada ao commit `7c0619e`, foram
verificados externamente:

```text
backend  sha256:c14ec8fe6b6c6719755924ec687b69dabbc486bdeb25d3d1cf3d87558a808c48
frontend sha256:c39240dcff6ad9d9db157118099dc7b18ece0dcfabf59420f1838408c50ee620
```

Cada digest final possui uma atestação SLSA de proveniência e duas atestações
SPDX 2.3, uma para cada arquitetura, mantidas no serviço GitHub Artifact
Attestations. Scan, SBOM e proveniência reduzem riscos da cadeia de entrega, mas
não substituem política de admissão, monitoramento, segredos, HTTPS ou homologação
do ambiente institucional.

As tags `sha-<commit>` identificam a revisão exata de uma release. Tags antigas
de `main` permanecem como histórico, mas não são atualizadas pela política atual.
Para `v0.4.0`, as referências imutáveis são:

```text
backend  sha-7c0619e6cb1abe226b78e26a6be2f11a607facea
frontend sha-7c0619e6cb1abe226b78e26a6be2f11a607facea
```

Exemplo:

```bash
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.4.0
```

Pacotes privados exigem autenticação com `read:packages`. A visibilidade pública
deve ser decidida e configurada por um responsável da organização. Registry não
é ambiente de execução: HTTPS institucional, observabilidade, backups protegidos,
promoção, rollback e operação continuam necessários em cada ambiente.

### Release técnica atual 0.4.0 — 23 de outubro de 2026

A tag anotada `v0.4.0` aponta para o commit revisado `7c0619e`. A execução
[`39887192955`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/39887192955)
validou os containers, o smoke test e o ZAP antes de publicar as variantes, os
manifests e as tags no GHCR e registrar proveniência e SBOMs no GitHub Artifact
Attestations. Para consumo operacional:

```bash
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.4.0
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-frontend:0.4.0
```

Os aliases semânticos resolvem para manifests com `linux/amd64` e `linux/arm64`:

```text
backend  sha256:c14ec8fe6b6c6719755924ec687b69dabbc486bdeb25d3d1cf3d87558a808c48
frontend sha256:c39240dcff6ad9d9db157118099dc7b18ece0dcfabf59420f1838408c50ee620
```

A release está implantada no ambiente técnico de homologação. Isso não autoriza
produção institucional nem uso de dados reais.

### Release técnica histórica 0.3.0 — 29 de setembro de 2026

A tag anotada `v0.3.0` aponta para o commit revisado `be49b67`. A execução
[`36647783284`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/36647783284)
validou os containers, o smoke test e o ZAP antes de publicar as quatro variantes,
os manifests e as tags no GHCR e registrar a proveniência e dois SBOMs por imagem
no GitHub Artifact Attestations. Para consumo operacional:

```bash
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.3.0
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-frontend:0.3.0
```

Os aliases semânticos resolvem para estes manifests com exatamente
`linux/amd64` e `linux/arm64`:

```text
backend  sha256:5c620d3c6609144c8cc0f53c1505dd3c2414d206aa29d69f96b6ab64b24d31b0
frontend sha256:cd9ed896b47327a6ca71f191284e71988411ffc608b3d1e634d1a9df01b8ddc1
```

Os packages principais recebem novas imagens somente a partir de tags SemVer
revisadas. Pushes na `main` executam validação, mas não publicam snapshots. A
[GitHub Release](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.3.0)
é adequada a demonstração e avaliação técnica; não autoriza produção institucional.

### Release técnica histórica 0.2.0 — 21 de setembro de 2026

A primeira release técnica versionada foi publicada a partir da tag anotada
`v0.2.0`, no commit de `main` `149c3c4`. As imagens podem ser obtidas por uma tag
legível e estável para essa versão:

```bash
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.2.0
docker pull ghcr.io/ifpebj-ti/controle-acesso-veiculos-frontend:0.2.0
```

A [execução `35556008849`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/35556008849)
confirmou build, scans, SBOMs, smoke test, OWASP ZAP, publicação e atestações. Os
aliases `0.2.0` apontam exatamente para estes
manifestos multi-arquitetura:

```text
backend  sha256:6525113e3ae9132f4082d464cc564a393902d1d7a559a5b2b2469044261e2d97
frontend sha256:9bc8293dc0bbbf9bd83d46981dca0c33e6ecb4bf1835bf7a7fb5a1cbf7e4f8bd
```

Para ambientes que exigem reprodutibilidade máxima, deve-se fixar a imagem pelo
digest, não apenas pela tag. A [GitHub Release](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.2.0)
registra as limitações conhecidas. A versão é adequada a demonstração e
avaliação técnica; não autoriza uso institucional em produção.

O GHCR também mantém referências técnicas `sha-<commit>` e tags por arquitetura
das imagens efetivamente analisadas. As atestações assinadas permanecem no
GitHub Artifact Attestations e não criam versões OCI `sha256-...` nos packages.
Para executar uma release, use a mesma versão semântica nos dois serviços ou os
digests imutáveis das notas da versão.

## Proveniência verificável das imagens — 31 de agosto de 2026

A Issue #104, concluída pela PR #105, adicionou atestações de proveniência SLSA
v1 para cada imagem publicada. O job resolve o digest imutável depois do push,
valida seu formato e solicita uma atestação vinculada ao nome e ao digest. As
permissões `attestations: write` e `id-token: write` existem apenas no job de
publicação da release. Depois do PR #231, somente o job que monta e atesta o
manifesto também recebe `artifact-metadata: write`, permissão utilizada pela
action oficial para registrar onde a imagem atestada está armazenada. Jobs de
Pull Request, build, scan e publicação por arquitetura não recebem essa
capacidade. Desde a Issue #318, somente tags SemVer revisadas publicam e atestam
os manifests principais; pushes na `main` permanecem apenas como validação. A
Issue #325 manteve essas evidências no serviço GitHub Artifact Attestations e
removeu sua duplicação como referrers OCI no GHCR.

Verificação recomendada, exigindo também o workflow assinante e a origem:

```bash
gh attestation verify \
  oci://ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.4.0 \
  --repo ifpebj-ti/controle-acesso-veiculos \
  --signer-workflow ifpebj-ti/controle-acesso-veiculos/.github/workflows/ci-containers.yml \
  --source-ref refs/tags/v0.4.0

gh attestation verify \
  oci://ghcr.io/ifpebj-ti/controle-acesso-veiculos-frontend:0.4.0 \
  --repo ifpebj-ti/controle-acesso-veiculos \
  --signer-workflow ifpebj-ti/controle-acesso-veiculos/.github/workflows/ci-containers.yml \
  --source-ref refs/tags/v0.4.0
```

Na validação da release `v0.4.0`, backend e frontend apresentaram proveniência
válida emitida para `refs/tags/v0.4.0`. Isso comprova origem e integridade, mas
não substitui scan, SBOM, política de admissão ou deploy.

## SBOM atestado das imagens — 31 de agosto de 2026

A Issue #106, concluída pela PR #107, faz o Trivy gerar e validar um documento
SPDX 2.3 para backend e frontend durante Pull Requests. Na tag de release, o
documento é gerado novamente para cada arquitetura e `actions/attest` vincula os
dois SBOMs ao mesmo nome e digest imutável do manifesto. Arquivo vazio, versão
inesperada, inventário sem pacotes ou tamanho superior a 16 MiB fazem o workflow
falhar.

Verificação e extração do SBOM:

```bash
gh attestation verify \
  oci://ghcr.io/ifpebj-ti/controle-acesso-veiculos-backend:0.4.0 \
  --repo ifpebj-ti/controle-acesso-veiculos \
  --signer-workflow ifpebj-ti/controle-acesso-veiculos/.github/workflows/ci-containers.yml \
  --source-ref refs/tags/v0.4.0 \
  --predicate-type https://spdx.dev/Document \
  --format json \
  --jq '.[].verificationResult.statement.predicate' \
  > backend.spdx.json
```

Repita para a imagem do frontend. Na validação pós-merge do commit `83fdd5e`, o
backend apresentou 128 pacotes e o frontend 72. O inventário auxilia resposta a
incidentes e análise de componentes; ele não afirma, sozinho, que não existem
vulnerabilidades.

## Smoke test integrado do Compose — 31 de agosto de 2026

A Issue #92, concluída pela PR #93, adicionou à CI uma verificação descartável da
stack completa. O job gera credenciais efêmeras e mascaradas, usa nome de projeto
exclusivo e portas aleatórias, valida o Compose sem imprimir a configuração,
constrói e inicia PostgreSQL, API e frontend e verifica:

- PostgreSQL saudável;
- `GET /health/ready` com estado `Healthy`;
- frontend HTTP 200 contendo o ponto de montagem da aplicação React.

Em caso de falha, a CI apresenta estado e logs dos containers. Com sucesso ou
falha, `docker compose down --volumes --remove-orphans` é executado apenas no
projeto descartável. A publicação no GHCR depende desse job, portanto uma revisão
cuja stack integrada não inicia não é publicada automaticamente.

O smoke test não aplica migrations, não provisiona contas, não utiliza dados
institucionais e não substitui a suíte funcional nem a homologação com usuários.

## Baseline operacional — 29 de agosto de 2026

O guia foi criado antes da fundação técnica. Atualmente já existem monorepo,
backend .NET 10, frontend React, PostgreSQL 16, Docker Compose, pipelines de CI,
autenticação e os fluxos operacionais geral e institucional.
Quando houver divergência de status nas seções históricas, esta atualização e o
README versionado representam a execução disponível.

Validação básica a partir da raiz:

```bash
dotnet restore src/backend/ControleAcessoVeiculos.slnx
dotnet build src/backend/ControleAcessoVeiculos.slnx --no-restore
dotnet test src/backend/ControleAcessoVeiculos.slnx --no-build --no-restore
```

Os testes de integração da suíte de integração backend exigem Docker
disponível, criam PostgreSQL 16 isolado e removem o container automaticamente. A
CI publica TRX e Cobertura.
Instruções operacionais atuais e comandos de migration também estão no README.

Produção, OCI, HTTPS, backup protegido externo, plataforma externa de
observabilidade e resposta a incidentes continuam planejados e não devem ser
apresentados como implementados.

**Rastreabilidade:** Issues #20, #23, #24, #29, #47, #67 e #69; PRs #21, #27, #28, #45, #46, #48, #68 e #70.

---

## 1. Objetivo

Este documento apresenta as instruções disponíveis e o planejamento de execução, configuração, deploy e operação do sistema de Controle de Acesso de Veículos do IFPE Campus Belo Jardim.

O objetivo é orientar a equipe sobre como o ambiente de desenvolvimento deverá ser organizado, como a aplicação deverá ser configurada, como o código deverá ser versionado, como as alterações deverão passar por revisão, como a conteinerização e a pipeline deverão ser planejadas e como a solução poderá ser operada após a implementação.

O desenvolvimento local, o banco, os containers, os workflows e a homologação técnica na OCI possuem configuração versionada. O PostgreSQL possui backup lógico, manifesto SHA-256, rejeição de adulteração e restauração isolada verificáveis localmente e na CI. Produção institucional, monitoramento operado, backup externo protegido e exercício de recuperação permanecem pendentes; instruções dessas áreas usam placeholders explícitos quando ainda dependem de decisão institucional.

O documento separa explicitamente:

- Stack de aplicação.
- Decisões arquiteturais.
- Infraestrutura e entrega.
- Ferramentas ainda pendentes.
- Estruturas ainda não implementadas.

---

## 2. Escopo

### 2.1. Incluído no escopo

Este guia aborda preliminarmente:

- Organização do ambiente de desenvolvimento.
- Estrutura prevista do monorepo.
- Organização de pastas.
- Convenções de branch.
- Convenções de commits.
- Fluxo de Pull Request.
- Revisão de código.
- Variáveis de ambiente.
- Proteção de segredos.
- Execução local planejada.
- Testes locais planejados.
- Lint e build planejados.
- Conteinerização local.
- Pipeline inicial e sua evolução.
- Ambientes de desenvolvimento, homologação e produção.
- Estratégia preliminar de deploy.
- Operação inicial.
- Logs e monitoramento futuros.
- Backup e recuperação.
- Contingência.
- Checklist de entrega.

### 2.2. Fora do escopo desta versão

- Implementar casos de uso, endpoints ou telas.
- Executar deploy real.
- Configurar infraestrutura de produção.
- Criar monitoramento funcional.
- Configurar backup real.
- Publicar segredos, credenciais, tokens ou chaves.
- Definir URLs reais de homologação ou produção.
- Escolher ferramentas ainda pendentes sem discussão da equipe.

---

## 3. Classificação das informações

| Classificação | Significado |
|---|---|
| Confirmado em documento | Informação identificada diretamente nos documentos do projeto ou da disciplina |
| Confirmado em reunião | Informação validada verbalmente por responsável pelo processo |
| Informado | Informação relatada por participante, ainda sujeita a confirmação |
| Preliminar | Entendimento inicial usado para orientar o projeto |
| Proposta | Solução ou prática sugerida para futura implementação |
| Futuro | Atividade prevista para evolução posterior |
| Pendente | Informação que precisa ser confirmada antes da implementação definitiva |
| Fora do escopo | Item não pertencente ao núcleo inicial do projeto |

---

## 4. Estado atual do projeto

### 4.1. Situação atual

O projeto encontra-se na fase de implementação incremental, com fundação técnica, segurança inicial, fluxos geral e institucional e manutenção controlada dos catálogos de frota e motoristas implementados.

Já foram produzidos documentos relacionados a:

- Processo Atual da Portaria.
- Visão do Projeto.
- Requisitos e Backlog.
- Regras de Negócio.
- MVP e Fluxo Digital.
- Modelo de Dados.
- Arquitetura de Software — arc42.
- Segurança e Privacidade.
- Estratégia de Testes.
- Decisão de Stack Tecnológica.

A implementação inclui o monorepo, frontend funcional, backend .NET 10, modelo de domínio, persistência PostgreSQL, containers, CI, suítes backend e frontend com evidência datada no Status do Projeto, autenticação com sessão renovável e encerramento por inatividade humana, ciclo administrativo de contas e consulta restrita da auditoria, controles HTTP, rate limiting e os fluxos geral e institucional. O produto está disponível somente em homologação técnica e ainda não está liberado para operação institucional real.

### 4.2. Decisões técnicas registradas

| Categoria | Item | Situação |
|---|---|---|
| Stack — Frontend | React + TypeScript | Confirmada pela equipe |
| Stack — Backend | ASP.NET Core Web API + C# | Confirmada pela equipe |
| Stack — Backend | .NET 10 com target `net10.0` | Implementada |
| Stack — Dados | PostgreSQL 16 | Configurado localmente e no Compose |
| Stack — Dados | Entity Framework Core 10, Npgsql e Migrations | Implementados |
| Arquitetura | Clean Architecture adaptada ao MVP | Confirmada como direcionamento arquitetural |
| Arquitetura | Monólito modular | Confirmada como direcionamento arquitetural |
| Infraestrutura | Docker e Docker Compose | Configurados e endurecidos para o estágio atual |
| Infraestrutura | GitHub Actions | Build, testes, cobertura e scans implementados |
| Infraestrutura | VM Linux privada na OCI, Load Balancer HTTPS, WAF e Bastion | Provisionados para homologação técnica |
| Segurança | Autenticação e contas individuais | Ciclo técnico de login, renovação, revogação e logout implementado; recuperação de senha e política institucional pendentes |
| Segurança | Rate limiting | Global por usuário/IP e específico para login; calibração distribuída pendente |
| Infraestrutura | Proxy reverso e HTTPS | Implementados na homologação com hostname temporário e certificado publicamente confiável; renovação automática pendente |
| Operação | Logs, métricas e traces | Pendentes |
| Operação | Backup e recuperação | Dump, manifesto e restauração isolada implementados; política e infraestrutura de produção pendentes |

### 4.3. Estado técnico atual

| Item | Situação |
|---|---|
| SDK requerido pelo projeto | .NET 10 |
| Runtime ASP.NET Core | 10.x |
| Target framework do backend | `net10.0` |
| Código-fonte da aplicação | Fundação, fluxos geral e institucional e manutenção controlada dos catálogos de frota e motoristas implementados |
| Backend | Domínio, Application, API, segurança inicial e persistência implementados |
| Frontend | Aplicação React funcional, responsiva e integrada à API |
| Banco de dados PostgreSQL | PostgreSQL 16 configurado |
| Migrations | Dezesseis migrations versionadas |
| Ambiente local | Documentado no README e neste guia |
| Ambiente de homologação | Provisionado na OCI com acesso público somente pelo Load Balancer protegido pelo WAF |
| Ambiente de produção | Não definido |
| Containerização | Dockerfiles e Compose configurados |
| Pipeline | Workflows de aplicação, containers, dependências e recuperação do PostgreSQL implementados |
| Lint | ESLint configurado no frontend |
| Build | Backend e frontend configurados na CI |
| Testes automatizados | 368 backend (CI 41217458021) e 572 frontend (main ad54c41, 54 arquivos); são contagens de testes, não cobertura |
| Cobertura de testes | Coleta e artefato implementados; meta não definida |
| Monitoramento | Instrumentação OpenTelemetry opt-in implementada; collector, painéis e alertas pendentes |
| Backup | Dump, manifesto SHA-256 e restauração local verificáveis; armazenamento protegido de produção pendente |
| Deploy | Release `v0.4.0` implantada na homologação técnica; produção não realizada |

### 4.4. Princípio de continuidade

Este guia deve ser atualizado progressivamente quando a equipe definir ou implementar:

- Funcionalidades do MVP e seus testes.
- Autenticação, autorização e auditoria operacional.
- Endurecimento dos containers e workflows.
- Infraestrutura na OCI.
- Deploy.
- Monitoramento.
- Backup.
- Procedimentos operacionais.

---

## 5. Pré-requisitos de desenvolvimento

### 5.1. Pré-requisitos gerais

Para contribuir com a implementação, cada integrante deverá possuir:

- Conta GitHub com acesso ao repositório.
- Git instalado.
- Acesso ao GitHub Project.
- Acesso à Wiki do repositório.
- Conhecimento básico do fluxo de branches, commits e Pull Requests.
- Ferramenta de comunicação definida pela equipe.
- Acesso aos documentos do projeto.
- Ambiente capaz de executar containers quando a conteinerização for iniciada.

**Classificação:** Preliminar.

### 5.2. Pré-requisitos do backend

| Item | Direcionamento atual | Situação |
|---|---|---|
| Sistema operacional | Windows 64 bits no ambiente principal | Confirmado no ambiente principal |
| SDK .NET | 10.x | Obrigatório para o backend |
| Runtime ASP.NET Core | 10.x | Utilizado pela API |
| Versão do .NET do projeto | .NET 10 | Implementada |
| Target framework | `net10.0` | Implementado |
| IDE ou editor backend | A definir pela equipe | Pendente |
| Ferramenta de testes backend | xUnit v3 e Microsoft Testing Platform | Implementado |
| ORM | Entity Framework Core | Confirmado como direcionamento técnico |
| Banco | PostgreSQL | Confirmado pela equipe |

### 5.3. Pré-requisitos do frontend

| Item | Direcionamento atual | Situação |
|---|---|---|
| Biblioteca de interface | React | Confirmada pela equipe |
| Linguagem | TypeScript | Confirmada pela equipe |
| Runtime JavaScript | `<RUNTIME_FRONTEND>` | Pendente |
| Versão do runtime | `<VERSAO_RUNTIME_FRONTEND>` | Pendente |
| Gerenciador de dependências | `<GERENCIADOR_FRONTEND>` | Pendente |
| Ferramenta de build | `<FERRAMENTA_BUILD_FRONTEND>` | Pendente |
| Biblioteca de componentes | `<BIBLIOTECA_COMPONENTES>` | Pendente |
| Validação de formulários | `<FERRAMENTA_VALIDACAO_FRONTEND>` | Pendente |
| Testes de interface | `<FERRAMENTA_TESTES_FRONTEND>` | Pendente |

### 5.4. Pré-requisitos dependentes de ferramentas pendentes

| Item | Placeholder |
|---|---|
| Ferramenta de lint backend | `<FERRAMENTA_LINT_BACKEND>` |
| Ferramenta de lint frontend | `<FERRAMENTA_LINT_FRONTEND>` |
| Ferramenta de cobertura backend | `<FERRAMENTA_COBERTURA_BACKEND>` |
| Ferramenta de cobertura frontend | `<FERRAMENTA_COBERTURA_FRONTEND>` |
| Ferramenta de testes de integração | `<FERRAMENTA_TESTES_INTEGRACAO>` |
| Ferramenta de testes de interface | `<FERRAMENTA_TESTES_E2E>` |
| Ferramenta de containerização | Docker |
| Ferramenta de orquestração local | Docker Compose |
| Ferramenta de proxy reverso | `<PROXY_REVERSO>` |
| Ferramenta de logs e monitoramento | `<FERRAMENTA_OBSERVABILIDADE>` |

**Classificação:** Pendente.

---

## 6. Estrutura prevista do monorepo

### 6.1. Objetivo

O repositório deverá utilizar uma estrutura de monorepo para centralizar código, documentação versionada, automação, configurações e arquivos de infraestrutura do projeto.

A estrutura definitiva dependerá de decisões adicionais do frontend e do ambiente, mas a organização preliminar recomendada é:

```text
controle-acesso-veiculos/
├── apps/
│   ├── frontend/
│   └── backend/
│       ├── src/
│       │   ├── ControleAcessoVeiculos.Domain/
│       │   ├── ControleAcessoVeiculos.Application/
│       │   ├── ControleAcessoVeiculos.Infrastructure/
│       │   └── ControleAcessoVeiculos.Api/
│       ├── tests/
│       │   ├── ControleAcessoVeiculos.Domain.Tests/
│       │   ├── ControleAcessoVeiculos.Application.Tests/
│       │   ├── ControleAcessoVeiculos.Infrastructure.Tests/
│       │   └── ControleAcessoVeiculos.IntegrationTests/
│       ├── ControleAcessoVeiculos.sln
│       ├── Directory.Build.props
│       └── Directory.Packages.props
├── docs/
│   ├── arquitetura/
│   ├── operacao/
│   ├── seguranca/
│   └── qualidade/
├── infrastructure/
│   ├── docker/
│   │   ├── frontend/
│   │   ├── backend/
│   │   └── docker-compose.yml
│   ├── deploy/
│   └── monitoring/
├── scripts/
├── tests/
│   ├── integration/
│   └── e2e/
├── .github/
│   └── workflows/
├── README.md
├── CHANGELOG.md
├── LICENSE
└── .gitignore
```

**Classificação:** Proposta.

### 6.2. Responsabilidade das pastas

| Pasta ou arquivo | Responsabilidade | Situação |
|---|---|---|
| `apps/frontend` | Interface web em React e TypeScript | Confirmada como direcionamento; não implementada |
| `apps/backend` | Backend ASP.NET Core Web API | Confirmada como direcionamento; não implementada |
| `apps/backend/src/ControleAcessoVeiculos.Domain` | Entidades, regras e contratos de domínio | Proposta arquitetural |
| `apps/backend/src/ControleAcessoVeiculos.Application` | Casos de uso, DTOs e interfaces | Proposta arquitetural |
| `apps/backend/src/ControleAcessoVeiculos.Infrastructure` | EF Core, PostgreSQL, migrations e repositórios | Proposta arquitetural |
| `apps/backend/src/ControleAcessoVeiculos.Api` | Controllers, configuração, middlewares e API | Proposta arquitetural |
| `apps/backend/tests` | Testes de domínio, aplicação, infraestrutura e integração | Proposta |
| `docs` | Documentação versionada complementar à Wiki | Proposta |
| `infrastructure/docker` | Dockerfiles e Docker Compose | Futuro |
| `infrastructure/deploy` | Configurações de deploy | Futuro |
| `infrastructure/monitoring` | Configurações de logs, métricas e traces | Futuro |
| `scripts` | Scripts de apoio ao desenvolvimento e manutenção | Futuro |
| `tests/integration` | Testes integrados entre componentes, quando aplicável | Futuro |
| `tests/e2e` | Testes de ponta a ponta, se adotados | Futuro |
| `.github/workflows` | Pipelines do GitHub Actions | Futuro |
| `README.md` | Visão geral e instruções rápidas do repositório | Confirmado em documento da disciplina |
| `CHANGELOG.md` | Histórico de mudanças e releases | Confirmado em documento da disciplina |
| `.gitignore` | Arquivos que não devem ser versionados | Proposta |

### 6.3. Observação sobre a Wiki e o repositório

A Wiki deve continuar sendo a principal fonte de documentação de leitura do projeto.

A pasta `docs/` poderá conter versões técnicas ou exportáveis dos documentos mais importantes, quando a equipe decidir versioná-los por Pull Request.

A duplicação de documentação deve ser evitada. Quando houver um documento nas duas fontes, a equipe deverá identificar qual é a fonte principal e manter ambas sincronizadas.

**Classificação:** Proposta.

---

## 7. Configuração do projeto

### 7.1. Arquivos de configuração

A aplicação futura poderá utilizar arquivos de configuração para diferentes ambientes.

Exemplos previstos:

```text
.env.example
.env.local
.env.development
.env.test
.env.staging
.env.production
```

Para o backend ASP.NET Core, a equipe também poderá utilizar:

```text
appsettings.json
appsettings.Development.json
appsettings.Testing.json
appsettings.Production.json
```

A estrutura definitiva deverá ser definida depois da criação do monorepo e da confirmação das ferramentas.

**Classificação:** Proposta.

### 7.2. Arquivo de exemplo de variáveis

O repositório poderá conter um arquivo `.env.example` sem valores reais de segredo.

Exemplo preliminar:

```dotenv
# Ambiente
APP_ENV=<development|test|staging|production>

# Aplicação
APP_NAME=controle-acesso-veiculos
APP_URL=http://localhost:<PORTA_APP>

# Backend ASP.NET Core
ASPNETCORE_ENVIRONMENT=<Development|Testing|Staging|Production>
ASPNETCORE_URLS=http://localhost:<PORTA_BACKEND>
BACKEND_PORT=<PORTA_BACKEND>
BACKEND_URL=http://localhost:<PORTA_BACKEND>

# Frontend React
FRONTEND_PORT=<PORTA_FRONTEND>
FRONTEND_URL=http://localhost:<PORTA_FRONTEND>

# PostgreSQL
POSTGRES_HOST=<HOST_BANCO>
POSTGRES_PORT=<PORTA_BANCO>
POSTGRES_DB=<NOME_BANCO>
POSTGRES_USER=<USUARIO_BANCO>
POSTGRES_PASSWORD=<SENHA_BANCO>
DATABASE_URL=<STRING_CONEXAO_BANCO>
ConnectionStrings__DefaultConnection=<STRING_CONEXAO_BANCO>

# Autenticação
AUTH_SECRET=<SEGREDO_AUTENTICACAO>
AUTH_TOKEN_EXPIRATION=<TEMPO_EXPIRACAO>

# Logs
LOG_LEVEL=<Debug|Information|Warning|Error>

# Integrações futuras
STORAGE_URL=<URL_ARMAZENAMENTO_OPCIONAL>
```

### 7.3. Proteção de segredos

Os seguintes itens nunca devem ser incluídos em commits, Pull Requests, Wiki, issues públicas ou arquivos rastreados:

- Senhas.
- Tokens.
- Chaves privadas.
- Strings de conexão reais.
- Credenciais de banco de dados.
- Segredos de autenticação.
- Chaves de serviços externos.
- Certificados.
- Dados pessoais reais usados em testes.
- URLs privadas de infraestrutura.
- Credenciais OCI.
- Códigos de bypass de MFA.
- Chaves SSH privadas da VM.

O arquivo `.env.example` deve conter apenas placeholders.

Arquivos locais com segredos devem ser incluídos no `.gitignore`.

**Classificação:** Proposta.

### 7.4. Gestão de segredos

A forma de armazenar segredos em homologação, produção e pipeline será definida quando a infraestrutura e as ferramentas forem escolhidas.

Possibilidades futuras incluem:

- Segredos do GitHub Actions.
- Variáveis protegidas do ambiente de deploy.
- Cofre de segredos compatível com a infraestrutura.
- Arquivos de ambiente protegidos e não versionados.
- Configurações seguras da OCI.

**Classificação:** Futuro.

---

## 8. Convenções de versionamento

### 8.1. Branch principal

A branch `main` é a branch principal do repositório.

Alterações não devem ser enviadas diretamente para `main`.

O merge deve ocorrer por Pull Request, após revisão e aprovação dos critérios definidos para o projeto.

**Classificação:** Confirmado em documento da disciplina.

### 8.2. Branch de documentação

A branch `docs/update` já foi utilizada para documentação.

Ela pode continuar sendo utilizada para atualizações documentais versionadas, quando fizer sentido criar Pull Request para documentos presentes no repositório.

A Wiki possui fluxo próprio e não depende necessariamente da branch `docs/update`.

**Classificação:** Confirmado no contexto do projeto.

### 8.3. Convenção de branches

A convenção proposta é:

```text
feat/<descricao-curta>
fix/<descricao-curta>
docs/<descricao-curta>
test/<descricao-curta>
chore/<descricao-curta>
refactor/<descricao-curta>
ci/<descricao-curta>
build/<descricao-curta>
security/<descricao-curta>
```

Exemplos:

```text
feat/registro-entrada-veiculo
feat/autenticacao-usuarios
fix/validacao-quilometragem
docs/estrategia-testes
test/registro-saida
chore/configurar-editorconfig
refactor/servico-registro-acesso
ci/pipeline-inicial
build/docker-compose-inicial
security/proteger-segredos
```

**Classificação:** Proposta.

### 8.4. Convenção de commits

A equipe adotará preliminarmente commits semânticos.

Formato:

```text
tipo: descrição curta
```

Tipos sugeridos:

| Tipo | Uso |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de defeito |
| `docs` | Alteração de documentação |
| `test` | Criação ou alteração de testes |
| `refactor` | Melhoria interna sem alterar comportamento esperado |
| `chore` | Configuração, manutenção ou tarefa auxiliar |
| `ci` | Pipeline, GitHub Actions ou automação |
| `build` | Build, dependências ou containerização |
| `security` | Ajuste de segurança |

Exemplos:

```text
feat: registrar entrada de veículo
fix: corrigir validação de quilometragem
docs: adicionar guia de operação v0.2
test: adicionar testes de saída de veículo
ci: criar pipeline inicial de lint e testes
build: adicionar configuração inicial do container
security: restringir acesso à correção de registros
```

**Classificação:** Proposta.

### 8.5. Tags, releases e changelog

O projeto utiliza tags Git anotadas, GitHub Releases e `CHANGELOG.md` para
incrementos relevantes e versões demonstráveis. A primeira versão publicada é
`v0.2.0`, e a versão técnica atual é `v0.4.0`.

A convenção segue Semantic Versioning no formato:

```text
v<MAJOR>.<MINOR>.<PATCH>
```

Exemplo atual:

```text
v0.4.0
```

Não deve ser criada release antes de existir um incremento implementado, testado
e demonstrável. A publicação das tags semânticas de container ocorre somente
depois da validação do commit marcado e não substitui aprovação de produção.

**Classificação:** Implementado e verificado na release técnica `v0.4.0`.

---

## 9. Fluxo de Pull Request

### 9.1. Processo proposto

```text
Issue criada e pronta
    ↓
Branch criada a partir da main
    ↓
Implementação ou documentação realizada
    ↓
Lint, build e testes executados localmente
    ↓
Documentação atualizada
    ↓
Pull Request criado
    ↓
Revisão realizada
    ↓
Pipeline aprovada, quando existir
    ↓
Correções aplicadas, se necessárias
    ↓
Merge na main
```

**Classificação:** Proposta.

### 9.2. Requisitos mínimos de Pull Request

Cada Pull Request deve conter:

- Título claro.
- Referência à issue relacionada.
- Objetivo da alteração.
- Descrição das mudanças.
- Testes executados.
- Resultado local.
- Resultado da pipeline, quando existir.
- Impacto em segurança, privacidade ou dados, quando aplicável.
- Pendências conhecidas.
- Atualização de documentação, quando necessária.
- Evidência de demonstração, quando aplicável.

**Classificação:** Proposta alinhada à disciplina.

### 9.3. Modelo de descrição de Pull Request

```markdown
## Issue relacionada

Closes #<NUMERO_DA_ISSUE>

## Objetivo

Descreva o objetivo da alteração.

## Alterações realizadas

- Item 1
- Item 2
- Item 3

## Testes executados

- [ ] Testes unitários
- [ ] Testes de integração
- [ ] Testes manuais
- [ ] Lint
- [ ] Build
- [ ] Pipeline, quando disponível

## Segurança e privacidade

Descreva impactos, se houver.

## Documentação

- [ ] Wiki atualizada
- [ ] README atualizado, se necessário
- [ ] Estratégia de Testes atualizada, se necessário
- [ ] Nenhuma alteração documental necessária

## Evidências

Inclua capturas, comandos executados, logs sem segredos ou outras evidências necessárias.

## Pendências

Liste pendências conhecidas, se existirem.
```

**Classificação:** Proposta.

### 9.4. Revisão de código

A revisão deve verificar, quando aplicável:

- Atendimento à issue.
- Atendimento aos critérios de aceite.
- Clareza e organização do código.
- Testes adequados.
- Tratamento de erros.
- Validações.
- Autorização.
- Auditoria.
- Segurança e privacidade.
- Ausência de segredos.
- Atualização de documentação.
- Ausência de alteração não justificada em regras pendentes.

**Classificação:** Proposta.

---

## 10. Execução local

Para comandos executáveis atuais, use o [README](https://github.com/ifpebj-ti/controle-acesso-veiculos#início-rápido-com-docker). Os passos abaixo preservam a sequência conceitual; placeholders não devem ser colados no terminal. Swagger/OpenAPI só existem em Development.


### 10.1. Situação atual

A aplicação ainda não foi implementada.

A stack principal foi definida, mas as ferramentas complementares, o monorepo real, o banco local, os containers e os comandos de execução ainda não foram criados.

Os comandos históricos desta seção devem ser comparados com a atualização operacional e o README. Placeholders só permanecem para ambientes ainda não definidos, como homologação e produção. Os comandos locais devem usar:

- .NET 10 e a solução `src/backend/ControleAcessoVeiculos.slnx`.
- npm e os scripts versionados em `src/frontend/package.json`.
- Criação da solução backend.
- Configuração do PostgreSQL.
- Configuração do Docker Compose.

**Classificação:** Confirmado.

### 10.2. Fluxo previsto de execução local

```text
Clonar repositório
    ↓
Criar arquivo de ambiente local
    ↓
Instalar dependências do frontend
    ↓
Restaurar dependências do backend
    ↓
Configurar PostgreSQL local ou containerizado
    ↓
Executar migrations, quando existirem
    ↓
Iniciar backend ASP.NET Core
    ↓
Iniciar frontend React
    ↓
Acessar aplicação local
    ↓
Executar testes
```

**Classificação:** Proposta.

### 10.3. Comandos previstos

```bash
# Clonar o repositório
git clone https://github.com/ifpebj-ti/controle-acesso-veiculos.git

# Entrar na pasta
cd controle-acesso-veiculos

# Criar configuração local a partir do exemplo
cp .env.example .env.local

# Instalar dependências do frontend
<COMANDO_INSTALAR_DEPENDENCIAS_FRONTEND>

# Restaurar dependências do backend
dotnet restore

# Configurar banco ou iniciar serviços locais
<COMANDO_INICIAR_POSTGRES_LOCAL>

# Executar migrations, quando existirem
dotnet ef database update

# Iniciar backend
dotnet run --project apps/backend/src/ControleAcessoVeiculos.Api

# Em outro terminal, iniciar frontend
<COMANDO_INICIAR_FRONTEND>

# Executar testes backend
dotnet test

# Executar testes frontend
<COMANDO_EXECUTAR_TESTES_FRONTEND>

# Executar lint
<COMANDO_EXECUTAR_LINT>

# Executar build backend
dotnet build

# Executar build frontend
<COMANDO_EXECUTAR_BUILD_FRONTEND>
```

Os comandos `dotnet` são executáveis com o SDK .NET 10 a partir da solução versionada. Caso um exemplo desta baseline use caminho diferente, prevalecem os comandos da atualização operacional e do README.

### 10.4. Endereços locais previstos

| Serviço | URL ou porta prevista |
|---|---|
| Frontend | `http://localhost:<PORTA_FRONTEND>` |
| Backend ou API | `http://localhost:<PORTA_BACKEND>` |
| Documentação OpenAPI, quando configurada | `http://localhost:<PORTA_BACKEND>/swagger` |
| PostgreSQL | `localhost:<PORTA_BANCO>` |
| Documentação local, se aplicável | `http://localhost:<PORTA_DOCS>` |

**Classificação:** Pendente de configuração.

---

## 11. Testes locais, lint e build

### 11.1. Testes locais

Antes de abrir Pull Request, a equipe deverá executar os testes aplicáveis à alteração.

Exemplos previstos:

```bash
# Backend
dotnet test

# Cobertura backend
<COMANDO_COBERTURA_DOTNET>

# Integração com PostgreSQL
<COMANDO_TESTES_INTEGRACAO>

# Frontend
<COMANDO_TESTES_FRONTEND>

# Interface ou ponta a ponta
<COMANDO_TESTES_E2E>
```

As ferramentas complementares e os comandos reais serão definidos após a organização do monorepo e do frontend.

**Classificação:** Pendente.

### 11.2. Lint

O lint deverá verificar padrões de código, problemas básicos e possíveis inconsistências antes da abertura de Pull Request.

Exemplos previstos:

```bash
# Backend
<COMANDO_LINT_DOTNET>

# Frontend
<COMANDO_LINT_FRONTEND>
```

As ferramentas ainda não foram definidas.

**Classificação:** Pendente.

### 11.3. Build

O build deverá confirmar que os componentes do projeto podem ser compilados ou empacotados.

Exemplos previstos:

```bash
# Backend
dotnet build

# Frontend
<COMANDO_BUILD_FRONTEND>
```

A ferramenta e os artefatos do frontend ainda não foram definidos.

**Classificação:** Pendente.

### 11.4. Cobertura

A Unidade 2 exige pelo menos 90% nos componentes e fluxos críticos. A proposta
antiga de 70% foi substituída. Medição consolidada, recorte e gate continuam na
Issue #499 e no candidato #507; a presença de testes ou coleta de Cobertura não
comprova o cumprimento da meta.

A cobertura real ainda não foi medida porque não existe código ou ferramenta de cobertura configurada.

**Classificação:** Proposta.

---

## 12. Containerização

### 12.1. Objetivo

A aplicação deverá ser planejada para execução em containers.

A conteinerização deverá permitir que frontend, backend e banco de dados sejam executados de forma reproduzível em diferentes ambientes.

A decisão de infraestrutura considera:

- Docker.
- Docker Compose.
- Backend ASP.NET Core.
- Frontend React.
- PostgreSQL.

**Classificação:** Confirmada como direcionamento técnico; não implementada.

### 12.2. Estrutura prevista

```text
infrastructure/
└── docker/
    ├── frontend/
    │   └── Dockerfile
    ├── backend/
    │   └── Dockerfile
    ├── docker-compose.yml
    └── docker-compose.override.yml
```

A estrutura real deverá ser criada após a organização do monorepo.

**Classificação:** Futuro.

### 12.3. Serviços previstos

| Serviço | Responsabilidade | Situação |
|---|---|---|
| Frontend React | Disponibilizar interface web | Implementado e implantado na homologação |
| Backend ASP.NET Core | Expor API e camada de aplicação | Implementado e implantado na homologação |
| PostgreSQL | Persistir registros e auditoria | Implementado na rede privada da homologação |
| Proxy reverso | Encaminhar requisições e preservar HTTPS | Implementado na homologação |
| Serviço de monitoramento | Coletar logs, métricas ou traces | Instrumentação implementada; operação externa pendente |

### 12.4. Comandos previstos

```bash
# Construir imagens
docker compose build

# Iniciar ambiente com containers
docker compose up -d

# Visualizar logs
docker compose logs -f

# Interromper ambiente
docker compose down
```

Os comandos são direcionamentos para Docker Compose e deverão ser validados quando o arquivo real existir.

### 12.5. Segurança de containers

Quando a containerização for implementada, a equipe deverá considerar:

- Imagens base atualizadas.
- Imagens oficiais compatíveis com .NET 10, PostgreSQL 16 e o frontend definido.
- Dependências sem vulnerabilidades conhecidas críticas.
- Não inclusão de segredos nas imagens.
- Usuário não privilegiado, quando aplicável.
- Arquivos mínimos necessários na imagem.
- Análise de imagem na pipeline, quando disponível.
- Atualização periódica das dependências.

**Classificação:** Proposta.

---

## 13. Pipeline e integração contínua

### 13.1. Objetivo

A pipeline deverá automatizar verificações de qualidade antes do merge e, futuramente, apoiar a geração de artefatos, imagens e deploy.

A pipeline inicial já existe para backend e frontend. Build de imagens, scanners e deploy continuam como evolução da Issue #25.

**Classificação:** Confirmado.

### 13.2. Fluxo planejado

```text
Pull Request ou push em branch permitida
    ↓
Configuração do ambiente .NET e frontend
    ↓
Instalação e restauração de dependências
    ↓
Lint
    ↓
Build do backend
    ↓
Build do frontend
    ↓
Testes unitários
    ↓
Testes de integração, quando configurados
    ↓
Relatório de cobertura, quando configurado
    ↓
Análise de dependências
    ↓
Build de imagem, quando containerizado
    ↓
Análise de imagem, quando configurada
    ↓
Publicação de artefato ou imagem, quando aprovada
```

**Classificação:** Futuro.

### 13.3. Workflows previstos

| Workflow | Objetivo | Situação |
|---|---|---|
| `quality.yml` | Executar lint, build e testes | Futuro |
| `security.yml` | Verificar dependências e segredos | Futuro |
| `container.yml` | Construir e analisar imagens | Futuro |
| `deploy-staging.yml` | Realizar deploy em homologação | Futuro |
| `deploy-production.yml` | Realizar deploy em produção | Futuro |

### 13.4. Requisitos da pipeline

A pipeline futura deverá:

- Utilizar versão do .NET compatível com a decisão confirmada.
- Configurar ambiente de frontend após a definição de suas ferramentas.
- Não expor segredos em logs.
- Executar testes aplicáveis.
- Falhar quando houver erro de lint, build ou teste crítico.
- Produzir relatórios quando suportado.
- Registrar evidências de execução.
- Integrar-se ao Pull Request.
- Ser atualizada junto com a evolução do projeto.

**Classificação:** Proposta.

---

## 14. Ambientes

### 14.1. Desenvolvimento

O ambiente de desenvolvimento será utilizado pela equipe para implementar, executar e testar localmente.

Características esperadas:

- React e TypeScript no frontend.
- ASP.NET Core Web API no backend.
- PostgreSQL local ou containerizado.
- Dados fictícios ou anonimizados.
- Variáveis de ambiente locais.
- Ferramentas de desenvolvimento.
- Execução de lint, build e testes.
- Sem dados reais de produção.

**Classificação:** Proposta.

### 14.2. Homologação

O ambiente de homologação permite validação integrada antes do uso real.

Características esperadas:

- Acesso controlado.
- Dados fictícios, anonimizados ou aprovados.
- Aplicação conteinerizada, quando implementada.
- Execução de testes manuais.
- Demonstração para professores e stakeholders.
- Registro de erros e pendências.
- Possibilidade futura de teste básico de carga.

O ambiente técnico de homologação está provisionado na OCI com dados fictícios,
VM Ubuntu privada, Load Balancer HTTPS protegido pelo WAF e acesso administrativo
temporário pelo OCI Bastion. O hostname temporário `dat.ernandescosta.me` possui
certificado publicamente confiável. A renovação automática, o alerta e o rollback
do certificado ainda precisam ser implantados. O ambiente não está autorizado
para produção ou para tratamento de dados institucionais reais.

**Classificação:** Implementado para homologação técnica; piloto observado pendente.

### 14.3. Produção

O ambiente de produção poderá ser utilizado somente depois de validações, testes, definição de infraestrutura e aprovação dos responsáveis.

Características esperadas:

- Acesso protegido.
- Conexão segura por HTTPS.
- Autenticação e autorização configuradas.
- Backup.
- Logs.
- Monitoramento.
- Política de retenção.
- Processo de atualização controlado.
- Procedimento de contingência.
- VM Linux na OCI ou infraestrutura equivalente aprovada.

O ambiente de produção ainda não foi definido.

**Classificação:** Futuro.

---

## 15. Estratégia de deploy

### 15.1. Situação atual

O PR #527 distingue a imagem implantada `0.4.0`, a configuração temporária de
HTTPS e as melhorias posteriores da `main`. O código de segredos por arquivos e
o callback `/signin-google` precisam de promoção na próxima release. Para essa
transição, siga o
[procedimento versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/versioned-container-deployment.md#primeira-promoção-após-os-ajustes-de-https):
prepare arquivos protegidos compatíveis com a imagem, preserve o projeto
`cav-hml`, retire a montagem temporária Nginx no candidato e valide o ciclo de
sessão antes de remover a cópia de rollback. Se a promoção falhar, restaure o
conjunto compatível de Compose, ambiente, montagem e imagens anteriores.

A release técnica `v0.4.0` está implantada em homologação na OCI. A VM Ubuntu não
possui IP público; a entrada ocorre pelo OCI Load Balancer HTTPS protegido pelo
WAF, e a administração temporária usa OCI Bastion. PostgreSQL, backend, Docker e
interfaces administrativas permanecem privados. A stack conteinerizada respondeu
com frontend, API e banco saudáveis na verificação pós-implantação.

Ainda faltam renovação automática do certificado, backup externo, PITR,
monitoramento operado, teste de carga, Google OIDC e piloto formal. Portanto, o
ambiente não equivale a produção institucional.

**Classificação:** Homologação técnica implementada; produção pendente.

### 15.2. Estratégia preliminar

A estratégia de deploy deverá considerar a stack e a infraestrutura escolhidas.

O cenário arquitetural preliminar considera:

```text
Usuário autorizado
    ↓
Navegador
    ↓
HTTPS e proxy reverso, quando implantado
    ↓
Frontend React
    ↓
Backend ASP.NET Core
    ↓
PostgreSQL
    ↓
Backup e monitoramento
```

**Classificação:** Proposta.

### 15.3. Infraestrutura futura

O direcionamento atual é utilizar uma VM Linux na OCI.

A evolução do ambiente deverá avaliar e comprovar:

- IAM e MFA.
- Compartments.
- VM Compute.
- VCN.
- Subnets.
- Security Lists ou Network Security Groups.
- entrada pública somente pelo Load Balancer.
- administração temporária pelo Bastion, sem SSH público.
- Firewall.
- Docker e Docker Compose.
- Proxy reverso.
- HTTPS.
- Backup.
- Monitoramento.
- Custos e limites.

A [ADR 0004](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/decisions/0004-oci-homologation-topology.md)
propõe para a primeira homologação um nó único reversível, com somente HTTPS
público e PostgreSQL, backend, Docker e interfaces administrativas restritos à
rede interna. Essa proposta não define a topologia definitiva de produção.

Antes de conectar o Terraform à tenancy, deve ser executado o
[preflight da homologação OCI](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/oci-homologation-preflight.md).
O processo possui três gates separados:

1. consulta somente leitura da conta, região, limites, orçamento, DNS e responsáveis;
2. revisão humana de um `terraform plan` sem provisionamento;
3. `terraform apply` somente após autorização explícita e registro da decisão.

O preflight resulta em **apto para planejar**, **bloqueado** ou **revisar
arquitetura**. Os gates de leitura, plano e aplicação autorizada foram executados
antes do provisionamento da homologação. Nenhum identificador sensível,
credencial, endereço ou dado da conta deve ser publicado como evidência.

**Classificação:** Preliminar.

### 15.4. Deploy de homologação

O deploy em homologação ocorre a partir de imagens SemVer do GHCR e do Compose
versionado, sem recompilar o código no servidor. Cada promoção deve registrar a
versão, conferir os health checks e preservar um caminho de rollback. Alterações
na `main` não atualizam automaticamente a VM: é necessário publicar uma nova
release e executar a promoção controlada.

### 15.5. Deploy de produção

O deploy em produção deverá ocorrer somente após:

- Pull Request aprovado.
- Pipeline aprovada.
- Testes executados.
- Ambiente validado.
- Backup confirmado.
- Configuração de segredos validada.
- Segurança revisada.
- HTTPS configurado, quando aplicável.
- Aprovação da equipe e responsáveis aplicáveis.

Exemplo futuro:

```bash
<COMANDO_DEPLOY_PRODUCAO>
```

---

## 16. Operação inicial

### 16.1. Usuários operacionais previstos

| Perfil | Atividade operacional preliminar |
|---|---|
| Porteiro | Registrar entradas e saídas e consultar dados necessários |
| Vigilante | Dar continuidade a registros e consultar acessos abertos conforme permissão |
| Setor de Transporte | Consultar, conferir, pesquisar históricos e corrigir conforme validação |
| Administrador | Gerenciar usuários, perfis e configurações técnicas |
| Setor de Segurança | Consultar dados relacionados às suas atribuições, se aprovado |
| SEGAI | Consultar ou gerenciar fluxo de residentes, se aprovado |

As permissões definitivas ainda dependem de validação.

### 16.2. Operações previstas do MVP

O sistema deverá permitir, após implementação e validação:

- Autenticar usuário.
- Registrar entrada de veículo.
- Registrar saída de veículo.
- Consultar registros por placa, veículo, condutor, motorista ou período.
- Consultar veículos sem saída.
- Registrar saída institucional.
- Registrar retorno institucional.
- Consultar veículos institucionais sem retorno.
- Corrigir registros conforme permissão.
- Consultar histórico de alterações conforme permissão.
- Conferir registros pelo Setor de Transporte.

### 16.3. Operações não previstas inicialmente

- Operar catraca automaticamente.
- Liberar veículo automaticamente.
- Reconhecer placa por imagem.
- Controlar estacionamento.
- Controlar todos os pedestres.
- Gerenciar todos os eventos.
- Controlar visitantes sem veículo.
- Integrar equipamentos físicos.

---

## 17. Logs e monitoramento

### 17.1. Logs

A aplicação futura deverá registrar logs técnicos sem expor dados sensíveis.

Os logs poderão incluir:

- Inicialização da aplicação.
- Erros técnicos.
- Falhas de conexão.
- Falhas de autenticação.
- Falhas de autorização.
- Erros de integração.
- Falhas de banco de dados.
- Eventos de backup.
- Eventos de deploy.

Logs não devem incluir:

- Senhas.
- Hashes de senha.
- Tokens.
- Strings de conexão.
- RG ou CPF completos.
- Segredos.
- Dados pessoais sem necessidade operacional.

**Classificação:** Logging HTTP mínimo implementado; centralização pendente.

### 17.2. Monitoramento

Os sinais exportáveis já incluem métricas HTTP e do runtime. O monitoramento de
homologação e produção deverá incluir:

- Disponibilidade da aplicação.
- Disponibilidade do banco de dados.
- Uso de CPU e memória.
- Espaço em disco.
- Taxa de erros.
- Falhas de autenticação.
- Falhas de backup.
- Tempo de resposta.
- Uso de recursos dos containers.

Collector, armazenamento, painéis, alertas e centralização de logs ainda não
foram escolhidos.

**Classificação:** Instrumentação implementada; plataforma externa pendente.

### 17.3. Observabilidade

A Issue #102 implementou OpenTelemetry opt-in com:

- Métricas.
- Traces.
- Exportação OTLP.
- Redação obrigatória dos valores de query.
- Exclusão dos health checks dos traces.

Use `OTEL_ENABLED=true`, `OTEL_SERVICE_NAME` e
`OTEL_EXPORTER_OTLP_ENDPOINT` somente quando houver collector acessível. Logs
centralizados, alertas e painéis continuam pendentes. Consulte
[Observabilidade](Observabilidade).

**Classificação:** Base técnica implementada; operação externa pendente.

---

## 18. Backup e recuperação

### 18.1. Backup

O ambiente local possui `Backup-PostgreSql.ps1`, que cria dump lógico no formato
custom do PostgreSQL sem incluir credenciais no comando ou no artefato. Os dumps
ficam em `infrastructure/database/backups/`, diretório ignorado pelo Git. Cada
dump recebe um manifesto JSON com nome, tamanho, horário UTC e SHA-256.

Esse procedimento é um ensaio técnico iniciado na Issue #67 e fortalecido pela
Issue #308 e pelo PR #309. A aplicação ainda deverá possuir estratégia
institucional após a definição final da infraestrutura.

A estratégia deverá definir:

- Frequência.
- Retenção.
- Local de armazenamento.
- Proteção de acesso.
- Responsável.
- Monitoramento de execução.
- Testes de restauração.

**Classificação:** Parcialmente implementado; produção pendente.

### 18.2. Recuperação

`Test-PostgreSqlRestore.ps1` verifica o manifesto antes de copiar o dump ao
container, restaura em banco temporário isolado, confirma as tabelas essenciais
e remove os recursos ao terminar. Ele não aceita um banco operacional como destino.

O procedimento destrutivo de recuperação real dependerá da infraestrutura escolhida, da estratégia de PostgreSQL e da política de backup aprovada.

**Classificação:** Ensaio local implementado; recuperação operacional pendente.

### 18.3. Testes de recuperação

O workflow `CI - Database recovery` já testa com dados fictícios:

- Criação do backup.
- Geração e validação do manifesto SHA-256.
- Rejeição de uma cópia adulterada.
- Restauração em ambiente seguro.
- Conferência das tabelas essenciais restauradas.
- Limpeza dos recursos temporários.

A CI não valida o tempo real de recuperação nem a política de acesso ao
armazenamento. O PR #313 definiu backup lógico diário, janela móvel de 35 dias,
RPO-alvo de uma hora, RTO-alvo de quatro horas e exercício trimestral. O dump
atual entrega apenas RPO técnico de até 24 horas. Object Storage privado, Vault,
instance principal, separação IAM e restauração externa continuam pendentes na
Issue #311; WAL/PITR permanece na Issue #312. O primeiro exercício institucional
está previsto para a segunda unidade.

Consulte [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade) para a
matriz de decisões e os critérios de encerramento.

**Classificação:** Implementado localmente e na CI; produção pendente.

---

## 19. Contingência

### 19.1. Falha de rede

O processo definitivo ainda precisa ser validado com a Portaria, Vigilância e o
Setor de Transporte.

Fluxo preliminar:

```text
Falha de rede identificada
    ↓
Porteiro ou Vigilante abre incidente e formulário numerado
    ↓
Registro temporário contém somente os dados mínimos
    ↓
Ocorrência é comunicada quando necessário
    ↓
Sistema retorna
    ↓
Uma pessoa digita e outra confere os dados posteriormente
    ↓
Setor de Transporte fecha a reconciliação e o descarte do papel
```

Os endpoints operacionais atuais não aceitam horário histórico com segurança.
Até a implementação da Issue #100, eles não devem ser usados para lançar a
contingência retroativamente.

**Classificação:** Proposta documentada; homologação e suporte técnico à reconciliação pendentes.

### 19.2. Falha da aplicação

O procedimento futuro deverá considerar:

- Registro da indisponibilidade.
- Comunicação ao responsável técnico ou Setor de Transporte.
- Uso de procedimento temporário aprovado.
- Registro posterior no sistema.
- Auditoria do lançamento posterior.
- Verificação de duplicidade após normalização.

**Classificação:** Pendente.

### 19.3. Falha de dispositivo

Ainda precisa ser confirmado:

- Se existe computador ou tablet na portaria.
- Se haverá dispositivo alternativo.
- Quem realizará suporte técnico.
- Qual procedimento será seguido em caso de falha.

**Classificação:** Pendente.

### 19.4. Catraca indisponível

A catraca está sem motor, empenada e quebrada.

O MVP não deve depender da catraca para operar o controle de veículos.

**Classificação:** Informado.

---

## 20. Checklist de entrega

### 20.1. Checklist para uma funcionalidade

```markdown
## Funcionalidade

- [ ] Issue criada e vinculada.
- [ ] Objetivo definido.
- [ ] Critérios de aceite definidos.
- [ ] Regras de negócio relacionadas identificadas.
- [ ] Fluxo revisado.
- [ ] Dados necessários identificados.
- [ ] Validações definidas.
- [ ] Permissões definidas.
- [ ] Testes planejados.
- [ ] Código implementado.
- [ ] Testes unitários executados.
- [ ] Testes de integração executados, quando aplicável.
- [ ] Testes manuais executados.
- [ ] Lint executado.
- [ ] Build executado.
- [ ] Documentação atualizada.
- [ ] Pull Request criado.
- [ ] Revisão realizada.
- [ ] Pipeline aprovada, quando existir.
- [ ] Resultado demonstrado localmente ou em homologação.
- [ ] Pendências registradas.
```

### 20.2. Checklist antes de merge

```markdown
- [ ] Issue vinculada.
- [ ] Pull Request descrito.
- [ ] Código revisado.
- [ ] Testes executados.
- [ ] Lint aprovado.
- [ ] Build aprovado.
- [ ] Pipeline aprovada, quando existir.
- [ ] Sem segredos expostos.
- [ ] Sem dados pessoais reais em testes.
- [ ] Documentação atualizada.
- [ ] Riscos ou pendências registrados.
```

### 20.3. Checklist antes de deploy

```markdown
- [ ] Requisitos e critérios de aceite atendidos.
- [ ] Pull Request aprovado.
- [ ] Pipeline aprovada.
- [ ] Testes críticos executados.
- [ ] Backup configurado ou validado.
- [ ] Variáveis de ambiente configuradas.
- [ ] Segredos protegidos.
- [ ] Acesso HTTPS configurado, quando aplicável.
- [ ] Logs verificados.
- [ ] Monitoramento configurado, quando disponível.
- [ ] Plano de rollback definido.
- [ ] Contingência documentada.
- [ ] Responsáveis informados.
```

### 20.4. Checklist de demonstração semanal

```markdown
- [ ] Issue vinculada ao trabalho apresentado.
- [ ] Funcionalidade ou documento pronto para demonstrar.
- [ ] Alterações revisadas.
- [ ] Testes executados, quando aplicável.
- [ ] Resultado executado localmente ou em ambiente disponível.
- [ ] Evidências disponíveis.
- [ ] Pendências conhecidas registradas.
- [ ] Próxima etapa definida.
```

---

## 21. Pendências para validação

### 21.1. Backend e dados

- Definir autenticação.
- Definir autorização.
- Definir formato de erros da API.
- Definir documentação OpenAPI.
- Definir logging.
- Definir tratamento de exceções.
- Definir padrão de DTOs.
- Definir padrão de respostas.
- Validar mudanças futuras do Modelo de Dados antes de gerar migrations.
- Revisar índices a partir dos padrões reais de consulta.
- Definir política de seed.
- Definir estratégia de migrations em Docker, homologação e OCI.

### 21.2. Frontend

- Definir biblioteca de componentes.
- Definir gerenciamento de estado.
- Validar o cliente HTTP e a validação de formulários existentes quando houver contratos de API.
- Definir estratégia de autenticação.
- Definir testes de interface.

### 21.3. Qualidade e automação

- Definir lint/format do backend e testes do frontend.
- Ampliar cobertura e testes PostgreSQL junto dos próximos fluxos.
- Definir scanner de dependências.
- Definir scanner de imagem Docker.
- Endurecer os workflows na Issue #25.
- Definir ambiente de homologação.
- Definir teste de carga.
- Implantar collector, painéis e alertas sobre a base OpenTelemetry existente.

### 21.4. Infraestrutura

- Onde será realizado o deploy?
- Haverá VM institucional, VM na OCI ou outro ambiente?
- Haverá ambiente de homologação?
- Haverá domínio e HTTPS?
- Como será configurado o proxy reverso?
- Quais recursos de CPU, memória e armazenamento estarão disponíveis?
- Como será configurada a VCN e as regras de rede na OCI?
- Quem será responsável pelo suporte técnico?
- Como será o acesso SSH à VM?
- Como serão armazenados os segredos de produção?

### 21.5. Operação e segurança

- Quem poderá administrar usuários?
- Quem poderá redefinir senhas?
- Quem poderá exportar registros?
- Qual será a política de retenção digital?
- Qual será a frequência de backup?
- Quem verificará os backups?
- Como será a recuperação?
- Como funcionará a contingência?
- Como serão tratados incidentes?
- Quais logs deverão ser mantidos?
- Quais métricas serão monitoradas?

---

## 22. Status, validação e próximas etapas

**Documento:** Guia de Execução, Configuração, Deploy e Operação  
**Versão:** 0.29<br>
**Status:** Execução local e containers documentados; deploy e operação de produção pendentes<br>
**Issue relacionada:** #13 — Criar guia de execução, configuração, deploy e operação  

### Stack de aplicação

- Frontend: React + TypeScript.
- Backend: ASP.NET Core Web API + C#.
- Versão do .NET: .NET 10 com target `net10.0`.
- Banco de dados: PostgreSQL 16.
- ORM: Entity Framework Core 10 com Npgsql.
- Migrações: Entity Framework Core Migrations.

### Arquitetura

- Clean Architecture adaptada ao MVP.
- Monólito modular.
- API Web organizada em camadas.

### Infraestrutura e entrega

- Docker e Docker Compose.
- GitHub Actions.
- VM Linux na OCI.
- Proxy reverso: Nginx implementado no Compose; destino institucional pendente.
- HTTPS: ativo na homologação com hostname temporário e certificado publicamente confiável; renovação automática pendente.
- Logs estruturados, métricas e traces: base exportável implementada; operação externa pendente.
- Backup e recuperação: ensaio local automatizado; política e infraestrutura de produção pendentes.

### Estado de implementação

- Código: backend e frontend do MVP integrados nos fluxos geral, institucional, eventos, resumo, auditoria e contas.
- Banco: PostgreSQL integrado ao backend.
- Migrations: Dezesseis migrations versionadas.
- Ambiente local: Configurado e documentado.
- Homologação: Ambiente técnico provisionado na OCI; piloto observado pendente.
- Produção: Ainda não definida.
- Containerização: Dockerfiles e Compose configurados.
- Pipeline: Workflows de código, containers, dependências e recuperação do PostgreSQL implementados.
- Lint e formatação: ESLint configurado no frontend e `dotnet format --verify-no-changes` aplicado ao backend na validação local.
- Build: Backend e frontend configurados na CI.
- Testes automatizados: 262 testes de backend na `main`, incluindo integração com PostgreSQL, além de 553 testes de frontend em 53 arquivos.
- Cobertura real: Artefato publicado pela CI; meta não definida.
- Monitoramento: Instrumentação OpenTelemetry opt-in implementada; collector, painéis e alertas pendentes.
- Backup: Dump lógico, manifesto SHA-256 e restauração isolada configurados para desenvolvimento; backup protegido de produção pendente.
- Deploy: Release `v0.4.0` implantada na homologação; produção não realizada.

### Principais alterações da versão 0.2

- Atualizada a referência da arquitetura para a versão 0.2.
- Incluída a Decisão de Stack Tecnológica v0.2 como documento relacionado.
- Registrados React e TypeScript como stack de frontend.
- Registrados ASP.NET Core Web API e C# como stack de backend.
- Registrada a proposta histórica de .NET 8 que orientou a versão 0.2; a versão 0.3 documenta o .NET 10 implementado.
- Registrados PostgreSQL, Entity Framework Core e Migrations como direcionamentos de persistência.
- Registradas Clean Architecture adaptada e monólito modular como decisões arquiteturais.
- Registrados Docker, Docker Compose, GitHub Actions e OCI como direcionamentos de infraestrutura e entrega.
- Atualizados os placeholders e comandos previstos para refletir o backend .NET e PostgreSQL.
- Preservada a baseline anterior à implementação e separadas as pendências reais de homologação, produção, monitoramento, backup e deploy.

### Principais alterações da versão 0.3

- Documentados monorepo, frontend, backend .NET 10, EF Core, PostgreSQL e migrations existentes.
- Registrados Dockerfiles, Compose, workflows e testes atuais.
- Mantidos como planejamento apenas os ambientes e controles ainda inexistentes.

### Principais alterações da versão 0.5

- Documentados os scripts de backup lógico e restauração isolada da Issue #67.
- Registrado o workflow `CI - Database recovery`, validado em Linux.
- Separado o ensaio local das decisões institucionais de retenção, RPO, RTO e contingência da Issue #30.

### Principais alterações da versão 0.6

- Registrado o rate limiting correlacionado da Issue #69.
- Documentados os limites globais e de login, health checks isentos e configuração por ambiente.
- Mantidos proxy confiável, controle distribuído, teste de carga e calibração como pendências de produção.

### Principais alterações da versão 0.7

- Registrada a auditoria transacional de login bem-sucedido e bloqueio temporário da Issue #71.
- Atualizada a baseline para 113 testes, sendo 56 de integração com PostgreSQL.
- Mantidos recuperação de acesso e encerramento explícito de sessões como pendências.

### Principais alterações da versão 0.8

- Registrado o ciclo administrativo seguro de contas da Issue #73.
- Documentadas desativação com efeito imediato, proteção do último Administrador e auditoria atômica.
- Atualizada a baseline para 124 testes, sendo 62 de integração com PostgreSQL.

### Principais alterações da versão 0.9

- Registrada a migration que permite ator nulo somente para auditorias de sistema.
- Documentadas auditoria atômica da criação de contas e proteção do downgrade.
- Atualizada a baseline para 129 testes, sendo 64 de integração com PostgreSQL.

### Principais alterações da versão 0.10

- Documentada a consulta `GET /audits`, restrita a Administrador.
- Registrados limites de período, paginação, filtros e distinção de ator de sistema.
- Atualizada a baseline para 136 testes, sendo 68 de integração com PostgreSQL.

### Principais alterações da versão 0.11

- Documentadas supervisão da portaria, cobertura pelo Vigilante e leitura geral por Transporte.
- Registrado o papel somente como contingência após homologação, com reconciliação posterior.
- Atualizada a baseline para 137 testes, sendo 69 de integração com PostgreSQL.

### Principais alterações da versão 0.13

- Sincronizada a proposta de retenção, backup, RPO, RTO e contingência da Issue #30.
- Registrado que os endpoints atuais não preservam com segurança o horário observado durante uma indisponibilidade.
- Vinculada a reconciliação autenticada e auditável à Issue #100 e à homologação institucional.

### Principais alterações da versão 0.14

- Documentada a exportação OpenTelemetry opt-in de métricas e traces da Issue #102.
- Registradas redação obrigatória de query, validação do endpoint OTLP e exclusão dos health checks dos traces.
- Separada a instrumentação existente da plataforma externa, dos painéis e dos alertas ainda pendentes.

### Principais alterações da versão 0.17

- Documentado o inicializador repetível de dados fictícios da Issue #108 e PR #109.
- Atualizada a baseline vigente para doze migrations e 175 testes, sendo 93 de integração.
- Mantida a distinção entre demonstração local, homologação e produção real.

### Principais alterações da versão 0.18

- Registrada a causa do aviso opcional de GSSAPI observado com Npgsql 10.
- Documentada a desativação somente local, sem instalar bibliotecas Kerberos desnecessárias.
- Mantida para homologação e produção a decisão explícita entre TLS verificado e GSSAPI institucional.

### Principais alterações da versão 0.19

- Registrado o workflow `CI - Demo data` da Issue #112 e PR #113.
- Documentados isolamento, credenciais efêmeras, migrations, repetição e limpeza obrigatória.
- Mantida a homologação com usuários como etapa manual e institucional.

### Principais alterações da versão 0.25

- Atualizada a baseline para 254 testes de backend e 432 testes de frontend.
- Registrados manifesto SHA-256, validação anterior à restauração e teste negativo de adulteração da Issue #308 e do PR #309.
- Mantidas como pendentes autenticidade, criptografia, armazenamento externo, RPO, RTO e validação institucional da Issue #30.

### Principais alterações da versão 0.26

- Registradas as decisões de retenção e continuidade incorporadas pelo PR #313.
- Separada a capacidade atual de RPO de 24 horas da meta de uma hora por WAL/PITR.
- Vinculados o backup protegido na OCI e a recuperação pontual às Issues #311 e #312.

### Principais alterações da versão 0.27

- Registrada a release técnica `v0.3.0` e seus manifests AMD64/ARM64 verificados.
- Atualizado o exemplo de verificação de proveniência para o canal de release.
- Documentado que a `main` valida containers sem publicar snapshots nos packages principais.

### Principais alterações da versão 0.29

- Vinculado o roteiro versionado de preflight da homologação OCI incorporado pelo PR #395.
- Separadas a consulta somente leitura, a revisão do `terraform plan` e a autorização de `terraform apply`.
- Preservado como pendente o provisionamento real e evitadas afirmações não verificadas sobre capacidade ou custo.

### Principais alterações da versão 0.30

- Registrada a release técnica `v0.4.0`, seus manifests AMD64/ARM64 e a execução de release verificada.
- Documentada a homologação OCI com VM privada, Load Balancer HTTPS, WAF, Bastion e stack conteinerizada saudável.
- Mantidos como pendentes backup externo, PITR, monitoramento, Google OIDC, carga, piloto observado e produção; hostname e certificado confiáveis foram validados depois dessa baseline.
- Registrado que mudanças na `main` exigem nova release e promoção controlada; não atualizam automaticamente a VM.

### Próximas etapas

1. Validar o documento com os professores.
2. Validar perfis, categorias, campos e comportamento da sessão com os usuários na Issue #162.
3. Revisar auditoria e controles transversais durante a homologação integrada.
4. Provisionar o backup protegido e o PITR das Issues #311 e #312 e exercitar recuperação e contingência na Issue #30.
5. Automatizar renovação, alerta e rollback do certificado publicamente confiável da homologação.
6. Validar backup, PITR, monitoramento, carga, atualização e rollback antes de qualquer produção institucional.

## Configuração Google após o PR #533 — 30/10/2026

O override `docker-compose.google.yml`, aplicado explicitamente com o Compose
de produção, exige Client ID e caminho externo do segredo, fixa o callback e
preserva a API sem porta publicada. A CI rejeita parâmetros ausentes. A stack
base não habilita o provedor automaticamente. Não aplique o Compose novo às
imagens `0.4.0`: primeiro prepare e valide uma release compatível, incluindo o
frontend, o proxy e os arquivos de segredos.

O cliente web Google foi cadastrado, mas ainda não foi habilitado/testado na VM.
Siga o [roteiro versionado de configuração](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/google-oidc-setup.md)
e preserve os dois arquivos Compose nos comandos de manutenção. Segredos não
integram esta Wiki. O estado de implantação permanece separado da `main`.

O [runbook de contingência](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/google-identity-contingency.md),
corrigido pelo PR #535, mantém Administrador Local e continuidade manual sob
orientação institucional; não cria contas de emergência ou reconciliação pronta.
Rastreabilidade: PRs #533/#535 e Issue #536.

## Promoção após o contrato de contas — PR #543

A correção de `GET /users` para `authenticationMethod` textual foi incorporada,
mas merge não atualiza as imagens da VM. Antes de promover o incremento, validar
consumidores da listagem e o candidato frontend #530 com a main atualizada,
além dos gates de segredo por arquivo, proxy, backup, migrations e rollback do
roteiro versionado. Não reutilizar nem sobrescrever a tag 0.4.0.

A avaliação do professor na hospedagem deve registrar a versão realmente
executada, separada dos candidatos locais. Contas de teste são provisionadas pelo
fluxo autorizado, com credenciais entregues por canal privado; a Wiki não é um
local para senhas. A aceitação dos quatro perfis permanece na Issue #162.
Sincronização: Issue #544, main ad54c41, PRs #543/#541.
