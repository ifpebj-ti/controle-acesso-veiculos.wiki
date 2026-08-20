# Guia de Execução, Configuração, Deploy e Operação

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.2  
**Status:** Preliminar — decisões de stack confirmadas pela equipe, pendente de validação pelos professores e pelos responsáveis pelo processo  
**Data de referência:** Agosto de 2026  
**Issue relacionada:** #13 — Criar guia de execução, configuração, deploy e operação  
**Documentos relacionados:** MVP e Fluxo Digital v0.1; Requisitos e Backlog v0.3; Modelo de Dados v0.3; Arquitetura de Software — arc42 v0.2; Segurança e Privacidade v0.1; Estratégia de Testes v0.2; Decisão de Stack Tecnológica v0.2  

---

## 1. Objetivo

Este documento apresenta o planejamento preliminar de execução, configuração, deploy e operação do sistema de Controle de Acesso de Veículos do IFPE Campus Belo Jardim.

O objetivo é orientar a equipe sobre como o ambiente de desenvolvimento deverá ser organizado, como a aplicação deverá ser configurada, como o código deverá ser versionado, como as alterações deverão passar por revisão, como a conteinerização e a pipeline deverão ser planejadas e como a solução poderá ser operada após a implementação.

Este documento não afirma que a aplicação, o banco de dados, os containers, a pipeline, os ambientes, o deploy, o monitoramento ou o backup já existem. As instruções dependentes de ferramentas ainda não definidas utilizam placeholders e deverão ser atualizadas progressivamente.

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
- Conteinerização futura.
- Pipeline futura.
- Ambientes de desenvolvimento, homologação e produção.
- Estratégia preliminar de deploy.
- Operação inicial.
- Logs e monitoramento futuros.
- Backup e recuperação.
- Contingência.
- Checklist de entrega.

### 2.2. Fora do escopo desta versão

- Implementar a aplicação.
- Criar código de backend ou frontend.
- Criar banco de dados real.
- Criar migrations reais.
- Criar imagens de container.
- Criar pipeline funcional.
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

O projeto encontra-se na fase de documentação e planejamento técnico.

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

A implementação ainda não foi iniciada.

### 4.2. Decisões técnicas registradas

| Categoria | Item | Situação |
|---|---|---|
| Stack — Frontend | React + TypeScript | Confirmada pela equipe |
| Stack — Backend | ASP.NET Core Web API + C# | Confirmada pela equipe |
| Stack — Backend | .NET 8 LTS com target `net8.0` | Proposta baseada no SDK identificado; pendente de validação pelos professores |
| Stack — Dados | PostgreSQL | Confirmada pela equipe |
| Stack — Dados | Entity Framework Core e Migrations | Confirmada como direcionamento técnico |
| Arquitetura | Clean Architecture adaptada ao MVP | Confirmada como direcionamento arquitetural |
| Arquitetura | Monólito modular | Confirmada como direcionamento arquitetural |
| Infraestrutura | Docker e Docker Compose | Confirmada como direcionamento técnico |
| Infraestrutura | GitHub Actions | Confirmada como direcionamento técnico |
| Infraestrutura | VM Linux na OCI | Confirmada como direcionamento de implantação |
| Segurança | Autenticação específica | Pendente |
| Infraestrutura | Proxy reverso e HTTPS | Pendentes |
| Operação | Logs, métricas e traces | Pendentes |
| Operação | Backup e recuperação | Pendentes |

### 4.3. Estado técnico atual

| Item | Situação |
|---|---|
| SDK .NET identificado no ambiente principal | 8.0.417 |
| Runtime ASP.NET Core identificado | 8.0.23 |
| Target framework do backend | `net8.0` proposto, pendente de validação pelos professores |
| Código-fonte da aplicação | Não implementado |
| Backend | Não implementado |
| Frontend | Não implementado |
| Banco de dados PostgreSQL | Não implementado |
| Migrations | Não implementadas |
| Ambiente local | Não definido tecnicamente |
| Ambiente de homologação | Não existe ou não foi confirmado |
| Ambiente de produção | Não definido |
| Containerização | Não implementada |
| Pipeline | Não criada |
| Lint | Não configurado |
| Build | Não configurado |
| Testes automatizados | Não implementados |
| Cobertura de testes | Não medida |
| Monitoramento | Não implementado |
| Backup | Não configurado |
| Deploy | Não realizado |

