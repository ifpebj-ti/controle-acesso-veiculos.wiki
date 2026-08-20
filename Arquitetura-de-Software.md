# Arquitetura de Software — arc42

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.1  
**Status:** Preliminar — pendente de validação pela equipe, pelos professores e pelos responsáveis pelo processo  
**Data de referência:** Agosto de 2026  
**Estrutura documental:** arc42 adaptado ao escopo do projeto  

---

## 1. Introdução e objetivos

### 1.1. Objetivo do documento

Este documento apresenta a arquitetura preliminar do sistema **Controle de Acesso de Veículos** do IFPE Campus Belo Jardim.

A arquitetura foi organizada segundo as doze seções do arc42 e adaptada ao estágio atual do projeto. Seu objetivo é orientar decisões de estrutura, componentes, segurança, dados, testes, implantação e evolução, sem antecipar uma stack definitiva ou decisões institucionais ainda pendentes.

O documento utiliza como base:

- Processo Atual da Portaria — versão 0.4.
- Visão do Projeto — versão 0.2.
- Requisitos e Backlog — versão 0.3.
- Regras de Negócio — versão 0.1.
- Modelo de Dados — versão 0.3.
- Feedback mais recente do cliente e participantes da apresentação.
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

O sistema não deve simplesmente transformar todas as planilhas em telas. Cada campo e etapa deve ser avaliado conforme sua finalidade, necessidade, impacto no atendimento e necessidade de consulta futura.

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

O MVP arquiteturalmente deve suportar:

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
| Stack definitiva ainda não foi escolhida | A arquitetura deve ser independente de linguagem e framework | Confirmado |
| Projeto exige documentação, testes, segurança e CI/CD | A solução deve prever estrutura compatível com essas práticas | Confirmado em documento da disciplina |
| Branch principal é protegida | Alterações devem chegar à `main` apenas por Pull Request | Confirmado em documento da disciplina |
| Repositório utiliza GitHub, Wiki e Project | Documentação e rastreabilidade devem ser mantidas nesses ambientes | Confirmado em documento da disciplina |
| Aplicação deve ser conteinerizada em etapa futura | A arquitetura deve permitir empacotamento em container, sem implementá-lo agora | Confirmado em documento da disciplina |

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
    Banco[(Banco de dados relacional)]
    Backup[Rotina de backup]
    Monitoramento[Logs e monitoramento futuros]

    Usuario --> Navegador
    Navegador -->|HTTPS, quando implantado| Aplicacao
    Aplicacao --> Banco
    Banco --> Backup
    Aplicacao -.-> Monitoramento
```

### 3.4. Dentro do MVP

- Interface web para usuários autorizados.
- Fluxo de entrada e saída geral de veículos.
- Fluxo de saída e retorno de veículos institucionais.
- Consultas operacionais e históricas básicas.
- Autenticação e perfis básicos.
- Registro de usuário responsável.
- Correção com justificativa e auditoria.
- Persistência de dados em banco relacional.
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

A proposta é construir uma aplicação web com arquitetura em camadas e responsabilidades separadas.

A solução deve permitir que usuários autorizados realizem operações por navegador, enquanto as regras de negócio, validações, autorização e auditoria sejam tratadas na camada de aplicação. Os dados devem ser persistidos em banco relacional, adequado ao relacionamento entre pessoas, veículos, acessos, viagens institucionais, usuários e histórico de alterações.

```text
Interface Web
    ↓
API ou Camada de Aplicação
    ↓
Serviços e Regras de Negócio
    ↓
Repositórios ou Camada de Persistência
    ↓
