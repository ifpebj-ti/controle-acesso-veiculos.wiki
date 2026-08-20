# Arquitetura de Software — arc42

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.2  
**Status:** Preliminar — pendente de validação pela equipe, pelos professores e pelos responsáveis pelo processo  
**Data de referência:** Agosto de 2026  
**Estrutura documental:** arc42 adaptado ao escopo do projeto  
**Issue relacionada:** #9 — Definir arquitetura inicial  
**Documentos relacionados:** MVP e Fluxo Digital v0.1; Requisitos e Backlog v0.3; Regras de Negócio v0.1; Modelo de Dados v0.3; Segurança e Privacidade v0.1; Estratégia de Testes v0.2; Decisão de Stack Tecnológica v0.2  

---

## 1. Introdução e objetivos

### 1.1. Objetivo do documento

Este documento apresenta a arquitetura preliminar do sistema **Controle de Acesso de Veículos** do IFPE Campus Belo Jardim.

A arquitetura foi organizada segundo as doze seções principais do arc42 e adaptada ao estágio atual do projeto. A seção 13 possui finalidade administrativa e registra status, validação e próximas etapas.

O objetivo é orientar decisões de estrutura, componentes, segurança, dados, testes, implantação e evolução, considerando a stack tecnológica definida pela equipe e as decisões ainda pendentes.

A arquitetura não representa um sistema implementado. Ela documenta uma proposta técnica que deverá ser validada pela equipe, pelos professores e pelos responsáveis pelo processo.

O documento utiliza como base:

- Processo Atual da Portaria — versão 0.4.
- Visão do Projeto — versão 0.2.
- Requisitos e Backlog — versão 0.3.
- MVP e Fluxo Digital — versão 0.1.
- Regras de Negócio — versão 0.1.
- Modelo de Dados — versão 0.3.
- Segurança e Privacidade — versão 0.1.
- Estratégia de Testes — versão 0.2.
- Decisão de Stack Tecnológica — versão 0.2.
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

O sistema não deve simplesmente transformar todas as planilhas em telas. Cada campo e etapa deve ser avaliado conforme:

- Finalidade.
- Necessidade operacional.
- Frequência de uso.
- Impacto no atendimento.
- Sensibilidade do dado.
- Necessidade de consulta posterior.
- Necessidade de auditoria.

### 1.4. Objetivos de qualidade

| Objetivo | Descrição | Classificação |
|---|---|---|
| Usabilidade | Permitir registros rápidos e compreensíveis para porteiros e vigilantes | Preliminar |
| Rastreabilidade | Identificar usuário, data, horário e alterações relevantes | Proposta |
| Integridade | Evitar registros inconsistentes, duplicados ou alterados sem histórico | Proposta |
| Segurança | Controlar acesso por perfil e proteger credenciais e dados pessoais | Proposta |
| Privacidade | Coletar somente os dados necessários ao controle veicular | Proposta |
| Disponibilidade operacional | Considerar contingência para falha de rede ou indisponibilidade do sistema | Pendente |
| Manutenibilidade | Separar responsabilidades para facilitar evolução, testes e correções | Proposta |
| Desempenho | Permitir atendimento adequado nos horários de pico | Pendente |

### 1.5. Stakeholders

| Stakeholder | Interesse ou responsabilidade | Classificação |
|---|---|---|
| Porteiro | Registrar entradas e saídas e consultar dados necessários ao atendimento | Confirmado em reunião |
| Vigilante | Dar continuidade ao processo durante a troca de turno e apoiar registros operacionais | Informado |
| Setor de Transporte | Conferir registros, consultar histórico e apoiar autorizações | Confirmado em reunião |
| Eurico Lopes | Cliente inicial e contato do Setor de Transporte | Confirmado em reunião |
| Setor de Segurança | Comunicar orientações, eventos, áreas autorizadas e restrições | Informado |
| SEGAI | Relacionamento futuro com veículos de discentes residentes | Informado |
| Condutor ou motorista | Fornecer informações relacionadas ao acesso ou uso do veículo | Confirmado em documento |
| Equipe do projeto | Documentar, validar, implementar e demonstrar a solução | Confirmado |
| Professores | Acompanhar decisões técnicas, qualidade, segurança e entregas | Confirmado em documento da disciplina |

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

| Restrição | Impacto arquitetural | Classificação |
|---|---|---|
| O processo atual utiliza formulários físicos | O sistema deve permitir rastreabilidade equivalente ou superior ao registro físico | Confirmado em documento |
| Formulários nº 01 e nº 02 são o foco inicial | A arquitetura deve priorizar fluxo geral e veículos institucionais | Confirmado em documento |
| Formulários nº 03 a nº 07 não pertencem ao núcleo inicial | Não devem gerar módulos obrigatórios no MVP | Confirmado em documento |
| Nem todos os campos do papel devem ser digitalizados | O modelo deve permitir somente dados com finalidade validada | Confirmado em reunião |
| Regras institucionais ainda estão em validação | Regras pendentes não devem ser codificadas como definitivas | Pendente |
| Implementação ainda não começou | A arquitetura descreve proposta, não sistema implantado | Confirmado |
| MVP ainda é preliminar | A estrutura deve permitir evolução sem expandir o primeiro incremento | Preliminar |

### 2.2. Restrições operacionais

| Restrição | Impacto arquitetural | Classificação |
|---|---|---|
| Troca de turno entre porteiro e vigilante | Registros abertos devem poder ser consultados por usuário autorizado | Informado |
| Horários de pico dificultam preenchimento manual | Interface deve reduzir passos e buscas repetidas | Informado |
| Registros físicos não podem ser rasurados | Sistema deve prever correção rastreável em vez de alteração silenciosa | Informado |
| Catraca sem motor, empenada e quebrada | O funcionamento do MVP não pode depender de automação física | Informado |
| Infraestrutura da portaria ainda não confirmada | Implantação deve permanecer preliminar e flexível | Pendente |
| Rede disponível na portaria ainda não confirmada | Deve existir estratégia de contingência | Pendente |
| Volume de acessos ainda não medido | Requisitos de desempenho precisam ser validados | Pendente |

### 2.3. Restrições de dados e privacidade

| Restrição | Impacto arquitetural | Classificação |
|---|---|---|
| RG ou CPF aparece no Formulário nº 02 | O campo só deve ser incluído após necessidade e finalidade confirmadas | Confirmado em documento e pendente |
| O significado do campo “veículo” não está definido | Modelo e interface não devem assumir tipo, modelo ou patrimônio sem validação | Pendente |
| A obrigatoriedade da placa pode variar por categoria | Regras de validação devem ser configuráveis ou revisadas após confirmação | Pendente |
| Retenção digital não está definida | Não deve haver política fixa de descarte sem validação institucional | Pendente |
| Correções precisam preservar histórico | Auditoria é necessária para operações relevantes | Proposta baseada no processo atual |

