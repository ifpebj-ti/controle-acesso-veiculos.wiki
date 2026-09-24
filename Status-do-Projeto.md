# Status do Projeto

> **Matriz de eventos alinhada — 24 de setembro de 2026:** a Issue #270 e o PR
> #280 restringiram a criação, alteração e o cancelamento de autorizações de
> eventos ao perfil Administrador. Porteiro, Vigilante e Setor de Transporte
> continuam consultando eventos; a interface remove ações enganosas e posiciona
> a consulta do Transporte em Supervisão, enquanto a API permanece como
> autoridade e rejeita mutações diretas com HTTP 403. A validação integrada
> aprovou 235 testes de backend e 356 de frontend, além de Compose, CodeQL,
> Dependency Review e imagens AMD64/ARM64. Essa integração não representa
> liberação para produção. Pedestres e bicicletas permanecem como evolução
> futura, fora do núcleo veicular atual.
>
> **Credenciais temporárias e primeiro acesso — 23 de setembro de 2026:** as
> Issues #258, #260 e #261 foram integradas pelo PR #259. O servidor gera uma
> credencial temporária aleatória, expirável e de uso único, devolvida somente
> uma vez e armazenada apenas como hash. O primeiro login fica restrito à criação
> da senha permanente; a conclusão revoga sessões anteriores e invalida tokens
> pela versão da credencial. O Administrador pode redefinir a credencial de outra
> conta ativa com motivo obrigatório e auditoria transacional, mas não escolhe a
> senha permanente. O frontend implementa a exibição única em memória, a troca
> obrigatória e os estados de expiração e redefinição. A integração validou 232
> testes de backend, 354 de frontend, PostgreSQL real, fluxos em navegador,
> acessibilidade, Docker AMD64/ARM64, dados fictícios repetíveis, Dependency
> Review e CodeQL. Canal de entrega, responsável institucional pela recuperação
> e identificador principal continuam pendentes nas Issues #162 e #220.
>
> **Release técnica 0.2.0 — 21 de setembro de 2026:** a tag anotada `v0.2.0` e a
> [GitHub Release](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.2.0)
> apontam para o commit de `main` `149c3c4`. A
> [execução `35556008849`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/35556008849)
> reconstruiu,
> analisou e publicou as tags semânticas de backend e frontend, aprovou o smoke
> test integrado e a baseline passiva do OWASP ZAP e verificou os manifestos
> `linux/amd64` e `linux/arm64`. Proveniência SLSA e SBOMs SPDX 2.3 foram
> verificados contra os digests imutáveis. Esta é uma release técnica para
> demonstração e avaliação; não representa deploy, homologação institucional ou
> autorização para produção.

> **Metadados das atestações OCI — 16 de setembro de 2026:** a Issue #230 e o
> PR #231 restringiram `artifact-metadata: write` ao job que monta e atesta os
> manifestos. Na execução pós-merge `35054736853`, backend e frontend foram
> publicados para AMD64 e ARM64, os dois manifestos receberam proveniência e
> dois SBOMs cada, e os jobs de manifesto terminaram sem anotações. A permissão
> registra onde o artefato atestado está armazenado; ela não concede acesso aos
> jobs de Pull Request, build, scan ou publicação por arquitetura.

> **Baseline DAST passiva — 16 de setembro de 2026:** a Issue #227 e o PR #228
> integraram o OWASP ZAP 2.17.0 ao ambiente descartável do Docker Compose na CI.
> O scanner verifica a superfície pública do frontend e os cabeçalhos HTTP sem
> executar ataques ativos, bloqueia achados classificados como `FAIL` e preserva
> relatórios HTML, JSON e Markdown por 14 dias. A validação técnica do PR percorreu
> 7 URLs, com 63 regras aprovadas, nenhum `FAIL` e quatro `WARN` revisáveis. Isso
> amplia a defesa automatizada, mas não comprova ausência de vulnerabilidades:
> fluxos autenticados, HTTPS, ambiente institucional e pentest autorizado
> continuam fora dessa baseline. A Issue #219 foi encerrada após a decisão de
> utilizar GitHub Code Quality e os controles nativos existentes, sem manter uma
> dependência operacional do SonarQube Cloud.

> **Retrato técnico atual — 23 de setembro de 2026:** a `main` incorpora os
> fluxos funcionais do MVP no backend e no frontend, PostgreSQL com 15
> migrations, containers verificados e pipelines de código, dependências,
> imagens, dados fictícios e recuperação do banco. A suíte integrada reúne 232 testes
> de backend, incluindo integração com PostgreSQL real via Testcontainers, e 354
> testes de frontend. O servidor implementa
> access token curto, renovação por cookie `HttpOnly`, rotação, revogação,
> proteção CSRF, logout, atualização progressiva de hashes e credenciais
> temporárias de uso único com troca obrigatória. O frontend
> integra restauração e renovação sem persistir tokens e coordena o encerramento
> entre abas, além do provisionamento e da redefinição administrativa sem
> persistir o segredo temporário. O Nginx local
> aplica CSP e cabeçalhos defensivos verificados pela CI, mas HTTPS, segredos,
> backup externo, observabilidade operada e deploy institucional continuam
> pendentes. Homologação com os quatro perfis, regras finais, retenção e
> contingência não estão aprovadas e permanecem nas Issues #162 e #30. A
> baseline DAST passiva e a publicação OCI multi-arquitetura da release foram
> confirmadas na [execução `35556008849`](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/35556008849);
> os relatórios ZAP dessa execução são
> preservados como artefato por 14 dias. O GitHub Code Quality nativo, os testes,
> lint, CodeQL, Dependency Review, Trivy e ZAP formam a estratégia automatizada
> atual; o SonarQube Cloud foi descartado na Issue #219 para evitar dependência
> de um serviço externo que exige manutenção contínua.
>
> As entradas datadas abaixo preservam o histórico incremental. Quando uma
> afirmação histórica divergir deste retrato, prevalece o estado da `main` e dos
> checks atuais.

> **Publicação OCI multi-arquitetura — 15 de setembro de 2026:** a Issue #218 e
> o PR #224 passaram a validar e publicar backend e frontend para
> `linux/amd64` e `linux/arm64`. A execução `35022984248`, no commit de merge
> `5c278ec`, aprovou build e scan por arquitetura, rejeição de vulnerabilidades
> críticas e altas corrigíveis, quatro SBOMs, smoke test integrado, publicação e
> montagem dos manifestos. A inspeção externa confirmou exatamente as duas
> plataformas nos digests `sha256:0330de81...d62` (backend) e
> `sha256:4b803ddb...84a` (frontend). Cada manifesto possui uma atestação SLSA de
> proveniência e duas SPDX 2.3 verificadas contra o repositório, o workflow e
> `refs/heads/main`. Isso fortalece a cadeia de entrega, mas não representa deploy
> ou liberação para produção institucional.

