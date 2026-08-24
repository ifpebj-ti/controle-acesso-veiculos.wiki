# Matriz de Ferramentas Técnicas

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.2  
**Status:** Atualizado com decisões de frontend e backend  
**Data de referência:** Agosto de 2026  
**Documentos relacionados:** Decisão de Stack Tecnológica v0.2; Arquitetura de Software — arc42 v0.2; Estratégia de Testes v0.3; Guia de Execução, Configuração, Deploy e Operação v0.2; Segurança e Privacidade v0.1  

---

## 1. Objetivo

Este documento apresenta uma matriz de ferramentas técnicas para apoiar a preparação do ambiente de desenvolvimento do projeto Controle de Acesso de Veículos.

A matriz tem como objetivo transformar as decisões gerais de stack em escolhas práticas para:

- Criar o monorepo.
- Desenvolver o frontend.
- Desenvolver o backend.
- Persistir dados.
- Criar migrations.
- Executar testes.
- Aplicar lint e formatação.
- Criar containers.
- Configurar pipeline.
- Preparar deploy futuro na OCI.
- Proteger credenciais e dependências.

Este documento não representa ferramentas já instaladas, configuradas ou implementadas. As escolhas classificadas como propostas devem ser discutidas antes da criação do ambiente real.

---

## 2. Decisões já confirmadas

| Categoria | Decisão | Situação |
|---|---|---|
| Frontend | React + TypeScript + Vite + Tailwind CSS | Confirmada pela equipe e orientadora |
| Backend | ASP.NET Core Web API + C# | Confirmada pela equipe |
| Versão backend | .NET 10 e `net10.0` | Confirmada pela equipe |
| Banco de dados | PostgreSQL | Confirmada pela equipe |
| ORM | Entity Framework Core | Confirmada como direcionamento técnico |
| Migrations | Entity Framework Core Migrations | Confirmada como direcionamento técnico |
| Arquitetura | Clean Architecture adaptada ao MVP | Confirmada como direcionamento arquitetural |
| Estilo arquitetural | Monólito modular | Confirmada como direcionamento arquitetural |
| Containerização | Docker e Docker Compose | Confirmados como direcionamento técnico |
| CI/CD | GitHub Actions | Confirmado como direcionamento técnico |
| Infraestrutura futura | VM Linux na OCI | Confirmada como direcionamento de implantação |

---

## 3. Ferramentas recomendadas

### 3.1. Matriz principal

