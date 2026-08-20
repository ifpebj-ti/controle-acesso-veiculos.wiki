# Decisão de Stack Tecnológica

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.2  
**Status:** Preliminar — decisão técnica confirmada pela equipe, pendente de validação pelos professores  
**Data de referência:** Agosto de 2026  
**Issue relacionada:** #14 — Documentar decisão de stack tecnológica  
**SDK .NET identificado no ambiente principal:** 8.0.417  

---

## 1. Objetivo

Este documento registra a decisão preliminar de stack tecnológica, arquitetura e infraestrutura do projeto Controle de Acesso de Veículos.

A decisão orientará:

- Desenvolvimento do frontend.
- Desenvolvimento do backend.
- Persistência dos dados.
- Organização arquitetural.
- Testes.
- Containerização.
- Pipeline de CI/CD.
- Implantação futura na OCI.
- Operação e manutenção do sistema.

A decisão foi tomada considerando o MVP, o Modelo de Dados, a Arquitetura de Software, a Estratégia de Testes, a Segurança e Privacidade, o conhecimento da equipe e os requisitos da disciplina.

Este documento separa explicitamente:

- Stack de aplicação.
- Decisão arquitetural.
- Infraestrutura e entrega.
- Decisões técnicas ainda pendentes.

---

## 2. Contexto do projeto

O sistema será desenvolvido para apoiar ou substituir o processo manual de controle de entrada, saída e movimentação de veículos do IFPE Campus Belo Jardim.

O MVP está concentrado nos Formulários nº 01 e nº 02 e deve contemplar preliminarmente:

- Cadastro de veículos.
- Cadastro de pessoas relacionadas a veículos.
- Associação entre pessoas e veículos.
- Registro de entrada.
- Registro de saída.
- Consulta por placa, veículo, condutor, motorista e período.
- Controle de veículos institucionais.
- Registro de motorista.
- Registro de quilometragem.
- Registro de itinerário.
- Correções controladas.
- Auditoria.
- Perfis e permissões.

O sistema ainda não foi implementado.

O frontend será responsabilidade principal de **Raíssa Beatriz Marinho dos Santos**.

Backend, banco de dados, DevSecOps, infraestrutura e QA terão responsabilidade principal de **José Ernandes Gonçalves Costa**.

---

## 3. Tecnologias e direcionamentos confirmados

### 3.1. Tecnologias e direcionamentos confirmados pela equipe

| Categoria | Item | Decisão | Situação |
|---|---|---|---|
| Stack — Frontend | Biblioteca de interface | React | Confirmada pela equipe |
| Stack — Frontend | Linguagem | TypeScript | Confirmada pela equipe |
| Stack — Backend | Framework | ASP.NET Core Web API | Confirmada pela equipe |
| Stack — Backend | Linguagem | C# | Confirmada pela equipe |
| Stack — Dados | Banco de dados | PostgreSQL | Confirmada pela equipe |
| Stack — Dados | ORM | Entity Framework Core | Confirmada como direcionamento técnico |
| Stack — Dados | Migrações | Entity Framework Core Migrations | Confirmada como direcionamento técnico |
| Arquitetura | Organização interna do backend | Clean Architecture adaptada ao MVP | Confirmada como direcionamento arquitetural |
| Arquitetura | Estilo de aplicação | Monólito modular | Confirmada como direcionamento arquitetural |
| Infraestrutura | Containerização | Docker e Docker Compose | Confirmada como direcionamento técnico |
| Infraestrutura | CI/CD | GitHub Actions | Confirmada como direcionamento técnico |
| Infraestrutura | Hospedagem futura | VM Linux na OCI | Confirmada como direcionamento de implantação |
| Stack — Backend | Versão do .NET | .NET 8 LTS | Proposta baseada no SDK identificado |
| Stack — Testes | Testes backend | xUnit e ferramentas complementares | Preliminar |
| Stack — Frontend | Ferramenta de build | A definir | Pendente |
| Stack — Frontend | Biblioteca de componentes | A definir | Pendente |
| Stack — Frontend | Validação de formulários | A definir | Pendente |
| Segurança | Autenticação específica | A definir | Pendente |
| Infraestrutura | Proxy reverso | A definir | Pendente |
| Operação | Logs, métricas e traces | A definir | Pendente |
| Operação | Estratégia de backup | A definir | Pendente |

