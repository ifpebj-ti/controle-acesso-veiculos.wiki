# Arquitetura de Software — arc42

## Estado de referência em 18/11/2026

A main 1801e0b mantém o monólito modular e incorpora pré-cadastro, sugestões,
funções de negócio do Transporte, consulta de eventos e filtros por relatório.
A contingência de papel acrescenta domínio/aplicação, persistência e endpoints
com revisão independente. As interfaces de revisão/papel conservam suas pendências.
A matriz de autorização versionada e o código atual prevalecem sobre propostas
históricas abaixo.

Consulte [Status do Projeto](Status-do-Projeto) e o
[balanço versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/presentation-status-2026-11-18.md).

Os trechos datados abaixo conservam o levantamento e as evidências históricas.

## Contratos incorporados em 13/11/2026 — #706

A main `8b61ccd` mantém o monólito modular. CampusDrivers acrescenta o caso de uso
de cadastro de condutores e sugestões, distribuído entre Domain, Application,
Infrastructure e API. Reutiliza as entidades existentes e usa transações com
auditoria. O contrato possui busca paginada e sugestões limitadas a dez itens.
A idade é validada no servidor pelo dia institucional.

As políticas do Transporte seguem a matriz #700. ManageUsers permanece exclusivo
do Administrador. O gate backend #697 consolida linhas cobertas e a automação
#701 prepara/publica releases revisadas. A topologia de hospedagem continua
conforme a última promoção registrada no [Status](Status-do-Projeto).

> **Revisão de 31/10/2026 — Issue #545:** Arquitetura na main `ad54c41`: 20 migrations, temas ativos, relatórios e governança de contas no backend. A hospedagem continua 0.4.0; Google real e interface de alteração de perfis permanecem candidatos.
> Estado consolidado e fontes: [Status do Projeto](Status-do-Projeto) e
> [Auditoria da Wiki](Auditoria-da-Wiki-2026-10-31).

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 2.5<br>
**Status:** Arquitetura, fluxos funcionais do MVP e controles técnicos principais implementados; homologação e implantação institucional permanecem em evolução<br>
**Data de referência:** 31 de outubro de 2026<br>
**Estrutura documental:** arc42 adaptado ao escopo do projeto  
**Issue relacionada:** #9 — Definir arquitetura inicial  
**Issue de implementação:** #16 — Estruturar monorepo inicial  
**Documentos relacionados:** MVP e Fluxo Digital; Requisitos e Backlog; Regras de Negócio; Modelo de Dados; Segurança e Privacidade; Estratégia de Testes; Decisão de Stack Tecnológica; Matriz de Ferramentas Técnicas<br>

---

## Baseline arquitetural — 31/10/2026

Quatro camadas backend, frontend React, EF Core/PostgreSQL, 20 migrations,
sessão renovável e autorização no servidor estão na main. Fluxos geral e
institucional usam transações e constraints de integridade; reserva de cotas
de evento é serializada. O resumo diário converte o dia local em limites UTC
semiabertos e agrega no banco, sem materializar pessoas/placas desnecessárias.
Relatórios administrativos são exclusivos do Administrador e auditam consulta
e exportação, com confirmação reforçada para PDF.

A homologação OCI usa 0.4.0 e origem privada atrás de HTTPS/WAF. O código Google
e a governança backend existem; interface #474/#530 e login Google real ainda
não foram concluídos. Temas Claro, Escuro e Automático já estão ativos.
Produção, recuperação externa e operação monitorada continuam pendentes.

## 1. Introdução e objetivos

### 1.1. Objetivo do documento

Este documento apresenta a arquitetura do sistema **Controle de Acesso de Veículos** do IFPE Campus Belo Jardim.

A arquitetura segue as doze seções principais do arc42, adaptadas ao escopo do projeto. A seção 13 possui finalidade administrativa e registra status, validação e próximas etapas.

O objetivo é orientar decisões de estrutura, componentes, segurança, dados, testes, implantação e evolução, considerando a stack tecnológica definida e o estado real da implementação.

A arquitetura não representa um sistema completo. A estrutura do monorepo, PostgreSQL, autenticação com renovação segura integrada, fluxos funcionais do MVP e telas integradas estão implementados, mas a homologação institucional e a operação de produção ainda precisam ser concluídas.

O documento utiliza como base:

- Processo Atual da Portaria — versão 0.4.
- Visão do Projeto — versão 0.2.
- Requisitos e Backlog — versão 0.3.
- MVP e Fluxo Digital — versão 0.1.
- Regras de Negócio — versão 0.1.
- Modelo de Dados — versão 0.3.
- Segurança e Privacidade — versão 0.1.
- Estratégia de Testes — versão 0.3.
- Decisão de Stack Tecnológica — versão 0.3.
- Feedback mais recente do cliente e dos participantes da apresentação.
- Formulários nº 01 e nº 02 como referência principal do MVP.

### 1.2. Problema de negócio

O processo atual de controle de entrada, saída e movimentação de veículos é realizado principalmente por formulários físicos preenchidos na portaria.

Esse processo apresenta dificuldades relacionadas a:

- Consulta demorada de registros antigos.
- Dependência de documentos físicos.
- Arquivamento e conferência manuais.
- Repetição de preenchimentos.
- Erros que exigem refazer formulários.
- Ausência de histórico digital de correções.
- Dificuldade para localizar veículos, placas, condutores e motoristas.
- Dificuldade para identificar o motorista associado a uma viagem, multa ou ocorrência.
- Dificuldade de continuidade durante a troca de turno.
- Uso de listas desatualizadas para verificar informações relacionadas ao acesso.
- Dificuldade para identificar veículos sem saída ou veículos institucionais sem retorno.

### 1.3. Objetivo da solução

A solução deve digitalizar e melhorar o fluxo de controle de veículos, preservando os controles que possuem finalidade operacional, administrativa, de consulta ou rastreabilidade.

O sistema não deve simplesmente transformar todos os formulários em telas. Cada campo e etapa deve ser avaliado conforme:

- Finalidade.
- Necessidade operacional.
- Frequência de uso.
- Impacto no atendimento.
- Sensibilidade do dado.
- Necessidade de consulta posterior.
- Necessidade de auditoria.

### 1.4. Objetivos de qualidade

| Objetivo | Descrição | Situação |
|---|---|---|
| Usabilidade | Permitir registros rápidos e compreensíveis para porteiros e vigilantes | Preliminar |
| Rastreabilidade | Identificar usuário, data, horário e alterações relevantes | Proposta |
| Integridade | Evitar registros inconsistentes, duplicados ou alterados sem histórico | Proposta |
| Segurança | Controlar acesso por perfil e proteger credenciais e dados pessoais | Proposta |
| Privacidade | Coletar somente os dados necessários ao controle veicular | Proposta |
| Disponibilidade operacional | Considerar contingência para falha de rede ou indisponibilidade | Pendente |
| Manutenibilidade | Separar responsabilidades para facilitar evolução, testes e correções | Proposta |
| Desempenho | Permitir atendimento adequado nos horários de pico | Pendente |

### 1.5. Stakeholders

| Stakeholder | Interesse ou responsabilidade | Situação |
|---|---|---|
| Porteiro | Registrar entradas e saídas e consultar dados necessários ao atendimento | Confirmado em reunião |
| Vigilante | Assumir integralmente a operação durante a ausência do Porteiro | Confirmado para o MVP |
| Setor de Transporte | Supervisionar a portaria, consultar históricos e gerir frota/motoristas | Confirmado para o MVP |
| Eurico Lopes | Cliente inicial e contato do Setor de Transporte | Confirmado em reunião |
| Setor de Segurança | Comunicar orientações, eventos, áreas autorizadas e restrições | Informado |
| SEGAI | Relacionamento futuro com veículos de discentes residentes | Informado |
| Condutor ou motorista | Fornecer informações relacionadas ao acesso ou uso do veículo | Confirmado em documento |
| Equipe do projeto | Documentar, validar, implementar e demonstrar a solução | Confirmado |
| Professores | Acompanhar decisões técnicas, qualidade, segurança e entregas | Confirmado |

### 1.6. Escopo arquitetural do MVP

O MVP deverá suportar preliminarmente:

- Interface web para usuários autorizados.
- Autenticação básica de usuários.
- Perfis básicos de acesso.
- Cadastro de veículos.
- Cadastro de pessoas relacionadas a veículos.
- Relação entre pessoas e veículos.
- Registro de entrada.
- Registro de saída.
- Registro de objetivo.
- Registro de condutor.
- Registro de motorista institucional.
- Registro de quilometragem de saída e entrada.
- Registro de itinerário institucional.
- Consulta por placa, veículo, condutor, motorista e período.
- Consulta de acessos sem saída.
- Consulta de veículos institucionais sem retorno.
- Conferência pelo Setor de Transporte.
- Correções controladas.
- Histórico de alterações.
- Registro do usuário responsável pelas operações.