| Área | Ferramenta recomendada | Finalidade | Situação |
|---|---|---|---|
| Runtime backend | .NET 10 SDK | Criar e executar a API ASP.NET Core | Confirmada pela equipe |
| API backend | ASP.NET Core Web API | Expor endpoints e organizar a camada HTTP | Confirmada pela equipe |
| Linguagem backend | C# | Implementar regras, casos de uso e persistência | Confirmada pela equipe |
| Arquitetura backend | Clean Architecture adaptada | Separar Domain, Application, Infrastructure e API | Confirmada como direcionamento |
| Banco de dados | PostgreSQL | Persistir dados relacionais e auditoria | Confirmada pela equipe |
| ORM | Entity Framework Core | Mapear entidades, consultas e relações | Confirmada como direcionamento |
| Migrations | Entity Framework Core Migrations | Versionar evolução do banco | Confirmada como direcionamento |
| Testes unitários backend | xUnit | Testar domínio, regras e casos de uso | Proposta recomendada |
| Assertions backend | FluentAssertions | Melhorar legibilidade de asserts em testes | Proposta recomendada |
| Testes de integração backend | WebApplicationFactory + PostgreSQL de teste | Testar API, EF Core e persistência | Proposta recomendada |
| Testes de banco em container | Testcontainers for .NET | Subir PostgreSQL temporário em testes de integração | Futuro recomendado |
| Documentação da API | Swagger / OpenAPI | Documentar e testar endpoints da API | Proposta recomendada |
| Validação backend | Data Annotations ou FluentValidation | Validar requisições e DTOs | Pendente de discussão |
| Logging backend | ILogger do ASP.NET Core | Registrar logs básicos da aplicação | Proposta recomendada |
| Frontend | React + TypeScript + Vite + Tailwind CSS | Construir interface web | Confirmada pela equipe e orientadora |
| Ferramenta de build frontend | Vite | Criar, desenvolver e gerar build do frontend React | Confirmada pela equipe e orientadora |
| Gerenciador de dependências frontend | npm | Gerenciar dependências inicialmente | Proposta recomendada |
| Cliente HTTP frontend | Axios | Comunicar frontend com backend | Proposta recomendada |
| Roteamento frontend | React Router | Organizar páginas e rotas | Proposta recomendada |
| Formulários frontend | React Hook Form | Gerenciar formulários e validações | Proposta recomendada |
| Validação frontend | Zod | Validar formulários e dados no frontend | Proposta recomendada |
| Componentes visuais | Tailwind CSS | Estilização utilitária e componentes customizados | Confirmada pela equipe e orientadora |
| Testes unitários frontend | Vitest | Testar componentes e utilitários React | Proposta recomendada |
| Testes de interface frontend | Testing Library | Testar interação com componentes React | Proposta recomendada |
| Testes ponta a ponta | Playwright | Testar fluxos completos no navegador | Futuro recomendado |
| Lint frontend | ESLint | Analisar padrões e problemas no código | Proposta recomendada |
| Formatação frontend | Prettier | Padronizar formatação de código | Proposta recomendada |
| Lint backend | dotnet format ou analyzers .NET | Analisar formatação e regras de código C# | Pendente de discussão |
| Formatação backend | dotnet format | Padronizar formatação de C# | Proposta recomendada |
| Containerização | Docker | Empacotar aplicação e dependências | Confirmada como direcionamento |
| Orquestração local | Docker Compose | Subir frontend, backend e PostgreSQL localmente | Confirmada como direcionamento |
| CI/CD | GitHub Actions | Automatizar lint, build, testes e imagens | Confirmada como direcionamento |
| Dependências | Dependabot | Alertar sobre dependências vulneráveis | Proposta recomendada |
| Segredos | GitHub Secret Scanning | Identificar segredos expostos | Proposta recomendada |
| Análise de imagem | Trivy ou ferramenta equivalente | Analisar vulnerabilidades de imagem Docker | Futuro recomendado |
| Teste de carga | k6 | Executar testes de carga básicos | Futuro recomendado |
| Proxy reverso | Caddy ou Nginx | Encaminhar tráfego e configurar HTTPS na VM | Pendente de discussão |
| HTTPS | Let's Encrypt ou mecanismo equivalente | Proteger acesso à aplicação | Futuro |
| Infraestrutura | Oracle Cloud Infrastructure | Hospedar VM Linux e aplicação | Confirmada como direcionamento |
| Monitoramento | A definir | Acompanhar logs, métricas e traces | Pendente |
| Backup | pg_dump ou estratégia equivalente | Gerar backup do PostgreSQL | Futuro recomendado |

---

## 4. Ferramentas do backend

### 4.1. .NET 10 e ASP.NET Core Web API

**Recomendação:**

```text
.NET 10
ASP.NET Core Web API
C#
Target Framework: net10.0
```

**Motivos:**

- Decisão confirmada pela equipe.
- Compatibilidade com APIs web.
- Compatibilidade com Entity Framework Core.
- Compatibilidade com PostgreSQL.
- Compatibilidade com Docker e Linux.
- Adequação para futura VM Linux na OCI.
- Aproveitamento da experiência da pessoa responsável pelo backend.
- Suporte até maio de 2027, cobrindo todo o período do projeto.

### 4.2. Entity Framework Core

**Recomendação:**

```text
Entity Framework Core
Provider PostgreSQL compatível
Entity Framework Core Migrations
```

**Finalidade:**

- Mapear entidades C# para tabelas.
- Configurar relacionamentos.
- Executar consultas.
- Criar migrations.
- Atualizar esquema do banco de forma versionada.
- Integrar persistência à camada Infrastructure.

**Cuidados:**