### 3.2. Resumo das decisões

```text
Stack de aplicação
- Frontend: React + TypeScript
- Backend: ASP.NET Core Web API + C#
- Banco de dados: PostgreSQL
- ORM e migrations: Entity Framework Core

Arquitetura
- Clean Architecture adaptada ao MVP
- Monólito modular
- API Web organizada em camadas

Infraestrutura e entrega
- Docker e Docker Compose
- GitHub Actions
- VM Linux na OCI
- Proxy reverso, HTTPS, logs e monitoramento: pendentes de decisão
```

---

## 4. Decisão sobre a versão do .NET

### 4.1. SDK identificado

O ambiente principal de desenvolvimento possui o seguinte SDK instalado:

```text
8.0.417 [C:\Program Files\dotnet\sdk]
```

Esse SDK pertence à linha .NET 8.

### 4.2. Decisão proposta

A equipe propõe utilizar:

```text
.NET 8 LTS
```

A decisão deve ser validada pelos professores antes da criação definitiva da solução backend.

### 4.3. Justificativa

A adoção do .NET 8 é recomendada porque:

- O SDK 8.0.417 já está instalado no ambiente principal de desenvolvimento.
- A versão pertence a uma linha LTS.
- É adequada para APIs web com ASP.NET Core.
- Possui suporte para Linux e Docker.
- É compatível com execução futura em VM Linux na OCI.
- Possui suporte ao Entity Framework Core.
- Permite desenvolvimento orientado a objetos em C#.
- Evita a criação do projeto em uma versão aleatória ou não instalada.
- Facilita a padronização inicial do ambiente da equipe.

### 4.4. Confirmação necessária

Antes de criar a solução backend, a equipe deverá confirmar:

- Se Raíssa também consegue instalar e utilizar o SDK .NET 8, caso precise executar o backend localmente.
- Se os professores possuem alguma orientação específica sobre a versão do .NET.
- Se não existe exigência acadêmica que determine outra versão.
- Se as imagens Docker e bibliotecas escolhidas serão compatíveis com .NET 8.

### 4.5. Regra de implementação

A solução backend não deve ser criada até que a versão seja formalmente mantida como:

```text
.NET 8 LTS
```

ou alterada por decisão da equipe e dos professores.

---

## 5. Justificativa da escolha da stack

### 5.1. Frontend com React e TypeScript

React e TypeScript foram definidos para o frontend do projeto.

Essa escolha permite:

- Criar uma interface web para a portaria e o Setor de Transporte.
- Utilizar tipagem estática no código.
- Organizar componentes reutilizáveis.
- Criar formulários com validações.
- Facilitar manutenção e evolução da interface.
- Trabalhar com uma tecnologia já escolhida pela equipe.

### 5.2. Backend com ASP.NET Core e C#

A escolha do ASP.NET Core Web API com C# considera:

- Experiência prévia da pessoa responsável pelo backend.
- Familiaridade com APIs e Entity Framework.
- Boa adequação a orientação a objetos.
- Suporte a arquitetura em camadas e Clean Architecture.
- Recursos para autenticação e autorização.
- Facilidade para testes automatizados.
- Compatibilidade com Docker.
- Compatibilidade com execução em Linux e VM na OCI.
- Adequação a regras de negócio, auditoria e validações.

A escolha também permite que o responsável pelo backend concentre seus esforços em segurança, banco, DevSecOps, infraestrutura e QA, sem adicionar uma curva de aprendizado desnecessária em outro ecossistema.

### 5.3. PostgreSQL

O PostgreSQL foi escolhido como banco de dados relacional porque o projeto possui relações estruturadas entre:

- Pessoas.
- Veículos.
- Relações entre pessoas e veículos.
- Registros de acesso.
- Viagens institucionais.
- Usuários.
- Perfis.
- Auditoria.

O banco relacional oferece:

- Chaves estrangeiras.
- Integridade referencial.
- Transações.
- Consultas por período.
- Consultas por placa.
- Consultas por motorista.
- Relacionamentos muitos-para-muitos.
- Suporte adequado à auditoria.

### 5.4. Entity Framework Core

O Entity Framework Core será utilizado como ORM e camada de acesso a dados.

Ele permitirá:

- Mapear entidades C# para tabelas.
- Configurar relacionamentos.
- Aplicar consultas tipadas.
- Criar migrations.
- Evoluir o esquema do banco de forma versionada.
- Reduzir a necessidade de SQL manual na aplicação.
- Manter regras de persistência organizadas na camada de infraestrutura.

O uso do ORM não elimina a necessidade de compreender SQL, modelagem relacional, índices, transações e desempenho.

### 5.5. Clean Architecture adaptada

A Clean Architecture é uma decisão arquitetural, não uma tecnologia da stack.

Ela será utilizada de forma adaptada ao tamanho do MVP.

A proposta é evitar complexidade artificial e manter uma separação clara entre:

- Domínio.
- Aplicação.
- Infraestrutura.
- API.

Estrutura preliminar:

```text
backend/
├── src/
│   ├── ControleAcessoVeiculos.Domain/
│   ├── ControleAcessoVeiculos.Application/
│   ├── ControleAcessoVeiculos.Infrastructure/
│   └── ControleAcessoVeiculos.Api/
└── tests/
    ├── ControleAcessoVeiculos.Domain.Tests/
    ├── ControleAcessoVeiculos.Application.Tests/
    └── ControleAcessoVeiculos.IntegrationTests/
```

### 5.6. Docker e Docker Compose

Docker e Docker Compose são decisões de infraestrutura e entrega.

Eles serão utilizados para criar ambientes reproduzíveis durante desenvolvimento, homologação e implantação futura.

O Docker Compose poderá ser utilizado inicialmente para executar localmente:

- Backend.
- Frontend.
- PostgreSQL.
- Serviços auxiliares, quando necessários.

A configuração real dos containers ainda será criada.

### 5.7. GitHub Actions

GitHub Actions é uma decisão de automação e entrega contínua.

Ele será utilizado futuramente para automatizar verificações de qualidade e, posteriormente, etapas de construção, análise e deploy.

A pipeline deverá evoluir gradualmente para contemplar:

```text
lint
    ↓
build
    ↓
testes
    ↓
cobertura
    ↓
análise de dependências
    ↓
build da imagem
    ↓
análise da imagem
    ↓
publicação ou deploy futuro
```

A pipeline ainda não foi criada.

### 5.8. OCI

A Oracle Cloud Infrastructure é uma decisão de infraestrutura futura.

O direcionamento preliminar é utilizar:

- VM Linux.
- Rede virtual.
- Regras de segurança.
- Containers Docker.
- Banco PostgreSQL conforme estratégia definida.
- Proxy reverso.
- HTTPS.
- Logs e monitoramento em etapa posterior.

A VM, a rede, o deploy e os serviços ainda não foram configurados.

---

## 6. Arquitetura da solução

### 6.1. Camadas do backend

```text
┌─────────────────────────────────────────┐
│ API                                     │
│ Controllers, autenticação HTTP, DI      │
└──────────────────────┬──────────────────┘
                       │
┌──────────────────────▼──────────────────┐
│ Application                             │
│ Casos de uso, DTOs, interfaces, serviços│
└──────────────────────┬──────────────────┘
                       │
┌──────────────────────▼──────────────────┐
│ Domain                                  │
│ Entidades, regras e contratos do domínio│
└──────────────────────▲──────────────────┘
                       │
┌──────────────────────┴──────────────────┐
│ Infrastructure                          │
│ EF Core, PostgreSQL, repositórios,      │
│ migrations e serviços externos          │
└─────────────────────────────────────────┘
```

### 6.2. Domain

A camada de domínio deverá conter as regras centrais do projeto, sem depender de banco, HTTP ou framework de infraestrutura.

Entidades preliminares:

- Pessoa.
- Veículo.
- PessoaVeiculo.
- CategoriaAcesso.
- RegistroAcesso.
- UsoVeiculoInstitucional.
- Usuário.
- Perfil.
- Auditoria.

Possíveis regras:

- Relação entre pessoa e veículo.
- Estados de registro.
- Consistência de quilometragem.
- Transições de entrada e saída.
- Validações de domínio.

### 6.3. Application

A camada de aplicação deverá organizar os casos de uso.

Casos de uso preliminares:

- Registrar entrada de veículo.
- Registrar saída de veículo.
- Cadastrar veículo.
- Cadastrar pessoa relacionada.
- Associar pessoa e veículo.
- Registrar saída institucional.
- Registrar retorno institucional.
- Consultar registros.
- Consultar veículos presentes.
- Consultar viagens sem retorno.
- Corrigir registro.
- Registrar auditoria.
- Autenticar usuário.

### 6.4. Infrastructure

A camada de infraestrutura deverá conter:

- `DbContext`.
- Configurações do Entity Framework Core.
- Implementação dos repositórios.
- Migrations.
- Acesso ao PostgreSQL.
- Serviços de hash de senha.
- Serviços de autenticação, quando definidos.
- Integrações externas futuras.
- Implementações de auditoria.

### 6.5. API

A camada de API deverá conter:

- Controllers.
- Configuração de injeção de dependência.
- Autenticação HTTP.
- Autorização.
- Middlewares.
- Tratamento de erros.
- Documentação OpenAPI/Swagger, quando definida.
- Configuração da aplicação.

---

## 7. Estrutura preliminar do backend

```text
ControleAcessoVeiculos/
├── src/
│   ├── ControleAcessoVeiculos.Domain/
│   │   ├── Entities/
│   │   ├── Enums/
│   │   ├── ValueObjects/
│   │   ├── Exceptions/
│   │   └── Interfaces/
│   │
│   ├── ControleAcessoVeiculos.Application/
│   │   ├── Common/
│   │   ├── DTOs/
│   │   ├── Interfaces/
│   │   ├── Services/
│   │   └── UseCases/
│   │
│   ├── ControleAcessoVeiculos.Infrastructure/
│   │   ├── Persistence/
│   │   │   ├── Context/
│   │   │   ├── Configurations/
│   │   │   ├── Migrations/
│   │   │   └── Repositories/
│   │   ├── Authentication/
│   │   └── Services/
│   │
│   └── ControleAcessoVeiculos.Api/
│       ├── Controllers/
│       ├── Middlewares/
│       ├── Extensions/
│       ├── Filters/
│       └── Program.cs/
│
├── tests/
│   ├── ControleAcessoVeiculos.Domain.Tests/
│   ├── ControleAcessoVeiculos.Application.Tests/
│   ├── ControleAcessoVeiculos.Infrastructure.Tests/
│   └── ControleAcessoVeiculos.IntegrationTests/
│
├── ControleAcessoVeiculos.sln
├── Directory.Build.props
├── Directory.Packages.props
├── Dockerfile
├── docker-compose.yml
└── README.md
```

A estrutura poderá ser ajustada durante a implementação, desde que continue coerente com a arquitetura aprovada.

---

## 8. Banco de dados e persistência

### 8.1. Entidades principais

O modelo relacional deverá considerar preliminarmente:

- `Pessoa`.
- `Veiculo`.
- `PessoaVeiculo`.
- `CategoriaAcesso`.
- `RegistroAcesso`.
- `UsoVeiculoInstitucional`.
- `Usuario`.
- `Perfil`.
- `Auditoria`.

### 8.2. Relações principais

```text
Pessoa 1 ─── N PessoaVeiculo N ─── 1 Veiculo

Pessoa 1 ─── N RegistroAcesso N ─── 1 Veiculo

CategoriaAcesso 1 ─── N RegistroAcesso

Veiculo 1 ─── N UsoVeiculoInstitucional

Pessoa 1 ─── N UsoVeiculoInstitucional

Pessoa 1 ─── 0..1 Usuario

Perfil 1 ─── N Usuario

Usuario 1 ─── N Auditoria
```

### 8.3. Migrations

As migrations serão utilizadas para versionar alterações no esquema do banco.

Fluxo futuro:

```text
Alteração no modelo
    ↓
Criação da migration
    ↓
Revisão do código gerado
    ↓
Execução no ambiente local
    ↓
Execução em homologação
    ↓
Execução em produção controlada
```

Comandos futuros:

```bash
dotnet ef migrations add <NomeDaMigration>
dotnet ef database update
```

Os comandos só deverão ser executados após a criação do projeto, configuração do EF Core e validação do modelo.

### 8.4. SQL e ORM

O Entity Framework Core será utilizado para as operações normais da aplicação, mas a equipe deverá compreender:

- SQL.
- Chaves primárias.
- Chaves estrangeiras.
- Índices.
- Joins.
- Transações.
- Restrições.
- Normalização.
- Plano de execução.
- Consultas com muitos dados.