> **Fluxo consecutivo de entradas gerais — 9 de setembro de 2026:** a Issue
> #167 e o PR #168 incorporaram dois caminhos de conclusão em
> `/acessos/novo`. “Registrar e continuar” limpa os dados somente após sucesso,
> anuncia a conclusão e devolve o foco à placa; “Registrar e ver acessos” abre a
> lista operacional. Falhas preservam os valores, removem sucesso antigo e as
> duas ações permanecem bloqueadas durante a requisição. A `main` possui 134
> testes frontend em 21 arquivos. A validação técnica em teclado e nas larguras
> 390 × 844 e 1440 × 1000 foi concluída, mas a utilidade do atalho e a aprovação
> institucional permanecem pendentes na Issue #162.
>
> **Clareza do estado do MVP e limpeza do frontend — 8 de setembro de 2026:** a
> Issue #169 e o PR #170 corrigiram o aviso global para informar que o MVP está
> integrado à API, sem confundir integração técnica com homologação
> institucional ou liberação para produção. Arquivos sem referência do scaffold
> inicial foram removidos, preservando a identidade visual em uso. A `main`
> possui 130 testes frontend em 21 arquivos, e os checks de frontend,
> dependências e containers foram aprovados.
>
> **Consulta da auditoria no frontend — 8 de setembro de 2026:** a Issue #161 e
> o PR #164 integraram `GET /audits` à área do Administrador em modo somente
> leitura. A interface filtra por período, ação, entidade, registro, usuário e
> origem, pagina resultados e distingue validação local ou da API, vazio, falha
> e acesso negado. Detalhes e estados JSON são exibidos como texto seguro. Os
> 129 testes frontend e os checks de frontend, dependências e containers foram
> aprovados. Homologação em navegador, com tecnologias assistivas e com os quatro
> perfis permanece pendente na Issue #162.
>
> **Administração de contas no frontend — 8 de setembro de 2026:** a Issue #158
> e o PR #159 conectaram a área do Administrador ao catálogo autenticado de
> contas. A interface pesquisa por nome ou e-mail, filtra por situação, pagina,
> cria, desativa e reativa contas conforme o contrato da API. Estados de
> carregamento, vazio, falha, acesso negado e recarga após mutação persistida são
> distintos; erros de campo possuem associação acessível e operações duplicadas
> são bloqueadas. A terminologia não presume vínculo funcional nem e-mail
> institucional. Naquele incremento, os 118 testes frontend e os checks de
> frontend, dependências e containers foram aprovados. A consulta da auditoria
> foi integrada posteriormente pelo PR #164. Recuperação de senha, homologação
> em navegador e validação institucional permanecem pendentes.
>
> **Resumo operacional no frontend — 8 de setembro de 2026:** a Issue #155 e o
> PR #156 substituíram os indicadores demonstrativos da Visão geral pela consulta
> autenticada de `GET /operations/daily-summary`. Os quatro perfis consultam uma
> data local e recebem totais agregados dos acessos gerais, da frota institucional
> e dos eventos, sem pessoas ou veículos. A tela diferencia carregamento, dia sem
> movimentações, falha com nova tentativa e acesso negado; falhas não preservam
> totais antigos nem apresentam zero como quantidade conhecida. Os 104 testes
> frontend e os checks de frontend, containers e dependências foram aprovados.
> Homologação em navegador, com tecnologias assistivas e com os usuários permanece
> pendente.
>
> **Utilizações institucionais no frontend — 7 de setembro de 2026:** a Issue
> #152 e o PR #153 conectaram a saída, as utilizações abertas, o retorno e o
> histórico institucional aos contratos reais da API. Porteiro e Vigilante
> operam saídas e retornos; Setor de Transporte consulta o histórico;
> Administrador possui ambas as visões conforme a política do servidor. A tela
> diferencia validação local, erros de campo da API, falha de consulta, acesso
> negado e resposta vazia; protege mutações duplicadas e permite repetir somente
> a recarga quando uma mutação já foi persistida. Os 91 testes frontend e os
> checks de frontend, containers e dependências foram aprovados. Homologação em
> navegador, com tecnologias assistivas e com os usuários permanece pendente.
>
> **Autorizações de eventos no frontend — 7 de setembro de 2026:** a Issue #148
> e o PR #149 conectaram a tela de eventos à consulta e manutenção autenticadas
> da API. Os quatro perfis autenticados podem consultar; Setor de Transporte e
> Administrador podem criar, editar e cancelar, enquanto Porteiro e Vigilante
> permanecem em modo de conferência. A interface separa vigência, quantidade
> prevista, entradas registradas e quantidade restante, representa regras por
> placa ou cota e diferencia validação local, falha de consulta e falha apenas na
> recarga após uma mutação persistida. Os 73 testes frontend e os checks de
> frontend, containers e dependências foram aprovados. Testes manuais e
> homologação institucional permanecem pendentes.
> Essa era a matriz daquele incremento e foi substituída pela decisão da Issue
> #270, integrada pelo PR #280 em 24 de setembro de 2026.
>
> **Catálogo de motoristas no frontend — 7 de setembro de 2026:** a Issue #141
> e o PR #142 conectaram a tela de motoristas institucionais ao catálogo ativo da
> API. Os quatro perfis autenticados podem consultar; Setor de Transporte e
> Administrador podem autorizar e desativar, enquanto Porteiro e Vigilante
> permanecem em modo de conferência. O documento é utilizado somente na
> autorização e não é devolvido nem exibido pela interface. A tela diferencia
> carregamento, vazio, falha e acesso negado, bloqueia operações duplicadas e
> associa erros aos campos para tecnologias assistivas. Os 56 testes frontend e
> os checks de frontend, containers e dependências foram aprovados. Edição e
> consulta de inativos dependem de contratos futuros. Não houve homologação
> institucional.
>
> **Catálogo institucional no frontend — 4 de setembro de 2026:** a Issue #138
> e o PR #139 conectaram a tela de frota ao catálogo ativo da API. Os quatro
> perfis autenticados podem consultar; Setor de Transporte e Administrador podem
> criar, editar e desativar, enquanto Porteiro e Vigilante permanecem em modo de
> conferência. A interface valida contratos e campos, diferencia carregamento,
> vazio, falha e acesso negado, confirma desativações, bloqueia operações
> duplicadas e associa erros aos campos para tecnologias assistivas. Os 44 testes
> frontend e os checks de frontend, containers e dependências foram aprovados.
> A API lista somente ativos, portanto reativação visual depende de um contrato
> futuro de consulta de inativos. Não houve homologação institucional.
>
> **Testes e acessibilidade do frontend — 3 de setembro de 2026:** a Issue #120
> e o PR #137 incorporaram 32 testes em 8 arquivos com Vitest, Testing Library e
> axe-core. Login, layout autenticado, entrada geral, acessos em aberto e histórico
> possuem cobertura automatizada de comportamento e acessibilidade. O menu móvel
> passou a controlar foco, fechar com `Escape` e restaurar o foco ao acionador. A
> CI executa a suíte antes do build. Onze checks foram aprovados no PR. Contraste
> real, zoom, responsividade e tecnologias assistivas permanecem como validações
> manuais e não houve homologação institucional.
>
> **Integração do fluxo geral no frontend — 3 de setembro de 2026:** a Issue
> #118 e o PR #136 conectaram à API as telas de registro de entrada, acessos em
> aberto, encerramento manual e histórico paginado. Os fluxos respeitam os
> perfis atuais do backend, validam os contratos recebidos e distinguem
> carregamento, sucesso vazio, indisponibilidade e acesso negado. Falhas removem
> dados antigos sem apresentar contadores zerados como se fossem resultados
> confirmados. Lint, build, 25 testes frontend, revisão de dependências e testes
> de containers foram aprovados. A entrega permanece destinada a
> desenvolvimento e QA até a homologação institucional. Naquela etapa, frota,
> eventos, administração e visão geral ainda não estavam integralmente conectados
> à API; o catálogo ativo da frota foi concluído depois pelo PR #139.

> **Atualização do frontend — 2 de setembro de 2026:** a Issue #127 e o PR #135
> alinharam o protótipo do fluxo geral de veículos ao escopo vigente dos
> Formulários nº 01 e nº 02. O registro geral passou a tratar placa, condutor,
> categoria e objetivo como dados centrais, mantendo o uso da frota
> institucional em fluxo separado. Foram removidas da interface hipóteses sem
> contrato aprovado, como previsão de permanência, alerta por tempo e descarte
> automático ou autorizado após prazo fixo. Lint, 10 testes frontend, build,
> revisão de dependências e testes de containers foram aprovados. Os registros
> operacionais ainda eram demonstrativos nessa etapa; a integração prevista na
> Issue #118 foi concluída posteriormente pelo PR #136.