### 1.7. Itens fora do escopo arquitetural inicial

- Controle geral de pedestres.
- Controle geral de visitantes sem veículo.
- Caminhadas sem veículo.
- Controle geral de servidores sem relação com veículos.
- Controle geral de terceirizados sem relação com veículos.
- Gestão geral de crachás.
- Reconhecimento facial.
- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Integração com catraca ou cancela.
- Liberação automática de acesso.
- Controle de vagas.
- Relatórios gerenciais avançados.
- Integração com sistemas institucionais.
- Migração completa dos Formulários nº 03 a nº 07.

---

## 2. Restrições

### 2.1. Restrições de processo

| Restrição | Impacto arquitetural | Situação |
|---|---|---|
| O processo atual utiliza formulários físicos | O sistema deve permitir rastreabilidade equivalente ou superior ao registro físico | Confirmado |
| Formulários nº 01 e nº 02 são o foco inicial | A arquitetura deve priorizar fluxo geral e veículos institucionais | Confirmado |
| Formulários nº 03 a nº 07 não pertencem ao núcleo inicial | Não devem gerar módulos obrigatórios no MVP | Confirmado |
| Nem todos os campos do papel devem ser digitalizados | O modelo deve permitir somente dados com finalidade validada | Confirmado |
| Regras institucionais ainda estão em validação | Regras pendentes não devem ser codificadas como definitivas | Pendente |
| MVP ainda é preliminar | A estrutura deve permitir evolução sem expandir o primeiro incremento | Preliminar |

### 2.2. Restrições operacionais

| Restrição | Impacto arquitetural | Situação |
|---|---|---|
| Troca de turno entre porteiro e vigilante | Registros abertos devem poder ser consultados por usuário autorizado | Informado |
| Horários de pico dificultam preenchimento manual | Interface deve reduzir passos e buscas repetidas | Informado |
| Registros físicos não podem ser rasurados | Sistema deve prever correção rastreável em vez de alteração silenciosa | Informado |
| Catraca sem motor, empenada e quebrada | O funcionamento do MVP não pode depender de automação física | Informado |
| Infraestrutura da portaria ainda não confirmada | Implantação deve permanecer preliminar e flexível | Pendente |
| Rede disponível na portaria ainda não confirmada | Deve existir estratégia de contingência | Pendente |
| Volume de acessos ainda não medido | Requisitos de desempenho precisam ser validados | Pendente |

### 2.3. Restrições de dados e privacidade

| Restrição | Impacto arquitetural | Situação |
|---|---|---|
| RG ou CPF aparece no Formulário nº 02 | O campo só deve ser incluído após necessidade e finalidade confirmadas | Pendente |
| O significado do campo “veículo” não está definido | Modelo e interface não devem assumir tipo, modelo ou patrimônio sem validação | Pendente |
| A obrigatoriedade da placa pode variar por categoria | Regras de validação devem ser revisadas após confirmação | Pendente |
| Retenção digital não está definida | Não deve haver política fixa de descarte sem validação institucional | Pendente |
| Correções precisam preservar histórico | Auditoria é necessária para operações relevantes | Proposta |

### 2.4. Restrições técnicas e acadêmicas

| Restrição | Impacto arquitetural | Situação |
|---|---|---|
| A stack foi definida pela equipe | A arquitetura deve refletir as tecnologias escolhidas sem tratá-las como funcionalidades concluídas | Confirmado |
| O backend utiliza .NET 10 e `net10.0` | A solução deve manter compatibilidade com o SDK adotado | Confirmado |
| O projeto exige documentação, testes, segurança e CI/CD | A solução deve prever estrutura compatível com essas práticas | Confirmado |
| A branch principal é protegida | Alterações devem chegar à `main` por Pull Request | Confirmado |
| O repositório utiliza GitHub, Wiki e Project | Documentação e rastreabilidade devem ser mantidas nesses ambientes | Confirmado |
| A aplicação deverá ser conteinerizada | A arquitetura deve permitir empacotamento em containers | Confirmado |
| A infraestrutura futura utilizará OCI | O deploy deverá considerar VM Linux, rede e segurança da OCI | Confirmado |

---

## 3. Contexto e escopo

### 3.1. Contexto de negócio

```mermaid
flowchart LR
    Condutor[Condutor ou Motorista]
    Porteiro[Porteiro]
    Vigilante[Vigilante]
    Transporte[Setor de Transporte]
    Seguranca[Setor de Segurança]
    SEGAI[SEGAI]
    Sistema[Sistema de Controle de Acesso de Veículos]

    Condutor -->|Informações do veículo e objetivo| Porteiro
    Porteiro -->|Registra entrada e saída| Sistema
    Vigilante -->|Dá continuidade e consulta registros| Sistema
    Transporte -->|Confere, consulta e corrige conforme permissão| Sistema
    Seguranca -->|Comunica restrições e atividades| Porteiro
    SEGAI -.->|Fluxo futuro de residentes| Sistema
    Sistema -->|Consultas e histórico| Transporte
```

### 3.2. Atores externos

| Ator | Interação com o sistema | Situação |
|---|---|---|
| Condutor | Fornece dados necessários ao registro; não possui acesso autenticado previsto no MVP | Preliminar |
| Motorista institucional | É associado à viagem institucional | Confirmado |
| Porteiro | Cria e encerra registros operacionais conforme permissão | Preliminar |
| Vigilante | Dá continuidade a registros e consulta veículos presentes conforme permissão | Preliminar |
| Setor de Transporte | Opera acessos e utilizações, mantém pré-cadastro/frota/motoristas/eventos e consulta relatórios/auditoria | Matriz e interface incorporadas; confirmação PDF Google na #699 |
| Setor de Segurança | Pode fornecer informações externas sobre eventos e restrições | Informado |
| SEGAI | Pode participar de fluxo futuro relacionado a residentes | Informado |
| Administrador | Gerencia contas, perfis e parâmetros técnicos | Proposta |

### 3.3. Contexto técnico

```mermaid
flowchart LR
    Usuario[Usuário autenticado]
    Navegador[Navegador web]
    Frontend[Frontend React + TypeScript + Vite + Tailwind CSS]
    Backend[Backend ASP.NET Core Web API + .NET 10]
    Banco[(PostgreSQL)]
    Backup[Backup local verificável]
    OCI[VM Linux na OCI]

    Usuario --> Navegador
    Navegador --> Frontend
    Frontend -->|HTTP interno e HTTPS na borda| Backend
    Backend --> Banco
    Banco --> Backup
    OCI --> Frontend
    OCI --> Backend
    OCI --> Banco
```

### 3.4. Dentro do MVP

- Interface web para usuários autorizados.
- Fluxo de entrada e saída geral de veículos.
- Fluxo de saída e retorno de veículos institucionais.
- Consultas operacionais e históricas básicas.
- Autenticação e perfis básicos.
- Registro de usuário responsável.
- Correção com justificativa e auditoria.
- Persistência em PostgreSQL.
- Backend em ASP.NET Core Web API com .NET 10.
- Frontend em React, TypeScript, Vite e Tailwind CSS 4.
- Contingência a ser definida.

### 3.5. Inclusão posterior condicionada

- Registro de recusa de acesso.
- Registro de permanência excepcional.
- Registro simplificado de mototáxi.
- Registro simplificado de evento com veículo.
- Veículos de discentes residentes.
- Ocorrência simples associada a um acesso.
- Exportações autorizadas.
- Relatórios básicos.

### 3.6. Fora do escopo

- Controle de pessoas sem veículo.
- Reconhecimento de placas.
- Integrações com câmeras, sensores e catraca.
- Controle de estacionamento.
- Liberação automática de acesso.
- Gestão de crachás.
- Reconhecimento facial.
- Integração obrigatória com sistemas institucionais.

---

## 4. Estratégia da solução

### 4.1. Estratégia geral

A solução será uma aplicação web em formato de monólito modular, utilizando Clean Architecture adaptada ao MVP.

A stack de aplicação será:

- React.
- TypeScript.
- Vite.
- Tailwind CSS 4.
- ASP.NET Core Web API.
- C#.
- .NET 10 e `net10.0`.
- PostgreSQL.
- Entity Framework Core.
- Entity Framework Core Migrations.