### 4.4. Princípio de continuidade

Este guia deve ser atualizado progressivamente quando a equipe definir ou implementar:

- Validação formal da versão do .NET.
- Estrutura real do monorepo.
- Ferramentas de frontend.
- Ferramentas de testes.
- Ferramentas de lint.
- Banco de dados local.
- Variáveis de ambiente reais.
- Docker.
- Pipeline.
- Infraestrutura na OCI.
- Deploy.
- Monitoramento.
- Backup.
- Procedimentos operacionais.

---

## 5. Pré-requisitos de desenvolvimento

### 5.1. Pré-requisitos gerais

Antes de iniciar a implementação, cada integrante deverá possuir:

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
| SDK .NET | 8.0.417 | Confirmado no ambiente principal |
| Runtime ASP.NET Core | 8.0.23 | Confirmado no ambiente principal |
| Versão do .NET do projeto | .NET 8 LTS | Pendente de validação pelos professores |
| Target framework | `net8.0` | Proposto |
| IDE ou editor backend | A definir pela equipe | Pendente |
| Ferramenta de testes backend | xUnit e ferramentas complementares | Preliminar |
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

O projeto deverá utilizar tags, releases e changelog quando houver incrementos relevantes e versões demonstráveis.

A convenção de versão será definida futuramente, podendo seguir o formato:

```text
v<MAJOR>.<MINOR>.<PATCH>
```

Exemplo:

```text
v0.1.0
```

Não deve ser criada release antes de existir um incremento implementado, testado e demonstrável.

**Classificação:** Confirmado em documento da disciplina e futuro para implementação.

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

### 10.1. Situação atual

A aplicação ainda não foi implementada.

A stack principal foi definida, mas as ferramentas complementares, o monorepo real, o banco local, os containers e os comandos de execução ainda não foram criados.

Por isso, os comandos desta seção continuam como placeholders e deverão ser atualizados após:

- Validação do .NET 8 LTS.
- Criação do monorepo.
- Definição das ferramentas do frontend.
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

Os comandos `dotnet` são direcionamentos previstos e dependem da criação futura da solução backend com .NET 8.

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

A equipe adotará uma meta preliminar de cobertura de 70% para componentes e fluxos críticos, sujeita à validação dos professores e às possibilidades da stack escolhida.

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
| Frontend React | Disponibilizar interface web | Futuro |
| Backend ASP.NET Core | Expor API e camada de aplicação | Futuro |
| PostgreSQL | Persistir registros e auditoria | Futuro |
| Proxy reverso | Encaminhar requisições e suportar HTTPS | Pendente |
| Serviço de monitoramento | Coletar logs, métricas ou traces | Futuro |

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
- Imagens oficiais compatíveis com .NET 8, PostgreSQL e a ferramenta de frontend definida.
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

A pipeline ainda não foi criada.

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

O ambiente de homologação deverá permitir validação integrada antes do uso real.

Características esperadas:

- Acesso controlado.
- Dados fictícios, anonimizados ou aprovados.
- Aplicação conteinerizada, quando implementada.
- Execução de testes manuais.
- Demonstração para professores e stakeholders.
- Registro de erros e pendências.
- Possibilidade futura de teste básico de carga.

O ambiente de homologação ainda não existe ou não foi confirmado.

**Classificação:** Futuro e pendente.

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

Nenhum deploy foi realizado.

Não existe VM configurada, rede configurada, domínio, proxy reverso, certificado, imagem de container ou workflow de deploy definido.

A OCI foi identificada como infraestrutura futura, mas a VM, a VCN, as regras de rede e os serviços ainda não foram criados.

**Classificação:** Confirmado.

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

A implantação futura deverá avaliar:

- IAM e MFA.
- Compartments.
- VM Compute.
- VCN.
- Subnets.
- Security Lists ou Network Security Groups.
- IP público.
- SSH.
- Firewall.
- Docker e Docker Compose.
- Proxy reverso.
- HTTPS.
- Backup.
- Monitoramento.
- Custos e limites.

A topologia definitiva ainda não foi definida.

**Classificação:** Preliminar.

### 15.4. Deploy de homologação

O deploy em homologação deverá ocorrer antes do deploy em produção, quando houver infraestrutura.

Exemplo futuro:

```bash
<COMANDO_DEPLOY_HOMOLOGACAO>
```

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

**Classificação:** Proposta.