> **Atualização de QA da demonstração — 31 de agosto de 2026:** a Issue #112 e a
> PR #113 adicionaram o workflow `CI - Demo data` à `main`, no commit `70b2112`.
> Em Linux, ele aplica migrations, provisiona o Administrador e executa duas
> vezes os cenários fictícios do MVP em infraestrutura descartável. As execuções
> de `push` e `pull_request` foram aprovadas. Isso reduz regressões antes da
> apresentação, mas não substitui a validação de Eurico e dos usuários.

> **Atualização de conexão local — 31 de agosto de 2026:** a Issue #110 e a PR
> #111 desabilitaram a tentativa opcional de GSSAPI somente nas conexões locais
> por senha. Bootstrap, readiness, Compose e 175 testes foram aprovados sem o
> aviso de biblioteca Kerberos ausente. A mudança não substitui TLS: homologação
> e produção ainda precisam escolher certificados verificados ou GSSAPI
> institucional conforme a infraestrutura definitiva.

> **Atualização de preparação para demonstração — 31 de agosto de 2026:** a
> Issue #108 e a PR #109 adicionaram à `main`, no commit `4157cf9`, um conjunto
> repetível de dados exclusivamente fictícios. O inicializador opera pelos
> endpoints autenticados, aceita somente loopback, protege credenciais e cobre
> contas operacionais, acessos geral e institucional, evento e resumo diário.
> Isso melhora a preparação da apresentação, mas não representa homologação já
> realizada nem autoriza uso de dados institucionais.

> **Atualização de inventário da cadeia de entrega — 31 de agosto de 2026:** a
> Issue #106 e a PR #107 adicionaram SBOM SPDX 2.3 às imagens publicadas. A
> execução da `main` no commit `83fdd5e` concluiu com sucesso, e as atestações
> foram verificadas exigindo repositório, workflow e `refs/heads/main`: 128
> pacotes no backend e 72 no frontend. O SBOM melhora rastreabilidade, mas não
> substitui o scan de vulnerabilidades nem uma futura política de admissão.

> **Atualização de segurança da cadeia de entrega — 31 de agosto de 2026:** a
> Issue #104 e a PR #105 adicionaram proveniência SLSA v1 às imagens de backend e
> frontend publicadas no GHCR. A execução da `main` no commit `4287e57` concluiu
> build, scan, smoke test, publicação e atestação, e os dois artefatos foram
> verificados exigindo o repositório, o workflow assinante e a origem
> `refs/heads/main`. A geração e atestação de SBOM foi concluída na Issue #106.

> **Atualização de observabilidade — 31 de agosto de 2026:** a Issue #102 e a PR
> #103 adicionaram OpenTelemetry opt-in com traces ASP.NET Core, métricas HTTP e
> métricas do runtime exportáveis por OTLP. Health checks não geram traces,
> valores de query permanecem redigidos e endpoints OTLP com credenciais são
> rejeitados. Collector, armazenamento, painéis, alertas e operação real seguem
> pendentes. Consulte [Observabilidade](Observabilidade).

> **Atualização de continuidade — 31 de agosto de 2026:** a Issue #30 recebeu,
> pela PR #98, uma proposta versionada de retenção, backup, recuperação e
> contingência, além de um formulário mínimo para indisponibilidade. O backup
> lógico e a restauração isolada seguem comprovados localmente e na CI. A política
> institucional, os responsáveis, a infraestrutura de produção, RPO/RTO e o
> exercício com usuários reais continuam pendentes de homologação. A Issue #100
> reserva a reconciliação segura e auditável, sem improvisar registros retroativos
> com os endpoints atuais. Consulte [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade).

> **Atualização de QA/infraestrutura — 31 de agosto de 2026:** a Issue #92 e a
> PR #93 adicionaram um smoke test integrado e descartável do Docker Compose. A
> CI agora comprova que PostgreSQL, API e frontend iniciam juntos, exige readiness
> saudável da API e resposta HTTP do frontend, e remove containers, rede e volume
> ao final. A publicação no GHCR depende dessa verificação. O job passou na
> `main` no commit `2a4649d`.

> **Atualização de infraestrutura — 31 de agosto de 2026:** a Issue #90 e a
> PR #91 habilitaram a publicação verificada das imagens de backend e frontend no
> GitHub Container Registry após integração na `main`. O workflow executou build,
> Trivy e push das duas imagens com sucesso no commit `182b999`. As tags por SHA
> foram confirmadas diretamente no registry. Essa entrega completa a fundação de
> registry da Unidade 1, mas não representa deploy, homologação ou produção.

> **Baseline de implementação — 30 de agosto de 2026:** a `main` contém a
> fundação técnica, PostgreSQL/EF Core, doze migrations, containers e CI
> endurecidos, 175 testes, autenticação JWT, ciclo administrativo de contas, consulta administrativa da auditoria, controles
> transversais de requisição, os fluxos geral e institucional, autorizações de eventos com consumo concorrente de cotas e resumo operacional diário.
> As telas operacionais, auditoria dos demais fluxos, correções de identidade ou horários,
> backup protegido de produção, homologação e produção permanecem pendentes; o
> backup lógico e a restauração isolada já são verificáveis no ambiente local.
> Esta baseline prevalece sobre estados históricos mantidos abaixo para preservar
> a evolução acadêmica. Rastreabilidade recente: Issues #69, #71, #73, #75, #77, #79, #82 e #86; PRs #70, #72, #74, #76, #78, #80, #85 e #87.

## 1. Identificação

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Data de referência:** 24 de setembro de 2026<br>
**Versão do documento:** 0.41<br>
**Status geral:** Fluxos geral e institucional, catálogos, autorização básica de eventos, resumo operacional, administração de contas, primeiro acesso obrigatório e consulta da auditoria integrados no frontend; produto ainda não validado nem pronto para operação real<br>

---

## 2. Situação atual

O projeto está na fase de implementação incremental. O levantamento, o escopo do MVP e a arquitetura continuam sujeitos à validação, enquanto a fundação técnica já está versionada.

A equipe avançou da etapa de levantamento e análise documental para a definição preliminar do MVP, arquitetura, segurança, testes, operação e stack tecnológica.

Já existem documentos estruturados sobre:

- Processo atual da portaria.
- Visão do projeto.
- Requisitos e backlog.
- Regras de negócio.
- MVP e Fluxo Digital.
- Modelo de Dados.
- Arquitetura de Software — arc42.
- Segurança e Privacidade.
- Estratégia de Testes.
- Guia de Execução, Configuração, Deploy e Operação.
- Decisão de Stack Tecnológica.
- Organização da Wiki.
- Acompanhamento das atividades no GitHub.

Já estão implementados o monorepo, o frontend funcional, o backend .NET 10, o domínio e a persistência, o PostgreSQL 16 no Compose, 15 migrations, Docker/CI endurecidos, autenticação com sessão renovável integrada, credencial temporária de uso único, troca obrigatória no primeiro acesso, redefinição administrativa auditada, consulta administrativa da auditoria, controles transversais, os fluxos geral e institucional, as autorizações de eventos, o resumo operacional diário e a exportação OpenTelemetry opcional. Entradas podem consumir placa específica ou cota por tipo, com validação de vigência e concorrência no PostgreSQL. A matriz do MVP permite ao Transporte supervisionar e consultar o histórico geral sem operar ou corrigir registros; nos eventos, somente Administrador cria, altera ou cancela, enquanto os quatro perfis consultam. O resumo por data institucional agrega movimentos, registros herdados do dia anterior e acessos vinculados a eventos sem expor pessoas ou veículos. A validação integrada mais recente aprovou 235 testes de backend e 356 de frontend.