Banco de Dados Relacional
```

### 4.2. Justificativa

A arquitetura em camadas é recomendada porque:

- Separa interface, regras de negócio e persistência.
- Facilita testes por componente.
- Permite que regras de negócio sejam alteradas após validação sem reescrever a interface.
- Ajuda a controlar autorização e auditoria em pontos centralizados.
- Favorece manutenção e evolução futura.
- É compatível com uma aplicação web simples e com a futura conteinerização.
- Não depende de uma tecnologia específica nesta etapa.

### 4.3. Estratégias adotadas

| Estratégia | Motivo | Classificação |
|---|---|---|
| Aplicação web | Permite acesso centralizado por navegador em computador ou tablet | Proposta |
| Arquitetura em camadas | Separa responsabilidades e facilita testes e manutenção | Proposta |
| Banco relacional | Adequado para relações entre pessoas, veículos, registros, usuários e auditoria | Proposta |
| Autenticação por conta de usuário | Substitui identificação manual repetida por registro autenticado | Proposta |
| Autorização por perfil | Restringe operações conforme papel operacional | Proposta |
| Auditoria de operações relevantes | Preserva histórico de criação, correção e encerramento | Proposta |
| Exclusão lógica | Preserva rastreabilidade de cadastros e registros históricos | Proposta |
| Contingência documentada | Evita dependência absoluta de rede ou automação física | Pendente |

### 4.4. Decisões não tomadas

A arquitetura não define ainda:

- Linguagem de programação.
- Framework backend.
- Framework frontend.
- Banco de dados específico.
- Serviço de hospedagem.
- Provedor de nuvem.
- Ferramenta de autenticação específica.
- Serviço de logs, métricas e traces.
- Mecanismo técnico de backup.
- Tecnologia de container.
- Estratégia de implantação final.

Essas decisões dependem da discussão da equipe, dos professores, da infraestrutura disponível e dos requisitos aprovados.

---

## 5. Visão de blocos

### 5.1. Visão geral

```mermaid
flowchart TB
    UI[Interface Web]
    API[API ou Camada de Aplicação]
    Auth[Autenticação e Autorização]
    Access[Serviço de Registros de Acesso]
    Institutional[Serviço de Veículos Institucionais]
    People[Serviço de Pessoas e Veículos]
    Query[Serviço de Consultas e Conferência]
    Audit[Serviço de Auditoria]
    Repositories[Repositórios ou Persistência]
    Database[(Banco de Dados Relacional)]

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

    Repositories --> Database
```

### 5.2. Interface Web

**Responsabilidade:** apresentar telas e fluxos para usuários autenticados, coletar dados, exibir validações e permitir consultas conforme o perfil.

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

**Classificação:** Proposta.

### 5.3. API ou Camada de Aplicação

**Responsabilidade:** receber requisições da interface, validar autorização, coordenar casos de uso, aplicar regras de negócio e retornar resultados.

**Principais responsabilidades:**

- Expor operações da aplicação.
- Validar usuário autenticado.
- Encaminhar operações aos serviços de negócio.
- Validar permissões do perfil.
- Tratar erros de aplicação.
- Garantir que ações relevantes gerem auditoria.

**Classificação:** Proposta.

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

**Principais responsabilidades:**

- Operações de leitura e escrita.
- Respeito às chaves, restrições e relacionamentos.
- Suporte a transações quando uma operação envolver vários registros.
- Aplicação de exclusão lógica, quando definida.
- Suporte a consultas filtradas e paginadas, quando necessário.

**Classificação:** Proposta.

### 5.11. Banco de dados relacional

**Responsabilidade:** armazenar registros operacionais, cadastros, relacionamentos, perfis e auditoria.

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

**Classificação:** Proposta de persistência baseada no Modelo de Dados v0.3.

---

## 6. Visão de execução

### 6.1. Registro de entrada geral

```mermaid
sequenceDiagram
    actor Operador as Porteiro ou Vigilante
    participant UI as Interface Web
    participant App as Camada de Aplicação
    participant Auth as Autorização
    participant Access as Serviço de Acesso
    participant Audit as Auditoria
    participant DB as Banco de Dados

    Operador->>UI: Inicia registro de entrada
    UI->>App: Envia dados da entrada
    App->>Auth: Valida usuário e permissão
    Auth-->>App: Usuário autorizado
    App->>Access: Registra entrada
    Access->>DB: Localiza ou grava pessoa e veículo
    Access->>DB: Cria RegistroAcesso aberto
    Access->>Audit: Registra criação
    Audit->>DB: Salva auditoria
    App-->>UI: Confirmação do registro
