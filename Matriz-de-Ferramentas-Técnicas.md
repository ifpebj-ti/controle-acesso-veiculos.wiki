# Matriz de Ferramentas Técnicas

**Objetivo:** registrar ferramentas confirmadas no repositório e separar opções
planejadas.

## Desenvolvimento

| Área | Ferramenta | Uso | Estado |
|---|---|---|---|
| Backend | .NET SDK 10 | Restore, build, test e execução | Implementado |
| API | ASP.NET Core Web API | Camada HTTP e DI | Implementado |
| Linguagem backend | C# | Domínio, aplicação e infraestrutura | Implementado |
| Frontend | React 19 | Interface web | Estrutura implementada |
| Linguagem frontend | TypeScript 6 | Tipagem e build | Implementado |
| Build frontend | Vite 8 | Desenvolvimento e bundle | Implementado |
| Estilos | Tailwind CSS 4 | Interface | Implementado |
| Formulários | React Hook Form e Zod | Formulários e validação | Dependências instaladas |
| HTTP frontend | Axios | Consumo da API | Dependência instalada |

## Dados

| Área | Ferramenta | Uso | Estado |
|---|---|---|---|
| Banco | PostgreSQL 16 | Persistência relacional | Implementado localmente |
| ORM | Entity Framework Core 10 | Mapeamento e unidade de trabalho | Implementado |
| Provider | Npgsql EF Core 10 | Integração PostgreSQL | Implementado |
| Migrations | `dotnet ef` | Evolução versionada do schema | Implementado |

## Qualidade

| Área | Ferramenta | Uso | Estado |
|---|---|---|---|
| Testes backend | xUnit | Testes unitários | Em revisão no PR #27 |
| Runner | Microsoft.NET.Test.Sdk | Execução de testes .NET | Em revisão no PR #27 |
| Cobertura | coverlet.collector | Coleta de cobertura | Pacote no PR #27; política pendente |
| Lint frontend | ESLint | Qualidade estática | Implementado |
| Formatação frontend | Prettier | Formatação | Dependência instalada |
| Formatação backend | `dotnet format` | Regras do `.editorconfig` | Uso manual; CI ampliada na Issue #25 |
| Auditoria NuGet | `dotnet list package --vulnerable` | Dependências conhecidamente vulneráveis | Validada manualmente na Issue #23 |

## Infraestrutura e entrega

| Área | Ferramenta | Uso | Estado |
|---|---|---|---|
| Containers | Docker | Imagens do frontend e backend | Implementado |
| Orquestração | Docker Compose | Frontend, backend e PostgreSQL | Implementado |
| Servidor frontend | Nginx Alpine | Servir a SPA | Implementado |
| CI | GitHub Actions | Build e testes por caminho | Implementado |
| Registro de código | GitHub | Repositório, Issues, PRs e Wiki | Implementado |
| Cloud | OCI | VM Linux e operação futura | Planejada |

## Ferramentas ainda não definidas

- autenticação e gestão de identidade;
- testes de integração com PostgreSQL;
- testes end-to-end;
- análise estática de segurança;
- scanner de imagem de container;
- observabilidade e alertas;
- gestão de backup;
- deploy automatizado e homologação.

Uma ferramenta só deve passar para “implementada” após estar versionada,
documentada e validada no fluxo correspondente.

**Última revisão:** 26 de agosto de 2026 — Issue #8.
