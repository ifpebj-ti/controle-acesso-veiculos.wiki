# Status do Projeto

**Referência:** 26 de agosto de 2026

**Fase:** fundação técnica do MVP e início da implementação do backend

**Rastreabilidade:** Issue #8

## Resumo executivo

O levantamento do processo, a definição inicial do MVP e a fundação técnica do
monorepo estão concluídos. O backend já compila em .NET 10, possui persistência
inicial com PostgreSQL e EF Core, ambiente Docker e pipelines de CI.

O modelo de dados alinhado aos fluxos dos Formulários nº 01 e nº 02 está em
revisão no PR #27. Endpoints de negócio, autenticação, autorização e interface
funcional ainda não fazem parte da versão disponível.

## Disponível na `main`

| Área | Situação | Referência |
|---|---|---|
| Monorepo | Estrutura de backend, frontend, infraestrutura e documentação | Issue #16 |
| Backend | ASP.NET Core Web API, C# e `net10.0` | Issues #16 e #20 |
| Persistência | EF Core 10, Npgsql e PostgreSQL 16 | Issue #20 |
| Banco | `DbContext`, Fluent API e migration inicial | Issue #20 |
| API | Endpoints técnicos `/health` e `/weatherforecast` | Issue #20 |
| Containers | Frontend, backend e PostgreSQL no Docker Compose | Issues #16 e #20 |
| CI | Restore, build e test do backend; validação do frontend | Workflows do GitHub Actions |
| Documentação | Visão, processo, requisitos, arquitetura, segurança, testes e operação | Issues #3–#15 |

## Em revisão

### PR #27 — alinhamento do modelo de dados

O [PR #27](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/27)
implementa a Issue #23:

- relação muitos-para-muitos entre pessoas e veículos;
- uso de veículos institucionais com itinerário e quilometragem;
- estados e invariantes dos registros de acesso;
- minimização de documento pessoal;
- auditoria com estados anterior e posterior em `jsonb`;
- migration `AlignMvpDataModel`;
- 12 testes unitários de domínio;
- validações locais, Docker e CI aprovadas.

Esses itens só serão considerados disponíveis na `main` após revisão e merge.

## Backlog técnico aberto

| Issue | Objetivo | Situação |
|---:|---|---|
| #8 | Sincronizar e estruturar a Wiki | Em andamento |
| #22 | Revisar análise de concorrência | Aberta |
| #23 | Alinhar modelo de dados e persistência | PR #27 em revisão |
| #24 | Ampliar a fundação de testes automatizados | Aberta; testes de domínio iniciados no PR #27 |
| #25 | Fortalecer CI/CD e segurança dos containers | Aberta |
| #26 | Criar modelagem de ameaças e guia seguro | Aberta |

## Não implementado

- endpoints e casos de uso de cadastro;
- registro e consulta operacional de entradas e saídas;
- autenticação e autorização por perfil;
- trilha automática de auditoria;
- interface funcional integrada à API;
- testes de integração com PostgreSQL;
- homologação e produção na OCI;
- backup, observabilidade e resposta a incidentes.

## Decisões e riscos pendentes

- validar com o cliente os campos obrigatórios e as permissões por perfil;
- definir política institucional de retenção e descarte;
- confirmar infraestrutura e disponibilidade de rede na portaria;
- definir contingência operacional;
- revisar proteção de dados pessoais e documentos;
- definir estratégia de backup e recuperação;
- evitar que documentação de PR aberto seja confundida com versão entregue.

## Próxima sequência recomendada

1. Revisar e, quando autorizado, integrar o PR #27.
2. Concluir a sincronização da Wiki pela Issue #8.
3. Evoluir testes automatizados pela Issue #24.
4. Implementar hardening de CI e containers pela Issue #25.
5. Criar a modelagem de ameaças pela Issue #26.
6. Abrir uma Issue específica para o primeiro caso de uso do backend.

## Critério de atualização

Esta página deve ser atualizada após merges que alterem arquitetura, modelo de
dados, operação ou estado do MVP. Planejamento deve permanecer identificado como
tal até existir código integrado e validado.
