# Arquitetura de Software — arc42

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.3  
**Status:** Arquitetura atualizada após a estruturação inicial do monorepo; pendente de validação pelos professores e responsáveis pelo processo  
**Data de referência:** Agosto de 2026  
**Estrutura documental:** arc42 adaptado ao escopo do projeto  
**Issue relacionada:** #9 — Definir arquitetura inicial  
**Issue de implementação:** #16 — Estruturar monorepo inicial  
**Documentos relacionados:** MVP e Fluxo Digital v0.1; Requisitos e Backlog v0.3; Regras de Negócio v0.1; Modelo de Dados v0.3; Segurança e Privacidade v0.1; Estratégia de Testes v0.3; Decisão de Stack Tecnológica v0.3; Matriz de Ferramentas Técnicas v0.3  

---

## 1. Introdução e objetivos

### 1.1. Objetivo do documento

Este documento apresenta a arquitetura do sistema **Controle de Acesso de Veículos** do IFPE Campus Belo Jardim.

A arquitetura segue as doze seções principais do arc42, adaptadas ao escopo do projeto. A seção 13 possui finalidade administrativa e registra status, validação e próximas etapas.

O objetivo é orientar decisões de estrutura, componentes, segurança, dados, testes, implantação e evolução, considerando a stack tecnológica definida e o estado real da implementação.

A arquitetura não representa um sistema completo. A estrutura inicial do monorepo foi criada, mas as funcionalidades de negócio, a integração efetiva com PostgreSQL, a autenticação e as telas funcionais ainda serão implementadas.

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
| Vigilante | Dar continuidade ao processo durante a troca de turno e apoiar registros operacionais | Informado |
| Setor de Transporte | Conferir registros, consultar histórico e apoiar autorizações | Confirmado em reunião |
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
| Setor de Transporte | Consulta, confere e corrige registros conforme permissão | Preliminar |
| Setor de Segurança | Pode fornecer informações externas sobre eventos e restrições | Informado |
| SEGAI | Pode participar de fluxo futuro relacionado a residentes | Informado |
| Administrador | Gerencia contas, perfis e parâmetros técnicos | Proposta |

### 3.3. Contexto técnico

```mermaid
flowchart LR
    Usuario[Usuário autenticado]
    Navegador[Navegador web]
    Frontend[Frontend React + TypeScript]
    Backend[Backend ASP.NET Core Web API]
    Banco[(PostgreSQL)]
    Backup[Rotina de backup futura]
    OCI[VM Linux na OCI]

    Usuario --> Navegador
    Navegador --> Frontend
    Frontend -->|HTTP/HTTPS futuro| Backend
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
- VM Linux na OCI em etapa futura.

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

A estrutura inicial do backend já foi criada com os projetos `API`, `Application`, `Domain` e `Infrastructure`. A estrutura interna detalhada do frontend será criada em issue específica.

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
| Entity Framework Core | Organiza persistência e migrations | Confirmado; configuração pendente |
| Autenticação por conta de usuário | Permite rastrear o responsável por cada operação | Proposta |
| Autorização por perfil | Restringe operações conforme função | Proposta |
| Auditoria de operações relevantes | Preserva histórico de criação, correção e encerramento | Proposta |
| Exclusão lógica | Preserva rastreabilidade de cadastros e registros | Proposta |
| Docker e Docker Compose | Permitem ambientes reproduzíveis | Estrutura inicial criada |
| GitHub Actions | Automatiza qualidade e entrega | Implementado e validado |
| VM Linux na OCI | Permite implantação futura | Confirmada; não implementada |
| Contingência documentada | Evita dependência absoluta da rede ou automação física | Pendente |

### 4.4. Decisões ainda não tomadas

A arquitetura ainda não define:

- Biblioteca definitiva de componentes frontend.
- Cliente HTTP do frontend.
- Gerenciamento de estado do frontend.
- Biblioteca específica de autenticação.
- Estratégia final de sessão ou token.
- Proxy reverso.
- Ferramentas de logs, métricas e traces.
- Estratégia final de backup.
- Topologia definitiva da OCI.
- Ambiente de homologação.
- Domínio.
- Certificado HTTPS.
- Configuração final do banco em produção.

---

## 5. Visão de blocos

### 5.1. Visão geral

```mermaid
flowchart TB
    UI[Interface Web<br/>React + TypeScript + Vite]
    API[API<br/>ASP.NET Core Web API]
    Auth[Autenticação e Autorização futuras]
    Access[Serviço de Registros de Acesso]
    Institutional[Serviço de Veículos Institucionais]
    People[Serviço de Pessoas e Veículos]
    Query[Serviço de Consultas e Conferência]
    Audit[Serviço de Auditoria]
    Repositories[Repositórios]
    EF[Entity Framework Core futuro]
    Database[(PostgreSQL futuro)]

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