A administração de contas, a consulta somente leitura da trilha de auditoria, a renovação transparente da sessão e o primeiro acesso obrigatório estão integrados no frontend. Permanecem pendentes correções de placa, condutor ou horários, correções institucionais, o canal institucional de entrega e recuperação de credenciais, ambiente de homologação, deploy, backup protegido de produção e plataforma externa de monitoramento. O ambiente local já possui dump lógico, restauração completa em banco isolado e verificação contínua no GitHub Actions; a API já oferece sinais OTLP, mas ainda não possui collector, painéis ou alertas. Isso não substitui as decisões institucionais das Issues #30, #162 e #220; por isso, o sistema não está pronto para uso real na portaria.

As decisões documentadas continuam preliminares até serem validadas pela equipe, pelos professores, pelo cliente e pelos responsáveis envolvidos no processo.

---

## 3. Feedback do cliente

A equipe apresentou a evolução do projeto e recebeu retorno positivo sobre o levantamento e a compreensão do funcionamento atual da portaria.

O feedback mais relevante foi:

- O levantamento da portaria foi considerado relevante.
- Os participantes compreenderam o processo atual baseado em formulários e controles manuais.
- A equipe foi autorizada a continuar o projeto.
- O sistema deve começar pelo fluxo atual de veículos.
- As outras planilhas poderão ser incorporadas futuramente.
- Nem tudo que existe no papel precisa ser levado para o sistema.
- Os campos devem ser avaliados antes de se transformarem em telas ou tabelas.
- O sistema deve melhorar o fluxo atual, e não apenas reproduzir a burocracia existente.

A decisão principal é:

```text
Digitalizar o que é necessário,
simplificar o que for possível,
preservar a rastreabilidade
e deixar expansões para fases futuras.
```

---

## 4. Atividades concluídas

### 4.1. Organização do repositório

- Repositório criado no GitHub.
- Branch principal `main` identificada.
- Branch de documentação `docs/update` identificada.
- Proteção da branch principal configurada, conforme informado.
- README estruturado.
- Licença adicionada ao repositório.
- Issues criadas para acompanhamento.
- GitHub Project configurado.
- Wiki criada.
- Página inicial da Wiki organizada por categorias.
- Seções de Projeto, Produto, Arquitetura, Segurança, Operação e Qualidade organizadas.
- Página MVP e Fluxo Digital adicionada à Wiki.
- Página Arquitetura de Software adicionada à Wiki.
- Página Decisão de Stack Tecnológica adicionada à Wiki.
- Página Segurança e Privacidade adicionada à Wiki.
- Página Estratégia de Testes adicionada à Wiki.
- Página Guia de Execução, Configuração, Deploy e Operação adicionada à Wiki.

### 4.2. Levantamento do processo

- Levantamento inicial realizado com porteiro.
- Conversa realizada com porteira em início de atividade.
- Reunião realizada com Eurico Lopes, do Setor de Transporte.
- Processo de entrada preliminarmente descrito.
- Processo de saída preliminarmente descrito.
- Troca de turno documentada.
- Atuação do porteiro identificada.
- Atuação do vigilante identificada.
- Atuação do Setor de Transporte identificada.
- Relação preliminar com SEGAI identificada.
- Participação do Setor de Segurança identificada.
- Fluxos de eventos, treinos, jogos, caminhadas e mototáxis levantados.
- Problemas relacionados à catraca registrados.
- Dificuldades de conferência, arquivamento, listas desatualizadas e consultas históricas registradas.

### 4.3. Formulários

Os sete formulários foram recebidos e analisados.

Foram identificados:

- Nome de cada formulário.
- Finalidade preliminar.
- Campos existentes.
- Diferenças entre os formulários.
- Relação dos documentos com o controle veicular.
- Campos específicos dos veículos institucionais.
- Campos específicos do controle geral de veículos.
- Formulários relacionados a pessoas sem veículo.

Os formulários foram classificados da seguinte forma:

| Formulário | Finalidade | Situação no projeto |
|---:|---|---|
| Nº 01 | Controle de saída e entrada dos veículos do campus | Núcleo inicial |
| Nº 02 | Controle geral de entrada e saída de veículos | Núcleo inicial |
| Nº 03 | Controle de entrada e saída de pedestres | Contexto ou expansão futura |
| Nº 04 | Controle de pedestres para caminhada ou atividade física | Contexto ou expansão futura |
| Nº 05 | Controle de entrada e saída de visitantes | Contexto ou expansão futura |
| Nº 06 | Controle de entrada e saída de servidores | Contexto ou expansão futura |
| Nº 07 | Controle de entrada e saída de terceirizados | Contexto ou expansão futura |

### 4.4. Documentação criada ou atualizada

Foram criados ou atualizados os seguintes documentos:

| Documento | Versão | Situação |
|---|---:|---|
| Processo Atual da Portaria | 0.4 | Levantamento preliminar complementado |
| Visão do Projeto | 0.2 | Preliminar, com foco no controle veicular |
| Ata da Reunião com o Setor de Transporte | Atual | Documento de apoio ao levantamento |
| Requisitos e Backlog | 0.3 | Preliminar, atualizado após definição do MVP |
| MVP e Fluxo Digital | 0.1 | Preliminar, publicado na Wiki |
| Regras de Negócio | 0.1 | Preliminar, publicada na Wiki |
| Modelo de Dados | 0.5 | Modelo físico inicial separado da baseline conceitual histórica |
| Arquitetura de Software — arc42 | 0.5 | Estado da persistência e pendências funcionais atualizados |
| Segurança e Privacidade | 0.1 | Preliminar, publicada na Wiki |
| Estratégia de Testes | 0.3 | Preliminar, atualizada com a stack |
| Guia de Execução, Configuração, Deploy e Operação | 0.2 | Preliminar, atualizada com a stack |
| Decisão de Stack Tecnológica | 0.2 | Decisão técnica confirmada pela equipe, pendente de validação pelos professores |
| Status do Projeto | 0.3 | Atualizado continuamente |

### 4.5. Regras de negócio

O documento de Regras de Negócio foi criado e publicado na Wiki.

Foram documentadas regras preliminares relacionadas a:

- Entrada de veículos.
- Saída de veículos.
- Veículos institucionais.
- Condutores e motoristas.
- Placas.
- Objetivo do acesso.
- Quilometragem.
- Itinerário.
- Eventos.
- Treinos e jogos.
- Caminhadas com veículos relacionados.
- Mototáxis.
- Veículos que permanecem no campus.
- Recusas de acesso.
- Troca de turno.
- Conferência.
- Arquivamento.
- Correções.
- Auditoria.
- Perfis e permissões.
- Segurança e privacidade.
- Contingência.

A Issue #7 — Criar regras de negócio iniciais — foi considerada concluída após a criação do documento na Wiki.

### 4.6. MVP e Fluxo Digital

O documento MVP e Fluxo Digital foi criado para consolidar o primeiro incremento do sistema antes da arquitetura e da implementação.

Foram definidos preliminarmente:

- Fluxo digital de entrada de veículo.
- Fluxo digital de saída de veículo.
- Fluxo de veículo institucional.
- Fluxo de correção rastreável.
- Campos que devem ser mantidos.
- Campos que dependem de confirmação.
- Campos possivelmente eliminados ou substituídos.
- Perfis iniciais.
- Funcionalidades incluídas no MVP.
- Funcionalidades condicionais.
- Funcionalidades fora do escopo inicial.
- Impactos no Modelo de Dados.