- Não colocar regras de negócio dentro do `DbContext`.
- Não tratar migrations como substituto da validação do Modelo de Dados.
- Revisar migrations antes de aplicá-las.
- Não executar migrations em produção sem backup e procedimento aprovado.
- Compreender SQL, índices, joins e transações mesmo usando ORM.

### 4.3. xUnit

**Recomendação:**

```text
xUnit
```

**Finalidade:**

- Testar regras de domínio.
- Testar casos de uso.
- Testar validações.
- Testar transições de estado.
- Testar regras de quilometragem.
- Testar correções e auditoria.

**Exemplos futuros:**

```text
Registro de entrada válido cria acesso aberto.
Saída duplicada é bloqueada.
Quilometragem de entrada menor que saída é rejeitada.
Correção sem motivo é rejeitada.
Usuário sem permissão não corrige registro.
```

**Situação:** Proposta recomendada.

### 4.4. FluentAssertions

**Recomendação:**

```text
FluentAssertions
```

**Finalidade:**

Melhorar a legibilidade dos testes.

Exemplo conceitual:

```csharp
resultado.Sucesso.Should().BeTrue();
registro.Status.Should().Be(StatusRegistroAcesso.Aberto);
```

**Situação:** Proposta recomendada.

### 4.5. Testes de integração

**Recomendação inicial:**

```text
WebApplicationFactory
PostgreSQL de teste
Entity Framework Core
```

**Evolução futura:**

```text
Testcontainers for .NET
```

**Finalidade:**

- Testar endpoints da API.
- Testar autenticação e autorização.
- Testar persistência real.
- Testar migrations.
- Testar consultas.
- Testar auditoria.
- Testar resposta de erros.
- Evitar testes que usem apenas mocks em fluxos críticos.

**Situação:** Proposta recomendada.

### 4.6. Swagger / OpenAPI

**Recomendação:**

```text
Swagger / OpenAPI
```

**Finalidade:**

- Documentar endpoints.
- Testar a API localmente.
- Visualizar contratos de requisição e resposta.
- Ajudar a integração entre frontend e backend.
- Apoiar demonstrações técnicas.

**Cuidados:**

- Não expor Swagger publicamente em produção sem decisão e proteção adequadas.
- Não expor exemplos com senhas, tokens ou dados pessoais reais.

**Situação:** Proposta recomendada.

### 4.7. Validação de DTOs

Existem duas opções iniciais:

| Opção | Vantagem | Situação |
|---|---|---|
| Data Annotations | Simples e integrada ao ASP.NET Core | Opção inicial possível |
| FluentValidation | Regras mais organizadas e expressivas | Opção recomendada para discussão |

**Recomendação inicial:**

```text
Usar Data Annotations para regras simples e avaliar FluentValidation
para regras mais complexas de entrada, saída, quilometragem e correção.
```

A decisão não precisa ser tomada antes de criar a solução, mas deve ser tomada antes de implementar os primeiros endpoints.

**Situação:** Pendente de discussão.

### 4.8. Logs do backend

**Recomendação inicial:**

```text
ILogger do ASP.NET Core
```

**Finalidade:**

- Registrar inicialização.
- Registrar erros técnicos.
- Registrar falhas de conexão.
- Registrar problemas de infraestrutura.
- Apoiar diagnóstico local e futuro monitoramento.

**Nunca registrar:**

- Senhas.
- Hashes.
- Tokens.
- Strings de conexão.
- RG ou CPF completos.
- Segredos.
- Dados pessoais desnecessários.

**Situação:** Proposta recomendada.

---

## 5. Ferramentas do frontend

### 5.1. Vite

**Recomendação:**

```text
Vite
```

**Finalidade:**

- Criar projeto React com TypeScript.
- Executar ambiente local de desenvolvimento.
- Gerar build de produção.
- Integrar Tailwind CSS, ESLint e Prettier.
- Integrar ferramentas de lint e testes.

**Motivos:**

- Configuração inicial simples.
- Boa integração com React e TypeScript.
- Desenvolvimento rápido.
- Adequado ao MVP.
- Confirmado pela orientadora como padrão do projeto.