**Estado atual:** estrutura inicial criada; arquitetura interna detalhada pendente.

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

**Estado atual:** projeto API criado e compilado; endpoints de negócio ainda não implementados.

**Responsabilidades previstas:**

- Expor operações da aplicação.
- Validar usuário autenticado.
- Encaminhar operações aos serviços de negócio.
- Validar permissões do perfil.
- Tratar erros de aplicação.
- Garantir que ações relevantes gerem auditoria.

### 5.4. Serviço de autenticação e autorização

**Responsabilidade:** controlar identidade e permissões dos usuários.

**Estado atual:** ainda não implementado.

**Responsabilidades previstas:**

- Validar credenciais.
- Criar sessão ou token de acesso.
- Verificar se o usuário está ativo.
- Verificar perfil e permissões.
- Associar o usuário autenticado às operações.
- Impedir acesso a funções não autorizadas.

### 5.5. Serviço de pessoas e veículos

**Responsabilidade:** manter cadastros de pessoas e veículos ligados ao fluxo veicular.

**Estado atual:** ainda não implementado.

**Responsabilidades previstas:**

- Cadastrar e localizar pessoa relacionada.
- Cadastrar e localizar veículo.
- Associar pessoa e veículo.
- Manter situação ativa ou inativa.
- Evitar coleta de dados sem finalidade aprovada.
- Permitir consulta por placa ou outras informações validadas.

### 5.6. Serviço de registros de acesso

**Responsabilidade:** controlar entradas, saídas, acessos abertos e situações relacionadas ao fluxo geral de veículos.

**Estado atual:** ainda não implementado.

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

**Estado atual:** ainda não implementado.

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

**Estado atual:** ainda não implementado.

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

**Estado atual:** ainda não implementado.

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

**Estado atual:** projeto Infrastructure criado; EF Core, `DbContext`, repositórios e migrations ainda não configurados.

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

**Estado atual:** definido; não integrado à aplicação.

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

Fluxo arquitetural previsto:

```text
1. Porteiro ou vigilante inicia o registro na interface.
2. React envia os dados à API.
3. A API valida usuário e permissão.
4. A camada Application valida os dados de entrada.
5. O serviço de acesso cria o registro aberto.
6. Infrastructure persiste os dados no PostgreSQL por meio do EF Core.
7. A auditoria registra a criação, quando essa regra for implementada.
8. A API retorna a confirmação à interface.
```

**Estado:** fluxo documentado; não implementado.

### 6.2. Registro de saída geral

```text
1. Usuário autorizado localiza um acesso aberto.
2. A interface solicita os registros à API.
3. A API valida permissões.
4. A camada de aplicação localiza o registro aberto.
5. O usuário confirma a saída.
6. O serviço atualiza data, horário e status.
7. A auditoria registra o encerramento, quando implementada.
8. A API retorna a confirmação.
```

**Estado:** fluxo documentado; não implementado.

### 6.3. Saída e retorno de veículo institucional