O documento reforça que o sistema não deve copiar automaticamente todas as planilhas para telas digitais.

### 4.7. Modelo de dados

O Modelo de Dados preliminar foi criado e revisado.

A versão atual considera as entidades:

- Pessoa.
- Veículo.
- PessoaVeiculo.
- CategoriaAcesso.
- RegistroAcesso.
- UsoVeiculoInstitucional.
- Usuário.
- Perfil.
- Auditoria.

Também foram documentados:

- Atributos.
- Relacionamentos.
- Cardinalidades.
- Modelo conceitual.
- Modelo lógico preliminar.
- Tipos PostgreSQL preliminares.
- Regras de integridade.
- Estados dos registros.
- Dicionário de dados.
- Campos pendentes.
- Controles preliminares de acesso.
- Rastreabilidade com requisitos e regras de negócio.
- Diretrizes para uso de PostgreSQL.
- Diretrizes para uso de Entity Framework Core.
- Diretrizes para migrations futuras.

O Modelo de Dados ainda não representa o banco implementado, as migrations implementadas ou um modelo físico definitivo.

### 4.8. Arquitetura de Software

O documento Arquitetura de Software foi criado usando arc42 adaptado ao escopo do projeto.

A arquitetura documenta:

- Problema de negócio.
- Objetivos de qualidade.
- Restrições.
- Contexto e escopo.
- Estratégia de solução.
- Visão de blocos.
- Visão de execução.
- Visão de implantação.
- Conceitos transversais.
- Decisões arquiteturais.
- Riscos e dívida técnica.
- Glossário.
- Status, validação e próximas etapas.

A arquitetura considera:

- Aplicação web.
- Monólito modular.
- Clean Architecture adaptada ao MVP.
- Frontend React com TypeScript.
- Backend ASP.NET Core Web API com C#.
- PostgreSQL.
- Entity Framework Core.
- Docker e Docker Compose.
- GitHub Actions.
- VM Linux na OCI como infraestrutura futura.

### 4.9. Segurança e privacidade

O documento Segurança e Privacidade foi criado e publicado na Wiki.

Foram documentadas diretrizes preliminares relacionadas a:

- Finalidade dos dados.
- Minimização de dados.
- Menor privilégio.
- Autenticação.
- Senha armazenada somente como hash.
- Perfis e permissões.
- Auditoria.
- Correções controladas.
- Integridade.
- Proteção de RG ou CPF, caso sejam aprovados.
- Proteção de segredos.
- Backup e recuperação.
- Retenção.
- Exportação.
- Logs e monitoramento.
- Contingência.
- Gestão de incidentes.
- Desenvolvimento seguro.

### 4.10. Estratégia de testes

O documento Estratégia de Testes foi criado e atualizado.

Foram definidos preliminarmente:

- Testes unitários.
- Testes de integração.
- Testes de API ou camada de aplicação.
- Testes de interface.
- Testes de aceitação.
- Testes exploratórios.
- Testes de segurança.
- Testes de privacidade.
- Testes de autenticação e autorização.
- Testes de auditoria.
- Testes de contingência.
- Testes de desempenho e carga.
- Dados fictícios e anonimizados.
- Critérios de entrada e saída.
- Rastreabilidade entre requisitos e testes.
- Integração futura com issues, Pull Requests e pipeline.
- Meta preliminar de cobertura de 70% para componentes e fluxos críticos.

A estratégia não afirma que testes, pipeline, cobertura, homologação ou carga já foram implementados.

### 4.11. Guia de execução, configuração, deploy e operação

O Guia de Execução, Configuração, Deploy e Operação foi criado e atualizado.

O documento contempla:

- Pré-requisitos.
- Estrutura prevista do monorepo.
- Organização de pastas.
- Variáveis de ambiente.
- Proteção de segredos.
- Convenções de branch.
- Convenções de commits.
- Fluxo de Pull Request.
- Revisão de código.
- Execução local planejada.
- Testes, lint e build planejados.
- Containerização futura.
- Pipeline futura.
- Ambientes de desenvolvimento, homologação e produção.
- Estratégia de deploy.
- Operação inicial.
- Logs, monitoramento, backup e recuperação.
- Contingência.
- Checklists de funcionalidade, merge, deploy e demonstração.

### 4.12. Decisão de stack tecnológica

A equipe definiu preliminarmente:

```text
Stack de aplicação
- Frontend: React + TypeScript
- Backend: ASP.NET Core Web API + C#
- Banco de dados: PostgreSQL
- ORM e migrations: Entity Framework Core

Arquitetura
- Clean Architecture adaptada ao MVP
- Monólito modular

Infraestrutura e entrega
- Docker e Docker Compose
- GitHub Actions
- VM Linux na OCI
```

A versão implementada do backend é:

```text
.NET 10
Target Framework: net10.0
Entity Framework Core: 10
PostgreSQL: 16
```

A compatibilidade acadêmica da stack ainda pode ser revisada com os professores, mas a documentação deve registrar o estado implementado e não uma proposta anterior.

---

## 5. Escopo atual

### 5.1. Núcleo inicial do MVP

O núcleo inicial está concentrado nos Formulários nº 01 e nº 02 e deverá considerar:

- Autenticação básica.
- Perfis básicos.
- Cadastro de veículos.
- Cadastro de pessoas relacionadas a veículos.
- Relação entre pessoas e veículos.
- Registro de entrada.
- Registro de saída.
- Registro de placa, quando aplicável.
- Registro de condutor.
- Registro de motorista institucional.
- Registro de objetivo.
- Classificação do acesso.
- Consulta por veículo.
- Consulta por placa.
- Consulta por condutor.
- Consulta por motorista.
- Consulta por período.
- Identificação de veículos sem saída.
- Identificação de veículos institucionais sem retorno.
- Registro de quilometragem de saída e entrada.
- Registro de itinerário.
- Conferência pelo Setor de Transporte.
- Correções controladas.
- Histórico de alterações.
- Perfis e permissões.
- Registro do usuário responsável pelas operações.

### 5.2. Funcionalidades condicionais

Os itens abaixo poderão ser avaliados após validação e priorização:

- Registro de recusa de acesso.
- Registro de permanência excepcional.
- Registro de mototáxi.
- Registro de evento com veículo.
- Registro de ocorrência simples.
- Veículos de discentes residentes.
- Exportação autorizada.
- Relatórios básicos.

### 5.3. Fora do escopo inicial

Não fazem parte do núcleo inicial:

- Controle geral de pedestres.
- Visitantes que entram a pé.
- Caminhadas sem veículo.
- Pessoas que entram para jogar bola sem veículo.
- Controle geral de servidores sem relação com veículos.
- Controle geral de terceirizados sem relação com veículos.
- Gestão de crachás.
- Reconhecimento facial.
- Reconhecimento automático de placas.
- Automação da catraca.
- Integração com câmeras.
- Integração com sensores.
- Controle de vagas.
- Vigilância completa do campus.
- Liberação automática de acesso.
- Integração com outros sistemas institucionais.
- Relatórios gerenciais avançados.

---

## 6. Principais problemas identificados

- Dependência de formulários físicos.
- Dificuldade para localizar documentos antigos.
- Conferência manual.
- Arquivamento em papel.
- Possibilidade de perda ou deterioração dos registros.
- Dificuldade durante a troca de turno.
- Aumento de erros nos horários de pico.
- Necessidade de refazer formulários quando ocorre erro.
- Falta de rastreabilidade das alterações.
- Dificuldade para localizar motoristas relacionados a multas.
- Dificuldade para identificar veículos que permanecem no campus.
- Dificuldade para pesquisar por placa, pessoa, veículo ou período.
- Dúvidas no preenchimento do tipo de veículo.
- Listas de pessoas autorizadas desatualizadas.
- Dependência de planilhas e memória dos porteiros.
- Catraca sem motor, empenada e quebrada.
- Ausência de solução digital integrada.