**Situação:** Confirmada pela equipe e orientadora.

### 5.2. npm

**Recomendação:**

```text
npm
```

**Finalidade:**

- Instalar dependências.
- Executar scripts.
- Gerenciar o projeto frontend.

A equipe poderá avaliar outro gerenciador futuramente, mas não deve misturar mais de um gerenciador de dependências no mesmo frontend.

**Situação:** Proposta recomendada.

### 5.3. React Router

**Recomendação:**

```text
React Router
```

**Finalidade:**

- Organizar páginas.
- Proteger rotas autenticadas futuramente.
- Separar telas de entrada, saída, consultas, veículos institucionais e administração.

**Situação:** Proposta recomendada.

### 5.4. React Hook Form

**Recomendação:**

```text
React Hook Form
```

**Finalidade:**

- Gerenciar formulários.
- Validar campos.
- Controlar erros de preenchimento.
- Reduzir repetição em telas de entrada, saída e veículos institucionais.

**Situação:** Proposta recomendada.

### 5.5. Zod

**Recomendação:**

```text
Zod
```

**Finalidade:**

- Definir schemas de validação.
- Validar formulários.
- Melhorar integração com TypeScript.
- Compartilhar regras simples de validação com a interface.

A validação do frontend não substitui a validação no backend.

**Situação:** Proposta recomendada.

### 5.6. Cliente HTTP

**Recomendação:**

```text
Axios
```

**Finalidade:**

- Centralizar URL da API.
- Configurar interceptors de autenticação.
- Tratar erros de requisição.
- Facilitar configuração futura de tokens.

**Situação:** Proposta recomendada.

### 5.7. Estilização com Tailwind CSS

**Recomendação:**

```text
Tailwind CSS
```

**Finalidade:**

- Estilização utilitária.
- Criar componentes customizados.
- Manter consistência visual.
- Permitir flexibilidade de design.

**Motivos:**

- Confirmado pela orientadora como padrão do projeto.
- Alta flexibilidade para criar interfaces personalizadas.
- Amplamente usado em projetos modernos.
- Boa integração com React e TypeScript.

**Situação:** Confirmada pela equipe e orientadora.

### 5.8. Testes de frontend

**Recomendação:**

```text
Vitest
Testing Library
Playwright (futuro)
```

**Finalidade:**

- Vitest: testar componentes e utilitários.
- Testing Library: testar interação com componentes React.
- Playwright: testes ponta a ponta futuros.

**Situação:** Proposta recomendada.

---

## 6. Qualidade de código

### 6.1. Backend

| Ferramenta | Finalidade | Situação |
|---|---|---|
| `dotnet format` | Formatar código C# | Proposta recomendada |
| Analyzers .NET | Identificar problemas e padrões no código | Proposta |
| EditorConfig | Padronizar estilo no repositório | Proposta recomendada |
| xUnit | Testes unitários | Proposta recomendada |
| FluentAssertions | Assertions legíveis | Proposta recomendada |
| Cobertura .NET | Medir cobertura | Pendente de ferramenta |

### 6.2. Frontend

| Ferramenta | Finalidade | Situação |
|---|---|---|
| ESLint | Analisar código TypeScript e React | Proposta recomendada |
| Prettier | Padronizar formatação | Proposta recomendada |
| EditorConfig | Padronizar estilo no repositório | Proposta recomendada |
| Vitest | Testes unitários frontend | Proposta recomendada |
| Testing Library | Testar componentes React | Proposta recomendada |
| Playwright | Testes ponta a ponta | Futuro recomendado |

### 6.3. EditorConfig

**Recomendação:**

Criar futuramente um arquivo `.editorconfig` na raiz do monorepo.

Finalidade:

- Padronizar indentação.
- Padronizar quebras de linha.
- Evitar diferenças de formatação entre Windows e Linux.
- Melhorar consistência entre C#, TypeScript, JSON, YAML e Markdown.

**Situação:** Proposta recomendada.

---

## 7. Containerização

### 7.1. Docker