```text
1. Usuário autorizado informa veículo, motorista, quilometragem e itinerário.
2. A API valida e registra a saída institucional.
3. A persistência salva a viagem em uso.
4. Usuário autorizado localiza o veículo em uso.
5. Informa retorno e quilometragem de entrada.
6. A aplicação valida a quilometragem.
7. A persistência encerra a viagem.
8. A auditoria registra as operações, quando implementada.
```

**Estado:** fluxo documentado; não implementado.

### 6.4. Consulta e conferência

```text
1. Usuário autenticado acessa a área de consulta.
2. React solicita dados à API.
3. A API verifica permissões.
4. A camada Application aplica filtros autorizados.
5. O EF Core consulta o PostgreSQL, quando integrado.
6. A API retorna somente dados permitidos.
7. O sistema apresenta os resultados.
8. O Setor de Transporte realiza conferência conforme permissão aprovada.
```

**Estado:** fluxo documentado; não implementado.

### 6.5. Correção rastreável

```text
1. Usuário autorizado localiza o registro.
2. A API verifica permissão de correção.
3. O usuário seleciona o campo e informa justificativa.
4. A Application preserva o valor anterior.
5. O novo valor é validado.
6. Infrastructure atualiza o registro.
7. A auditoria registra usuário, data, motivo, valor anterior e novo valor.
```

**Estado:** fluxo documentado; não implementado.

### 6.6. Contingência

O comportamento definitivo em caso de indisponibilidade ainda não foi aprovado.

Proposta preliminar:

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

**Situação:** Pendente.

---

## 7. Visão de implantação

### 7.1. Cenário preliminar