---

## 7. Principais descobertas

### 7.1. Formulário nº 01

O Formulário nº 01 possui campos para:

- Data.
- Porteiro.
- Assinatura.
- Veículo.
- Placa.
- Quilometragem de saída.
- Horário de saída.
- Quilometragem de entrada.
- Horário de entrada.
- Motorista.
- Itinerário.

Esse formulário é a principal referência para o controle de veículos institucionais.

### 7.2. Formulário nº 02

O Formulário nº 02 possui campos para:

- Data.
- Porteiro.
- Assinatura.
- Nome completo do condutor.
- RG ou CPF.
- Veículo.
- Placa.
- Horário de entrada.
- Horário de saída.
- Objetivo.

Esse formulário é a principal referência para o controle geral de entrada e saída de veículos.

### 7.3. Campos pendentes

Ainda precisam ser confirmados:

- Obrigatoriedade do RG ou CPF.
- Tipo de documento aceito.
- Significado exato do campo “veículo”.
- Tipos oficiais de veículos.
- Obrigatoriedade da placa por categoria.
- Formato do campo objetivo.
- Significado do itinerário.
- Identificação patrimonial.
- Número de frota.
- Obrigatoriedade de assinatura digital.
- Permissões de cada perfil.
- Prazo de retenção digital.
- Estratégia de backup.
- Procedimento de contingência.
- Infraestrutura da portaria.
- Volume de acessos em horários de pico.

---

## 8. Status dos documentos

| Documento | Versão | Situação |
|---|---:|---|
| Processo Atual da Portaria | 0.4 | Levantamento preliminar complementado |
| Visão do Projeto | 0.2 | Preliminar, com foco nos veículos |
| Ata da Reunião com o Setor de Transporte | Atual | Documento de apoio ao levantamento |
| Requisitos e Backlog | 0.3 | Preliminar, atualizado após definição do MVP |
| MVP e Fluxo Digital | 0.1 | Preliminar, publicado na Wiki |
| Regras de Negócio | 0.1 | Preliminar, publicada na Wiki |
| Modelo de Dados | 0.4 | Preliminar, revisado para PostgreSQL e Entity Framework Core |
| Arquitetura de Software — arc42 | 0.2 | Preliminar, atualizada com a stack |
| Segurança e Privacidade | 0.1 | Preliminar, publicada na Wiki |
| Estratégia de Testes | 0.4 | Testes na `main` e suíte ampliada em revisão documentados |
| Guia de Execução, Configuração, Deploy e Operação | 0.3 | Execução local atual separada do planejamento de produção |
| Decisão de Stack Tecnológica | 0.4 | Stack e persistência implementadas documentadas |
| Modelagem de Ameaças | 0.1 | Publicada; controles derivados rastreados em issues |
| Guia de Desenvolvimento Seguro | 0.1 | Publicado e relacionado ao repositório |
| Manual de Uso | 0.1 | Estrutura honesta para produto ainda em construção |
| Análise de Concorrência | 0.2 | Fontes e matriz de decisão revisadas; revisão da equipe pendente |
| Status do Projeto | 0.5 | Atualizado continuamente |

---

## 9. Issues do projeto

O estado das issues deve ser confirmado diretamente no GitHub antes de encerrar ou alterar alguma delas.

| Issue | Tema | Situação documental |
|---:|---|---|
| #7 | Criar regras de negócio iniciais | Documento criado e publicado; issue considerada concluída |
| #8 | Estruturar a Wiki do projeto | Em andamento |
| #9 | Definir arquitetura inicial | Arquitetura arc42 evoluída para v0.5; validação contínua |
| #10 | Modelar entidades de dados | Modelo de Dados evoluído para v0.5 e implementado inicialmente |
| #11 | Criar documento de segurança e privacidade | Documento v0.1 criado; pendente de validação |
| #12 | Criar estratégia de testes | Documento v0.3 criado; pendente de validação |
| #13 | Criar guia de execução, configuração, deploy e operação | Documento v0.2 criado; pendente de validação |
| #14 | Documentar decisão de stack tecnológica | Documento evoluído para v0.4; stack implementada |
| #16 | Estruturar monorepo inicial | Concluída e integrada à `main` |
| #18 | Estruturar frontend inicial | Concluída e integrada à `main` |
| #20 | Persistência PostgreSQL | Concluída e integrada à `main` |
| #22 | Análise de concorrência | Versão 0.2 publicada; revisão da equipe pendente |
| #23 | Alinhar modelo do MVP | Concluída pelo PR #27 |
| #24 | Fundação de testes | Concluída e integrada pelo PR #28 |
| #25 | CI/CD e containers | Concluída; hardening e scans integrados |
| #26 | Modelo de ameaças e guia seguro | Concluída e integrada pelo PR #32 |
| #29 | Autenticação e autorização | Fundação e provisionamento implementados; ciclo completo e matriz final pendentes |
| #30 | Retenção, backup e contingência | Proposta integrada pela PR #98; homologação institucional e exercício pendentes |
| #31 | Controles da API e auditoria | Concluída; fundação transversal validada e encerrada |
| #47 | Fluxo geral de acesso | Concluída e integrada pelo PR #48 |
| #49 | Segurança transversal das requisições | Concluída e integrada pelo PR #50 |
| #51 | Auditoria transacional do fluxo de acesso | Concluída e integrada pelo PR #52 |
| #53 | Fluxo de veículos institucionais | Concluída e integrada pelo PR #54 |
| #55 | Catálogo inicial de veículos institucionais | Concluída e integrada pelo PR #56 |
| #57 | Autorização de motoristas institucionais | Concluída e integrada pelo PR #58 |
| #59 | Consulta histórica de veículos institucionais | Concluída e integrada pelo PR #60 |
| #61 | Manutenção controlada da frota institucional | Concluída e integrada pelo PR #62 |
| #63 | Consulta histórica dos acessos gerais | Concluída e integrada pelo PR #64 |
| #65 | Correção descritiva rastreável dos acessos gerais | Concluída e integrada pelo PR #66 |
| #100 | Reconciliação segura após contingência | Backlog condicionado à homologação da Issue #30 |
| #102 | Observabilidade OpenTelemetry configurável | Concluída e integrada pela PR #103 |
| #104 | Proveniência verificável das imagens | Concluída e integrada pela PR #105 |
| #106 | SBOM atestado das imagens | Concluída e integrada pela PR #107 |
| #108 | Dados fictícios repetíveis para demonstração | Concluída e integrada pela PR #109 |
| #110 | Aviso opcional de GSSAPI na conexão local | Concluída e integrada pela PR #111 |
| #112 | Validação automática dos dados fictícios de demonstração | Concluída e integrada pela PR #113 |
| #118 | Integração do fluxo geral no frontend | Concluída e integrada pelo PR #136 |
| #119 | Cadastros e permissões administrativas no frontend | Concluída após revisão agregada das entregas filhas |
| #120 | Testes de interface e auditoria de acessibilidade | Concluída e integrada pelo PR #137 |
| #121 | Sincronização dos fluxos homologados com o Figma | Aguardando homologação da Issue #162 |
| #127 | Alinhamento do registro geral ao MVP | Concluída e integrada pelo PR #135 |
| #138 | Catálogo de veículos institucionais no frontend | Concluída e integrada pelo PR #139 |
| #141 | Catálogo de motoristas institucionais no frontend | Concluída e integrada pelo PR #142 |
| #148 | Autorizações de eventos no frontend | Concluída e integrada pelo PR #149 |
| #152 | Utilizações de veículos institucionais no frontend | Concluída e integrada pelo PR #153 |
| #155 | Resumo operacional diário no frontend | Concluída e integrada pelo PR #156 |
| #158 | Administração de contas no frontend | Concluída e integrada pelo PR #159 |
| #160 | Atualização da Wiki após o PR #159 | Concluída após a integração |
| #161 | Consulta de auditoria no frontend | Concluída e integrada pelo PR #164 |
| #162 | Homologação manual dos quatro perfis | Pendente de execução com representantes adequados |
| #163 | Validação do fluxo rápido de servidores e terceirizados | Pesquisa separada; fora do núcleo atual do MVP |
| #165 | Atualização da Wiki após o PR #164 | Concluída nesta atualização |
| #167 | Fluxo consecutivo de entradas gerais | Concluída e integrada pelo PR #168 |
| #169 | Estado do MVP e limpeza do scaffold do frontend | Concluída e integrada pelo PR #170 |
| #171 | Atualização da Wiki após o PR #170 | Concluída nesta atualização |
| #173 | Atualização da Wiki após o PR #168 | Concluída nesta atualização |
| #270 | Manutenção de eventos exclusiva do Administrador | Concluída e integrada pelo PR #280 |