### 2.4. Restrições técnicas e acadêmicas

| Restrição | Impacto arquitetural | Classificação |
|---|---|---|
| A stack foi definida preliminarmente pela equipe | A arquitetura deve refletir as tecnologias escolhidas sem tratá-las como implementação concluída | Confirmado |
| A versão do .NET é .NET 8 LTS, pendente de validação pelos professores | A solução backend deve aguardar a confirmação formal antes da criação | Preliminar |
| O projeto exige documentação, testes, segurança e CI/CD | A solução deve prever estrutura compatível com essas práticas | Confirmado em documento da disciplina |
| A branch principal é protegida | Alterações devem chegar à `main` apenas por Pull Request | Confirmado em documento da disciplina |
| O repositório utiliza GitHub, Wiki e Project | Documentação e rastreabilidade devem ser mantidas nesses ambientes | Confirmado em documento da disciplina |
| A aplicação deve ser conteinerizada em etapa futura | A arquitetura deve permitir empacotamento em container, sem implementá-lo agora | Confirmado em documento da disciplina |
| A infraestrutura futura utilizará OCI | O deploy deverá considerar VM Linux, rede e segurança da OCI | Confirmado como direcionamento técnico |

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

| Ator | Interação com o sistema | Classificação |
|---|---|---|
| Condutor | Fornece dados necessários ao registro; não possui acesso autenticado previsto no MVP | Preliminar |
| Motorista institucional | É associado à viagem institucional | Confirmado em documento |
| Porteiro | Cria e encerra registros operacionais conforme permissão | Preliminar |
| Vigilante | Dá continuidade a registros e consulta veículos presentes conforme permissão | Preliminar |
| Setor de Transporte | Consulta, confere e corrige registros conforme permissão | Preliminar |
| Setor de Segurança | Pode fornecer informações externas sobre eventos e restrições | Informado |
| SEGAI | Pode participar de fluxo futuro relacionado a residentes | Informado |
| Administrador | Gerencia contas, perfis e parâmetros técnicos | Proposta |

### 3.3. Contexto técnico preliminar

```mermaid
flowchart LR
    Usuario[Usuário autenticado]
    Navegador[Navegador web]
    Aplicacao[Aplicação de Controle de Acesso]
    Banco[(PostgreSQL)]
    Backup[Rotina de backup]
    Monitoramento[Logs e monitoramento futuros]
    OCI[VM Linux na OCI]

    Usuario --> Navegador
    Navegador -->|HTTPS, quando implantado| Aplicacao
    Aplicacao --> Banco
    Banco --> Backup
    Aplicacao -.-> Monitoramento
    OCI --> Aplicacao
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
- Backend em ASP.NET Core Web API.
- Frontend em React e TypeScript.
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

A solução será planejada como uma aplicação web em formato de monólito modular, utilizando Clean Architecture adaptada ao MVP.

A stack de aplicação será:

- React.
- TypeScript.
- ASP.NET Core Web API.
- C#.
- .NET 8 LTS, pendente de validação pelos professores.
- PostgreSQL.
- Entity Framework Core.
- Entity Framework Core Migrations.

A infraestrutura e entrega serão planejadas com:

- Docker.
- Docker Compose.
- GitHub Actions.
- VM Linux na OCI.

A solução deve permitir que usuários autorizados realizem operações por navegador, enquanto as regras de negócio, validações, autorização e auditoria sejam tratadas na camada de aplicação. Os dados devem ser persistidos no PostgreSQL por meio do Entity Framework Core.

```text
Interface Web — React + TypeScript
    ↓
ASP.NET Core Web API — C# / .NET 8
    ↓
Application e regras de negócio
    ↓
Domain
    ↓
Infrastructure — EF Core
    ↓
PostgreSQL
```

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

| Estratégia | Motivo | Classificação |
|---|---|---|
| Aplicação web | Permite acesso centralizado por navegador em computador ou tablet | Confirmada como proposta da solução |
| Monólito modular | Reduz complexidade de implantação e mantém módulos organizados | Confirmada como direcionamento arquitetural |
| Clean Architecture adaptada | Separa domínio, aplicação, infraestrutura e API | Confirmada como direcionamento arquitetural |
| ASP.NET Core Web API | Atenderá às operações do backend | Confirmada pela equipe |
| C# e .NET 8 LTS | Aproveita experiência da equipe e fornece base orientada a objetos | .NET 8 pendente de validação pelos professores |
| PostgreSQL | Adequado para relações, integridade e consultas históricas | Confirmada pela equipe |
| Entity Framework Core | Organiza persistência e migrations | Confirmada como direcionamento técnico |
| Autenticação por conta de usuário | Permite rastrear o responsável por cada operação | Proposta |
| Autorização por perfil | Restringe operações conforme função | Proposta |
| Auditoria de operações relevantes | Preserva histórico de criação, correção e encerramento | Proposta |
| Exclusão lógica | Preserva rastreabilidade de cadastros e registros | Proposta |
| Docker e Docker Compose | Permitem ambientes reproduzíveis | Confirmada como direcionamento de infraestrutura |
| GitHub Actions | Automatiza qualidade e entrega | Confirmada como direcionamento de infraestrutura |
| VM Linux na OCI | Permite implantação futura como IaaS | Confirmada como direcionamento de implantação |
| Contingência documentada | Evita dependência absoluta da rede ou automação física | Pendente |

### 4.4. Decisões ainda não tomadas

A arquitetura ainda não define:

- Biblioteca de componentes frontend.
- Ferramenta de build do frontend.
- Biblioteca de validação de formulários.
- Cliente HTTP do frontend.
- Gerenciamento de estado do frontend.
- Biblioteca específica de autenticação.
- Estratégia final de sessão ou token.
- Proxy reverso.
- Ferramenta de logs.
- Ferramenta de métricas.
- Ferramenta de traces.
- Estratégia final de backup.
- Topologia definitiva da OCI.
- Ambiente de homologação.
- Domínio.
- Certificado HTTPS.
- Configuração final do banco em produção.

### 4.5. Decisão sobre a versão do .NET

O ambiente principal possui:

```text
.NET SDK: 8.0.417
Microsoft.AspNetCore.App: 8.0.23
Microsoft.NETCore.App: 8.0.23
Sistema operacional: Windows 64 bits
```

A equipe propõe utilizar:

```text
.NET 8 LTS
Target Framework: net8.0
```

Essa decisão ainda deverá ser validada pelos professores antes da criação definitiva da solução backend.

---

## 5. Visão de blocos

### 5.1. Visão geral

```mermaid
flowchart TB
    UI[Interface Web<br/>React + TypeScript]
    API[API<br/>ASP.NET Core Web API]
    Auth[Autenticação e Autorização]
    Access[Serviço de Registros de Acesso]
    Institutional[Serviço de Veículos Institucionais]
    People[Serviço de Pessoas e Veículos]
    Query[Serviço de Consultas e Conferência]
    Audit[Serviço de Auditoria]
    Repositories[Repositórios]
    EF[Entity Framework Core]
    Database[(PostgreSQL)]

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