### 17.2. Monitoramento

O monitoramento futuro poderá incluir:

- Disponibilidade da aplicação.
- Disponibilidade do banco de dados.
- Uso de CPU e memória.
- Espaço em disco.
- Taxa de erros.
- Falhas de autenticação.
- Falhas de backup.
- Tempo de resposta.
- Uso de recursos dos containers.

Ferramentas de métricas, logs e traces ainda não foram escolhidas.

**Classificação:** Futuro.

### 17.3. Observabilidade

A arquitetura prevê a possibilidade futura de observabilidade com:

- Logs centralizados.
- Métricas.
- Traces.
- Alertas técnicos.
- Painéis de acompanhamento.

Esses recursos não estão implementados.

**Classificação:** Futuro.

---

## 18. Backup e recuperação

### 18.1. Backup

A aplicação deverá possuir estratégia de backup após a definição final da infraestrutura e da configuração do PostgreSQL.

A estratégia deverá definir:

- Frequência.
- Retenção.
- Local de armazenamento.
- Proteção de acesso.
- Responsável.
- Monitoramento de execução.
- Testes de restauração.

**Classificação:** Proposta.

### 18.2. Recuperação

Em caso de falha de banco, exclusão indevida ou incidente, deverá existir procedimento de recuperação.

O procedimento dependerá da infraestrutura escolhida, da estratégia de PostgreSQL e da política de backup.

**Classificação:** Pendente.

### 18.3. Testes de recuperação

Quando o ambiente existir, a equipe deverá testar:

- Criação do backup.
- Validação da cópia.
- Restauração em ambiente seguro.
- Integridade dos dados restaurados.
- Tempo necessário para recuperação.
- Restrição de acesso aos arquivos de backup.

**Classificação:** Futuro.

---

## 19. Contingência

### 19.1. Falha de rede

O processo definitivo ainda precisa ser validado com a portaria e o Setor de Transporte.

Fluxo preliminar:

```text
Falha de rede identificada
    ↓
Porteiro ou vigilante utiliza procedimento temporário aprovado
    ↓
Registro é realizado em meio definido pela instituição
    ↓
Ocorrência é comunicada quando necessário
    ↓
Sistema retorna
    ↓
Usuário autorizado registra os dados posteriormente
    ↓
Sistema registra justificativa e auditoria
```

**Classificação:** Pendente.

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

- Confirmar formalmente o uso de .NET 8 LTS.
- Definir autenticação.
- Definir autorização.
- Definir formato de erros da API.
- Definir documentação OpenAPI.
- Definir logging.
- Definir tratamento de exceções.
- Definir padrão de DTOs.
- Definir padrão de respostas.
- Confirmar o Modelo de Dados v0.3.
- Definir nomes finais das tabelas.
- Definir chaves e índices.
- Definir política de seed.
- Definir estratégia de migrations em Docker, homologação e OCI.

### 21.2. Frontend

- Definir runtime e versão.
- Definir gerenciador de dependências.
- Definir ferramenta de build.
- Definir biblioteca de componentes.
- Definir gerenciamento de estado.
- Definir cliente HTTP.
- Definir validação de formulários.
- Definir estratégia de autenticação.
- Definir testes de interface.

### 21.3. Qualidade e automação

- Definir ferramentas de lint.
- Definir ferramentas de testes.
- Definir ferramenta de cobertura.
- Definir testes de integração com PostgreSQL.
- Definir scanner de dependências.
- Definir scanner de imagem Docker.
- Definir pipeline inicial.
- Definir ambiente de homologação.
- Definir teste de carga.
- Definir observabilidade.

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
**Versão:** 0.2  
**Status:** Preliminar — decisões de stack confirmadas pela equipe, pendente de validação pelos professores e pelos responsáveis pelo processo  
**Issue relacionada:** #13 — Criar guia de execução, configuração, deploy e operação  

### Stack de aplicação

- Frontend: React + TypeScript.
- Backend: ASP.NET Core Web API + C#.
- Versão do .NET: .NET 8 LTS proposta, pendente de validação pelos professores.
- Banco de dados: PostgreSQL.
- ORM: Entity Framework Core.
- Migrações: Entity Framework Core Migrations.

### Arquitetura

- Clean Architecture adaptada ao MVP.
- Monólito modular.
- API Web organizada em camadas.

### Infraestrutura e entrega