A utilização de ORM não elimina a responsabilidade de compreender o banco de dados.

---

## 9. Testes e qualidade

### 9.1. Testes backend

A estratégia preliminar considera:

- xUnit para testes unitários.
- FluentAssertions, se aprovada.
- Testes de integração com PostgreSQL.
- Testes de API.
- Testes de autorização.
- Testes de auditoria.
- Testes de migrations.
- Testes de consistência de dados.

### 9.2. Fluxos críticos

Os testes devem priorizar:

- Registro de entrada.
- Registro de saída.
- Veículo institucional.
- Quilometragem.
- Itinerário.
- Consulta histórica.
- Veículos sem saída.
- Correções.
- Auditoria.
- Autenticação.
- Autorização.

### 9.3. Cobertura

A equipe adotará uma meta preliminar de cobertura de 70% para componentes e fluxos críticos, sujeita à validação dos professores e às possibilidades da stack escolhida.

A cobertura ainda não foi medida.

### 9.4. QA

A responsabilidade de QA deverá incluir:

- Planejamento dos testes.
- Criação dos casos de teste.
- Execução manual.
- Automação progressiva.
- Validação dos critérios de aceite.
- Registro de defeitos.
- Verificação de regressões.
- Acompanhamento de cobertura.
- Evidências para review e weekly.

---

## 10. Segurança e DevSecOps

A stack deverá ser implementada respeitando o documento Segurança e Privacidade v0.1.

### 10.1. Requisitos de segurança

- Autenticação.
- Autorização por perfil.
- Senha armazenada somente como hash.
- Validação de entrada.
- Proteção contra exposição de dados pessoais.
- Auditoria.
- Controle de correções.
- Proteção de segredos.
- Dependências atualizadas.
- Análise de vulnerabilidades.
- HTTPS em implantação.
- Backup protegido.

### 10.2. Ferramentas futuras

As ferramentas específicas ainda serão definidas, mas poderão incluir:

- Dependabot.
- Secret scanning.
- Análise estática.
- Scanner de imagens Docker.
- SAST.
- DAST, se aplicável.
- Verificação de dependências.
- Análise de cobertura.

### 10.3. Segredos

Nunca versionar:

- Senhas.
- Tokens.
- Chaves privadas.
- Strings de conexão reais.
- Segredos JWT.
- Credenciais OCI.
- Chaves SSH privadas.
- Dados pessoais reais usados em testes.

---

## 11. Containerização

### 11.1. Containers previstos

```text
Frontend React
Backend ASP.NET Core
PostgreSQL
Proxy reverso futuro
```

### 11.2. Dockerfile do backend

A estrutura futura poderá incluir um Dockerfile multi-stage:

```dockerfile
# Exemplo futuro — a versão real depende do SDK escolhido
FROM <IMAGEM_DOTNET_SDK> AS build
WORKDIR /src

COPY . .
RUN <COMANDO_RESTORE>
RUN <COMANDO_BUILD>
RUN <COMANDO_PUBLISH>

FROM <IMAGEM_DOTNET_RUNTIME> AS final
WORKDIR /app

COPY --from=build /src/<CAMINHO_PUBLICADO> .
ENTRYPOINT ["<COMANDO_EXECUCAO>"]
```

Este bloco é apenas um modelo. Não representa um arquivo implementado.

### 11.3. Docker Compose

O ambiente local poderá utilizar:

```yaml
services:
  backend:
    build:
      context: ./backend
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=${DATABASE_URL}
    depends_on:
      - database

  database:
    image: postgres:<VERSAO_POSTGRES>
    environment:
      POSTGRES_DB: ${DATABASE_NAME}
      POSTGRES_USER: ${DATABASE_USER}
      POSTGRES_PASSWORD: ${DATABASE_PASSWORD}
    ports:
      - "<PORTA_LOCAL>:5432"
```

O arquivo real será criado depois da organização do monorepo e da definição das configurações.

---

## 12. CI/CD

### 12.1. Pipeline futura

A pipeline deverá verificar:

```text
restore
    ↓
build
    ↓
lint
    ↓
testes unitários
    ↓
testes de integração
    ↓
cobertura
    ↓
análise de dependências
    ↓
build da imagem
    ↓
análise da imagem
    ↓
publicação ou deploy futuro
```