**Tecnologia preliminar:** React + TypeScript.

**Principais responsabilidades:**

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

**Classificação:** Modelado preliminarmente.

### 5.3. API ou camada de aplicação

**Responsabilidade:** receber requisições da interface, validar autorização, coordenar casos de uso, aplicar regras de negócio e retornar resultados.

**Tecnologia preliminar:** ASP.NET Core Web API com C# e .NET 8 LTS, pendente de validação pelos professores.

**Principais responsabilidades:**

- Expor operações da aplicação.
- Validar usuário autenticado.
- Encaminhar operações aos serviços de negócio.
- Validar permissões do perfil.
- Tratar erros de aplicação.
- Garantir que ações relevantes gerem auditoria.

**Classificação:** Modelado preliminarmente.

### 5.4. Serviço de autenticação e autorização

**Responsabilidade:** controlar identidade e permissões dos usuários.

**Principais responsabilidades:**

- Validar credenciais.
- Criar sessão ou token de acesso, conforme tecnologia futura.
- Verificar se o usuário está ativo.
- Verificar perfil e permissões.
- Associar o usuário autenticado às operações.
- Impedir acesso a funções não autorizadas.

**Dados relacionados:**

- Usuário.
- Perfil.
- Pessoa relacionada ao usuário.
- Auditoria.

**Classificação:** Proposta.

### 5.5. Serviço de pessoas e veículos

**Responsabilidade:** manter cadastros de pessoas e veículos ligados ao fluxo veicular.

**Principais responsabilidades:**

- Cadastrar e localizar pessoa relacionada.
- Cadastrar e localizar veículo.
- Associar pessoa e veículo.
- Manter situação ativa ou inativa.
- Evitar coleta de dados sem finalidade aprovada.
- Permitir consulta por placa ou outras informações validadas.

**Dados relacionados:**

- Pessoa.
- Veículo.
- PessoaVeiculo.

**Classificação:** Modelado preliminarmente.

### 5.6. Serviço de registros de acesso

**Responsabilidade:** controlar entradas, saídas, acessos abertos e situações relacionadas ao fluxo geral de veículos.

**Principais responsabilidades:**

- Registrar entrada.
- Registrar saída.
- Associar condutor, veículo, categoria e objetivo.
- Identificar registros em aberto.
- Sinalizar duplicidade ou inconsistências.
- Permitir consulta de acessos conforme perfil.
- Encaminhar correções para auditoria.

**Dados relacionados:**

- RegistroAcesso.
- Pessoa.
- Veículo.
- CategoriaAcesso.
- Usuário.
- Auditoria.

**Classificação:** Modelado preliminarmente.

### 5.7. Serviço de veículos institucionais

**Responsabilidade:** controlar o uso de veículos institucionais, incluindo saída, retorno, motorista, quilometragem e itinerário.

**Principais responsabilidades:**

- Registrar saída institucional.
- Associar motorista ao veículo.
- Registrar quilometragem de saída.
- Registrar itinerário.
- Localizar viagem em uso.
- Registrar retorno.
- Registrar quilometragem de entrada.
- Sinalizar quilometragem inconsistente.
- Identificar veículo institucional sem retorno.

**Dados relacionados:**

- UsoVeiculoInstitucional.
- Veículo.
- Pessoa.
- RegistroAcesso, quando aplicável.
- Auditoria.

**Classificação:** Modelado preliminarmente.

### 5.8. Serviço de consultas e conferência

**Responsabilidade:** permitir consultas operacionais e apoiar a conferência do Setor de Transporte.

**Principais responsabilidades:**

- Consultar por placa.
- Consultar por veículo.
- Consultar por condutor.
- Consultar por motorista.
- Consultar por data ou período.
- Consultar acessos sem saída.
- Consultar veículos institucionais sem retorno.
- Exibir histórico de alterações conforme permissão.
- Apoiar conferência de registros.

**Classificação:** Proposta baseada nos requisitos.

### 5.9. Serviço de auditoria

**Responsabilidade:** registrar operações relevantes realizadas por usuários autorizados.

**Principais responsabilidades:**

- Registrar criação.
- Registrar alteração.
- Registrar correção.
- Registrar encerramento.
- Registrar conferência, se aplicável.
- Registrar recusa, caso essa funcionalidade entre no MVP.
- Armazenar usuário, data, horário, valor anterior, novo valor e motivo quando aplicável.

**Dados relacionados:**

- Auditoria.
- Usuário.
- Entidades de domínio alteradas.

**Classificação:** Modelado preliminarmente.

### 5.10. Camada de persistência

**Responsabilidade:** persistir e recuperar dados sem expor detalhes de banco às regras de negócio.

**Tecnologia preliminar:** Entity Framework Core com PostgreSQL.

**Principais responsabilidades:**

- Operações de leitura e escrita.
- Respeito às chaves, restrições e relacionamentos.
- Suporte a transações quando uma operação envolver vários registros.
- Aplicação de exclusão lógica, quando definida.
- Suporte a consultas filtradas e paginadas, quando necessário.
- Execução de migrations versionadas.

**Classificação:** Modelado preliminarmente.

### 5.11. Banco de dados relacional

**Responsabilidade:** armazenar registros operacionais, cadastros, relacionamentos, perfis e auditoria.

**Tecnologia:** PostgreSQL.

**Entidades modeladas preliminarmente:**

- Pessoa.
- Veículo.
- PessoaVeiculo.
- CategoriaAcesso.
- RegistroAcesso.
- UsoVeiculoInstitucional.
- Usuário.
- Perfil.
- Auditoria.

**Classificação:** Modelado preliminarmente.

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
- A operação é persistida no PostgreSQL por meio do Entity Framework Core.

**Classificação:** Modelado preliminarmente.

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
    EF->>DB: Consulta PostgreSQL
    DB-->>EF: Registro encontrado
    EF-->>Access: Retorna registro
    Access-->>UI: Exibe registro
    Operador->>UI: Confirma saída
    UI->>API: Envia encerramento
    API->>Access: Registra data, hora e status de saída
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

**Classificação:** Modelado preliminarmente.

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
    Institutional->>EF: Cria uso institucional
    EF->>DB: Salva viagem em uso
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

