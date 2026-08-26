# Status do Projeto

> **Atualização de implementação — 26 de agosto de 2026:** o monorepo, as
> pipelines iniciais, os containers, o backend .NET 10 e a persistência com EF
> Core/PostgreSQL já foram implementados. O modelo inicial do MVP e 12 testes de
> domínio foram integrados pelo PR #27. A fundação de testes de Application,
> API e PostgreSQL está em revisão no
> [PR #28](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/28), com
> CI aprovada. As seções históricas abaixo serão revisadas pontualmente pela
> Issue #8; seu levantamento funcional e acadêmico permanece válido.

## 1. Identificação

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Data de referência:** Agosto de 2026  
**Versão do documento:** 0.3  
**Status geral:** Documentação estratégica e técnica preliminar avançada; validação formal, organização do monorepo e preparação do ambiente de desenvolvimento pendentes  

---

## 2. Situação atual

O projeto está na fase de consolidação da documentação, validação de decisões técnicas e preparação para iniciar a implementação de forma organizada.

A equipe avançou da etapa de levantamento e análise documental para a definição preliminar do MVP, arquitetura, segurança, testes, operação e stack tecnológica.

Já existem documentos estruturados sobre:

- Processo atual da portaria.
- Visão do projeto.
- Requisitos e backlog.
- Regras de negócio.
- MVP e Fluxo Digital.
- Modelo de Dados.
- Arquitetura de Software — arc42.
- Segurança e Privacidade.
- Estratégia de Testes.
- Guia de Execução, Configuração, Deploy e Operação.
- Decisão de Stack Tecnológica.
- Organização da Wiki.
- Acompanhamento das atividades no GitHub.

O projeto ainda não entrou na fase de implementação do sistema.

As decisões documentadas continuam preliminares até serem validadas pela equipe, pelos professores, pelo cliente e pelos responsáveis envolvidos no processo.

---

## 3. Feedback do cliente

A equipe apresentou a evolução do projeto e recebeu retorno positivo sobre o levantamento e a compreensão do funcionamento atual da portaria.

O feedback mais relevante foi:

- O levantamento da portaria foi considerado relevante.
- Os participantes compreenderam o processo atual baseado em formulários e controles manuais.
- A equipe foi autorizada a continuar o projeto.
- O sistema deve começar pelo fluxo atual de veículos.
- As outras planilhas poderão ser incorporadas futuramente.
- Nem tudo que existe no papel precisa ser levado para o sistema.
- Os campos devem ser avaliados antes de se transformarem em telas ou tabelas.
- O sistema deve melhorar o fluxo atual, e não apenas reproduzir a burocracia existente.

A decisão principal é:

```text
Digitalizar o que é necessário,
simplificar o que for possível,
preservar a rastreabilidade
e deixar expansões para fases futuras.
```

---

## 4. Atividades concluídas

### 4.1. Organização do repositório

- Repositório criado no GitHub.
- Branch principal `main` identificada.
- Branch de documentação `docs/update` identificada.
- Proteção da branch principal configurada, conforme informado.
- README estruturado.
- Licença adicionada ao repositório.
- Issues criadas para acompanhamento.
- GitHub Project configurado.
- Wiki criada.
- Página inicial da Wiki organizada por categorias.
- Seções de Projeto, Produto, Arquitetura, Segurança, Operação e Qualidade organizadas.
- Página MVP e Fluxo Digital adicionada à Wiki.
- Página Arquitetura de Software adicionada à Wiki.
- Página Decisão de Stack Tecnológica adicionada à Wiki.
- Página Segurança e Privacidade adicionada à Wiki.
- Página Estratégia de Testes adicionada à Wiki.
- Página Guia de Execução, Configuração, Deploy e Operação adicionada à Wiki.

### 4.2. Levantamento do processo

- Levantamento inicial realizado com porteiro.
- Conversa realizada com porteira em início de atividade.
- Reunião realizada com Eurico Lopes, do Setor de Transporte.
- Processo de entrada preliminarmente descrito.
- Processo de saída preliminarmente descrito.
- Troca de turno documentada.
- Atuação do porteiro identificada.
- Atuação do vigilante identificada.
- Atuação do Setor de Transporte identificada.
- Relação preliminar com SEGAI identificada.
- Participação do Setor de Segurança identificada.
- Fluxos de eventos, treinos, jogos, caminhadas e mototáxis levantados.
- Problemas relacionados à catraca registrados.
- Dificuldades de conferência, arquivamento, listas desatualizadas e consultas históricas registradas.

### 4.3. Formulários

Os sete formulários foram recebidos e analisados.

Foram identificados:

- Nome de cada formulário.
- Finalidade preliminar.
- Campos existentes.
- Diferenças entre os formulários.
- Relação dos documentos com o controle veicular.
- Campos específicos dos veículos institucionais.
- Campos específicos do controle geral de veículos.
- Formulários relacionados a pessoas sem veículo.

Os formulários foram classificados da seguinte forma:

| Formulário | Finalidade | Situação no projeto |
|---:|---|---|
| Nº 01 | Controle de saída e entrada dos veículos do campus | Núcleo inicial |
| Nº 02 | Controle geral de entrada e saída de veículos | Núcleo inicial |
| Nº 03 | Controle de entrada e saída de pedestres | Contexto ou expansão futura |
| Nº 04 | Controle de pedestres para caminhada ou atividade física | Contexto ou expansão futura |
| Nº 05 | Controle de entrada e saída de visitantes | Contexto ou expansão futura |
| Nº 06 | Controle de entrada e saída de servidores | Contexto ou expansão futura |
| Nº 07 | Controle de entrada e saída de terceirizados | Contexto ou expansão futura |

### 4.4. Documentação criada ou atualizada

Foram criados ou atualizados os seguintes documentos:

| Documento | Versão | Situação |
|---|---:|---|
| Processo Atual da Portaria | 0.4 | Levantamento preliminar complementado |
| Visão do Projeto | 0.2 | Preliminar, com foco no controle veicular |
| Ata da Reunião com o Setor de Transporte | Atual | Documento de apoio ao levantamento |
| Requisitos e Backlog | 0.3 | Preliminar, atualizado após definição do MVP |
| MVP e Fluxo Digital | 0.1 | Preliminar, publicado na Wiki |
| Regras de Negócio | 0.1 | Preliminar, publicada na Wiki |
| Modelo de Dados | 0.4 | Preliminar, revisado para PostgreSQL e Entity Framework Core |
| Arquitetura de Software — arc42 | 0.2 | Preliminar, atualizada com a stack |
| Segurança e Privacidade | 0.1 | Preliminar, publicada na Wiki |
| Estratégia de Testes | 0.3 | Preliminar, atualizada com a stack |
| Guia de Execução, Configuração, Deploy e Operação | 0.2 | Preliminar, atualizada com a stack |
| Decisão de Stack Tecnológica | 0.2 | Decisão técnica confirmada pela equipe, pendente de validação pelos professores |
| Status do Projeto | 0.3 | Atualizado continuamente |

### 4.5. Regras de negócio

O documento de Regras de Negócio foi criado e publicado na Wiki.

Foram documentadas regras preliminares relacionadas a:

- Entrada de veículos.
- Saída de veículos.
- Veículos institucionais.
- Condutores e motoristas.
- Placas.
- Objetivo do acesso.
- Quilometragem.
- Itinerário.
- Eventos.
- Treinos e jogos.
- Caminhadas com veículos relacionados.
- Mototáxis.
- Veículos que permanecem no campus.
- Recusas de acesso.
- Troca de turno.
- Conferência.
- Arquivamento.
- Correções.
- Auditoria.
- Perfis e permissões.
- Segurança e privacidade.
- Contingência.

A Issue #7 — Criar regras de negócio iniciais — foi considerada concluída após a criação do documento na Wiki.

### 4.6. MVP e Fluxo Digital

O documento MVP e Fluxo Digital foi criado para consolidar o primeiro incremento do sistema antes da arquitetura e da implementação.

Foram definidos preliminarmente:

- Fluxo digital de entrada de veículo.
- Fluxo digital de saída de veículo.
- Fluxo de veículo institucional.
- Fluxo de correção rastreável.
- Campos que devem ser mantidos.
- Campos que dependem de confirmação.
- Campos possivelmente eliminados ou substituídos.
- Perfis iniciais.
- Funcionalidades incluídas no MVP.
- Funcionalidades condicionais.
- Funcionalidades fora do escopo inicial.
- Impactos no Modelo de Dados.

O documento reforça que o sistema não deve copiar automaticamente todas as planilhas para telas digitais.

### 4.7. Modelo de dados

O Modelo de Dados preliminar foi criado e revisado.

A versão atual considera as entidades:

- Pessoa.
- Veículo.
- PessoaVeiculo.
- CategoriaAcesso.
- RegistroAcesso.
- UsoVeiculoInstitucional.
- Usuário.
- Perfil.
- Auditoria.

Também foram documentados:

- Atributos.
- Relacionamentos.
- Cardinalidades.
- Modelo conceitual.
- Modelo lógico preliminar.
- Tipos PostgreSQL preliminares.
- Regras de integridade.
- Estados dos registros.
- Dicionário de dados.
- Campos pendentes.
- Controles preliminares de acesso.
- Rastreabilidade com requisitos e regras de negócio.
- Diretrizes para uso de PostgreSQL.
- Diretrizes para uso de Entity Framework Core.
- Diretrizes para migrations futuras.

O Modelo de Dados ainda não representa o banco implementado, as migrations implementadas ou um modelo físico definitivo.

### 4.8. Arquitetura de Software

O documento Arquitetura de Software foi criado usando arc42 adaptado ao escopo do projeto.

A arquitetura documenta:

- Problema de negócio.
- Objetivos de qualidade.
- Restrições.
- Contexto e escopo.
- Estratégia de solução.
- Visão de blocos.
- Visão de execução.
- Visão de implantação.
- Conceitos transversais.
- Decisões arquiteturais.
- Riscos e dívida técnica.
- Glossário.
- Status, validação e próximas etapas.

A arquitetura considera:

- Aplicação web.
- Monólito modular.
- Clean Architecture adaptada ao MVP.
- Frontend React com TypeScript.
- Backend ASP.NET Core Web API com C#.
- PostgreSQL.
- Entity Framework Core.
- Docker e Docker Compose.
- GitHub Actions.
- VM Linux na OCI como infraestrutura futura.

### 4.9. Segurança e privacidade

O documento Segurança e Privacidade foi criado e publicado na Wiki.

Foram documentadas diretrizes preliminares relacionadas a:

- Finalidade dos dados.
- Minimização de dados.
- Menor privilégio.
- Autenticação.
- Senha armazenada somente como hash.
- Perfis e permissões.
- Auditoria.
- Correções controladas.
- Integridade.
- Proteção de RG ou CPF, caso sejam aprovados.
- Proteção de segredos.
- Backup e recuperação.
- Retenção.
- Exportação.
- Logs e monitoramento.
- Contingência.
- Gestão de incidentes.
- Desenvolvimento seguro.

### 4.10. Estratégia de testes

O documento Estratégia de Testes foi criado e atualizado.

Foram definidos preliminarmente:

- Testes unitários.
- Testes de integração.
- Testes de API ou camada de aplicação.
- Testes de interface.
- Testes de aceitação.
- Testes exploratórios.
- Testes de segurança.
- Testes de privacidade.
- Testes de autenticação e autorização.
- Testes de auditoria.
- Testes de contingência.
- Testes de desempenho e carga.
- Dados fictícios e anonimizados.
- Critérios de entrada e saída.
- Rastreabilidade entre requisitos e testes.
- Integração futura com issues, Pull Requests e pipeline.
- Meta preliminar de cobertura de 70% para componentes e fluxos críticos.

A estratégia não afirma que testes, pipeline, cobertura, homologação ou carga já foram implementados.

### 4.11. Guia de execução, configuração, deploy e operação

O Guia de Execução, Configuração, Deploy e Operação foi criado e atualizado.

O documento contempla:

- Pré-requisitos.
- Estrutura prevista do monorepo.
- Organização de pastas.
- Variáveis de ambiente.
- Proteção de segredos.
- Convenções de branch.
- Convenções de commits.
- Fluxo de Pull Request.
- Revisão de código.
- Execução local planejada.
- Testes, lint e build planejados.
- Containerização futura.
- Pipeline futura.
- Ambientes de desenvolvimento, homologação e produção.
- Estratégia de deploy.
- Operação inicial.
- Logs, monitoramento, backup e recuperação.
- Contingência.
- Checklists de funcionalidade, merge, deploy e demonstração.

### 4.12. Decisão de stack tecnológica

A equipe definiu preliminarmente:

```text
Stack de aplicação
- Frontend: React + TypeScript
- Backend: ASP.NET Core Web API + C#
- Banco de dados: PostgreSQL
- ORM e migrations: Entity Framework Core

Arquitetura
- Clean Architecture adaptada ao MVP
- Monólito modular

Infraestrutura e entrega
- Docker e Docker Compose
- GitHub Actions
- VM Linux na OCI
```

A versão do backend está direcionada para:

```text
.NET 8 LTS
Target Framework: net8.0
SDK identificado no ambiente principal: 8.0.417
```

A versão .NET 8 LTS ainda deverá ser validada pelos professores antes da criação definitiva da solução backend.

---

## 5. Escopo atual

### 5.1. Núcleo inicial do MVP

O núcleo inicial está concentrado nos Formulários nº 01 e nº 02 e deverá considerar:

- Autenticação básica.
- Perfis básicos.
- Cadastro de veículos.
- Cadastro de pessoas relacionadas a veículos.
- Relação entre pessoas e veículos.
- Registro de entrada.
- Registro de saída.
- Registro de placa, quando aplicável.
- Registro de condutor.
- Registro de motorista institucional.
- Registro de objetivo.
- Classificação do acesso.
- Consulta por veículo.
- Consulta por placa.
- Consulta por condutor.
- Consulta por motorista.
- Consulta por período.
- Identificação de veículos sem saída.
- Identificação de veículos institucionais sem retorno.
- Registro de quilometragem de saída e entrada.
- Registro de itinerário.
- Conferência pelo Setor de Transporte.
- Correções controladas.
- Histórico de alterações.
- Perfis e permissões.
- Registro do usuário responsável pelas operações.

### 5.2. Funcionalidades condicionais

Os itens abaixo poderão ser avaliados após validação e priorização:

- Registro de recusa de acesso.
- Registro de permanência excepcional.
- Registro de mototáxi.
- Registro de evento com veículo.
- Registro de ocorrência simples.
- Veículos de discentes residentes.
- Exportação autorizada.
- Relatórios básicos.

### 5.3. Fora do escopo inicial

Não fazem parte do núcleo inicial:

- Controle geral de pedestres.
- Visitantes que entram a pé.
- Caminhadas sem veículo.
- Pessoas que entram para jogar bola sem veículo.
- Controle geral de servidores sem relação com veículos.
- Controle geral de terceirizados sem relação com veículos.
- Gestão de crachás.
- Reconhecimento facial.
- Reconhecimento automático de placas.
- Automação da catraca.
- Integração com câmeras.
- Integração com sensores.
- Controle de vagas.
- Vigilância completa do campus.
- Liberação automática de acesso.
- Integração com outros sistemas institucionais.
- Relatórios gerenciais avançados.

---

## 6. Principais problemas identificados

- Dependência de formulários físicos.
- Dificuldade para localizar documentos antigos.
- Conferência manual.
- Arquivamento em papel.
- Possibilidade de perda ou deterioração dos registros.
- Dificuldade durante a troca de turno.
- Aumento de erros nos horários de pico.
- Necessidade de refazer formulários quando ocorre erro.
- Falta de rastreabilidade das alterações.
- Dificuldade para localizar motoristas relacionados a multas.
- Dificuldade para identificar veículos que permanecem no campus.
- Dificuldade para pesquisar por placa, pessoa, veículo ou período.
- Dúvidas no preenchimento do tipo de veículo.
- Listas de pessoas autorizadas desatualizadas.
- Dependência de planilhas e memória dos porteiros.
- Catraca sem motor, empenada e quebrada.
- Ausência de solução digital integrada.

---

## 7. Principais descobertas

### 7.1. Formulário nº 01

O Formulário nº 01 possui campos para:

- Data.
- Porteiro.
- Assinatura.
- Veículo.
- Placa.
- Quilometragem de saída.
- Horário de saída.
- Quilometragem de entrada.
- Horário de entrada.
- Motorista.
- Itinerário.

Esse formulário é a principal referência para o controle de veículos institucionais.

### 7.2. Formulário nº 02

O Formulário nº 02 possui campos para:

- Data.
- Porteiro.
- Assinatura.
- Nome completo do condutor.
- RG ou CPF.
- Veículo.
- Placa.
- Horário de entrada.
- Horário de saída.
- Objetivo.

Esse formulário é a principal referência para o controle geral de entrada e saída de veículos.

### 7.3. Campos pendentes

Ainda precisam ser confirmados:

- Obrigatoriedade do RG ou CPF.
- Tipo de documento aceito.
- Significado exato do campo “veículo”.
- Tipos oficiais de veículos.
- Obrigatoriedade da placa por categoria.
- Formato do campo objetivo.
- Significado do itinerário.
- Identificação patrimonial.
- Número de frota.
- Obrigatoriedade de assinatura digital.
- Permissões de cada perfil.
- Prazo de retenção digital.
- Estratégia de backup.
- Procedimento de contingência.
- Infraestrutura da portaria.
- Volume de acessos em horários de pico.

---

## 8. Status dos documentos

| Documento | Versão | Situação |
|---|---:|---|
| Processo Atual da Portaria | 0.4 | Levantamento preliminar complementado |
| Visão do Projeto | 0.2 | Preliminar, com foco nos veículos |
| Ata da Reunião com o Setor de Transporte | Atual | Documento de apoio ao levantamento |
| Requisitos e Backlog | 0.3 | Preliminar, atualizado após definição do MVP |
| MVP e Fluxo Digital | 0.1 | Preliminar, publicado na Wiki |
| Regras de Negócio | 0.1 | Preliminar, publicada na Wiki |
| Modelo de Dados | 0.4 | Preliminar, revisado para PostgreSQL e Entity Framework Core |
| Arquitetura de Software — arc42 | 0.2 | Preliminar, atualizada com a stack |
| Segurança e Privacidade | 0.1 | Preliminar, publicada na Wiki |
| Estratégia de Testes | 0.3 | Preliminar, atualizada com a stack |
| Guia de Execução, Configuração, Deploy e Operação | 0.2 | Preliminar, atualizado com a stack |
| Decisão de Stack Tecnológica | 0.2 | Decisão confirmada pela equipe, pendente de validação pelos professores |
| Status do Projeto | 0.3 | Atualizado continuamente |

---

## 9. Issues do projeto

O estado das issues deve ser confirmado diretamente no GitHub antes de encerrar ou alterar alguma delas.

| Issue | Tema | Situação documental |
|---:|---|---|
| #7 | Criar regras de negócio iniciais | Documento criado e publicado; issue considerada concluída |
| #8 | Estruturar a Wiki do projeto | Em andamento |
| #9 | Definir arquitetura inicial | Arquitetura arc42 v0.2 criada; pendente de validação |
| #10 | Modelar entidades de dados | Modelo de Dados v0.4 criado; pendente de validação |
| #11 | Criar documento de segurança e privacidade | Documento v0.1 criado; pendente de validação |
| #12 | Criar estratégia de testes | Documento v0.3 criado; pendente de validação |
| #13 | Criar guia de execução, configuração, deploy e operação | Documento v0.2 criado; pendente de validação |
| #14 | Documentar decisão de stack tecnológica | Documento v0.2 criado; pendente de validação pelos professores |

---

## 10. Atividades em andamento

- Validação dos documentos com a equipe.
- Validação dos requisitos com o cliente.
- Validação das regras de negócio.
- Validação do Modelo de Dados.
- Organização dos links da Wiki.
- Organização das issues.
- Confirmação da versão .NET 8 LTS pelos professores.
- Definição das ferramentas complementares do frontend.
- Definição das ferramentas de testes, lint e cobertura.
- Planejamento do monorepo.
- Planejamento do ambiente local.
- Planejamento de PostgreSQL local ou containerizado.
- Planejamento de Docker Compose.
- Planejamento de pipeline inicial.
- Planejamento de infraestrutura futura na OCI.
- Definição de perfis e permissões.
- Consolidação de segurança, privacidade, backup e contingência.

---

## 11. Pendências

### 11.1. Processo

- Confirmar o fluxo de veículos de discentes residentes.
- Confirmar responsabilidades do SEGAI.
- Confirmar permissões de porteiros.
- Confirmar permissões de vigilantes.
- Confirmar permissões do Setor de Transporte.
- Confirmar permissões do Setor de Segurança.
- Confirmar permissões do SEGAI.
- Confirmar procedimento para veículos que permanecem no campus.
- Confirmar procedimento para registros sem saída.
- Confirmar procedimento para recusas.
- Confirmar procedimento para exceções.

### 11.2. Dados

- Confirmar obrigatoriedade de RG ou CPF.
- Confirmar tipo de documento aceito.
- Definir o campo “veículo”.
- Definir tipos oficiais de veículos.
- Confirmar obrigatoriedade da placa.
- Definir o significado do itinerário.
- Confirmar identificação patrimonial.
- Confirmar número de frota.
- Confirmar necessidade de assinatura digital.
- Definir campos obrigatórios por categoria.
- Confirmar política de retenção digital.
- Definir estratégia de índices após levantamento de consultas e volume.

### 11.3. Backend e arquitetura

- Validar formalmente .NET 8 LTS com os professores.
- Definir autenticação.
- Definir autorização.
- Definir formato de erros da API.
- Definir documentação OpenAPI.
- Definir logging.
- Definir tratamento de exceções.
- Definir padrão de DTOs.
- Definir padrão de respostas.
- Definir configuração final de Entity Framework Core.
- Definir estratégia de migrations.
- Definir estratégia de PostgreSQL na OCI.

### 11.4. Frontend

- Definir runtime e versão.
- Definir gerenciador de dependências.
- Definir ferramenta de build.
- Definir biblioteca de componentes.
- Definir gerenciamento de estado.
- Definir cliente HTTP.
- Definir validação de formulários.
- Definir estratégia de autenticação.
- Definir testes de interface.
- Definir lint e cobertura.

### 11.5. Segurança e privacidade

- Confirmar se RG ou CPF será armazenado.
- Definir perfis e permissões.
- Definir política de retenção.
- Definir proteção dos documentos.
- Definir política de exportação.
- Definir logs e auditoria.
- Definir backup e recuperação.
- Definir procedimento para incidentes.
- Definir armazenamento seguro de segredos.
- Definir estratégia de HTTPS e proxy reverso.

### 11.6. Qualidade e testes

- Definir ferramentas de testes backend.
- Definir ferramentas de testes frontend.
- Definir ferramenta de lint.
- Definir ferramenta de cobertura.
- Definir testes de integração com PostgreSQL.
- Definir pipeline.
- Definir ambiente de homologação.
- Definir teste de carga.
- Definir scanner de dependências.
- Definir scanner de imagem Docker.
- Definir observabilidade.

### 11.7. Infraestrutura e operação

- Confirmar infraestrutura disponível na portaria.
- Confirmar computadores, tablets e rede.
- Criar e configurar VM Linux na OCI futuramente.
- Configurar VCN, subnets e regras de rede na OCI futuramente.
- Definir acesso SSH.
- Definir proxy reverso.
- Definir domínio e HTTPS.
- Definir monitoramento.
- Definir backup.
- Definir suporte técnico.
- Definir contingência para indisponibilidade.

---

## 12. Próximo marco

O próximo marco do projeto é concluir a validação das decisões técnicas e preparar o ambiente de desenvolvimento antes do início da implementação.

A sequência recomendada é:

```text
Validar documentos e decisões técnicas
    ↓
Confirmar .NET 8 LTS
    ↓
Definir ferramentas pendentes de frontend, testes e qualidade
    ↓
Atualizar documentos finais necessários
    ↓
Organizar monorepo
    ↓
Criar solução backend
    ↓
Criar aplicação frontend
    ↓
Configurar PostgreSQL local ou containerizado
    ↓
Configurar Docker Compose
    ↓
Configurar lint, build e testes
    ↓
Criar pipeline inicial
    ↓
Criar primeiras issues técnicas
    ↓
Iniciar implementação
```

Antes do desenvolvimento, a equipe deverá confirmar:

- MVP.
- Campos dos Formulários nº 01 e nº 02.
- .NET 8 LTS.
- Ferramentas principais do frontend.
- Ferramentas de testes.
- Ferramentas de lint.
- Estrutura do monorepo.
- Ambiente local.
- PostgreSQL.
- Estratégia inicial de Docker Compose.
- Primeiras issues técnicas.

---

## 13. Apresentação semanal

A apresentação deve demonstrar a evolução do projeto, não um sistema pronto.

A narrativa recomendada é:

```text
Começamos com um processo manual pouco estruturado.
Realizamos entrevistas e uma reunião com o Setor de Transporte.
Recebemos e analisamos os sete formulários.
Identificamos os problemas operacionais.
Definimos o foco inicial nos veículos.
Recebemos feedback positivo sobre o levantamento.
Criamos o MVP e Fluxo Digital.
Criamos regras de negócio e um modelo de dados preliminar.
Documentamos arquitetura, segurança, testes e operação.
Definimos a stack tecnológica de forma preliminar.
Agora precisamos validar as decisões finais, preparar o ambiente e iniciar o primeiro incremento de implementação.
```

A equipe deve deixar claro que:

- O levantamento avançou.
- Os documentos foram estruturados.
- O escopo foi reduzido para o núcleo veicular.
- A implementação ainda não começou.
- A validação com o cliente ainda é necessária.
- O Modelo de Dados ainda é preliminar.
- A versão .NET 8 LTS ainda depende de validação pelos professores.
- A infraestrutura, pipeline, containers e deploy ainda não foram implementados.
- A próxima fase será preparar o ambiente e iniciar o primeiro incremento após as validações necessárias.

---

## 14. Ideias futuras

As seguintes ideias permanecem como possibilidades futuras:

- Autorizações temporárias digitais.
- Alertas de permanência.
- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Integração com catraca ou cancela.
- Liberação automática.
- Controle de vagas.
- Relatórios avançados.
- Integração com sistemas institucionais.
- Expansão para os Formulários nº 03 a nº 07.
- Observabilidade avançada.
- Integração com serviços institucionais de autenticação, se aprovada.

Esses itens não devem ser tratados como requisitos obrigatórios do primeiro incremento.

---

## 15. Riscos atuais

- Regras institucionais ainda não formalizadas.
- Campos dos formulários ainda sem obrigatoriedade definida.
- Dependência da validação do cliente.
- Dependência da validação dos professores para .NET 8 LTS.
- Infraestrutura da portaria ainda não confirmada.
- Catraca quebrada.
- Possível indisponibilidade de rede.
- Risco de ampliação excessiva do escopo.
- Risco de implementar prematuramente regras não validadas.
- Dificuldade de migração dos documentos físicos antigos.
- Necessidade de proteção de dados pessoais.
- Dependência de definição dos perfis e permissões.
- Ferramentas complementares do frontend ainda não definidas.
- Ferramentas de testes, lint e cobertura ainda não definidas.
- Pipeline ainda não criada.
- Ambiente de homologação ainda não confirmado.
- Infraestrutura de deploy na OCI ainda não configurada.
- Estratégia de backup e recuperação ainda não definida.
- Risco de expor segredos em repositório, Wiki, issues ou pipeline.
- Necessidade de manter coerência entre Wiki, issues, branches e documentação técnica.

---

## 16. Indicadores de evolução

Os seguintes indicadores podem ser utilizados para acompanhar o projeto:

- Sete de sete formulários analisados.
- Dois formulários definidos como núcleo inicial do MVP.
- MVP e Fluxo Digital documentado.
- Regras de Negócio documentadas.
- Modelo de Dados v0.4 criado e revisado para PostgreSQL e Entity Framework Core.
- Arquitetura arc42 v0.2 criada e atualizada com a stack.
- Segurança e Privacidade v0.1 criada.
- Estratégia de Testes v0.3 criada e atualizada com a stack.
- Guia de Execução, Configuração, Deploy e Operação v0.2 criado e atualizado.
- Decisão de Stack Tecnológica v0.2 documentada.
- Wiki criada e organizada.
- Issues criadas para acompanhamento.
- Pendências classificadas.
- Stack principal definida pela equipe.
- SDK .NET 8.0.417 identificado no ambiente principal.
- Pipeline ainda não criada.
- Código ainda não implementado.
- Banco ainda não implementado.
- Deploy ainda não realizado.
- Validação formal ainda não concluída.

---

## 17. Próximas atualizações

Este documento deverá ser atualizado após:

- Validação da versão .NET 8 LTS pelos professores.
- Definição das ferramentas complementares do frontend.
- Definição das ferramentas de testes, lint e cobertura.
- Validação do MVP com o cliente.
- Validação das regras de negócio.
- Validação do Modelo de Dados.
- Definição de perfis e permissões.
- Organização do monorepo.
- Criação da solução backend.
- Criação da aplicação frontend.
- Configuração do PostgreSQL local.
- Criação do Docker Compose.
- Criação da pipeline inicial.
- Definição de homologação.
- Criação da infraestrutura na OCI.
- Início da implementação.
- Alteração do escopo.

---

## 18. Status final

**Status geral:** Documentação estratégica e técnica preliminar avançada; validações e preparação do ambiente pendentes.

**Versão do documento:** 0.3.

**Formulários analisados:** 7 de 7.

**Foco inicial:** Formulários nº 01 e nº 02.

**MVP e Fluxo Digital:** Documento v0.1 criado e publicado na Wiki.

**Regras de Negócio:** Documento v0.1 criado e publicado na Wiki.

**Modelo de Dados:** Documento preliminar v0.4 criado, revisado para PostgreSQL e Entity Framework Core.

**Arquitetura de Software:** Documento arc42 v0.2 criado e atualizado com a stack.

**Segurança e Privacidade:** Documento v0.1 criado e publicado na Wiki.

**Estratégia de Testes:** Documento v0.3 criado e atualizado com a stack.

**Guia de Execução, Configuração, Deploy e Operação:** Documento v0.2 criado e atualizado com a stack.

**Decisão de Stack Tecnológica:** Documento v0.2 criado; decisão confirmada pela equipe e pendente de validação pelos professores.

**Frontend:** React + TypeScript.

**Backend:** ASP.NET Core Web API + C#.

**Banco de dados:** PostgreSQL.

**ORM e migrations:** Entity Framework Core.

**Arquitetura:** Clean Architecture adaptada ao MVP e monólito modular.

**Infraestrutura e entrega:** Docker, Docker Compose, GitHub Actions e VM Linux na OCI.

**Versão do .NET:** .NET 8 LTS proposta, pendente de validação pelos professores.

**Validação pelo cliente:** Pendente.

**Validação institucional:** Pendente.

**Validação pelos professores:** Pendente.

**Implementação:** Ainda não iniciada.

**Pipeline:** Ainda não criada.

**Deploy:** Ainda não realizado.

**Próximo passo:** Validar as decisões pendentes, confirmar .NET 8 LTS, definir ferramentas complementares e preparar o monorepo e o ambiente local antes de iniciar a implementação.

**Responsáveis pela documentação:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

Este documento representa o estado conhecido do projeto até o momento. As informações preliminares e pendentes deverão ser atualizadas conforme forem validadas pelos responsáveis pelo processo, pela equipe e pelos professores.

---