---

## 10. Atividades em andamento

- Validação dos documentos com a equipe.
- Validação dos requisitos com o cliente.
- Validação das regras de negócio.
- Validação do Modelo de Dados.
- Organização dos links da Wiki.
- Organização das issues.
- Revisão da Wiki completa pela equipe.
- Planejamento de infraestrutura futura na OCI.
- Validação da matriz preliminar de perfis e das categorias de acesso.
- Consolidação de segurança, privacidade, backup e contingência.
- Homologação manual dos fluxos integrados com os quatro perfis pela Issue #162.
- Sincronização no Figma somente das decisões aprovadas pela Issue #121.

---

## 11. Pendências

### 11.1. Processo

- Confirmar o fluxo de veículos de discentes residentes.
- Confirmar responsabilidades do SEGAI.
- Confirmar permissões de porteiros.
- Confirmar permissões de vigilantes.
- Confirmar permissões do Setor de Transporte.
- Confirmar permissões do Setor de Segurança.
- Confirmar permissões do SEGAI.
- Confirmar procedimento para veículos que permanecem no campus.
- Confirmar procedimento para registros sem saída.
- Confirmar procedimento para recusas.
- Confirmar procedimento para exceções.

### 11.2. Dados

- Confirmar obrigatoriedade de RG ou CPF.
- Confirmar tipo de documento aceito.
- Definir o campo “veículo”.
- Definir tipos oficiais de veículos.
- Confirmar obrigatoriedade da placa.
- Definir o significado do itinerário.
- Confirmar identificação patrimonial.
- Confirmar número de frota.
- Confirmar necessidade de assinatura digital.
- Definir campos obrigatórios por categoria.
- Confirmar política de retenção digital.
- Definir estratégia de índices após levantamento de consultas e volume.

### 11.3. Backend e arquitetura

- Definir autenticação.
- Definir autorização.
- Definir formato de erros da API.
- Definir documentação OpenAPI.
- Definir logging.
- Definir tratamento de exceções.
- Definir padrão de DTOs.
- Definir padrão de respostas.
- Revisar migrations futuras e sua aplicação por ambiente.
- Definir estratégia de PostgreSQL na OCI.

### 11.4. Frontend

- Definir biblioteca de componentes.
- Definir gerenciamento de estado.
- Validar cliente HTTP e formulários quando houver contratos de API.
- Definir estratégia de autenticação.
- Ampliar testes de interface junto de cada módulo integrado.
- Definir testes ponta a ponta e critérios de cobertura por risco.

### 11.5. Segurança e privacidade

- Confirmar se RG ou CPF será armazenado.
- Definir perfis e permissões.
- Definir política de retenção.
- Definir proteção dos documentos.
- Definir política de exportação.
- Definir logs e auditoria.
- Definir backup e recuperação.
- Definir procedimento para incidentes.
- Definir armazenamento seguro de segredos.
- Definir estratégia de HTTPS e proxy reverso.

### 11.6. Qualidade e testes

- Definir estratégia de testes ponta a ponta do frontend.
- Definir lint/format do backend.
- Ampliar cobertura e testes PostgreSQL junto de cada novo fluxo.
- Acompanhar e manter os scans da pipeline.
- Definir ambiente de homologação.
- Definir teste de carga.
- Definir scanner de dependências.
- Definir scanner de imagem Docker.
- Implantar collector, painéis e alertas sobre a base OpenTelemetry existente.

### 11.7. Infraestrutura e operação

- Confirmar infraestrutura disponível na portaria.
- Confirmar computadores, tablets e rede.
- Criar e configurar VM Linux na OCI futuramente.
- Configurar VCN, subnets e regras de rede na OCI futuramente.
- Definir acesso SSH.
- Definir proxy reverso.
- Definir domínio e HTTPS.
- Definir monitoramento.
- Homologar e implantar o backup protegido de produção.
- Definir suporte técnico.
- Homologar e exercitar a contingência proposta para indisponibilidade.

---

## 12. Próximo marco

O próximo marco do projeto é transformar a fundação técnica em um primeiro fluxo vertical seguro e testável, sem ampliar o MVP.

A sequência recomendada é:

```text
Revisar e integrar as PRs #28 e #32
    ↓
Endurecer containers e CI/CD (#25)
    ↓
Definir autenticação e autorização (#29)
    ↓
Implementar um caso de uso e endpoint do MVP
    ↓
Integrar a primeira tela operacional
    ↓
Validar o fluxo com testes e critérios de aceite
```

Antes de disponibilizar qualquer fluxo para uso, a equipe deverá confirmar:

- MVP.
- Campos dos Formulários nº 01 e nº 02.
- Perfis e permissões.
- Regras e campos do fluxo implementado.
- Proteção de dados e auditoria necessárias.
- Testes proporcionais ao risco.
- Procedimento de contingência.

---

## 13. Apresentação semanal

A apresentação deve demonstrar a evolução do projeto, não um sistema pronto.

A narrativa recomendada é:

```text
Começamos com um processo manual pouco estruturado.
Realizamos entrevistas e uma reunião com o Setor de Transporte.
Recebemos e analisamos os sete formulários.
Identificamos os problemas operacionais.
Definimos o foco inicial nos veículos.
Recebemos feedback positivo sobre o levantamento.
Criamos o MVP e Fluxo Digital.
Criamos regras de negócio e um modelo de dados preliminar.
Documentamos arquitetura, segurança, testes e operação.
Implementamos a fundação técnica, o domínio e a persistência inicial.
Agora precisamos revisar as mudanças abertas e entregar o primeiro fluxo vertical do MVP.
```

A equipe deve deixar claro que:

- O levantamento avançou.
- Os documentos foram estruturados.
- O escopo foi reduzido para o núcleo veicular.
- A implementação técnica começou, mas o produto ainda não possui fluxo operacional completo.
- A validação com o cliente ainda é necessária.
- O Modelo de Dados físico inicial está implementado e as regras institucionais continuam preliminares.
- .NET 10, PostgreSQL, containers e CI inicial estão implementados.
- Homologação, produção, backup externo protegido, monitoramento e deploy ainda não foram implementados; backup/restauração local já possuem ensaio automatizado.
- A próxima fase é integrar a base de testes e entregar um fluxo de negócio seguro e revisado.

---

## 14. Ideias futuras

As seguintes ideias permanecem como possibilidades futuras:

- Autorizações temporárias digitais.
- Alertas de permanência.
- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Integração com catraca ou cancela.
- Liberação automática.
- Controle de vagas.
- Relatórios avançados.
- Integração com sistemas institucionais.
- Expansão para os Formulários nº 03 a nº 07.
- Observabilidade avançada.
- Integração com serviços institucionais de autenticação, se aprovada.