- Docker e Docker Compose.
- GitHub Actions.
- VM Linux na OCI.
- Proxy reverso: pendente.
- HTTPS: pendente.
- Logs, métricas e traces: pendentes.
- Backup e recuperação: pendentes.

### Estado de implementação

- Código: Ainda não implementado.
- Banco: Ainda não implementado.
- Migrations: Ainda não implementadas.
- Ambiente local: Ainda não definido tecnicamente.
- Homologação: Ainda não existe ou não foi confirmada.
- Produção: Ainda não definida.
- Containerização: Ainda não implementada.
- Pipeline: Ainda não criada.
- Lint: Ainda não configurado.
- Build: Ainda não configurado.
- Testes automatizados: Ainda não implementados.
- Cobertura real: Ainda não medida.
- Monitoramento: Ainda não implementado.
- Backup: Ainda não configurado.
- Deploy: Ainda não realizado.

### Principais alterações da versão 0.2

- Atualizada a referência da arquitetura para a versão 0.2.
- Incluída a Decisão de Stack Tecnológica v0.2 como documento relacionado.
- Registrados React e TypeScript como stack de frontend.
- Registrados ASP.NET Core Web API e C# como stack de backend.
- Registrado .NET 8 LTS como proposta baseada no SDK 8.0.417 identificado no ambiente principal, pendente de validação pelos professores.
- Registrados PostgreSQL, Entity Framework Core e Migrations como direcionamentos de persistência.
- Registradas Clean Architecture adaptada e monólito modular como decisões arquiteturais.
- Registrados Docker, Docker Compose, GitHub Actions e OCI como direcionamentos de infraestrutura e entrega.
- Atualizados os placeholders e comandos previstos para refletir o backend .NET e PostgreSQL.
- Mantido que frontend, backend, banco, migrations, containers, pipeline, homologação, produção, monitoramento, backup e deploy ainda não foram implementados.

### Próximas etapas

1. Validar o documento com os professores.
2. Confirmar formalmente a utilização de .NET 8 LTS.
3. Atualizar a Estratégia de Testes com xUnit, testes de integração e ferramentas futuras.
4. Revisar o Modelo de Dados conforme PostgreSQL e Entity Framework Core.
5. Atualizar o Status do Projeto.
6. Organizar o monorepo real.
7. Criar a solução backend somente após confirmar o .NET 8 LTS.
8. Definir e configurar o ambiente local.
9. Configurar o PostgreSQL local ou containerizado.
10. Criar o primeiro Docker Compose.
11. Definir ferramentas de lint, testes e cobertura.
12. Configurar lint, build e testes.
13. Criar a pipeline inicial.
14. Criar as primeiras issues técnicas.
15. Iniciar a implementação do primeiro incremento.

### Mensagem de commit sugerida

```text
docs: atualizar guia de execução e operação v0.2
```

### Comentário sugerido para a Issue #13

```markdown
## Atualização

Foi revisado o documento **Guia de Execução, Configuração, Deploy e Operação — versão 0.2**.

A atualização incorporou a decisão técnica preliminar da equipe:

- React + TypeScript no frontend.
- ASP.NET Core Web API com C# no backend.
- .NET 8 LTS como versão proposta, pendente de validação pelos professores.
- PostgreSQL como banco de dados.
- Entity Framework Core e Migrations para persistência.
- Clean Architecture adaptada e monólito modular como direcionamentos arquiteturais.
- Docker e Docker Compose para containerização.
- GitHub Actions para CI/CD.
- VM Linux na OCI como infraestrutura futura.

Também foram atualizados:

- Estrutura prevista do monorepo.
- Pré-requisitos do backend e frontend.
- Variáveis de ambiente.
- Execução local planejada.
- Comandos previstos para .NET e PostgreSQL.
- Planejamento de containers.
- Pipeline futura.
- Ambientes e deploy.
- Pendências técnicas, de infraestrutura e operação.

## Situação atual

O guia permanece preliminar.

Ainda não foram implementados:

- Código do frontend.
- Código do backend.
- Banco de dados.
- Migrations.
- Ambiente local real.
- Containers.
- Pipeline.
- Homologação.
- Produção.
- Monitoramento.
- Backup.
- Deploy.

A próxima etapa é validar a decisão de .NET 8 LTS e atualizar os documentos de testes, modelo de dados e status antes de criar o monorepo e iniciar a implementação.
```