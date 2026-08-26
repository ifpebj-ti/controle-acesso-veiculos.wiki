# Arquitetura de Software

**Estilo:** monólito modular com Clean Architecture adaptada

**Estado:** fundação técnica implementada; casos de uso do MVP em construção

**Referências:** Issues #9, #16, #20 e #23; PR #27

## Objetivos

A arquitetura deve permitir evolução incremental do controle de veículos com:

- separação entre negócio, aplicação, persistência e transporte HTTP;
- integridade e rastreabilidade dos registros;
- coleta mínima de dados pessoais;
- testes automatizados e ambientes reproduzíveis;
- implantação simples para o porte acadêmico e operacional do MVP.

Microserviços não são necessários neste estágio. O monólito modular reduz custo
operacional sem impedir a separação interna de responsabilidades.

## Contexto

```mermaid
flowchart LR
    Pessoa[Usuário autorizado]
    Browser[Navegador]
    Frontend[React SPA]
    Api[ASP.NET Core API]
    Db[(PostgreSQL)]

    Pessoa --> Browser
    Browser --> Frontend
    Frontend -->|HTTP/HTTPS| Api
    Api -->|EF Core / Npgsql| Db
```

No estado atual, frontend e backend são construídos separadamente. A integração
funcional entre eles, autenticação e autorização ainda não foram implementadas.

## Estrutura do backend

```text
ControleAcessoVeiculos.API
  ├─ ControleAcessoVeiculos.Application
  └─ ControleAcessoVeiculos.Infrastructure
       ├─ ControleAcessoVeiculos.Application
       └─ ControleAcessoVeiculos.Domain

ControleAcessoVeiculos.Application
  └─ ControleAcessoVeiculos.Domain

ControleAcessoVeiculos.Domain
  └─ sem dependência de EF Core, ASP.NET Core ou PostgreSQL
```

| Projeto | Responsabilidade | Estado |
|---|---|---|
| Domain | Entidades, enums e invariantes | Entidades iniciais implementadas; ampliação em revisão no PR #27 |
| Application | Casos de uso, DTOs e contratos | Estrutura criada; casos de uso pendentes |
| Infrastructure | EF Core, PostgreSQL, migrations e integrações | Persistência inicial implementada |
| API | Configuração HTTP, DI, middlewares e endpoints | Bootstrap, OpenAPI em desenvolvimento e endpoints técnicos |
| Domain.Tests | Testes unitários do domínio | Em revisão no PR #27 |

Regras de negócio não devem ser implementadas no `DbContext`, em configurações
do EF Core ou diretamente em endpoints.

## Persistência

O acesso a dados usa `ControleAcessoVeiculosDbContext`, configurações Fluent API
por entidade e migrations versionadas. A connection string é injetada no
construtor e configurada pela API.

Princípios:

- PostgreSQL como banco relacional;
- schema `dbo` por decisão já adotada no projeto;
- nomes de tabelas e colunas explícitos;
- constraints, índices e chaves estrangeiras definidos na Infrastructure;
- nenhuma referência ao EF Core no Domain;
- migrations não são executadas automaticamente no startup;
- segredos não são versionados.

A migration inicial está na `main`. O PR #27 adiciona uma migration de evolução
com proteção contra inferência insegura de dados legados.

## Execução em containers

```mermaid
flowchart TB
    Host[Host local]
    Frontend[frontend :3000 -> nginx :80]
    Backend[backend :8080]
    Postgres[postgresql :5432 interno]
    Volume[(postgres-data)]

    Host --> Frontend
    Host --> Backend
    Frontend --> Backend
    Backend --> Postgres
    Postgres --> Volume
```

O Compose cria uma rede interna e aguarda o health check do PostgreSQL antes de
iniciar o backend. As imagens usam builds em múltiplos estágios.

## Fluxos técnicos atuais

### Inicialização da API

1. A configuração lê `ConnectionStrings:DefaultConnection` ou
   `ConnectionStrings__DefaultConnection`.
2. A API registra o `DbContext` com `UseNpgsql`.
3. OpenAPI é exposto somente no ambiente Development.
4. A aplicação publica `/health` e `/weatherforecast`.

O `/health` atual confirma somente que o processo HTTP responde; ele ainda não
verifica banco ou dependências externas. Esse hardening pertence à Issue #25.

### Alteração do banco

1. A entidade e suas invariantes são alteradas no Domain.
2. O mapeamento é alterado na Infrastructure.
3. Uma nova migration é gerada e revisada.
4. Upgrade, downgrade e banco limpo são validados.
5. O snapshot deve permanecer sincronizado com o modelo.

## Segurança arquitetural

Controles já existentes:

- segredos locais em `.env` ignorado;
- exemplo de configuração sem senha real;
- parametrização da connection string;
- senha de usuário representada por hash no domínio;
- auditoria modelada;
- dependências auditadas durante a validação da Issue #23.

Controles pendentes:

- autenticação e autorização;
- política de hash e gestão de credenciais;
- HTTPS e proxy reverso para ambientes publicados;
- health check de dependências;
- geração automática da auditoria;
- limites, validação HTTP e tratamento padronizado de erros;
- modelagem de ameaças da Issue #26.

## Qualidade e CI

O workflow de backend executa restore, build e test em .NET 10 para mudanças em
`src/backend/**`. O workflow de frontend executa instalação, lint e build em
Node.js 20 para mudanças em `src/frontend/**`.

O PR #27 adiciona 12 testes unitários. Testes de integração com PostgreSQL,
cobertura, análise estática ampliada e scanners de imagem permanecem no backlog.

## Decisões registradas

| Decisão | Justificativa | Estado |
|---|---|---|
| .NET 10 e ASP.NET Core | Stack do backend já versionada | Implementada |
| React, TypeScript e Vite | SPA do frontend | Estrutura implementada |
| PostgreSQL 16 | Integridade relacional e consultas históricas | Implementada localmente |
| EF Core 10 e Npgsql | Mapeamento e migrations | Implementada |
| Monólito modular | Complexidade adequada ao MVP | Adotada |
| Docker Compose | Reprodutibilidade local | Implementada |
| GitHub Actions | Validação contínua | Implementada |
| OCI | Hospedagem futura | Planejada |

## Riscos e dívida técnica

- Application ainda não possui casos de uso reais;
- API ainda contém o endpoint de exemplo `weatherforecast`;
- autenticação e autorização não existem;
- health check não verifica PostgreSQL;
- estratégia de backup e recuperação não está definida;
- política de retenção depende de validação institucional;
- integração funcional frontend/backend ainda não foi validada;
- versões flutuantes de imagens e dependências devem ser avaliadas na Issue #25.

## Regra de manutenção

Esta página descreve o código integrado na `main`. Mudanças em revisão devem ser
identificadas com o respectivo PR até o merge.

**Última revisão:** 26 de agosto de 2026 — Issue #8.