Esses itens não devem ser tratados como requisitos obrigatórios do primeiro incremento.

---

## 15. Riscos atuais

- Regras institucionais ainda não formalizadas.
- Campos dos formulários ainda sem obrigatoriedade definida.
- Dependência da validação do cliente.
- Necessidade de validar com os professores a adequação acadêmica das decisões implementadas.
- Infraestrutura da portaria ainda não confirmada.
- Catraca quebrada.
- Possível indisponibilidade de rede.
- Risco de ampliação excessiva do escopo.
- Risco de implementar prematuramente regras não validadas.
- Dificuldade de migração dos documentos físicos antigos.
- Necessidade de proteção de dados pessoais.
- Dependência de definição dos perfis e permissões.
- Contraste real, zoom, responsividade e leitores de tela ainda exigem validação manual do frontend.
- Lint/format do backend e metas de qualidade ainda não definidos.
- Workflows ainda não incluem imagens, scanners ou deploy.
- Ambiente de homologação ainda não confirmado.
- Infraestrutura de deploy na OCI ainda não configurada.
- Estratégia institucional de backup e recuperação ainda não definida; o procedimento técnico local foi validado na Issue #67.
- Risco de expor segredos em repositório, Wiki, issues ou pipeline.
- Necessidade de manter coerência entre Wiki, issues, branches e documentação técnica.

---

## 16. Indicadores de evolução

Os seguintes indicadores podem ser utilizados para acompanhar o projeto:

- Sete de sete formulários analisados.
- Dois formulários definidos como núcleo inicial do MVP.
- MVP e Fluxo Digital documentado.
- Regras de Negócio documentadas.
- Modelo de Dados v0.5 sincronizado com PostgreSQL e Entity Framework Core.
- Arquitetura arc42 v0.5 sincronizada com o estado técnico.
- Segurança e Privacidade v0.1 criada.
- Estratégia de Testes v0.4 sincronizada com testes e CI.
- Guia de Execução, Configuração, Deploy e Operação v0.3 sincronizado.
- Decisão de Stack Tecnológica v0.4 documentada.
- Wiki criada e organizada.
- Instruções hierárquicas para agentes incorporadas na raiz e no frontend pelo PR #134.
- Issues criadas para acompanhamento.
- Pendências classificadas.
- Stack principal definida pela equipe.
- Backend em .NET 10 e frontend React estruturados.
- PostgreSQL 16, EF Core e 13 migrations implementados.
- 201 testes de backend, sendo 105 de integração com PostgreSQL, além de 299 testes de frontend.
- Rate limiting global por usuário/IP e política específica de login implementados, com health checks isentos.
- Login bem-sucedido e bloqueio temporário auditados na mesma transação da alteração da conta, sem senha, token ou e-mail nos detalhes.
- Workflows, build e scans de backend/frontend implementados.
- Workflow de recuperação cria um dump e comprova a restauração isolada do PostgreSQL em Linux.
- Autenticação JWT, contas individuais e política operacional implementadas.
- Consulta, desativação e reativação administrativas implementadas; conta ou perfil inativo invalida o JWT na próxima requisição.
- Criação administrativa e bootstrap auditados atomicamente, distinguindo ator humano de origem de sistema.
- Primeiro fluxo vertical de entrada, acessos abertos e saída implementado.
- 73 testes frontend em 14 arquivos e auditoria automatizada com axe-core integrados à CI.
- Deploy ainda não realizado.
- Validação formal ainda não concluída.

---

## 17. Próximas atualizações

Este documento deverá ser atualizado após:

- Definição de testes automatizados do frontend e lint/format do backend.
- Validação do MVP com o cliente.
- Validação das regras de negócio.
- Validação do Modelo de Dados.
- Definição de perfis e permissões.
- Implementação dos próximos casos de uso e das telas do MVP.
- Definição de homologação.
- Criação da infraestrutura na OCI.
- Início da implementação.
- Alteração do escopo.

---

## 18. Status final

**Status geral:** MVP técnico integrado na `main`, com fluxos funcionais no backend e frontend, credenciais temporárias com troca obrigatória e cadeia de entrega verificada; homologação institucional e produção permanecem pendentes.

**Data de referência:** 23 de setembro de 2026.

**Versão do documento:** 0.40.

**Formulários analisados:** 7 de 7.

**Foco inicial:** Formulários nº 01 e nº 02.

**MVP e Fluxo Digital:** Documento v0.1 criado e publicado na Wiki.

**Regras de Negócio:** Documento v0.1 criado e publicado na Wiki.

**Modelo de Dados:** Versão 0.5 distingue a baseline conceitual do modelo físico implementado.

**Arquitetura de Software:** Documento arc42 v0.5 atualizado sem remover o contexto acadêmico.

**Segurança e Privacidade:** Documento v1.5 registra autenticação e sessão renovável integradas, rate limiting, auditoria transacional, cabeçalhos defensivos e a proposta de continuidade, mantendo validações institucionais pendentes.

**Estratégia de Testes:** a suíte atual reúne 201 testes de backend e 299 testes de frontend na `main`, incluindo persistência PostgreSQL real, fluxos operacionais, sessão segura e verificações automatizadas de acessibilidade.

**Guia de Execução, Configuração, Deploy e Operação:** Documento v0.23 separa execução atual, release técnica, ensaio local de recuperação, proposta de continuidade e produção planejada.

**Decisão de Stack Tecnológica:** Documento v0.4 sincronizado com a implementação.

**Frontend:** React + TypeScript.

**Backend:** ASP.NET Core Web API + C#.

**Banco de dados:** PostgreSQL.

**ORM e migrations:** Entity Framework Core.

**Arquitetura:** Clean Architecture adaptada ao MVP e monólito modular.

**Infraestrutura e entrega:** Docker, Docker Compose e GitHub Actions implementados; release técnica `v0.2.0` publicada, com imagens de backend e frontend no GHCR para `linux/amd64` e `linux/arm64`, scan, proveniência e SBOM por arquitetura. VM Linux na OCI permanece planejada.

**Versão do .NET:** .NET 10 com target `net10.0`.

**Validação pelo cliente:** Pendente.

**Validação institucional:** Pendente.

**Validação pelos professores:** Pendente.

**Implementação:** Fundação frontend/backend, segurança inicial, fluxos geral e institucional, registro consecutivo de entradas gerais, manutenção controlada dos catálogos, vínculo operacional das entradas aos eventos, resumo operacional diário, administração de contas, credenciais temporárias com troca obrigatória e consulta da auditoria integrados ao frontend; validação e produto completo pendentes.

**Pipeline:** Workflows, build, testes, GitHub Code Quality, CodeQL, Dependency Review, scans Trivy, smoke test integrado, baseline DAST passiva com OWASP ZAP, ensaio de recuperação do PostgreSQL e publicação OCI verificável implementados. O SonarQube Cloud foi descartado por decisão arquitetural na Issue #219.

**Deploy:** Ainda não realizado.

**Próximo passo:** Homologar os quatro perfis pela Issue #162 e sincronizar no Figma somente os fluxos aprovados pela Issue #121, sem antecipar decisões de produção. Retenção, backup externo e contingência permanecem na Issue #30; o canal de entrega, a responsabilidade institucional pela recuperação e o identificador principal das contas permanecem na Issue #220.

**Responsáveis pela documentação:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

Este documento representa o estado conhecido do projeto até o momento. As informações preliminares e pendentes deverão ser atualizadas conforme forem validadas pelos responsáveis pelo processo, pela equipe e pelos professores.

---