**Classificação:** Modelado preliminarmente.

### 6.4. Consulta e conferência

```text
1. Usuário autenticado acessa a área de consulta.
2. React solicita dados à API ASP.NET Core.
3. A API verifica as permissões do usuário.
4. A camada de aplicação aplica os filtros autorizados.
5. O Entity Framework Core consulta o PostgreSQL.
6. A API retorna somente os dados permitidos.
7. O sistema apresenta os resultados na interface.
8. O Setor de Transporte pode realizar conferência conforme permissão aprovada.
9. Operações relevantes de conferência poderão ser auditadas, se essa regra for aprovada.
```

**Classificação:** Modelado preliminarmente.

### 6.5. Correção rastreável

```text
1. Usuário autorizado localiza o registro.
2. A API verifica se o perfil possui permissão para correção.
3. Usuário seleciona o campo a corrigir.
4. Sistema solicita justificativa.
5. Usuário informa novo valor.
6. A camada de aplicação preserva o valor anterior.
7. O Entity Framework Core atualiza o registro no PostgreSQL.
8. O sistema registra usuário, data, horário, motivo, valor anterior e novo valor na auditoria.
9. O registro corrigido permanece disponível para conferência.
```

**Classificação:** Modelado preliminarmente.

### 6.6. Contingência

O comportamento definitivo em caso de indisponibilidade ainda não foi aprovado.

A proposta preliminar é:

```text
Indisponibilidade identificada
    ↓
Porteiro ou vigilante utiliza procedimento de contingência aprovado
    ↓
Registro temporário em meio definido pela instituição
    ↓
Comunicação ao Setor de Transporte, quando aplicável
    ↓
Registro posterior no sistema por usuário autorizado
    ↓
Auditoria do lançamento posterior e da justificativa
```

**Classificação:** Pendente.

---

## 7. Visão de implantação

### 7.1. Cenário preliminar

```mermaid
flowchart TB
    Portaria[Computador ou tablet da portaria]
    Transporte[Computador do Setor de Transporte]
    Admin[Dispositivo administrativo]
    Rede[Rede institucional ou internet]
    OCI[VM Linux na OCI]
    Proxy[Proxy reverso futuro]
    Frontend[Container React]
    Backend[Container ASP.NET Core]
    Banco[(PostgreSQL)]
    Backup[Backup]
    Observabilidade[Logs, métricas e traces futuros]

    Portaria --> Rede
    Transporte --> Rede
    Admin --> Rede
    Rede --> OCI
    OCI --> Proxy
    Proxy --> Frontend
    Proxy --> Backend
    Backend --> Banco
    Banco --> Backup
    OCI -.-> Observabilidade
```

### 7.2. Componentes de implantação

| Componente | Responsabilidade | Situação |
|---|---|---|
| Dispositivo da portaria | Acesso à interface do sistema | Pendente de confirmação |
| Dispositivo do Setor de Transporte | Consulta, conferência e correções autorizadas | Pendente de confirmação |
| Rede institucional ou internet | Comunicação com o sistema | Pendente de confirmação |
| VM Linux na OCI | Hospedar a aplicação futura | Direcionamento confirmado; não implementado |
| Proxy reverso | Encaminhar requisições e suportar HTTPS | Pendente |
| Container frontend | Executar aplicação React | Futuro |
| Container backend | Executar aplicação ASP.NET Core | Futuro |
| PostgreSQL | Persistir dados operacionais e auditoria | Direcionamento confirmado; não implementado |
| Backup | Preservar dados e apoiar recuperação | Proposta |
| Observabilidade | Coletar logs, métricas e traces | Futuro |

### 7.3. Premissas de implantação

- A solução deve poder ser acessada por navegador.
- A infraestrutura definitiva ainda precisa ser confirmada.
- A escolha entre VM institucional, VM em nuvem ou outro ambiente ainda não foi detalhada.
- A implantação deve seguir práticas de segurança, backups e controle de acesso.
- O funcionamento inicial não deve depender de catraca, câmera ou sensor.
- A aplicação deverá ser compatível com conteinerização.
- A VM futura deverá utilizar Linux, conforme o direcionamento de implantação.
- O backend deverá ser compatível com execução em container Linux.
- O banco deverá ser executado conforme estratégia de persistência aprovada.

### 7.4. Contingência de implantação

| Situação | Resposta preliminar | Classificação |
|---|---|---|
| Falha de rede | Utilizar procedimento de contingência aprovado e registrar posteriormente | Pendente |
| Falha do sistema | Registrar indisponibilidade e utilizar meio temporário aprovado | Pendente |
| Falha de dispositivo | Utilizar dispositivo alternativo, se disponível | Pendente |
| Falha de banco | Recuperar conforme política de backup e recuperação | Proposta |
| Catraca indisponível | Manter controle manual da passagem sem bloquear o uso do sistema | Informado |

---

## 8. Conceitos transversais

### 8.1. Autenticação

O sistema deve exigir autenticação para operações internas.

Cada usuário deve possuir uma conta associada a uma pessoa e a um perfil.

A senha deve ser armazenada somente como hash.

A biblioteca específica, o mecanismo de sessão ou token e a política de senha ainda serão definidos.

**Classificação:** Proposta.

### 8.2. Autorização

O acesso às operações deve ser controlado por perfil e, futuramente, por permissões mais detalhadas se necessário.

Perfis preliminares:

- Porteiro.
- Vigilante.
- Setor de Transporte.
- Setor de Segurança.
- SEGAI.
- Administrador.

A matriz definitiva de permissões permanece pendente de validação.

**Classificação:** Preliminar.

### 8.3. Auditoria

Operações relevantes devem registrar:

- Usuário responsável.
- Data e horário.
- Entidade ou registro afetado.
- Tipo da ação.
- Valor anterior e novo valor, quando existir alteração.
- Motivo, quando a ação for correção.
- Informações técnicas adicionais, quando definidas.

A auditoria deve apoiar conferência e rastreabilidade, sem permitir alteração silenciosa de registros relevantes.

**Classificação:** Proposta.

### 8.4. Validação de dados

A camada de aplicação deve validar os dados antes de salvar registros.

Validações preliminares:

- Campos obrigatórios conforme categoria aprovada.
- Existência de veículo e pessoa relacionados.
- Usuário autorizado para a operação.
- Saída associada a registro aberto, quando existente.
- Quilometragem de entrada maior ou igual à de saída, salvo correção justificada.
- Ausência de encerramento duplicado.
- Datas e horários coerentes.

Validações relacionadas a RG/CPF, placa obrigatória, tipos oficiais de veículo e significado do campo “veículo” permanecem pendentes.

**Classificação:** Proposta.

### 8.5. Tratamento de erros