```

**Resultado esperado:**

- O acesso fica registrado com data, horário, veículo, condutor, objetivo, categoria e usuário responsável.
- O registro permanece aberto até a saída, salvo fluxo excepcional validado.
- O sistema deve aplicar somente os campos obrigatórios aprovados para a categoria.

**Classificação:** Proposta baseada no MVP.

### 6.2. Registro de saída geral

```mermaid
sequenceDiagram
    actor Operador as Porteiro ou Vigilante
    participant UI as Interface Web
    participant App as Camada de Aplicação
    participant Auth as Autorização
    participant Access as Serviço de Acesso
    participant Audit as Auditoria
    participant DB as Banco de Dados

    Operador->>UI: Localiza acesso aberto
    UI->>App: Solicita registros por placa ou veículo
    App->>Auth: Valida usuário e permissão
    Auth-->>App: Usuário autorizado
    App->>Access: Localiza registro aberto
    Access->>DB: Consulta RegistroAcesso
    DB-->>Access: Registro encontrado
    Operador->>UI: Confirma saída
    UI->>App: Envia encerramento
    App->>Access: Registra data, hora e status de saída
    Access->>DB: Atualiza RegistroAcesso
    Access->>Audit: Registra encerramento
    Audit->>DB: Salva auditoria
    App-->>UI: Confirma saída registrada
```

**Resultado esperado:**

- A saída encerra o acesso aberto.
- O usuário responsável pela saída é rastreável.
- Uma saída duplicada deve ser impedida ou sinalizada.
- Caso não exista entrada correspondente, o comportamento deve seguir procedimento ainda pendente de validação.

**Classificação:** Proposta baseada no MVP.

### 6.3. Saída e retorno de veículo institucional

```mermaid
sequenceDiagram
    actor Operador as Usuário autorizado
    participant UI as Interface Web
    participant App as Camada de Aplicação
    participant Institutional as Serviço Institucional
    participant Audit as Auditoria
    participant DB as Banco de Dados

    Operador->>UI: Inicia saída institucional
    UI->>App: Envia veículo, motorista, km e itinerário
    App->>Institutional: Valida e registra saída
    Institutional->>DB: Cria UsoVeiculoInstitucional em uso
    Institutional->>Audit: Registra saída
    Audit->>DB: Salva auditoria
    App-->>UI: Confirma saída

    Operador->>UI: Localiza veículo em uso
    UI->>App: Envia retorno com km e horário
    App->>Institutional: Registra retorno
    Institutional->>Institutional: Valida quilometragem
    Institutional->>DB: Atualiza viagem como concluída
    Institutional->>Audit: Registra retorno
    Audit->>DB: Salva auditoria
    App-->>UI: Confirma retorno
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
2. Sistema verifica permissões.
3. Usuário informa filtro por placa, veículo, condutor, motorista ou período.
4. Sistema consulta registros permitidos ao perfil.
5. Sistema apresenta dados necessários à finalidade da consulta.
6. Setor de Transporte pode realizar conferência conforme permissão aprovada.
7. Operações relevantes de conferência poderão ser auditadas, se essa regra for aprovada.
```

**Classificação:** Proposta baseada no MVP.

### 6.5. Correção rastreável

```text
1. Usuário autorizado localiza o registro.
2. Sistema verifica se o perfil possui permissão para correção.
3. Usuário seleciona o campo a corrigir.
4. Sistema solicita justificativa.
5. Usuário informa novo valor.
6. Sistema preserva valor anterior.
7. Sistema atualiza o registro.
8. Sistema registra usuário, data, horário, motivo, valor anterior e novo valor na auditoria.
9. Registro corrigido permanece disponível para conferência.
```

**Classificação:** Proposta de implementação baseada nas regras de negócio.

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
    Servidor[Servidor da aplicação]
    Banco[(Banco de dados)]
    Backup[Backup]
    Observabilidade[Logs, métricas e traces futuros]

    Portaria --> Rede
    Transporte --> Rede
    Admin --> Rede
    Rede --> Servidor
    Servidor --> Banco
    Banco --> Backup
    Servidor -.-> Observabilidade
```

### 7.2. Componentes de implantação