```mermaid
flowchart TB
    Portaria[Computador ou tablet da portaria]
    Transporte[Computador do Setor de Transporte]
    Admin[Dispositivo administrativo]
    Rede[Rede institucional ou internet]
    OCI[VM Linux na OCI futura]
    Proxy[Proxy reverso futuro]
    Frontend[Container frontend futuro]
    Backend[Container backend futuro]
    Banco[(PostgreSQL futuro)]
    Backup[Backup futuro]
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
| Dispositivo da portaria | Acesso à interface | Pendente de confirmação |
| Dispositivo do Setor de Transporte | Consulta e conferência | Pendente de confirmação |
| Rede | Comunicação com o sistema | Pendente de confirmação |
| VM Linux na OCI | Hospedar a aplicação futura | Direcionamento confirmado; não implementado |
| Proxy reverso | Encaminhar requisições e suportar HTTPS | Pendente |
| Container frontend | Executar aplicação React | Dockerfile inicial criado; validação pendente |
| Container backend | Executar aplicação ASP.NET Core | Dockerfile inicial criado; validação pendente |
| PostgreSQL | Persistir dados | Direcionamento confirmado; não integrado |
| Backup | Preservar dados e apoiar recuperação | Proposta |
| Observabilidade | Coletar logs, métricas e traces | Futuro |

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
- A implantação futura deverá utilizar Linux e considerar OCI.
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

A biblioteca específica, o mecanismo de sessão ou token e a política de senha ainda serão definidos.

**Situação:** Proposta e não implementada.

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

A API deverá tratar erros de forma padronizada conforme decisão futura da equipe.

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

A solução deverá prever registros técnicos de erro e operação.

Métricas, traces, centralização de logs e alertas técnicos são necessários para implantação e monitoramento, mas a ferramenta específica ainda não foi definida.

### 8.9. Backup e recuperação

O sistema deverá possuir estratégia de backup e recuperação proporcional à infraestrutura escolhida.

Periodicidade, retenção, armazenamento e testes de recuperação ainda precisam ser definidos.

### 8.10. Retenção de dados

O prazo de retenção digital deverá ser definido formalmente pela instituição antes da implantação definitiva.

### 8.11. Contingência

O sistema deverá prever procedimentos para indisponibilidade de rede, dispositivo, aplicação ou banco.

O procedimento operacional oficial ainda precisa ser validado com a portaria e o Setor de Transporte.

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

**Situação:** Estrutura inicial implementada no backend; funcionalidades ainda não implementadas.

**Consequências:** Exige disciplina na separação entre camadas e deve evitar complexidade artificial, como CQRS ou microserviços sem necessidade.

### ADR-003 — Utilizar PostgreSQL e Entity Framework Core

**Status:** Confirmada como direcionamento técnico.

**Contexto:** O sistema possui entidades e relações entre pessoas, veículos, registros, viagens, usuários, perfis e auditoria.

**Decisão:** Utilizar PostgreSQL como banco relacional e Entity Framework Core como ORM e ferramenta de migrations.

**Situação:** PostgreSQL foi definido; EF Core e integração ainda não foram configurados.

### ADR-004 — Utilizar ASP.NET Core Web API com C# e .NET 10

**Status:** Confirmada pela equipe.

**Contexto:** O backend foi criado com .NET 10 e `net10.0`, considerando a experiência da equipe e a compatibilidade com Docker, Linux, PostgreSQL e OCI.

**Decisão:** Utilizar ASP.NET Core Web API com C# e .NET 10.

**Situação:** Estrutura criada, compilada e validada localmente.

**Consequências:** Os projetos, pacotes e imagens Docker deverão permanecer compatíveis com `net10.0`.

### ADR-005 — Registrar operações com usuário autenticado e auditoria

**Status:** Proposta.

**Contexto:** Formulários físicos dificultam rastrear correções e alterações.

**Decisão:** Registrar o usuário autenticado nas operações relevantes e manter auditoria para criação, alteração, correção e encerramento.

**Situação:** Ainda não implementada.

### ADR-006 — Manter fluxo institucional separado do acesso geral

**Status:** Preliminar.

**Contexto:** O Formulário nº 01 possui campos próprios de motorista, quilometragem, horários e itinerário, enquanto o Formulário nº 02 representa o fluxo geral.

**Decisão:** Modelar o fluxo institucional separadamente, com vínculo opcional ao registro geral.

**Pendências:** Confirmar o significado de “veículo”, itinerário e a relação entre os dois fluxos.

### ADR-007 — Não tornar RG ou CPF obrigatório antes da validação

**Status:** Proposta de privacidade.

**Decisão:** Não exigir RG ou CPF no MVP até que necessidade, finalidade, acesso e retenção sejam validados.

### ADR-008 — Não depender de catraca, câmera ou reconhecimento de placa no MVP

**Status:** Confirmado como direcionamento de escopo.

**Decisão:** O MVP deverá operar independentemente de catraca, câmera, sensor ou reconhecimento automático de placas.

---

## 10. Requisitos de qualidade

### 10.1. Usabilidade

- A interface deverá reduzir passos no registro de entrada e saída.
- Usuários deverão localizar registros por placa, veículo ou filtros aprovados.
- A troca de turno deverá permitir visualizar registros abertos.
- Mensagens de validação deverão ser claras.

**Situação:** Requisitos preliminares; interface funcional ainda não implementada.

### 10.2. Segurança

- Usuários não autenticados deverão ser impedidos de acessar operações internas.
- Permissões deverão ser verificadas no backend.
- Senhas deverão ser armazenadas somente como hash.
- Dados pessoais deverão ser protegidos e minimizados.

**Situação:** Requisitos documentados; implementação pendente.

### 10.3. Rastreabilidade

- Registros deverão associar usuário, data e horário.
- Correções deverão preservar valores anteriores e motivo.
- Operações relevantes deverão ser auditáveis.

**Situação:** Proposta; implementação pendente.

### 10.4. Desempenho

Metas numéricas dependem do levantamento de volume, dispositivos e infraestrutura.

- Busca por placa deverá responder em tempo adequado para atendimento.
- Consultas históricas deverão substituir buscas manuais em papel.
- O sistema deverá manter estabilidade conforme o volume medido.

**Situação:** Pendente de medição.

### 10.5. Disponibilidade e contingência

- A rede indisponível deverá acionar procedimento aprovado.
- A aplicação indisponível deverá permitir registro temporário conforme regra institucional.
- A catraca indisponível não deverá impedir o uso do sistema.
- A recuperação de dados deverá depender de backup validado.

**Situação:** Parcialmente documentada; procedimento oficial pendente.

### 10.6. Manutenibilidade

- Regras de negócio deverão ficar concentradas na camada adequada.
- O frontend e o backend deverão manter contratos claros.
- Pull Requests deverão ser utilizados para alterações na branch principal.
- Lint e build deverão permanecer automatizados na CI.

**Situação:** Estrutura inicial e CI implementadas; funcionalidades pendentes.

### 10.7. Privacidade

- Dados sem finalidade aprovada não deverão ser coletados.
- Documentos pessoais deverão ter acesso restrito e auditável.
- Exportações deverão depender de autorização.
- Retenção e descarte deverão seguir política institucional.

**Situação:** Requisitos preliminares; política definitiva pendente.

---

## 11. Riscos e dívida técnica

### 11.1. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Regras institucionais não formalizadas | Implementação de comportamento incorreto | Validar antes de codificar regras pendentes |
| MVP crescer com eventos, mototáxis e residentes | Atraso e complexidade excessiva | Manter esses fluxos como condicionais |
| Infraestrutura da portaria desconhecida | Dificuldade de implantação | Levantar dispositivos, rede e disponibilidade |
| Dependência de rede | Interrupção do registro digital | Definir contingência com os responsáveis |
| Catraca quebrada | Expectativa de automação incorreta | Não depender de integração física no MVP |
| Dados pessoais sem finalidade validada | Risco de privacidade | Não exigir RG/CPF até validação |
| Permissões indefinidas | Acesso indevido ou bloqueio operacional | Validar matriz de perfis |
| Volume de acessos não medido | Metas de desempenho inadequadas | Levantar horários e volume de pico |
| Docker Compose não validado integrado | Ambiente local inconsistente | Criar issue específica de validação |
| EF Core ainda não configurado | Persistência não implementada | Criar issue de integração PostgreSQL |
| Testes de negócio ainda inexistentes | Regressões não detectadas | Criar projetos e estratégia de testes |

### 11.2. Dívida técnica prevista

| Item | Consequência | Tratamento proposto |
|---|---|---|
| Arquitetura interna do frontend ainda não detalhada | Código pode crescer sem convenção | Criar issue de arquitetura frontend |
| Autenticação específica pendente | Segurança sem implementação técnica definida | Registrar decisão antes do login |
| Infraestrutura não confirmada | Implantação permanece preliminar | Validar ambiente antes do deploy |
| Perfis sem matriz definitiva | Autorização pode precisar de revisão | Documentar matriz e validar com setores |
| RG/CPF pendente | Modelo pode exigir ajuste futuro | Não utilizar sem aprovação |
| Contingência indefinida | Processo pode falhar em indisponibilidade | Criar procedimento com a portaria |
| Testes automatizados de negócio inexistentes | CI valida estrutura, não regras de negócio | Criar testes por incremento |
| Cobertura não medida | Qualidade não possui métrica quantitativa | Configurar ferramenta futuramente |

---

## 12. Glossário

| Termo | Definição |
|---|---|
| ASP.NET Core | Framework utilizado para construir a API web do backend |
| Auditoria | Registro de ações relevantes realizadas no sistema |
| C# | Linguagem utilizada no backend |
| Clean Architecture | Organização que separa domínio, aplicação, infraestrutura e interface |
| Docker | Tecnologia de conteinerização utilizada na estrutura inicial |
| Entity Framework Core | ORM previsto para persistência e migrations no backend .NET |
| GitHub Actions | Plataforma de automação utilizada nos workflows de CI |
| Migrations | Alterações versionadas do esquema do banco |
| Monólito modular | Aplicação única organizada em módulos internos separados |
| MVP | Produto Mínimo Viável |
| OCI | Oracle Cloud Infrastructure, prevista para hospedagem futura |
| PostgreSQL | Banco de dados relacional escolhido para o projeto |
| React | Biblioteca utilizada no frontend |
| Registro de acesso | Registro digital de entrada e saída de veículo |
| Tailwind CSS | Ferramenta de estilização utilizada no frontend |
| TypeScript | Linguagem utilizada no frontend |
| Usuário | Pessoa autenticada que realiza operações no sistema |
| Veículo institucional | Veículo relacionado à operação do campus |
| Vite | Ferramenta de desenvolvimento e build do frontend |

---

## 13. Status, validação e próximas etapas

**Documento:** Arquitetura de Software — arc42  
**Versão:** 0.3  
**Status:** Arquitetura atualizada após a estruturação inicial do monorepo; pendente de validação pelos professores e responsáveis pelo processo  
**Núcleo considerado:** Formulários nº 01 e nº 02  
**MVP:** Preliminar  
**Stack:** React + TypeScript + Vite + Tailwind CSS 4; ASP.NET Core Web API + C# + .NET 10; PostgreSQL; Entity Framework Core previsto  
**Arquitetura:** Clean Architecture adaptada ao MVP; monólito modular  
**Infraestrutura:** Docker; Docker Compose; GitHub Actions; VM Linux futura na OCI  
**Implementação:** Estrutura inicial do monorepo criada; funcionalidades de negócio ainda não implementadas  
**Issue relacionada:** #9 — Definir arquitetura inicial  
**Issue de implementação:** #16 — Estruturar monorepo inicial  

### Estado por componente

| Componente | Situação |
|---|---|
| Monorepo | Criado e integrado à `main` |
| Backend | Projetos iniciais criados e compilados |
| Frontend | React, TypeScript, Vite e Tailwind CSS 4 configurados e compilados |
| PostgreSQL | Definido; ainda não integrado |
| Entity Framework Core | Definido; ainda não configurado |
| Dockerfiles | Criados; validação integrada pendente |
| Docker Compose | Criado; validação integrada pendente |
| GitHub Actions | Criado e validado com checks aprovados |
| Testes de negócio | Ainda não implementados |
| Autenticação | Ainda não implementada |
| Auditoria | Ainda não implementada |
| Deploy | Ainda não realizado |

### Principais alterações da versão 0.3

- Atualizado o status de arquitetura proposta para arquitetura parcialmente implementada.
- Registrado o resultado da Issue #16.
- Substituído o direcionamento de .NET 8 por .NET 10 e `net10.0`.
- Registrado o formato `.slnx` da solução backend.
- Registrados React, TypeScript, Vite e Tailwind CSS 4 no frontend.
- Registrada a configuração de Tailwind por meio do plugin `@tailwindcss/vite`.
- Atualizada a estrutura real do monorepo.
- Registrados Dockerfiles e Docker Compose iniciais.
- Registrados os workflows reais de GitHub Actions.
- Registrada a validação local de lint e build do frontend.
- Registrada a validação local de restore, build e teste do backend.
- Mantidas como pendentes as funcionalidades de negócio, PostgreSQL integrado, EF Core, autenticação, auditoria e testes de negócio.

### Pendências principais

- Validar o documento com os professores e responsáveis pelo processo.
- Confirmar campos obrigatórios dos Formulários nº 01 e nº 02.
- Confirmar necessidade de RG ou CPF.
- Confirmar significado do campo “veículo”.
- Confirmar obrigatoriedade da placa por categoria.
- Confirmar significado de itinerário.
- Definir matriz de perfis e permissões.
- Definir autenticação e autorização.
- Definir arquitetura interna do frontend.
- Definir cliente HTTP e bibliotecas complementares.
- Configurar Entity Framework Core e PostgreSQL.
- Criar migrations.
- Criar projetos de testes.
- Validar Docker Compose integrado.
- Definir proxy reverso, HTTPS, logs e monitoramento.
- Definir contingência em caso de falha de rede ou sistema.
- Confirmar infraestrutura da portaria.
- Definir ambiente de homologação e estratégia de deploy.