A infraestrutura e entrega utilizarão:

- Docker.
- Docker Compose.
- GitHub Actions.
- VM Linux privada na OCI provisionada para homologação técnica.

```text
Interface Web — React + TypeScript + Vite + Tailwind CSS
    ↓
ASP.NET Core Web API — C# / .NET 10
    ↓
Application e regras de negócio
    ↓
Domain
    ↓
Infrastructure — EF Core
    ↓
PostgreSQL
```

A estrutura do backend utiliza os projetos `API`, `Application`, `Domain` e
`Infrastructure`. O frontend React também está estruturado por componentes,
funcionalidades, páginas, serviços, tipos e testes, conforme o código integrado
à `main`.

### 4.2. Justificativa

A arquitetura em camadas e o monólito modular são recomendados porque:

- Separam interface, regras de negócio e persistência.
- Facilitam testes por componente.
- Permitem alterar regras sem reescrever a interface.
- Centralizam autorização e auditoria.
- Favorecem manutenção e evolução.
- São adequados ao porte do MVP.
- Evitam a complexidade prematura de microserviços.
- São compatíveis com Docker, GitHub Actions e OCI.
- Aproveitam a experiência da equipe em C#, .NET e bancos relacionais.

### 4.3. Estratégias adotadas

| Estratégia | Motivo | Situação |
|---|---|---|
| Aplicação web | Permite acesso centralizado por navegador | Confirmada como proposta |
| Monólito modular | Reduz complexidade de implantação e mantém módulos organizados | Confirmada |
| Clean Architecture adaptada | Separa domínio, aplicação, infraestrutura e API | Confirmada |
| ASP.NET Core Web API | Atenderá às operações do backend | Implementado na estrutura inicial |
| C# e .NET 10 | Aproveita experiência da equipe e fornece base orientada a objetos | Implementado e validado |
| PostgreSQL | Adequado para relações, integridade e consultas históricas | Confirmado |
| Entity Framework Core | Organiza persistência e migrations | Implementado com configurações Fluent API e migrations versionadas |
| Autenticação por conta de usuário | Permite rastrear o responsável por cada operação | Implementada com renovação segura integrada entre servidor e frontend |
| Autorização por perfil | Restringe operações conforme função | Implementada com matriz preliminar |
| Auditoria de operações relevantes | Preserva histórico de criação, correção e encerramento | Implementada nos casos de uso do MVP |
| Exclusão lógica | Preserva rastreabilidade de cadastros e registros | Proposta |
| Docker e Docker Compose | Permitem ambientes reproduzíveis | Estrutura inicial criada |
| GitHub Actions | Automatiza qualidade e entrega | Implementado e validado |
| VM Linux na OCI | Hospeda a homologação técnica | Provisionada em rede privada conforme a ADR 0006, que substituiu a ADR 0004; produção institucional pendente |
| Contingência documentada | Evita dependência absoluta da rede ou automação física | Pendente |

### 4.4. Decisões implementadas e decisões operacionais pendentes

O frontend usa componentes/tokens compartilhados, Axios e estado por features;
o servidor mantém sessão renovável, RBAC e auditoria. Nginx, Caddy, Load Balancer,
WAF e hostname HTTPS já participam da homologação. A configuração opt-in Google
por arquivo está na main; cadastro externo não comprova autenticação real.