| Componente | Responsabilidade | Situação |
|---|---|---|
| Dispositivo da portaria | Acesso à interface do sistema | Pendente de confirmação |
| Dispositivo do Setor de Transporte | Consulta, conferência e correções autorizadas | Pendente de confirmação |
| Rede institucional ou internet | Comunicação com o sistema | Pendente de confirmação |
| Servidor de aplicação | Executar interface e/ou API, conforme arquitetura futura | Proposta |
| Banco de dados relacional | Persistir dados operacionais e auditoria | Proposta |
| Backup | Preservar dados e apoiar recuperação | Proposta |
| Observabilidade | Coletar logs, métricas e traces em etapa posterior | Futuro |

### 7.3. Premissas de implantação

- A solução deve poder ser acessada por navegador.
- A infraestrutura definitiva ainda precisa ser confirmada.
- A escolha entre servidor local, VM institucional ou nuvem pública não foi definida.
- A implantação deve seguir práticas de segurança, backups e controle de acesso.
- O funcionamento inicial não deve depender de catraca, câmera ou sensor.
- A aplicação deverá ser compatível com conteinerização futura, conforme exigências da disciplina.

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

A senha deve ser armazenada somente como hash. A escolha do algoritmo, mecanismo de sessão ou token e política de senha será definida após a escolha da stack.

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

Exemplos:

- “Não foi localizado um acesso aberto para esta placa.”
- “Você não possui permissão para corrigir este registro.”
- “A quilometragem de entrada não pode ser inferior à quilometragem de saída.”
- “Informe o motivo da correção.”

Erros técnicos devem ser registrados em logs conforme arquitetura futura.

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
- Definir tecnologia de interface e backend.

### ADR-002 — Adotar arquitetura em camadas

**Status:** Proposta.

**Contexto:** O projeto possui regras de negócio, perfis, validações, consultas e auditoria que não devem ficar misturados com telas ou detalhes de banco de dados.

**Decisão:** Organizar a solução em camadas de interface, aplicação, domínio ou regras de negócio e persistência.

**Benefícios:**

- Separação de responsabilidades.
- Melhor testabilidade.
- Menor acoplamento com interface e banco.
- Facilidade para evolução de regras após validação.
- Organização adequada para manutenção.

**Consequências:**

- Exige disciplina na separação entre camadas.
- Pode introduzir mais arquivos e abstrações do que uma aplicação sem organização.
- Deve ser adaptada ao porte do projeto, sem complexidade artificial.

**Pendências:**

- Definir convenção de pastas e projetos após a escolha da stack.
- Validar o nível de separação adequado para a equipe.

### ADR-003 — Utilizar banco de dados relacional

**Status:** Proposta.

**Contexto:** O sistema possui entidades e relações consistentes entre pessoas, veículos, registros de acesso, viagens institucionais, usuários, perfis e auditoria.

**Decisão:** Utilizar banco de dados relacional para persistência operacional.

**Benefícios:**

- Suporte a chaves estrangeiras e integridade referencial.
- Consultas por período, veículo, placa, condutor e motorista.
- Transações para operações compostas.
- Adequação ao modelo de dados atual.
- Facilidade de rastreabilidade entre entidades relacionadas.

**Consequências:**

- Exige modelagem e migrações consistentes.
- Regras de integridade precisam ser validadas antes da implementação.
- A tecnologia específica ainda deve ser definida.

**Pendências:**

- Escolher banco de dados.
- Definir estratégia de migração.
- Definir índices após conhecer volume de uso.
- Validar o Modelo de Dados v0.3 com os responsáveis.

### ADR-004 — Registrar operações com usuário autenticado e auditoria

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

### ADR-005 — Manter fluxo institucional separado do acesso geral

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

### ADR-006 — Não tornar RG ou CPF obrigatório antes da validação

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

### ADR-007 — Não depender de catraca, câmera ou reconhecimento de placa no MVP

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

### 11.2. Dívida técnica prevista