### 12.2. Workflows futuros

```text
.github/workflows/
├── ci.yml
├── security.yml
├── container.yml
└── deploy.yml
```

### 12.3. Situação atual

- Pipeline não criada.
- Workflows não criados.
- Cobertura não medida.
- Imagens não construídas.
- Registry não definido.
- Deploy não configurado.

---

## 13. OCI e implantação futura

### 13.1. OCI

A OCI será utilizada como infraestrutura futura para hospedar a aplicação em uma VM Linux.

A equipe deverá estudar:

- IAM.
- MFA.
- Compartments.
- Compute.
- VCN.
- Subnets.
- Security Lists ou NSGs.
- IP público.
- SSH.
- Armazenamento.
- Firewall.
- Backup.
- Monitoramento.
- Custos e limites.

### 13.2. Cenário futuro

```text
Usuário
    ↓
Domínio
    ↓
HTTPS
    ↓
Proxy reverso
    ↓
Container frontend
    ↓
Container backend
    ↓
PostgreSQL
    ↓
Backup e monitoramento
```

### 13.3. Estado atual

- Conta OCI criada.
- MFA deve ser habilitado.
- Código de bypass deve ser armazenado com segurança.
- Curso OCI Foundations recomendado pelo professor.
- VM ainda não criada.
- VCN ainda não criada.
- Rede ainda não configurada.
- Deploy ainda não realizado.

### 13.4. Segurança da OCI

Antes de criar infraestrutura real:

- Habilitar MFA.
- Gerar e guardar código de bypass.
- Não compartilhar credenciais.
- Não publicar chaves privadas.
- Não abrir portas desnecessárias.
- Utilizar somente regras necessárias.
- Registrar decisões de infraestrutura.
- Monitorar recursos criados.
- Excluir recursos de teste que não forem mais necessários.

---

## 14. Pendências técnicas

### 14.1. Backend

- Versão do .NET: .NET 8 LTS proposta, pendente de validação pelos professores.
- Definir padrão de controllers.
- Definir autenticação.
- Definir autorização.
- Definir formato de erros.
- Definir documentação OpenAPI.
- Definir logging.
- Definir tratamento de exceções.
- Definir padrão de DTOs.
- Definir padrão de respostas.

### 14.2. Banco

- Confirmar modelo de dados v0.3.
- Definir nomes finais das tabelas.
- Definir chaves.
- Definir índices.
- Definir migrations.
- Definir política de seed.
- Definir backup.
- Definir estratégia de execução em Docker e OCI.

### 14.3. Frontend

- Definir ferramenta de build.
- Definir biblioteca de componentes.
- Definir gerenciamento de estado.
- Definir cliente HTTP.
- Definir validação de formulários.
- Definir estratégia de autenticação.
- Definir testes de interface.

### 14.4. DevSecOps e QA

- Definir ferramentas de lint.
- Definir pipeline.
- Definir análise de dependências.
- Definir scanner de imagem.
- Definir cobertura.
- Definir ambiente de homologação.
- Definir teste de carga.
- Definir observabilidade.

---

## 15. Consequências da decisão

### 15.1. Benefícios

- Aproveitamento da experiência da equipe em C# e .NET.
- Backend orientado a objetos e organizado.
- Boa separação de camadas.
- Integração adequada com PostgreSQL.
- Migrations versionadas.
- Compatibilidade com Docker.
- Compatibilidade com Linux e OCI.
- Boa base para testes.
- Possibilidade de aplicar segurança e auditoria de forma organizada.

### 15.2. Custos e riscos

- Necessidade de aprender ou revisar recursos específicos do ASP.NET Core.
- Necessidade de dominar EF Core migrations.
- Necessidade de configurar autenticação e autorização corretamente.
- Necessidade de aprender Docker para .NET e PostgreSQL.
- Necessidade de estudar OCI, redes, VM e segurança.
- Necessidade de manter alinhamento entre frontend React e backend .NET.
- Possível aumento inicial de configuração no monorepo.

### 15.3. Limites da decisão

Esta decisão não define:

- Regras institucionais.
- Campos obrigatórios finais.
- Permissões definitivas.
- Necessidade de RG ou CPF.
- Ambiente de produção.
- Serviços específicos da OCI.
- Biblioteca definitiva de autenticação.
- Proxy reverso.
- Ferramenta definitiva de observabilidade.
- Data de implantação.

---

## 16. Atualizações necessárias nos documentos

A decisão de stack exige atualizações futuras nos seguintes documentos:

| Documento | Atualização necessária |
|---|---|
| Arquitetura de Software — arc42 | Registrar ASP.NET Core, Clean Architecture, PostgreSQL, Docker, GitHub Actions e OCI |
| Guia de Execução, Configuração, Deploy e Operação | Substituir placeholders por comandos reais após criação do ambiente |
| Estratégia de Testes | Registrar xUnit, testes de integração e ferramentas escolhidas |
| Modelo de Dados | Registrar EF Core e migrations como estratégia de persistência |
| Segurança e Privacidade | Atualizar controles específicos da stack |
| Requisitos e Backlog | Criar tarefas técnicas relacionadas ao ambiente e backend |
| Status do Projeto | Atualizar stack e etapa atual |

Essas atualizações devem ocorrer depois da publicação e revisão deste documento.

---

## 17. Status, validação e próximas etapas

**Documento:** Decisão de Stack Tecnológica  
**Versão:** 0.2  
**Status:** Preliminar — decisão técnica confirmada pela equipe, pendente de validação pelos professores  
**Issue relacionada:** #14 — Documentar decisão de stack tecnológica  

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
- Containerização: Ainda não implementada.
- Pipeline: Ainda não criada.
- Deploy: Ainda não realizado.
- Monitoramento: Ainda não implementado.

### Principais alterações da versão 0.2

- Separada a stack de aplicação das decisões arquiteturais e de infraestrutura.
- Clean Architecture passou a ser identificada corretamente como decisão arquitetural.
- Docker, Docker Compose, GitHub Actions e OCI passaram a ser identificados como decisões de infraestrutura e entrega.
- Registrado o SDK .NET 8.0.417 identificado no ambiente principal.
- Incluída a proposta de utilizar .NET 8 LTS.
- Registrada a regra de não criar a solução backend antes da confirmação da versão do .NET.
- Mantidas as ferramentas e decisões ainda pendentes sem tratá-las como implementadas.

### Próximas etapas

1. Validar o documento com os professores.
2. Confirmar a utilização de .NET 8 LTS antes de criar a solução backend.
3. Atualizar a Arquitetura de Software arc42.
4. Atualizar o Guia de Execução, Configuração, Deploy e Operação.
5. Atualizar a Estratégia de Testes.
6. Revisar o Modelo de Dados conforme PostgreSQL e Entity Framework Core.
7. Organizar o monorepo real.
8. Criar a solução backend somente após definir formalmente a versão do .NET.
9. Configurar o PostgreSQL local.
10. Criar o primeiro Docker Compose.
11. Configurar lint, build e testes.
12. Criar a pipeline inicial.
13. Criar as primeiras issues técnicas.
14. Iniciar a implementação do primeiro incremento.

### Mensagem de commit sugerida

```text
docs: atualizar decisão de stack tecnologica v0.2
```

### Comentário sugerido para a Issue #14

```markdown
## Atualização

Foi revisado o documento **Decisão de Stack Tecnológica — versão 0.2**.

A revisão inclui:

- Separação entre stack de aplicação, arquitetura e infraestrutura.
- React e TypeScript definidos como stack de frontend.
- ASP.NET Core Web API e C# definidos como stack de backend.
- PostgreSQL, Entity Framework Core e migrations definidos para persistência.
- Clean Architecture adaptada identificada como decisão arquitetural.
- Docker, Docker Compose, GitHub Actions e OCI identificados como direcionamentos de infraestrutura e entrega.
- Registro do SDK .NET 8.0.417 disponível no ambiente principal.
- Proposta de uso do .NET 8 LTS, pendente de validação pelos professores.
- Registro de que a solução backend não deve ser criada antes da confirmação formal da versão do .NET.

## Situação

A decisão técnica foi confirmada pela equipe e permanece pendente de validação pelos professores.

Ainda não foram implementados:

- Código do frontend.
- Código do backend.
- Banco de dados.
- Migrations.
- Containers.
- Pipeline.
- VM na OCI.
- Deploy.
- Monitoramento.
```