A interface deve apresentar mensagens claras e operacionais, sem expor informações técnicas desnecessárias.

A API deverá tratar erros de forma padronizada conforme decisão futura da equipe.

Exemplos:

- “Não foi localizado um acesso aberto para esta placa.”
- “Você não possui permissão para corrigir este registro.”
- “A quilometragem de entrada não pode ser inferior à quilometragem de saída.”
- “Informe o motivo da correção.”

Erros técnicos devem ser registrados em logs sem exposição de segredos ou dados pessoais desnecessários.

**Classificação:** Proposta.

### 8.6. Exclusão lógica

Cadastros e registros que possuem relevância histórica não devem ser removidos fisicamente sem procedimento aprovado.

Pessoas, veículos, usuários e perfis podem possuir situação ativa ou inativa, preservando relações e histórico.

A definição detalhada de cancelamento e exclusão permanece pendente.

**Classificação:** Proposta.

### 8.7. Privacidade e minimização de dados

O sistema deve coletar somente dados necessários à finalidade do controle veicular.

RG ou CPF não deve ser obrigatório enquanto sua finalidade, necessidade, retenção e perfis autorizados não forem definidos.

Telefone, e-mail, marca, modelo, cor, identificação patrimonial e número de frota só devem ser coletados se houver necessidade validada.

**Classificação:** Proposta baseada em privacidade.

### 8.8. Logs e monitoramento

A solução deve prever registros técnicos de erro e operação.

Métricas, traces, centralização de logs e alertas técnicos são necessários para a etapa de implantação e monitoramento, mas a ferramenta específica ainda não foi definida.

**Classificação:** Futuro.

### 8.9. Backup e recuperação

O sistema deve possuir estratégia de backup e recuperação proporcional à infraestrutura escolhida.

A periodicidade, retenção, armazenamento e testes de recuperação ainda precisam ser definidos.

**Classificação:** Proposta.

### 8.10. Retenção de dados

O prazo físico de cinco anos foi informado como prática atual, mas sua obrigatoriedade ainda não foi confirmada.

O prazo de retenção digital deve ser definido formalmente pela instituição antes da implantação definitiva.

**Classificação:** Pendente.

### 8.11. Contingência

O sistema deve prever procedimentos para indisponibilidade de rede, dispositivo, aplicação ou banco.

O procedimento operacional oficial ainda precisa ser validado com a portaria e o Setor de Transporte.

**Classificação:** Pendente.

---

## 9. Decisões arquiteturais

### ADR-001 — Utilizar aplicação web

**Status:** Proposta.

**Contexto:** A portaria, o vigilante e o Setor de Transporte precisam acessar registros centralizados sem depender de instalação local em cada dispositivo.

**Decisão:** Utilizar uma aplicação web acessível por navegador.

**Benefícios:**

- Acesso centralizado.
- Atualização centralizada.
- Possibilidade de utilização em computador ou tablet.
- Menor necessidade de instalação local.
- Facilidade de evolução e implantação futura.

**Consequências:**

- Depende da disponibilidade de rede ou de estratégia de contingência.
- Exige autenticação e controle de sessão.
- Requer confirmação da infraestrutura da portaria.

**Pendências:**

- Confirmar dispositivos disponíveis.
- Confirmar conectividade.
- Definir implantação.
- Definir ferramentas complementares do frontend.

### ADR-002 — Adotar Clean Architecture adaptada e monólito modular

**Status:** Confirmada como direcionamento arquitetural, pendente de validação pelos professores.

**Contexto:** O projeto possui regras de negócio, perfis, validações, consultas e auditoria que não devem ficar misturados com telas ou detalhes de banco de dados.

**Decisão:** Organizar a solução como monólito modular, utilizando Clean Architecture adaptada ao MVP, com camadas de API, Application, Domain e Infrastructure.

**Benefícios:**

- Separação de responsabilidades.
- Melhor testabilidade.
- Menor acoplamento com interface e banco.
- Facilidade para evolução de regras após validação.
- Organização adequada para manutenção.
- Menor complexidade operacional que uma arquitetura de microserviços.

**Consequências:**

- Exige disciplina na separação entre camadas.
- Pode introduzir mais arquivos e abstrações do que uma aplicação sem organização.
- Deve ser adaptada ao porte do projeto, sem complexidade artificial.
- A implementação será realizada inicialmente como uma aplicação integrada, não como múltiplos serviços independentes.

**Pendências:**

- Validar a estrutura com os professores.
- Definir convenção final de projetos e pastas.
- Definir quais abstrações realmente serão necessárias.
- Evitar adoção automática de CQRS, mensageria ou padrões não necessários ao MVP.

### ADR-003 — Utilizar PostgreSQL e Entity Framework Core

**Status:** Confirmada pela equipe, pendente de validação pelos professores.

**Contexto:** O sistema possui entidades e relações consistentes entre pessoas, veículos, registros de acesso, viagens institucionais, usuários, perfis e auditoria.

**Decisão:** Utilizar PostgreSQL como banco relacional e Entity Framework Core como ORM e ferramenta de migrations.

**Benefícios:**

- Suporte a chaves estrangeiras e integridade referencial.
- Consultas por período, veículo, placa, condutor e motorista.
- Transações para operações compostas.
- Adequação ao Modelo de Dados v0.3.
- Migrations versionadas.
- Integração com ASP.NET Core.
- Compatibilidade com Docker e OCI.

**Consequências:**

- Exige modelagem e migrations consistentes.
- Regras de integridade precisam ser validadas antes da implementação.
- A equipe precisa compreender SQL mesmo utilizando ORM.
- Índices deverão ser definidos após conhecer o volume de consultas.

**Pendências:**

- Validar o modelo de dados.
- Definir nomes finais de tabelas e colunas.
- Definir índices.
- Definir estratégia de migrations em cada ambiente.
- Definir estratégia do PostgreSQL na OCI.

### ADR-004 — Utilizar ASP.NET Core Web API com C# e .NET 8 LTS

**Status:** Confirmada pela equipe, pendente de validação pelos professores.

**Contexto:** O backend será responsabilidade principal de José Ernandes, que possui experiência prévia com C#, .NET, APIs e Entity Framework. O ambiente principal possui o SDK .NET 8.0.417 e runtime ASP.NET Core 8.0.23.

**Decisão:** Utilizar ASP.NET Core Web API com C#, adotando .NET 8 LTS e target framework `net8.0`, após a validação pelos professores.

**Benefícios:**

- Aproveitamento da experiência da equipe.
- Adequação à orientação a objetos.
- Suporte a Clean Architecture.
- Integração com Entity Framework Core.
- Compatibilidade com PostgreSQL.
- Compatibilidade com Docker e Linux.
- Compatibilidade com futura execução na OCI.