| Item | Consequência | Tratamento proposto |
|---|---|---|
| Stack ainda não definida | Algumas decisões técnicas ficam abstratas | Definir após discussão da equipe e professores |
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
| Auditoria | Registro de ações relevantes realizadas no sistema, incluindo usuário, data, horário e alterações |
| Categoria de acesso | Classificação preliminar da situação de entrada ou saída de veículo |
| Condutor | Pessoa que conduz o veículo no acesso geral |
| Catraca | Equipamento físico de controle de passagem atualmente informado como sem motor, empenado e quebrado |
| Correção controlada | Alteração autorizada que preserva valor anterior, novo valor, motivo e responsável |
| Entrada | Registro do início do acesso de um veículo ao campus |
| Formulário nº 01 | Controle de saída e entrada dos veículos do Campus Belo Jardim; referência para veículos institucionais |
| Formulário nº 02 | Controle geral de entrada e saída de veículos no Campus Belo Jardim |
| Itinerário | Campo existente no Formulário nº 01; seu significado detalhado ainda precisa ser validado |
| Motorista institucional | Pessoa relacionada à utilização de veículo institucional |
| MVP | Produto Mínimo Viável; menor conjunto de funcionalidades que atende ao fluxo principal validado |
| Pessoa relacionada | Pessoa cadastrada por possuir vínculo direto com veículo ou operação veicular |
| Placa | Identificação registrada nos Formulários nº 01 e nº 02; obrigatoriedade por categoria ainda pendente |
| Portaria | Local onde ocorre o controle inicial de entrada e saída |
| Porteiro | Profissional que realiza o preenchimento inicial dos registros na portaria |
| Registro de acesso | Registro digital preliminar de entrada e saída de veículo |
| Setor de Segurança | Setor que comunica orientações, eventos, áreas e restrições à portaria |
| Setor de Transporte | Setor responsável por receber, conferir, arquivar e consultar registros relacionados ao processo |
| Saída | Registro do encerramento do acesso de veículo ao campus |
| SEGAI | Setor relacionado a discentes residentes e possível fluxo futuro de veículos de internos |
| Usuário | Pessoa autenticada que realiza operações no sistema |
| Veículo institucional | Veículo relacionado à operação do campus e controlado com motorista, quilometragem e itinerário |
| Vigilante | Profissional que assume continuidade do processo durante a troca de turno |
| Uso de veículo institucional | Registro preliminar da saída, retorno, motorista, quilometragem e itinerário de veículo institucional |

---

## 13. Status, validação e próximas etapas

**Documento:** Arquitetura de Software — arc42  
**Versão:** 0.1  
**Status:** Preliminar — pendente de validação pela equipe, pelos professores e pelos responsáveis pelo processo  
**Núcleo considerado:** Formulários nº 01 e nº 02  
**MVP:** Preliminar  
**Stack tecnológica:** Não definida  
**Modelo de Dados:** Versão 0.3, modelado preliminarmente  
**Implementação:** Não iniciada  
**Issue relacionada:** #9 — Definir arquitetura inicial  

### Principais decisões documentadas

- Proposta de aplicação web acessível por navegador.
- Proposta de arquitetura em camadas.
- Proposta de banco de dados relacional.
- Separação entre fluxo geral de acesso e uso de veículo institucional.
- Autenticação, autorização e auditoria como conceitos transversais.
- Não obrigatoriedade de RG/CPF antes de validação.
- Não dependência de catraca, câmera, sensor ou reconhecimento de placa no MVP.
- Implantação e contingência tratadas como preliminares devido à infraestrutura ainda não confirmada.
- Nenhuma stack, banco específico ou serviço de hospedagem foi definido.

### Pendências principais

- Validar o escopo final do MVP com o Setor de Transporte.
- Confirmar campos obrigatórios dos Formulários nº 01 e nº 02.
- Confirmar necessidade de RG ou CPF.
- Confirmar o significado do campo “veículo”.
- Confirmar obrigatoriedade de placa por categoria.
- Confirmar significado de itinerário.
- Definir matriz de perfis e permissões.
- Definir procedimento para registros sem saída.
- Definir procedimento para veículos que permanecem no campus.
- Definir contingência em caso de falha de rede, sistema ou dispositivo.
- Confirmar infraestrutura da portaria.
- Definir stack e ambiente de implantação após discussão da equipe e professores.
- Definir retenção digital, backup e recuperação conforme orientação institucional.

### Próxima etapa recomendada

Após revisar e validar este documento com a equipe, a próxima atividade recomendada é criar ou consolidar o documento:

```text
Segurança e Privacidade
```

Ele deve detalhar autenticação, autorização, dados pessoais, minimização de dados, auditoria, retenção, backup, exportação, logs, gestão de credenciais e resposta a incidentes, usando esta arquitetura como referência.