# Decisão de Stack Tecnológica

**Estado:** adotada e parcialmente implementada

**Referências:** Issues #14, #16, #18 e #20

## Decisão

| Camada | Tecnologia | Estado no repositório |
|---|---|---|
| Frontend | React 19, TypeScript 6, Vite 8 e Tailwind CSS 4 | Estrutura e build implementados |
| Backend | C#, ASP.NET Core e .NET 10 (`net10.0`) | Implementado |
| Persistência | Entity Framework Core 10 e Npgsql | Implementado |
| Banco | PostgreSQL 16 | Implementado no ambiente local |
| Testes backend | xUnit | Implementado inicialmente pelo PR #27 |
| Containers | Docker, Docker Compose, Nginx e imagens oficiais .NET | Implementado |
| CI | GitHub Actions | Implementado |
| Hospedagem | VM Linux na OCI | Planejada, não implementada |

## Arquitetura

O sistema utiliza monólito modular e Clean Architecture adaptada, com projetos
separados em API, Application, Domain e Infrastructure. Essa escolha mantém as
regras de negócio independentes de HTTP e persistência sem introduzir a
complexidade operacional de microserviços.

## Motivações

### .NET 10 e ASP.NET Core

- stack efetivamente utilizada pelo backend;
- tipagem forte e suporte a APIs HTTP;
- integração madura com testes, DI e configuração;
- suporte às versões de EF Core adotadas.

Referências antigas a .NET 8 foram substituídas porque não representam o projeto
versionado.

### PostgreSQL e EF Core

- integridade referencial e transações;
- consultas históricas e índices;
- migrations revisáveis e versionadas;
- suporte do Npgsql a tipos PostgreSQL, incluindo `jsonb`.

### React e TypeScript

- interface web componentizada;
- validação estática com TypeScript;
- ecossistema já configurado com Vite, ESLint, React Hook Form e Zod.

### Docker Compose

- ambiente local reproduzível;
- separação de frontend, API e banco;
- volume persistente para PostgreSQL;
- mesma construção do backend validada em CI/local.

## Restrições

- não versionar segredos ou connection strings reais;
- não adicionar EF Core ao Domain;
- não executar migrations automaticamente no startup;
- não considerar OCI como disponível antes de implementação e validação;
- manter versões compatíveis com `net10.0`;
- revisar atualizações de dependências com build, testes e auditoria.

## Alternativas não adotadas

| Alternativa | Motivo |
|---|---|
| Microserviços | Complexidade desnecessária para o MVP e para a equipe atual |
| Banco não relacional como principal | O domínio depende de relações e integridade referencial |
| SQL manual como padrão | EF Core e Fluent API já são a estratégia adotada |
| Migração automática no startup | Reduz controle operacional e dificulta rollback seguro |

## Pontos pendentes

- solução de autenticação e autorização;
- ferramenta e meta de cobertura;
- testes de integração e aceitação;
- observabilidade;
- scanner de dependências e imagens;
- proxy reverso, HTTPS e topologia OCI;
- backup e recuperação.

Essas pendências devem ser implementadas em Issues próprias, sem alterar a stack
principal de forma implícita.

**Última revisão:** 26 de agosto de 2026 — Issue #8.