**Consequências:**

- O backend deverá utilizar projetos compatíveis com `net8.0`.
- Os pacotes do Entity Framework Core deverão ser compatíveis com .NET 8.
- As imagens Docker futuras deverão utilizar imagens oficiais compatíveis com .NET 8.
- A equipe deverá acompanhar atualizações de segurança da linha adotada.
- A solução backend não deve ser criada antes da confirmação formal da versão.

**Pendências:**

- Validar .NET 8 LTS com os professores.
- Confirmar que os integrantes que precisarem executar o backend possuem o SDK necessário.
- Definir autenticação e autorização.
- Definir bibliotecas de logging e observabilidade.

### ADR-005 — Registrar operações com usuário autenticado e auditoria

**Status:** Proposta.

**Contexto:** O processo atual utiliza identificação e assinatura do porteiro, mas formulários físicos dificultam rastrear correções e alterações.

**Decisão:** Registrar o usuário autenticado nas operações relevantes e manter auditoria para criação, alteração, correção e encerramento.

**Benefícios:**

- Melhora rastreabilidade.
- Substitui ou reduz dependência de assinatura manual repetida.
- Apoia conferência pelo Setor de Transporte.
- Ajuda na investigação de divergências e erros.
- Permite preservar valor anterior e novo valor em correções.

**Consequências:**

- Exige autenticação.
- Exige política de acesso por perfil.
- Exige cuidado com privacidade e retenção.
- Exige definição dos eventos que devem ser auditados.

**Pendências:**

- Confirmar se assinatura digital específica é necessária.
- Confirmar quais perfis poderão corrigir.
- Definir política de auditoria e retenção.
- Definir se consultas sensíveis e exportações devem ser auditadas.

### ADR-006 — Manter fluxo institucional separado do acesso geral

**Status:** Preliminar.

**Contexto:** O Formulário nº 01 possui campos próprios de motorista, quilometragem, horários e itinerário, enquanto o Formulário nº 02 representa o fluxo geral de entrada e saída.

**Decisão:** Modelar o fluxo de veículos institucionais por meio de `UsoVeiculoInstitucional`, mantendo vínculo opcional com `RegistroAcesso`.

**Benefícios:**

- Evita tratar viagem institucional como simples acesso genérico.
- Preserva motorista, quilometragem e itinerário.
- Facilita consulta de veículos institucionais sem retorno.
- Mantém compatibilidade com o Modelo de Dados v0.3.

**Consequências:**

- Exige atenção para não duplicar campos entre os dois fluxos.
- A relação exata entre entrada/saída institucional e acesso geral precisa ser validada.
- O fluxo pode ser revisado após validação com o Setor de Transporte.

**Pendências:**

- Confirmar o significado de “veículo” no Formulário nº 01.
- Confirmar significado de itinerário.
- Confirmar tratamento de retorno sem saída.
- Confirmar necessidade de vincular sempre ou opcionalmente a viagem ao registro geral.

### ADR-007 — Não tornar RG ou CPF obrigatório antes da validação

**Status:** Proposta de privacidade.

**Contexto:** O Formulário nº 02 contém campo para RG ou CPF, mas a necessidade, obrigatoriedade, finalidade e acesso ainda não foram formalmente definidos.

**Decisão:** Não exigir RG ou CPF no MVP até que a necessidade seja validada pelos responsáveis.

**Benefícios:**

- Reduz coleta de dados pessoais sem finalidade comprovada.
- Simplifica o atendimento inicial.
- Evita exposição indevida de dados.
- Mantém o sistema alinhado ao princípio de minimização.

**Consequências:**

- Algumas categorias futuras podem exigir revisão do fluxo.
- O banco e a interface devem permitir evolução controlada caso o campo seja aprovado.
- A decisão precisa ser reavaliada com o cliente e os responsáveis institucionais.

**Pendências:**

- Confirmar necessidade do documento.
- Confirmar RG, CPF ou ambos.
- Definir perfis autorizados.
- Definir retenção e proteção do dado.

### ADR-008 — Não depender de catraca, câmera ou reconhecimento de placa no MVP

**Status:** Confirmado como direcionamento de escopo.

**Contexto:** A catraca está sem motor, empenada e quebrada; não há validação de infraestrutura para automação, câmeras ou reconhecimento de placas.

**Decisão:** O MVP deve operar independentemente de catraca, câmera, sensor ou reconhecimento automático de placas.

**Benefícios:**

- Permite iniciar pelo problema central de registros.
- Reduz dependência de infraestrutura não confirmada.
- Evita expansão prematura de escopo.
- Mantém possibilidade de integração futura.

**Consequências:**

- O registro de veículo será manual no primeiro incremento.
- Integrações físicas exigirão arquitetura futura e validação própria.
- Não haverá liberação automática de acesso no MVP.

**Pendências:**

- Confirmar futuro da catraca.
- Verificar infraestrutura de câmeras e rede.
- Avaliar custo, privacidade e regras institucionais antes de integrações.

---

## 10. Requisitos de qualidade

### 10.1. Usabilidade

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Porteiro registra entrada em horário de pico | Interface permite localizar ou cadastrar veículo e condutor com poucos passos | Preliminar |
| Vigilante assume turno | Sistema mostra registros abertos e veículos sem saída conforme permissão | Proposta |
| Usuário novo utiliza o sistema | Campos e mensagens são compreensíveis e orientam correções | Proposta |
| Setor de Transporte consulta multa antiga | Sistema permite buscar motorista, veículo, placa e período | Proposta |

### 10.2. Segurança

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Usuário não autenticado tenta acessar o sistema | Sistema exige autenticação | Proposta |
| Porteiro tenta corrigir registro sem permissão | Sistema bloqueia a operação | Proposta |
| Usuário tenta acessar RG/CPF sem necessidade aprovada | Sistema restringe a visualização | Pendente |
| Senha é persistida | Sistema armazena apenas hash, nunca texto puro | Proposta |

### 10.3. Rastreabilidade

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Registro é criado | Sistema armazena usuário, data e horário | Proposta |
| Registro é corrigido | Sistema preserva valor anterior, novo valor, motivo e responsável | Proposta |
| Veículo institucional retorna | Sistema registra operação e responsável pelo retorno | Proposta |
| Setor de Transporte confere registro | Ação poderá ser identificada se aprovada para auditoria | Preliminar |

### 10.4. Desempenho

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Busca por placa em horário de pico | Sistema responde em tempo adequado para atendimento | Pendente |
| Consulta por período histórico | Sistema retorna dados sem exigir busca manual em papéis | Proposta |
| Vários usuários consultam simultaneamente | Sistema mantém operação estável conforme volume a ser medido | Pendente |