**Direcionamento confirmado:**

```text
Docker
```

**Finalidade:**

- Padronizar ambiente.
- Executar backend, frontend e banco.
- Reproduzir ambiente local.
- Preparar deploy futuro.
- Facilitar execução em VM Linux na OCI.

**Situação:** Confirmada como direcionamento.

### 7.2. Docker Compose

**Direcionamento confirmado:**

```text
Docker Compose
```

**Serviços previstos:**

```text
frontend
backend
postgresql
proxy reverso futuro
```

**Situação:** Confirmada como direcionamento.

### 7.3. Estrutura futura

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

### 7.4. Segurança de containers

- Usar imagens base atualizadas.
- Usar imagens oficiais quando possível.
- Não incluir segredos em imagens.
- Executar processo sem privilégios quando aplicável.
- Copiar apenas arquivos necessários.
- Analisar imagens futuramente.
- Atualizar dependências vulneráveis.

---

## 8. CI/CD e segurança automatizada

### 8.1. GitHub Actions

**Direcionamento confirmado:**

```text
GitHub Actions
```

**Situação:** Confirmada como direcionamento.

### 8.2. Pipeline planejada

```text
Configurar .NET
    ↓
Configurar frontend
    ↓
Restaurar dependências
    ↓
Lint backend
    ↓
Lint frontend
    ↓
Build backend
    ↓
Build frontend
    ↓
Testes backend
    ↓
Testes frontend
    ↓
Testes de integração, quando configurados
    ↓
Cobertura, quando configurada
    ↓
Análise de dependências
    ↓
Build de imagem, quando aplicável
    ↓
Análise de imagem, quando configurada
    ↓
Publicação ou deploy futuro
```

### 8.3. Dependabot

**Recomendação:**

```text
Dependabot
```

**Finalidade:**

- Avisar sobre dependências vulneráveis.
- Criar Pull Requests de atualização.
- Ajudar a acompanhar atualizações de dependências.

**Situação:** Proposta recomendada.

### 8.4. Secret Scanning

**Recomendação:**

```text
GitHub Secret Scanning
```

**Finalidade:**

- Identificar segredos enviados acidentalmente.
- Apoiar proteção de tokens, senhas e chaves.
- Evitar exposição de credenciais OCI ou banco.

**Situação:** Proposta recomendada.

### 8.5. Análise de imagens

Opções futuras:

```text
Trivy ou ferramenta equivalente
```

A ferramenta específica deve ser definida quando os containers existirem.

**Situação:** Futuro recomendado.

---

## 9. Infraestrutura e OCI

### 9.1. Oracle Cloud Infrastructure

**Direcionamento confirmado:**

```text
VM Linux na OCI
```

**Situação:** Confirmada como direcionamento.

### 9.2. Conhecimentos necessários

Antes da criação de infraestrutura, a equipe deverá compreender:

- IAM.
- MFA.
- Código de bypass.
- Compartments.
- Compute.
- VCN.
- Subnets.
- Security Lists ou Network Security Groups.
- IP público.
- SSH.
- Firewall.
- Armazenamento.
- Custos e limites.
- Backup.
- Monitoramento.

### 9.3. Ações de segurança imediatas

- Habilitar MFA.
- Gerar e guardar código de bypass em local seguro.
- Não compartilhar credenciais.
- Não publicar chaves privadas.
- Não publicar código de bypass.
- Não abrir portas desnecessárias.
- Não criar recursos pagos sem entendimento.
- Não criar VM antes do planejamento da infraestrutura.

### 9.4. Proxy reverso

Opções para discussão:

| Opção | Característica |
|---|---|
| Nginx | Maduro, muito utilizado e flexível |
| Caddy | Configuração simples e suporte facilitado a HTTPS |

**Recomendação:**

```text
Adiar a escolha até a etapa de deploy.
```

---

## 10. Ferramentas que ainda precisam de decisão

### 10.1. Pendências do frontend

- Versão do runtime JavaScript (Node.js).
- Configuração do Tailwind CSS.
- Estratégia de temas e cores.
- Gerenciamento de estado (se necessário).
- Estrutura de pastas e organização de componentes.
- Estratégia de autenticação e autorização no frontend.