Permanecem pendentes: operação de métricas/logs/traces (#500), backup externo e
PITR (#311/#312), renovação automática TLS (#509), gestão de contêineres (#501),
calibração de carga (#502) e topologia/governança definitiva de produção.

### 4.5. Decisão sobre a versão do .NET

O ambiente de desenvolvimento utiliza o SDK .NET 10 e o projeto backend utiliza `net10.0`.

A equipe propõe manter:

```text
.NET 10
Target Framework: net10.0
```

A decisão deverá ser validada pelos professores e mantida compatível com a infraestrutura de desenvolvimento, os containers e a OCI.

---

## 5. Visão de blocos

### 5.1. Visão geral

```mermaid
flowchart TB
    UI[Interface Web<br/>React + TypeScript + Vite + Tailwind CSS]
    API[API<br/>ASP.NET Core Web API + .NET 10]
    Auth[Autenticação e autorização implementadas]
    Access[Serviço de Registros de Acesso]
    Institutional[Serviço de Veículos Institucionais]
    People[Serviço de Pessoas e Veículos]
    Query[Serviço de Consultas e Conferência]
    Audit[Serviço de Auditoria]
    Repositories[Repositórios]
    EF[Entity Framework Core 10]
    Database[(PostgreSQL 16)]

    UI --> API
    API --> Auth
    API --> Access
    API --> Institutional
    API --> People
    API --> Query
    API --> Audit

    Auth --> Repositories
    Access --> Repositories
    Institutional --> Repositories
    People --> Repositories
    Query --> Repositories
    Audit --> Repositories

    Repositories --> EF
    EF --> Database
```

### 5.2. Interface Web

**Responsabilidade:** apresentar telas e fluxos para usuários autenticados, coletar dados, exibir validações e permitir consultas conforme o perfil.

**Tecnologias:** React, TypeScript, Vite e Tailwind CSS 4.

**Estado atual:** frontend funcional organizado por páginas, features, componentes,
serviços e contratos. As rotas autenticadas são carregadas sob demanda, e o
[contrato de tokens semânticos](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/development/frontend-design-tokens.md)
separa a paleta institucional das funções de interface. Valores claros e escuros
possuem testes de contraste, e os temas Claro, Escuro e Automático estão ativos desde o PR #436.
Migrações visuais incrementais e homologação permanecem em evolução.

**Responsabilidades previstas:**

- Tela de autenticação.
- Registro de entrada.
- Registro de saída.
- Registro de saída e retorno institucional.
- Consulta por placa, veículo, condutor, motorista e período.
- Consulta de registros em aberto.
- Consulta de veículos institucionais sem retorno.
- Correção autorizada.
- Conferência pelo Setor de Transporte.
- Gestão de usuários e perfis, quando autorizada.

### 5.3. API

**Responsabilidade:** receber requisições da interface, validar autorização, coordenar casos de uso, aplicar regras de negócio e retornar resultados.

**Tecnologias:** ASP.NET Core Web API, C# e .NET 10.

**Estado atual:** API autenticada com os fluxos funcionais do MVP implementados; homologação institucional e evolução pós-MVP permanecem pendentes.

**Responsabilidades previstas:**

- Expor operações da aplicação.
- Validar usuário autenticado.
- Encaminhar operações aos serviços de negócio.
- Validar permissões do perfil.
- Tratar erros de aplicação.
- Garantir que ações relevantes gerem auditoria.

### 5.4. Serviço de autenticação e autorização

**Responsabilidade:** controlar identidade e permissões dos usuários.

**Estado atual:** autenticação renovável, contas individuais, credenciais temporárias, revogação e autorização por políticas implementadas; homologação institucional pendente.

**Responsabilidades previstas:**

- Validar credenciais.
- Criar sessão ou token de acesso.
- Verificar se o usuário está ativo.
- Verificar perfil e permissões.
- Associar o usuário autenticado às operações.
- Impedir acesso a funções não autorizadas.

### 5.5. Serviço de pessoas e veículos

**Responsabilidade:** manter cadastros de pessoas e veículos ligados ao fluxo veicular.

**Estado atual:** cadastro mínimo, normalização, vínculo e busca de recorrentes implementados nos fluxos do MVP.

**Responsabilidades previstas:**

- Cadastrar e localizar pessoa relacionada.
- Cadastrar e localizar veículo.
- Associar pessoa e veículo.
- Manter situação ativa ou inativa.
- Evitar coleta de dados sem finalidade aprovada.
- Permitir consulta por placa ou outras informações validadas.

### 5.6. Serviço de registros de acesso

**Responsabilidade:** controlar entradas, saídas, acessos abertos e situações relacionadas ao fluxo geral de veículos.

**Estado atual:** entrada, saída normal, acessos abertos, histórico, correção descritiva e encerramento excepcional implementados.

**Responsabilidades previstas:**

- Registrar entrada.
- Registrar saída.
- Associar condutor, veículo, categoria e objetivo.
- Identificar registros em aberto.
- Sinalizar duplicidade ou inconsistências.
- Permitir consulta de acessos conforme perfil.
- Encaminhar correções para auditoria.

### 5.7. Serviço de veículos institucionais

**Responsabilidade:** controlar o uso de veículos institucionais, incluindo saída, retorno, motorista, quilometragem e itinerário.

**Estado atual:** frota, motoristas autorizados, saída, retorno, histórico e quilometragem implementados.

**Responsabilidades previstas:**

- Registrar saída institucional.
- Associar motorista ao veículo.
- Registrar quilometragem de saída.
- Registrar itinerário.
- Localizar viagem em uso.
- Registrar retorno.
- Registrar quilometragem de entrada.
- Sinalizar quilometragem inconsistente.
- Identificar veículo institucional sem retorno.

### 5.8. Serviço de consultas e conferência

**Responsabilidade:** permitir consultas operacionais e apoiar a conferência do Setor de Transporte.

**Estado atual:** consultas operacionais e históricas implementadas conforme as permissões atuais; relatórios e exportação segura permanecem na Issue #272.

**Responsabilidades previstas:**

- Consultar por placa.
- Consultar por veículo.
- Consultar por condutor.
- Consultar por motorista.
- Consultar por data ou período.
- Consultar acessos sem saída.
- Consultar veículos institucionais sem retorno.
- Exibir histórico de alterações conforme permissão.
- Apoiar conferência de registros.

### 5.9. Serviço de auditoria

**Responsabilidade:** registrar operações relevantes realizadas por usuários autorizados.

**Estado atual:** auditoria transacional implementada nos casos de uso relevantes do MVP e consulta restrita ao Administrador; cobertura de novos fluxos deve ser revisada continuamente.

**Responsabilidades previstas:**

- Registrar criação.
- Registrar alteração.
- Registrar correção.
- Registrar encerramento.
- Registrar conferência, se aplicável.
- Armazenar usuário, data, horário, valor anterior, novo valor e motivo quando aplicável.

### 5.10. Camada de persistência

**Responsabilidade:** persistir e recuperar dados sem expor detalhes de banco às regras de negócio.

**Tecnologias previstas:** Entity Framework Core e PostgreSQL.

**Estado atual:** EF Core, `DbContext`, configurações Fluent API, stores transacionais e 20 migrations implementados em Infrastructure.

**Responsabilidades previstas:**

- Operações de leitura e escrita.
- Respeito às chaves, restrições e relacionamentos.
- Suporte a transações.
- Aplicação de exclusão lógica, quando definida.
- Consultas filtradas e paginadas, quando necessário.
- Execução de migrations versionadas.

### 5.11. Banco de dados relacional

**Responsabilidade:** armazenar registros operacionais, cadastros, relacionamentos, perfis e auditoria.

**Tecnologia:** PostgreSQL.

**Estado atual:** PostgreSQL 16 integrado à aplicação, com schema `dbo`, constraints, índices e migrations versionadas.

**Entidades preliminares:**

- Pessoa.
- Veículo.
- PessoaVeiculo.
- CategoriaAcesso.
- RegistroAcesso.
- UsoVeiculoInstitucional.
- Usuário.
- Perfil.
- Auditoria.

---

## 6. Visão de execução

### 6.1. Registro de entrada geral

```mermaid
sequenceDiagram
    actor Operador as Porteiro ou Vigilante
    participant UI as React + TypeScript
    participant API as ASP.NET Core Web API
    participant Auth as Autorização
    participant Access as Serviço de Acesso
    participant EF as Entity Framework Core
    participant DB as PostgreSQL
    participant Audit as Auditoria

    Operador->>UI: Inicia registro de entrada
    UI->>API: Envia dados da entrada
    API->>Auth: Valida usuário e permissão
    Auth-->>API: Usuário autorizado
    API->>Access: Registra entrada
    Access->>EF: Persiste pessoa e veículo
    EF->>DB: Salva dados
    Access->>EF: Cria RegistroAcesso aberto
    EF->>DB: Salva registro
    Access->>Audit: Registra criação
    Audit->>DB: Salva auditoria
    API-->>UI: Confirmação do registro
```

**Resultado esperado:**

- O acesso fica registrado com data, horário, veículo, condutor, objetivo, categoria e usuário responsável.
- O registro permanece aberto até a saída, salvo fluxo excepcional validado.
- O sistema aplica somente os campos obrigatórios aprovados para a categoria.

**Situação:** Backend e frontend integrados; hipóteses operacionais permanecem revisáveis na homologação.

### 6.2. Registro de saída geral

```mermaid
sequenceDiagram
    actor Operador as Porteiro ou Vigilante
    participant UI as React + TypeScript
    participant API as ASP.NET Core Web API
    participant Auth as Autorização
    participant Access as Serviço de Acesso
    participant EF as Entity Framework Core
    participant DB as PostgreSQL
    participant Audit as Auditoria

    Operador->>UI: Localiza acesso aberto
    UI->>API: Solicita registros por placa ou veículo
    API->>Auth: Valida usuário e permissão
    Auth-->>API: Usuário autorizado
    API->>Access: Localiza registro aberto
    Access->>EF: Consulta RegistroAcesso
    EF->>DB: Busca registro
    DB-->>EF: Retorna registro
    EF-->>Access: Registro encontrado
    Access-->>API: Registro disponível
    API-->>UI: Exibe acesso aberto
    Operador->>UI: Confirma saída
    UI->>API: Envia encerramento
    API->>Access: Registra data, hora e status
    Access->>EF: Atualiza RegistroAcesso
    EF->>DB: Salva alteração
    Access->>Audit: Registra encerramento
    Audit->>DB: Salva auditoria
    API-->>UI: Confirma saída registrada
```

**Resultado esperado:**

- A saída encerra o acesso aberto.
- O usuário responsável pela saída é rastreável.
- Uma saída duplicada deve ser impedida ou sinalizada.
- Caso não exista entrada correspondente, o comportamento deve seguir procedimento ainda pendente de validação.

**Situação:** Backend e frontend integrados; encerramento excepcional auditado foi acrescentado pela Issue #271.

### 6.3. Saída e retorno de veículo institucional

```mermaid
sequenceDiagram
    actor Operador as Usuário autorizado
    participant UI as React + TypeScript
    participant API as ASP.NET Core Web API
    participant Institutional as Serviço Institucional
    participant EF as Entity Framework Core
    participant DB as PostgreSQL
    participant Audit as Auditoria

    Operador->>UI: Inicia saída institucional
    UI->>API: Envia veículo, motorista, km e itinerário
    API->>Institutional: Valida e registra saída
    Institutional->>EF: Cria viagem em uso
    EF->>DB: Salva UsoVeiculoInstitucional
    Institutional->>Audit: Registra saída
    Audit->>DB: Salva auditoria
    API-->>UI: Confirma saída

    Operador->>UI: Localiza veículo em uso
    UI->>API: Envia retorno com km e horário
    API->>Institutional: Registra retorno
    Institutional->>Institutional: Valida quilometragem
    Institutional->>EF: Atualiza viagem como concluída
    EF->>DB: Salva retorno
    Institutional->>Audit: Registra retorno
    Audit->>DB: Salva auditoria
    API-->>UI: Confirma retorno
```

**Resultado esperado:**

- Uma saída institucional contém veículo, motorista, data, horário, quilometragem e itinerário.
- Um retorno completa horário e quilometragem de entrada.
- Quilometragem de entrada inferior à de saída deve ser sinalizada e somente tratada por correção autorizada.
- O vínculo com `RegistroAcesso` pode existir, mas é opcional no modelo atual.

**Situação:** Backend e frontend integrados; regras institucionais finais permanecem em homologação.

### 6.4. Consulta e conferência

```mermaid
sequenceDiagram
    actor Usuario as Usuário autorizado
    participant UI as React + TypeScript
    participant API as ASP.NET Core Web API
    participant Auth as Autorização
    participant Query as Serviço de Consultas
    participant EF as Entity Framework Core
    participant DB as PostgreSQL

    Usuario->>UI: Informa filtros de consulta
    UI->>API: Solicita registros
    API->>Auth: Valida perfil e permissões
    Auth-->>API: Consulta autorizada
    API->>Query: Processa filtros
    Query->>EF: Executa consulta
    EF->>DB: Consulta registros
    DB-->>EF: Retorna dados
    EF-->>Query: Retorna resultado
    Query-->>API: Resultado filtrado
    API-->>UI: Exibe dados permitidos
```

**Resultado esperado:**

- Usuários consultam somente dados permitidos por seus perfis.
- O Setor de Transporte consegue pesquisar por placa, veículo, condutor, motorista e período.
- Registros históricos são recuperados sem consulta manual aos arquivos físicos.

**Situação:** Consultas gerais e institucionais implementadas; relatórios e exportação segura permanecem na Issue #272.

### 6.5. Correção rastreável

```mermaid
sequenceDiagram
    actor Usuario as Usuário autorizado
    participant UI as React + TypeScript
    participant API as ASP.NET Core Web API
    participant Auth as Autorização
    participant Domain as Regras de Negócio
    participant EF as Entity Framework Core
    participant DB as PostgreSQL
    participant Audit as Auditoria

    Usuario->>UI: Seleciona registro para correção
    UI->>API: Envia campo, novo valor e motivo
    API->>Auth: Verifica permissão
    Auth-->>API: Correção autorizada
    API->>Domain: Valida correção
    Domain->>EF: Preserva valor anterior
    EF->>DB: Atualiza registro
    Domain->>Audit: Cria auditoria
    Audit->>DB: Salva valor anterior, novo valor e motivo
    API-->>UI: Confirma correção
```

**Resultado esperado:**

- Somente usuários autorizados realizam correções.
- O motivo da correção é armazenado.
- O valor anterior permanece disponível na auditoria.
- A alteração pode ser conferida posteriormente.

**Situação:** Correção descritiva do acesso geral implementada e auditada; correções de identidade, horários e fluxo institucional dependem de escopo próprio.

### 6.6. Contingência

```mermaid
flowchart TD
    Falha[Falha de rede ou sistema]
    Decisao{Procedimento de contingência aprovado?}
    Temporario[Registrar temporariamente no meio definido]
    Comunicar[Comunicar Setor de Transporte, quando aplicável]
    Sistema[Aplicação disponível novamente]
    Lancar[Lançar registro posteriormente]
    Auditoria[Registrar justificativa e auditoria]

    Falha --> Decisao
    Decisao -->|Sim| Temporario
    Decisao -->|Não definido| Comunicar
    Temporario --> Comunicar
    Comunicar --> Sistema
    Sistema --> Lancar
    Lancar --> Auditoria
```

**Situação:** Procedimento operacional pendente de validação.

---

## 7. Visão de implantação

### 7.1. Topologia técnica de homologação

```mermaid
flowchart LR
    Usuario[Navegador] -->|HTTPS| Borda[OCI Load Balancer e WAF]
    Borda --> Proxy[Caddy e Nginx na origem privada]
    Proxy --> Frontend[Frontend React 0.4.0]
    Proxy --> API[API 0.4.0 com ajuste temporário de proxy]
    API --> Banco[(PostgreSQL privado)]
    API --> Auditoria[Auditoria transacional no PostgreSQL]
    Banco -.-> Backup[Backup externo e restauração pendentes]
    API -.-> Telemetria[Collector e operação OTLP pendentes]
    Operador[Operador individual] --> Bastion[OCI Bastion temporário]
    Bastion --> Proxy
```

O diagrama representa a implantação conhecida, não alta disponibilidade ou
produção institucional. A main está adiante das imagens 0.4.0; promoção exige
release compatível, configuração de segredos e rollback conjunto. O Bastion é
canal de administração temporário, não rota pública do usuário.

### 7.2. Componentes de implantação

| Componente | Responsabilidade | Situação |
|---|---|---|
| Dispositivo da portaria | Acesso à interface | Pendente de confirmação |
| Dispositivo do Setor de Transporte | Consulta e conferência | Pendente de confirmação |
| Rede | Comunicação com o sistema | Pendente de confirmação |
| VM Linux na OCI | Hospedar a homologação técnica | Provisionada em sub-rede privada; produção institucional pendente |
| Proxy reverso | Encaminhar requisições e preservar HTTPS | Nginx e borda HTTPS implementados na homologação; origem confiável validada |
| Container frontend | Executar aplicação React | Imagem versionada implantada e saudável na homologação |
| Container backend | Executar aplicação ASP.NET Core | Imagem versionada implantada e saudável na homologação |
| PostgreSQL | Persistir dados | Integrado e saudável na rede privada da homologação |
| Backup | Preservar dados e apoiar recuperação | Ensaio local implementado; produção pendente |
| Rate limiting | Reduzir abuso e consumo excessivo da API | Em memória por usuário/IP; distribuição e calibração pendentes |
| Observabilidade | Coletar logs, métricas e traces | Base OTLP implementada; collector, alertas e operação externa pendentes |

### 7.3. Estrutura criada no monorepo

```text
controle-acesso-veiculos/
├── .github/
│   └── workflows/
│       ├── ci-backend.yml
│       └── ci-frontend.yml
├── infrastructure/
│   └── docker/
│       ├── backend/
│       │   └── Dockerfile
│       ├── frontend/
│       │   ├── Dockerfile
│       │   └── nginx.conf
│       └── docker-compose.yml
├── src/
│   ├── backend/
│   │   ├── ControleAcessoVeiculos.slnx
│   │   ├── ControleAcessoVeiculos.API/
│   │   ├── ControleAcessoVeiculos.Application/
│   │   ├── ControleAcessoVeiculos.Domain/
│   │   └── ControleAcessoVeiculos.Infrastructure/
│   └── frontend/
│       ├── src/
│       ├── package.json
│       ├── package-lock.json
│       ├── vite.config.ts
│       └── eslint.config.js
├── .editorconfig
├── .gitignore
├── LICENSE
└── README.md
```

### 7.4. Premissas de implantação

- A solução deve poder ser acessada por navegador.
- A infraestrutura definitiva ainda precisa ser confirmada.
- O funcionamento inicial não depende de catraca, câmera ou sensor.
- A aplicação deve ser compatível com conteinerização.
- A homologação utiliza Ubuntu Linux na OCI; a produção institucional requer revisão e autorização próprias.
- O backend deverá ser compatível com execução em container Linux.
- O banco deverá ser executado conforme estratégia aprovada.

### 7.5. Contingência de implantação

| Situação | Resposta preliminar | Situação |
|---|---|---|
| Falha de rede | Utilizar procedimento aprovado e registrar posteriormente | Pendente |
| Falha do sistema | Registrar indisponibilidade e utilizar meio temporário aprovado | Pendente |
| Falha de dispositivo | Utilizar dispositivo alternativo, se disponível | Pendente |
| Falha de banco | Recuperar conforme política de backup | Proposta |
| Catraca indisponível | Manter controle manual sem bloquear o uso do sistema | Informado |

---

## 8. Conceitos transversais

### 8.1. Autenticação

O sistema deverá exigir autenticação para operações internas.

Cada usuário deverá possuir uma conta associada a uma pessoa e a um perfil. A senha deverá ser armazenada somente como hash.

O backend usa `PasswordHasher` do ASP.NET Core Identity, JWT curto e sessão renovável controlada pelo servidor. O frontend mantém o access token somente em memória, restaura e renova a sessão por cookie opaco `HttpOnly`, aplica proteção CSRF e coordena renovação e encerramento entre abas. O key ring do ASP.NET Core Data Protection fica em armazenamento durável compartilhável, com discriminador estável e XML protegido por certificado X.509 fornecido externamente; uma configuração incompleta falha de forma fechada em produção. Os tempos e a política operacional final ainda precisam de validação institucional, e o armazenamento compartilhado e o serviço de segredos ainda precisam ser provisionados na OCI.

**Situação:** Implementada e integrada tecnicamente; validação institucional dos tempos permanece pendente.

### 8.2. Autorização

O acesso às operações deverá ser controlado por perfil e, futuramente, por permissões mais detalhadas se necessário.

Perfis preliminares:

- Porteiro.
- Vigilante.
- Setor de Transporte.
- Setor de Segurança.
- SEGAI.
- Administrador.

A matriz definitiva de permissões permanece pendente.

### 8.3. Auditoria

Operações relevantes deverão registrar:

- Usuário responsável.
- Data e horário.
- Entidade ou registro afetado.
- Tipo da ação.
- Valor anterior e novo valor, quando existir alteração.
- Motivo, quando a ação for correção.

A auditoria deverá apoiar conferência e rastreabilidade, sem permitir alteração silenciosa de registros relevantes.

### 8.4. Validação de dados

A camada Application deverá validar os dados antes de salvar registros.

Validações preliminares:

- Campos obrigatórios conforme categoria aprovada.
- Existência de veículo e pessoa relacionados.
- Usuário autorizado para a operação.
- Saída associada a registro aberto, quando existente.
- Quilometragem de entrada maior ou igual à de saída.
- Ausência de encerramento duplicado.
- Datas e horários coerentes.

Validações relacionadas a RG/CPF, placa obrigatória, tipos oficiais de veículo e significado do campo “veículo” permanecem pendentes.

### 8.5. Tratamento de erros

A interface deverá apresentar mensagens claras e operacionais, sem expor informações técnicas desnecessárias.

A API trata erros com ProblemDetails e correlation ID, sem stack trace público; os contratos são verificados em testes de integração.

Exemplos:

- “Não foi localizado um acesso aberto para esta placa.”
- “Você não possui permissão para corrigir este registro.”
- “A quilometragem de entrada não pode ser inferior à quilometragem de saída.”
- “Informe o motivo da correção.”

Erros técnicos deverão ser registrados sem exposição de segredos ou dados pessoais desnecessários.

### 8.6. Exclusão lógica

Cadastros e registros que possuem relevância histórica não deverão ser removidos fisicamente sem procedimento aprovado.

Pessoas, veículos, usuários e perfis poderão possuir situação ativa ou inativa, preservando relações e histórico.

A definição detalhada de cancelamento e exclusão permanece pendente.

### 8.7. Privacidade e minimização de dados

O sistema deverá coletar somente dados necessários à finalidade do controle veicular.

RG ou CPF não deverá ser obrigatório enquanto sua finalidade, necessidade, retenção e perfis autorizados não forem definidos.

Telefone, e-mail, marca, modelo, cor, identificação patrimonial e número de frota só deverão ser coletados se houver necessidade validada.

### 8.8. Logs e monitoramento

A API possui logging HTTP mínimo e exportação OpenTelemetry opcional de métricas
HTTP/runtime e traces ASP.NET Core por OTLP. A exportação é vendor-neutral,
desabilitada por padrão e não inclui logs, corpos, credenciais ou SQL. Valores de
query são redigidos e health checks não geram traces.

O collector, armazenamento, centralização de logs, painéis, alertas e resposta
operacional ainda precisam ser definidos com a infraestrutura real. Consulte
[Observabilidade](Observabilidade).

### 8.9. Backup e recuperação

O sistema possui um ensaio local reproduzível de backup lógico, manifesto
SHA-256 e restauração em banco isolado, validado também pela CI nas Issues #67 e
#308. Nome, tamanho e hash são conferidos antes de copiar o dump ao PostgreSQL, e
uma cópia adulterada é rejeitada. O procedimento não permite restaurar sobre o
banco operacional por padrão e o checksum não substitui autenticidade ou
criptografia.

O PR #313 aprovou backup lógico diário como caminho adicional, janela móvel de
35 dias, RPO-alvo de uma hora, RTO-alvo de quatro horas e exercício trimestral.
O dump atual entrega apenas RPO técnico de até 24 horas. A Issue #311 provisionará
Object Storage privado, Vault, instance principal, MFA e separação IAM; a Issue
#312 implementará WAL/PITR. O desenho está aprovado, mas ainda não foi implantado
nem exercitado.

### 8.10. Retenção de dados

A decisão operacional usa cinco anos para acessos, usos, eventos, auditorias e
formulários físicos reconciliados, 90 dias para logs técnicos e 35 dias para
backups. Pessoas, veículos e identidade mínima permanecem enquanto necessários
a registros retidos. A referência arquivística ou de proteção de dados ainda
deve confirmar o enquadramento antes do descarte automático.

### 8.11. Contingência

O sistema deverá prever procedimentos para indisponibilidade de rede,
dispositivo, aplicação ou banco. A proposta usa formulário numerado com dados
mínimos, comunicação do incidente, digitação e conferência por pessoas distintas
e guarda restrita do papel por cinco anos após a reconciliação.

Os endpoints atuais registram horário e ator do servidor e não devem ser usados
para recriar ocorrências antigas. A Issue #100 rastreia um fluxo autenticado,
idempotente e auditável, condicionado à validação da Issue #30 pela Portaria,
Vigilância e Setor de Transporte. Consulte
[Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade).

---

## 9. Decisões arquiteturais

### ADR-001 — Utilizar aplicação web

**Status:** Proposta.

**Contexto:** A portaria, o vigilante e o Setor de Transporte precisam acessar registros centralizados por navegador.

**Decisão:** Utilizar uma aplicação web acessível por navegador.

**Consequências:** A solução dependerá da disponibilidade de rede ou de uma estratégia de contingência, além de exigir autenticação e controle de acesso.

### ADR-002 — Adotar Clean Architecture adaptada e monólito modular

**Status:** Confirmada como direcionamento arquitetural.

**Contexto:** O projeto possui regras de negócio, perfis, validações, consultas e auditoria que não devem ficar misturados com telas ou detalhes de banco.

**Decisão:** Organizar a solução como monólito modular, com camadas API, Application, Domain e Infrastructure.

**Situação:** Camadas implementadas e exercitadas pelos fluxos do MVP, mantendo dependências no sentido `API → Application → Domain` e detalhes em Infrastructure.

**Consequências:** Exige disciplina na separação entre camadas e deve evitar complexidade artificial, como CQRS ou microserviços sem necessidade.

### ADR-003 — Utilizar PostgreSQL e Entity Framework Core

**Status:** Confirmada como direcionamento técnico.

**Contexto:** O sistema possui entidades e relações entre pessoas, veículos, registros, viagens, usuários, perfis e auditoria.

**Decisão:** Utilizar PostgreSQL como banco relacional e Entity Framework Core como ORM e ferramenta de migrations.

**Situação:** PostgreSQL 16 e EF Core 10 integrados, com 13 entidades e 20 migrations versionadas.

### ADR-004 — Utilizar ASP.NET Core Web API com C# e .NET 10

**Status:** Confirmada pela equipe.

**Contexto:** O backend foi criado com .NET 10 e `net10.0`, considerando a experiência da equipe e a compatibilidade com Docker, Linux, PostgreSQL e OCI.

**Decisão:** Utilizar ASP.NET Core Web API com C# e .NET 10.

**Situação:** Estrutura criada, compilada e validada localmente.

**Consequências:** Os projetos, pacotes e imagens Docker deverão permanecer compatíveis com `net10.0`.

### ADR-005 — Registrar operações com usuário autenticado e auditoria

**Status:** Parcialmente implementada.

**Contexto:** Formulários físicos dificultam rastrear correções e alterações.

**Decisão:** Registrar o usuário autenticado nas operações relevantes e manter auditoria para criação, alteração, correção e encerramento.

**Situação:** Login, ciclo de contas, fluxos geral e institucional e catálogos possuem auditoria transacional. A trilha é consultável por Administrador com política, filtros e limites próprios.

### ADR-006 — Utilizar React, TypeScript, Vite e Tailwind CSS 4

**Status:** Confirmada como direcionamento técnico.

**Contexto:** O projeto precisa de uma interface web para a portaria e o Setor de Transporte, com formulários, consultas e componentes reutilizáveis.

**Decisão:** Utilizar React com TypeScript, Vite e Tailwind CSS 4.

**Situação:** Frontend funcional integrado à API para os fluxos veiculares do MVP, com testes automatizados e validações de acessibilidade.

**Consequências:** Componentes, estado, cliente HTTP e validação de formulários
estão organizados por features. O carregamento sob demanda reduz o JavaScript
inicial, e os tokens semânticos permitem evolução visual incremental sem acoplar
componentes a nomes de cores; novos fluxos devem preservar contratos,
acessibilidade, foco e estados de carregamento.

### ADR-007 — Não tornar RG ou CPF obrigatório antes da validação

**Status:** Proposta de privacidade.

**Contexto:** O Formulário nº 02 contém campo para RG ou CPF, mas a necessidade e a finalidade ainda não foram formalmente definidas.

**Decisão:** Não exigir RG ou CPF no MVP até validação pelos responsáveis.

**Consequências:** O modelo poderá evoluir caso o campo seja aprovado, mas não haverá coleta obrigatória prematura.

### ADR-008 — Não depender de catraca, câmera ou reconhecimento de placa no MVP

**Status:** Confirmada como direcionamento de escopo.

**Contexto:** A catraca está quebrada e não há infraestrutura validada para automação, câmeras ou reconhecimento de placas.

**Decisão:** O MVP funcionará sem integração com equipamentos físicos.

**Consequências:** O controle inicial será realizado pelo usuário no sistema, e integrações futuras serão tratadas separadamente.

### ADR-009 — Utilizar GitHub Actions para CI/CD

**Status:** Confirmada como direcionamento técnico.

**Contexto:** O projeto utiliza GitHub, branch principal protegida, Pull Requests e exige automação de qualidade e entrega.

**Decisão:** Utilizar GitHub Actions para lint, build, testes e etapas futuras de containerização e deploy.

**Situação:** Workflows de build, testes, análise, recuperação, containers, ZAP, SBOM, proveniência e publicação no GHCR implementados; deploy institucional pendente.

### ADR-010 — Utilizar Docker e Docker Compose

**Status:** Confirmada como direcionamento técnico.

**Contexto:** A disciplina exige conteinerização e o projeto precisa de ambientes reproduzíveis.

**Decisão:** Utilizar Docker para empacotamento e Docker Compose para ambiente local, quando os serviços estiverem configurados.

**Situação:** Imagens e Compose local validados na CI; Compose versionado para consumir imagens do GHCR implementado, sem deploy institucional.

### ADR-011 — Utilizar monorepo

**Status:** Confirmada como direcionamento de organização.

**Contexto:** O projeto possui frontend, backend, infraestrutura, workflows e documentação relacionados ao mesmo produto.

**Decisão:** Manter frontend, backend, infraestrutura e automações no mesmo repositório.

**Consequências:** Facilita rastreabilidade, Pull Requests e sincronização das versões, mas exige organização clara de pastas.

### ADR-012 — Utilizar OCI como infraestrutura futura

**Status:** Confirmada como direcionamento de implantação.

**Contexto:** A equipe definiu uma VM Linux na OCI para uma etapa futura de implantação.

**Decisão:** Planejar a implantação futura em VM Linux na Oracle Cloud Infrastructure.

**Situação:** Infraestrutura ainda não criada ou configurada.

**Consequências:** A equipe deverá estudar rede, firewall, IAM, SSH, containers, backup e custos antes do deploy.

### ADR-013 — Separar arquivo histórico de backup protegido na OCI

**Status:** Direção aceita; provisionamento e exercício pendentes.

**Contexto:** O histórico operacional precisa permanecer por cinco anos, mas
backups existem para recuperação e ampliam exposição e custo quando retidos sem
necessidade.

**Decisão:** Reter registros e papel reconciliado por cinco anos, logs por 90
dias e backups por 35 dias. Proteger as cópias em Object Storage privado com
Vault, instance principal, MFA e grupos IAM separados. Adotar RPO-alvo de uma
hora por WAL/PITR e RTO-alvo de quatro horas.

**Situação:** ADR 0002 e PR #313 incorporados; Issues #311 e #312 abertas.

**Consequências:** Regras de retenção imutável devem ser testadas antes do
bloqueio; chaves não são compartilhadas como arquivos; produção depende do
exercício de recuperação e contingência da segunda unidade.

### ADR-014 — Adotar homologação OCI progressiva e econômica

**Status:** Proposta; depende do preflight da tenancy e da revisão de custo.

**Contexto:** A segunda unidade prevê um piloto acompanhado, enquanto o crédito,
a vigência, a região, os limites e a capacidade efetiva da conta OCI ainda
precisam ser conferidos.

**Decisão:** Começar com uma implantação reversível de nó único. Somente HTTPS
fica público; frontend, API e PostgreSQL permanecem organizados pelo Compose
versionado, sem publicar backend, banco, Docker ou interfaces administrativas.
O acesso administrativo deve ser temporário, individual e auditável. Imagens
versionadas são baixadas do GHCR sem build no host, e segredos não entram em Git,
imagem, Terraform ou `cloud-init`.

**Situação:** a ADR 0004 e o PR #392 registram a alternativa original, substituída
pela ADR 0006 antes da implantação. VM privada, rede, Load Balancer HTTPS e WAF
foram provisionados; a Issue #382 continua aberta por validações operacionais.
Arm ou benefícios gratuitos não são garantidos.

**Consequências:** O piloto reduz custo e complexidade, mas aceita uma VM como
ponto único de falha. O Load Balancer foi adotado para aplicar o WAF; serviços
gerenciados adicionais e alta disponibilidade continuam sujeitos a medições,
orçamento e capacidade operacional.

---

## 10. Requisitos de qualidade

### 10.1. Usabilidade

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Porteiro registra entrada em horário de pico | Interface permite localizar ou cadastrar veículo e condutor com poucos passos | Preliminar |
| Vigilante assume turno | Sistema mostra registros abertos conforme permissão | Proposta |
| Usuário novo utiliza o sistema | Campos e mensagens são compreensíveis | Proposta |
| Setor de Transporte consulta multa antiga | Sistema permite buscar motorista, veículo, placa e período | Proposta |

### 10.2. Segurança

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Usuário não autenticado tenta acessar o sistema | Sistema exige autenticação | Proposta |
| Porteiro tenta corrigir registro sem permissão | Sistema bloqueia a operação | Proposta |
| Usuário tenta acessar RG/CPF sem necessidade aprovada | Sistema restringe a visualização | Pendente |
| Senha é persistida | Sistema armazena apenas hash | Proposta |

### 10.3. Rastreabilidade

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Registro é criado | Sistema armazena usuário, data e horário | Proposta |
| Registro é corrigido | Sistema preserva valor anterior, novo valor, motivo e responsável | Proposta |
| Veículo institucional retorna | Sistema registra operação e responsável | Proposta |
| Setor de Transporte confere registro | Ação poderá ser identificada se aprovada para auditoria | Preliminar |

### 10.4. Desempenho

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Busca por placa em horário de pico | Sistema responde em tempo adequado | Pendente |
| Consulta por período histórico | Sistema retorna dados sem busca manual em papéis | Proposta |
| Vários usuários consultam simultaneamente | Sistema mantém estabilidade conforme volume medido | Pendente |

### 10.5. Disponibilidade e contingência

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Rede indisponível | Portaria segue procedimento aprovado | Pendente |
| Sistema indisponível | Registros são feitos temporariamente e lançados depois conforme regra | Pendente |
| Catraca indisponível | Sistema continua funcionando sem integração física | Informado |
| Falha de banco | Dados podem ser recuperados por backup validado | Proposta |

### 10.6. Manutenibilidade

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Regra de placa muda após validação | Alteração é concentrada na camada de negócio | Proposta |
| Campo RG/CPF é aprovado ou removido | Modelo e interface evoluem sem reestruturar o sistema inteiro | Proposta |
| Novo fluxo futuro é aprovado | Pode ser adicionado como módulo sem comprometer o MVP | Proposta |
| Defeito é identificado | Logs, testes e Pull Requests apoiam correção controlada | Proposta |

### 10.7. Privacidade

| Cenário | Resposta esperada | Situação |
|---|---|---|
| Campo não possui finalidade aprovada | Não é coletado no MVP | Proposta |
| Documento pessoal é necessário | Acesso é restrito e auditável conforme política aprovada | Pendente |
| Usuário exporta dados | Exportação depende de autorização e pode ser auditada | Pendente |
| Dados atingem prazo de retenção | Tratamento segue política institucional definida | Pendente |

---

## 11. Riscos e dívida técnica

### 11.1. Riscos

| Risco | Impacto | Mitigação preliminar | Situação |
|---|---|---|---|
| Regras institucionais não formalizadas | Implementação de comportamento incorreto | Manter pendências e validar antes de implementar | Pendente |
| MVP crescer com eventos, mototáxis e residentes | Atraso e complexidade excessiva | Manter fluxos condicionais | Preliminar |
| Infraestrutura da portaria desconhecida | Dificuldade de implantação e uso | Levantar dispositivos, rede e disponibilidade | Pendente |
| Dependência de rede | Interrupção do registro digital | Homologar e exercitar a contingência proposta | Proposta documentada |
| Catraca quebrada | Expectativa incorreta de automação | Não depender de integração física no MVP | Informado |
| Dados pessoais sem finalidade validada | Risco de privacidade | Não exigir RG/CPF até validação | Proposta |
| Documentos físicos históricos | Migração incompleta ou esforço excessivo | Não assumir migração total no MVP | Preliminar |
| Dados duplicados entre fluxos | Inconsistência em veículo institucional | Revisar modelo de dados | Preliminar |
| Permissões indefinidas | Acesso indevido ou bloqueio operacional | Validar matriz de perfis | Pendente |
| Volume de acessos não medido | Metas de desempenho inadequadas | Levantar horários de pico | Pendente |
| Curva de aprendizado de .NET 10, React e Docker | Atraso no primeiro incremento | Manter escopo pequeno e dividir responsabilidades | Preliminar |
| Persistência ainda sem uso por casos de negócio | O esquema existe, mas não há operação funcional completa | Integrar casos de uso e endpoints em issues específicas | Pendente |
| OCI ainda não implantada | Deploy e operação não demonstráveis | Executar o preflight e revisar o plano da Issue #382 antes de qualquer `apply` | Futuro |

### 11.2. Dívida técnica prevista

| Item | Consequência | Tratamento proposto | Situação |
|---|---|---|---|
| Política institucional de duração da sessão não homologada | Os limites técnicos podem precisar de ajuste ao turno e à operação real | Validar tempos e comportamento na Issue #162 sem enfraquecer os controles | Pendente |
| Regras ainda não homologadas | Casos de uso podem precisar de ajustes após uso observado | Executar a Issue #162 e registrar decisões | Pendente |
| Frontend funcional ainda não homologado | Integração técnica não comprova adequação ao trabalho real | Observar os quatro perfis e ajustar hipóteses | Pendente |
| Docker validado apenas localmente e na CI | Reprodutibilidade técnica não define produção | Definir e validar ambiente institucional | Parcial |
| Pipelines sem ambiente institucional | CI valida código, imagens e recuperação local, mas não opera o campus | Definir deploy, segredos, observabilidade e recuperação | Parcial |
| Perfis sem matriz definitiva | Autorização pode precisar de revisão | Validar permissões com responsáveis | Pendente |
| RG/CPF pendente | Modelo pode exigir ajuste futuro | Não coletar sem aprovação | Pendente |
| Campo “veículo” indefinido | Pode gerar modelagem inadequada | Validar antes de fixar o significado | Pendente |
| Contingência indefinida | Processo pode falhar em indisponibilidade | Criar procedimento antes de operação real | Pendente |
| Observabilidade futura | Diagnóstico em produção será limitado inicialmente | Planejar logs, métricas e alertas | Futuro |

---

## 12. Glossário

| Termo | Definição |
|---|---|
| API | Interface de programação utilizada para comunicação entre frontend e backend |
| Auditoria | Registro de ações relevantes realizadas no sistema |
| ASP.NET Core | Framework utilizado para desenvolver a API backend |
| Categoria de acesso | Classificação da situação de entrada ou saída de veículo |
| C# | Linguagem utilizada no backend |
| Clean Architecture | Organização arquitetural que separa domínio, aplicação, infraestrutura e entrada |
| Condutor | Pessoa que conduz o veículo no acesso geral |
| Container | Unidade empacotada para executar aplicação e dependências de forma reproduzível |
| Catraca | Equipamento físico da portaria, informado como quebrado |
| Correção controlada | Alteração autorizada que preserva histórico |
| Docker | Plataforma de conteinerização |
| Docker Compose | Ferramenta para executar múltiplos serviços localmente |
| Entity Framework Core | ORM utilizado para mapear entidades e executar migrations |
| Entrada | Registro do início do acesso de veículo |
| Formulário nº 01 | Controle de saída e entrada dos veículos do campus |
| Formulário nº 02 | Controle geral de entrada e saída de veículos |
| GitHub Actions | Serviço de automação de workflows e CI/CD |
| Itinerário | Campo do Formulário nº 01 relacionado à movimentação institucional |
| Migrations | Versionamento das alterações do esquema do banco |
| Monólito modular | Aplicação única organizada internamente em módulos e camadas |
| Monorepo | Repositório único para diferentes partes do mesmo projeto |
| Motorista institucional | Pessoa relacionada à utilização de veículo institucional |
| MVP | Menor conjunto de funcionalidades capaz de atender ao fluxo principal |
| OCI | Oracle Cloud Infrastructure, utilizada como infraestrutura futura |
| PostgreSQL | Banco de dados relacional escolhido para o projeto |
| Pessoa relacionada | Pessoa cadastrada por possuir relação com veículo ou operação veicular |
| Perfil | Conjunto preliminar de permissões de usuário |
| Placa | Identificação do veículo registrada nos formulários |
| Portaria | Local onde ocorre o controle inicial de acesso |
| Porteiro | Profissional que realiza o registro inicial |
| React | Biblioteca utilizada na interface web |
| Registro de acesso | Registro de entrada ou saída de veículo |
| Setor de Transporte | Setor que confere e consulta os registros |
| Saída | Registro do encerramento de acesso ou saída de veículo |
| Tailwind CSS | Framework de estilos utilizado no frontend |
| TypeScript | Linguagem com tipagem estática utilizada no frontend |
| Vite | Ferramenta de build e desenvolvimento do frontend |
| Usuário | Pessoa autenticada que realiza operações |
| Veículo institucional | Veículo relacionado à operação do campus |
| Vigilante | Profissional que apoia a continuidade do processo |
| Uso de veículo institucional | Registro de saída, retorno, motorista, quilometragem e itinerário |

---

## 13. Status vigente, validação e próximas etapas

**Documento:** Arquitetura de Software — arc42  
**Versão:** 2.5<br>
**Status:** Arquitetura e fluxos técnicos do MVP implementados; homologação e produção institucional pendentes<br>
**Núcleo considerado:** Formulários nº 01 e nº 02  
**MVP:** Preliminar  
**Stack:** React, TypeScript, Vite, Tailwind CSS 4, ASP.NET Core Web API, C#, .NET 10, PostgreSQL, Entity Framework Core, Docker, Docker Compose, GitHub Actions e homologação OCI<br>
**Monorepo:** Estrutura inicial criada  
**Backend:** Domínio, persistência, segurança inicial, fluxos geral e institucional e manutenção controlada dos catálogos de frota e motoristas implementados; demais casos de uso pendentes<br>
**Frontend:** Telas e fluxos veiculares do MVP integrados à API, carregamento sob demanda por rota e tokens semânticos com testes de contraste; temas Claro/Escuro/Automático ativos; homologação permanece pendente<br>
**PostgreSQL:** Serviço local configurado e modelo inicial versionado<br>
**EF Core:** DbContext, configurações Fluent API e 20 migrations implementados<br>
**Docker:** Dockerfiles, Compose local e Compose versionado de homologação configurados e validados; produção institucional pendente<br>
**CI/CD:** Workflows de aplicação, containers, dependências e recuperação local do PostgreSQL criados e validados; pipeline ainda será ampliada<br>
**Rate limiting:** Janela fixa por usuário/IP e política de login implementadas; protocolo original reconhecido somente pelo proxy privado; controle distribuído pendente<br>
**OCI:** VM privada, Load Balancer HTTPS, base WAF, Bastion e stack versionada provisionados para homologação; operação e produção institucional pendentes<br>
**Autenticação:** JWT, contas individuais, ciclo administrativo, validação imediata de conta/perfil e autorização preliminar implementados<br>
**Auditoria:** Autenticação, criação e estado de contas, fluxos geral e institucional e catálogos auditados de forma transacional; atores humanos e origem de sistema são distinguidos<br>
**Implementação de negócio:** Fluxos geral e institucional, consultas históricas, catálogos, eventos, resumo diário, correção descritiva e encerramento excepcional implementados; decisões pós-MVP permanecem no backlog<br>

### 13.1. Principais decisões documentadas

- Aplicação web.
- Monólito modular.
- Clean Architecture adaptada.
- React, TypeScript, Vite e Tailwind CSS 4.
- ASP.NET Core Web API com C# e .NET 10.
- PostgreSQL.
- Entity Framework Core e migrations.
- Docker e Docker Compose.
- GitHub Actions.
- VM Linux na OCI como infraestrutura futura.
- Homologação OCI progressiva, de nó único, com somente HTTPS público e gate de custo.
- Monorepo.
- Separação entre fluxo geral e fluxo institucional.
- Não obrigatoriedade de RG/CPF antes da validação.
- Não dependência de catraca, câmera ou reconhecimento de placa no MVP.

### 13.2. Principais pendências

- Validar a arquitetura com os professores.
- Confirmar compatibilidade do .NET 10 com os requisitos da disciplina.
- Homologar autenticação, autorização e fluxos com os quatro perfis.
- Ampliar os testes automatizados junto de cada novo fluxo.
- Validar a proposta de contingência com os usuários reais.
- Conferir a tenancy e revisar o plano da infraestrutura OCI na Issue #382.
- Definir backup protegido e recuperação operacional de produção.

### 13.3. Próxima etapa recomendada

A estruturação do monorepo (#16), a persistência inicial (#20), o alinhamento do
modelo (#23) e os fluxos veiculares do MVP foram concluídos. As próximas entregas
devem seguir issues menores e revisáveis:

1. Homologar os quatro perfis e as hipóteses de interface na Issue #162.
2. Decidir identificador institucional e exceções nas Issues #266–#275; a recuperação segura do MVP foi concluída na Issue #220.
3. Evoluir o ensaio de backup/restauração somente após definir a infraestrutura real.
4. Homologar retenção, backup e contingência na Issue #30 antes da reconciliação da Issue #100.
5. Preparar implantação somente com TLS, segredos, monitoramento e responsabilidades definidos.