Metas numéricas de desempenho dependem do levantamento de volume, dispositivos e infraestrutura.

### 10.5. Disponibilidade e contingência

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Rede indisponível | Portaria segue procedimento de contingência aprovado | Pendente |
| Sistema indisponível | Ocorrência é registrada e registros são inseridos posteriormente conforme regra aprovada | Pendente |
| Catraca indisponível | Sistema continua funcionando sem integração física | Informado |
| Falha de banco | Dados podem ser recuperados por backup validado | Proposta |

### 10.6. Manutenibilidade

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Regra de placa muda após validação | Alteração é concentrada na camada de negócio | Proposta |
| Campo de RG/CPF é aprovado ou removido | Modelo e interface podem evoluir sem reestruturar o sistema inteiro | Proposta |
| Novo fluxo futuro é aprovado | Pode ser adicionado como módulo sem comprometer o MVP | Proposta |
| Defeito é identificado | Logs, testes e Pull Requests apoiam correção controlada | Proposta |

### 10.7. Privacidade

| Cenário | Resposta esperada | Classificação |
|---|---|---|
| Campo não possui finalidade aprovada | Não é coletado no MVP | Proposta |
| Documento pessoal é necessário | Acesso é restrito e auditável conforme política aprovada | Pendente |
| Usuário exporta dados | Exportação depende de autorização e pode ser auditada | Pendente |
| Dados atingem prazo de retenção | Tratamento segue política institucional definida | Pendente |

---

## 11. Riscos e dívida técnica

### 11.1. Riscos

| Risco | Impacto | Mitigação preliminar | Classificação |
|---|---|---|---|
| Regras institucionais não formalizadas | Implementação de comportamento incorreto | Manter classificação pendente e validar antes de implementar | Pendente |
| MVP crescer com eventos, mototáxis e residentes | Atraso e complexidade excessiva | Manter esses fluxos como condicionais | Preliminar |
| Infraestrutura da portaria desconhecida | Dificuldade de implantação e uso | Levantar dispositivos, rede e disponibilidade antes da implementação | Pendente |
| Dependência de rede | Interrupção do registro digital | Definir contingência com portaria e Setor de Transporte | Pendente |
| Catraca quebrada | Expectativa incorreta de automação | Não depender de integração física no MVP | Informado |
| Dados pessoais sem finalidade validada | Risco de privacidade | Não exigir RG/CPF até validação | Proposta |
| Documentos físicos históricos | Migração incompleta ou esforço excessivo | Não assumir migração total no MVP | Preliminar |
| Dados duplicados entre fluxos | Inconsistência em veículo institucional | Revisar modelo de dados após consolidação do MVP | Preliminar |
| Permissões indefinidas | Acesso indevido ou bloqueio operacional | Validar matriz de perfis antes de implementação | Pendente |
| Volume de acessos não medido | Metas de desempenho inadequadas | Levantar horários e volume de pico | Pendente |
| Versão do .NET não validada pelos professores | Criação de projeto incompatível com a orientação acadêmica | Confirmar a versão antes de iniciar o backend | Pendente |
| Stack ainda não refletida em todos os documentos | Contradições entre arquitetura, testes e operação | Atualizar documentos dependentes após aprovação | Preliminar |

### 11.2. Dívida técnica prevista

| Item | Consequência | Tratamento proposto |
|---|---|---|
| Versão do .NET pendente de validação | Solução backend não pode ser criada definitivamente | Confirmar .NET 8 LTS antes da implementação |
| Ferramentas frontend pendentes | Guia de execução ainda possui placeholders | Definir após detalhar o frontend |
| Autenticação específica pendente | Segurança ainda não possui implementação técnica definida | Registrar decisão antes de criar login |
| Infraestrutura não confirmada | Visão de implantação permanece preliminar | Validar ambiente antes de implantar |
| Perfis sem matriz definitiva | Autorização inicial pode precisar de revisão | Documentar matriz e validar com setores |
| RG/CPF pendente | Modelo pode exigir ajuste futuro | Manter campo opcional e não utilizar sem aprovação |
| Campo “veículo” indefinido | Pode gerar modelagem inadequada | Validar antes de fixar tipo, modelo ou patrimônio |
| Eventos e mototáxis fora do núcleo | Entidades futuras podem ser necessárias | Criar somente após validação de prioridade |
| Contingência indefinida | Processo pode falhar em indisponibilidade | Criar procedimento antes da operação real |
| Integrações físicas futuras | Necessitam revisão arquitetural | Tratar como evolução independente |

---

## 12. Glossário

| Termo | Definição |
|---|---|
| ASP.NET Core | Framework utilizado para construir a API web do backend |
| Auditoria | Registro de ações relevantes realizadas no sistema, incluindo usuário, data, horário e alterações |
| Categoria de acesso | Classificação preliminar da situação de entrada ou saída de veículo |
| C# | Linguagem utilizada no backend |
| Clean Architecture | Organização arquitetural que separa domínio, aplicação, infraestrutura e interface |
| Condutor | Pessoa que conduz o veículo no acesso geral |
| Catraca | Equipamento físico de controle de passagem atualmente informado como sem motor, empenado e quebrado |
| Docker | Tecnologia de conteinerização planejada para desenvolvimento e implantação |
| Entity Framework Core | ORM utilizado para persistência e migrations no backend .NET |
| Entrada | Registro do início do acesso de um veículo ao campus |
| Formulário nº 01 | Controle de saída e entrada dos veículos do Campus Belo Jardim; referência para veículos institucionais |
| Formulário nº 02 | Controle geral de entrada e saída de veículos no Campus Belo Jardim |
| GitHub Actions | Plataforma de automação e CI/CD planejada para o projeto |
| Itinerário | Campo existente no Formulário nº 01; seu significado detalhado ainda precisa ser validado |
| Migrations | Alterações versionadas do esquema do banco de dados |
| Monólito modular | Aplicação única organizada em módulos internos bem separados |
| Motorista institucional | Pessoa relacionada à utilização de veículo institucional |
| MVP | Produto Mínimo Viável; menor conjunto de funcionalidades que atende ao fluxo principal validado |
| OCI | Oracle Cloud Infrastructure; plataforma prevista para hospedagem futura em VM Linux |
| Pessoa relacionada | Pessoa cadastrada por possuir vínculo direto com veículo ou operação veicular |
| PostgreSQL | Banco de dados relacional escolhido para o projeto |
| Placa | Identificação registrada nos Formulários nº 01 e nº 02; obrigatoriedade por categoria ainda pendente |
| Portaria | Local onde ocorre o controle inicial de entrada e saída |
| Porteiro | Profissional que realiza o preenchimento inicial dos registros na portaria |
| React | Biblioteca utilizada no frontend |
| Registro de acesso | Registro digital preliminar de entrada e saída de veículo |
| Setor de Segurança | Setor que comunica orientações, eventos, áreas e restrições à portaria |
| Setor de Transporte | Setor responsável por receber, conferir, arquivar e consultar registros relacionados ao processo |
| Saída | Registro do encerramento do acesso de veículo ao campus |
| SEGAI | Setor relacionado a discentes residentes e possível fluxo futuro de veículos de internos |
| TypeScript | Linguagem utilizada no frontend |
| Usuário | Pessoa autenticada que realiza operações no sistema |
| Veículo institucional | Veículo relacionado à operação do campus e controlado com motorista, quilometragem e itinerário |
| Vigilante | Profissional que assume continuidade do processo durante a troca de turno |
| Uso de veículo institucional | Registro preliminar da saída, retorno, motorista, quilometragem e itinerário de veículo institucional |
| VM | Máquina virtual utilizada para hospedar serviços na infraestrutura futura |