### 10.2. Pendências do backend

- Biblioteca de autenticação.
- Estratégia de token ou sessão.
- Data Annotations ou FluentValidation.
- Ferramenta complementar de testes de integração.
- Ferramenta de cobertura.
- Analyzers específicos.
- Estratégia de logs mais avançada.
- Formato de erros da API.
- Estratégia de seed de dados.

### 10.3. Pendências de infraestrutura

- Ambiente de homologação.
- Estratégia de PostgreSQL na OCI.
- Proxy reverso.
- HTTPS.
- Domínio.
- Monitoramento.
- Backup.
- Recuperação.
- Estratégia de deploy.
- Acesso SSH.
- Política de segredos.
- Testes de carga.
- Scanner de imagens.

---

## 11. Ordem recomendada de definição

```text
1. Confirmar .NET 10 com a equipe (já confirmado)
    ↓
2. Definir ferramentas mínimas do frontend com Raíssa (em andamento)
    ↓
3. Definir ferramentas de backend e testes
    ↓
4. Atualizar documentos com decisões aprovadas
    ↓
5. Criar issue técnica de estrutura inicial do monorepo
    ↓
6. Criar monorepo real
    ↓
7. Criar solução backend
    ↓
8. Criar aplicação frontend
    ↓
9. Configurar PostgreSQL local ou containerizado
    ↓
10. Criar Docker Compose inicial
    ↓
11. Configurar lint, build e testes
    ↓
12. Criar pipeline inicial
    ↓
13. Criar primeiras issues de implementação
    ↓
14. Iniciar o primeiro incremento
```

---

## 12. Próximas decisões recomendadas

### 12.1. Decisão imediata

A primeira decisão pendente é:

```text
Confirmar ferramentas complementares de frontend com Raíssa:
- npm
- Axios
- React Router
- React Hook Form
- Zod
- ESLint
- Prettier
- Vitest
- Testing Library
```

### 12.2. Decisão seguinte

Depois da confirmação do frontend, a equipe deverá confirmar:

```text
- xUnit.
- FluentAssertions.
- Estratégia de testes de integração.
- Swagger/OpenAPI.
- Data Annotations ou FluentValidation.
- dotnet format.
- EditorConfig.
```

### 12.3. Decisão de infraestrutura

Depois disso, a equipe deverá planejar:

```text
- Estratégia de containers.
- Pipeline de CI/CD.
- Infraestrutura na OCI.
- Proxy reverso.
- HTTPS.
- Monitoramento.
- Backup.
```

---

## 13. Status, validação e próximas etapas

**Documento:** Matriz de Ferramentas Técnicas  
**Versão:** 0.2  
**Status:** Atualizado com decisões de frontend e backend  
**Stack principal:** Definida pela equipe e orientadora  
**Ferramentas complementares:** Parcialmente definidas ou pendentes  
**Código:** Ainda não implementado  
**Banco:** Ainda não implementado  
**Containers:** Ainda não implementados  
**Pipeline:** Ainda não criada  
**Deploy:** Ainda não realizado  

### Principais recomendações

- Backend com .NET 10, ASP.NET Core, xUnit e Entity Framework Core.
- Banco PostgreSQL.
- Frontend com React, TypeScript, Vite e Tailwind CSS.
- Qualidade com ESLint, Prettier, dotnet format e EditorConfig.
- Docker e Docker Compose.
- GitHub Actions.
- Dependabot e Secret Scanning.
- OCI para VM Linux.
- Testcontainers e Playwright como evoluções futuras recomendadas.
- Proxy reverso e monitoramento adiados para a fase de deploy.

### Próxima etapa recomendada

A próxima atividade deve ser discutir e confirmar as ferramentas complementares de frontend e backend listadas como propostas recomendadas.

Depois das confirmações, a equipe deve criar a issue de estrutura inicial do monorepo.

### Mensagem de commit sugerida

```text
docs: atualizar matriz de ferramentas tecnicas v0.2
```