---

## 13. Status, validação e próximas etapas

**Documento:** Arquitetura de Software — arc42  
**Versão:** 0.2  
**Status:** Preliminar — pendente de validação pela equipe, pelos professores e pelos responsáveis pelo processo  
**Núcleo considerado:** Formulários nº 01 e nº 02  
**MVP:** Preliminar  
**Stack de aplicação:** React + TypeScript; ASP.NET Core Web API + C#; PostgreSQL; Entity Framework Core  
**Arquitetura:** Clean Architecture adaptada ao MVP; monólito modular  
**Infraestrutura e entrega:** Docker; Docker Compose; GitHub Actions; VM Linux na OCI  
**Versão do .NET:** .NET 8 LTS proposta, pendente de validação pelos professores  
**Modelo de Dados:** Versão 0.3, modelado preliminarmente  
**Implementação:** Não iniciada  
**Issue relacionada:** #9 — Definir arquitetura inicial  

### Principais alterações da versão 0.2

- Atualizada a arquitetura para refletir a decisão de stack tecnológica.
- Separadas as categorias stack de aplicação, arquitetura e infraestrutura.
- React e TypeScript registrados como tecnologias do frontend.
- ASP.NET Core Web API, C# e .NET 8 LTS registrados como direcionamento do backend.
- PostgreSQL registrado como banco de dados.
- Entity Framework Core registrado como ORM e ferramenta de migrations.
- Clean Architecture registrada como decisão arquitetural, não como tecnologia de stack.
- Monólito modular registrado como estilo arquitetural.
- Docker e Docker Compose registrados como infraestrutura de containerização.
- GitHub Actions registrado como ferramenta de CI/CD.
- VM Linux na OCI registrada como infraestrutura futura de implantação.
- Fluxos de execução atualizados com React, ASP.NET Core, Entity Framework Core e PostgreSQL.
- ADRs atualizados para registrar as decisões técnicas.
- Adicionada a pendência de validação do .NET 8 LTS pelos professores.
- Mantido o princípio de que nenhuma tecnologia representa uma funcionalidade implementada.

### Principais decisões documentadas

- Utilizar React e TypeScript no frontend.
- Utilizar ASP.NET Core Web API e C# no backend.
- Utilizar .NET 8 LTS como versão proposta do backend.
- Utilizar PostgreSQL como banco relacional.
- Utilizar Entity Framework Core para persistência e migrations.
- Utilizar Clean Architecture adaptada ao MVP.
- Utilizar monólito modular.
- Utilizar Docker e Docker Compose.
- Utilizar GitHub Actions para CI/CD.
- Utilizar VM Linux na OCI como infraestrutura futura.
- Não depender de catraca, câmera, sensor ou reconhecimento de placa no MVP.

### Pendências principais

- Validar o documento de arquitetura com os professores.
- Confirmar formalmente o uso do .NET 8 LTS.
- Confirmar os campos obrigatórios dos Formulários nº 01 e nº 02.
- Confirmar a necessidade de RG ou CPF.
- Confirmar o significado do campo “veículo”.
- Confirmar a obrigatoriedade da placa por categoria.
- Confirmar o significado de itinerário.
- Definir matriz de perfis e permissões.
- Definir autenticação e autorização.
- Definir ferramentas complementares do frontend.
- Definir proxy reverso, HTTPS, logs e monitoramento.
- Definir contingência em caso de falha de rede ou sistema.
- Confirmar infraestrutura da portaria.
- Definir ambiente de homologação.
- Definir a estratégia de PostgreSQL na OCI.
- Atualizar os documentos dependentes da decisão de stack.

### Próximas etapas

1. Validar o documento de arquitetura com os professores.
2. Confirmar formalmente o uso do .NET 8 LTS.
3. Atualizar o Guia de Execução, Configuração, Deploy e Operação.
4. Atualizar a Estratégia de Testes.
5. Revisar o Modelo de Dados conforme PostgreSQL e Entity Framework Core.
6. Atualizar o Status do Projeto.
7. Organizar o monorepo real.
8. Criar a solução backend somente após confirmar o .NET 8 LTS.
9. Configurar o PostgreSQL local.
10. Criar o primeiro Docker Compose.
11. Configurar lint, build e testes.
12. Criar a pipeline inicial.
13. Criar as primeiras issues técnicas.
14. Iniciar a implementação do primeiro incremento.

### Mensagem de commit sugerida

```text
docs: atualizar arquitetura com stack tecnologica v0.2
```

### Comentário sugerido para a Issue #9

```markdown
## Atualização

Foi revisado o documento **Arquitetura de Software — arc42, versão 0.2**.

A atualização incorporou a decisão preliminar de stack tecnológica:

- React + TypeScript no frontend.
- ASP.NET Core Web API com C# no backend.
- .NET 8 LTS como versão proposta, pendente de validação pelos professores.
- PostgreSQL como banco de dados.
- Entity Framework Core como ORM e ferramenta de migrations.
- Clean Architecture adaptada ao MVP.
- Monólito modular.
- Docker e Docker Compose.
- GitHub Actions.
- VM Linux na OCI como infraestrutura futura.

Também foram atualizados:

- Visão de contexto técnico.
- Estratégia da solução.
- Visão de blocos.
- Fluxos de execução.
- Visão de implantação.
- ADRs.
- Glossário.
- Riscos e dívida técnica.
- Status, validação e próximas etapas.

## Situação

A arquitetura permanece preliminar.

Ainda não foram implementados:

- Frontend.
- Backend.
- Banco de dados.
- Migrations.
- Containers.
- Pipeline.
- VM na OCI.
- Deploy.
- Monitoramento.

A definição do .NET 8 LTS ainda depende de validação pelos professores antes da criação da solução backend.
```