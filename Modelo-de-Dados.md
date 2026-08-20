# Modelo de Dados — Controle de Acesso de Veículos

**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Projeto:** Controle de Acesso de Veículos  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Versão do documento:** 0.3  
**Status:** Preliminar — revisão técnica pendente de validação  
**Data de referência:** Agosto de 2026  

---

## 1. Objetivo

Este documento define a modelagem de dados preliminar do sistema de Controle de Acesso de Veículos do IFPE Campus Belo Jardim.

A modelagem foi revisada após:

- Análise dos sete formulários.
- Criação das Regras de Negócio.
- Criação dos Requisitos e Backlog.
- Criação do documento MVP e Fluxo Digital.
- Feedback positivo recebido na apresentação do projeto.
- Orientação do cliente para digitalizar e melhorar o processo atual sem copiar automaticamente todas as planilhas.

O modelo considera apenas os dados necessários ao fluxo inicial do MVP.

A existência de um campo no formulário físico não significa que ele será automaticamente mantido no sistema. Cada campo deverá ser validado conforme sua finalidade, necessidade operacional, proteção de dados e utilidade para consultas futuras.

Este modelo servirá como base para:

- Definição da arquitetura.
- Implementação futura do banco de dados.
- Criação de validações.
- Controle de acesso.
- Auditoria.
- Estratégia de testes.

Este documento não representa o banco de dados implementado nem o modelo físico definitivo.

## 2. Escopo da modelagem

### 2.1. Incluído no MVP

- Veículos.
- Pessoas relacionadas a veículos.
- Relações entre pessoas e veículos.
- Categorias de acesso.
- Registros de entrada e saída.
- Condutores.
- Motoristas institucionais.
- Objetivos de acesso.
- Quilometragem de veículos institucionais.
- Itinerário de veículos institucionais.
- Usuários.
- Perfis.
- Auditoria.
- Histórico de correções.

### 2.2. Possível inclusão posterior

- Registro de recusa.
- Permanência excepcional.
- Mototáxis.
- Eventos com veículos.
- Ocorrências simples.
- Veículos de discentes residentes.

Esses fluxos somente deverão ser adicionados ao modelo principal depois de validados e priorizados.

### 2.3. Fora do escopo inicial

- Controle geral de pedestres sem veículo.
- Controle geral de visitantes sem veículo.
- Controle geral de servidores sem veículo.
- Controle geral de terceirizados sem veículo.
- Caminhadas sem veículo.
- Gestão de crachás.
- Reconhecimento facial.
- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Automação de catraca ou cancela.
- Controle de vagas.

## 3. Classificação das informações

| Classificação | Significado |
|---|---|
| Confirmado em documento | Campo identificado diretamente nos formulários analisados. |
| Confirmado em reunião | Informação validada verbalmente por responsável pelo processo. |
| Informado | Relato de participante ainda sujeito a confirmação. |
| Preliminar | Decisão inicial utilizada para orientar a modelagem. |
| Proposta | Solução sugerida, ainda não pertencente ao processo atual. |
| Futuro | Item previsto para evolução posterior. |
| Pendente | Informação que precisa ser confirmada antes da implementação definitiva. |
| Fora do escopo | Item não incluído no MVP. |

## 4. Princípios da modelagem

### MD-01 — Modelar somente o necessário

O modelo deve conter apenas as entidades e os campos necessários para o fluxo aprovado do MVP.

### MD-02 — Não copiar planilhas automaticamente

Os campos dos formulários devem ser avaliados antes de serem transformados em atributos obrigatórios.

### MD-03 — Preservar rastreabilidade

O modelo deve permitir identificar quem criou, alterou, corrigiu ou conferiu um registro.

### MD-04 — Separar fluxos diferentes

O registro geral de acesso e o uso de veículo institucional possuem necessidades diferentes e podem ser representados por entidades relacionadas, mas não necessariamente iguais.

### MD-05 — Proteger dados pessoais

Dados como RG ou CPF somente devem ser armazenados se sua necessidade for confirmada.

### MD-06 — Permitir evolução

Eventos, mototáxis, permanências e ocorrências poderão ser adicionados futuramente sem obrigar sua implementação no MVP.

## 5. Entidades principais

As entidades preliminares do MVP são:

1. Pessoa.
2. Veículo.
3. PessoaVeiculo.
4. CategoriaAcesso.
5. RegistroAcesso.
6. UsoVeiculoInstitucional.
7. Usuário.
8. Perfil.
9. Auditoria.

## 6. Entidades e atributos

### 6.1. Pessoa

Representa uma pessoa relacionada a um veículo ou a uma operação veicular.

Exemplos:

- Condutor.
- Motorista institucional.
- Responsável pelo veículo.
- Passageiro, se necessário.
- Usuário do sistema.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| nome | VARCHAR(200) | Sim | Confirmado em documento | Nome completo |
| documento_tipo | VARCHAR(10) | Não | Pendente | RG ou CPF, se necessário |
| documento_numero | VARCHAR(20) | Não | Pendente | Número do documento |
| tipo_vinculo | VARCHAR(50) | Não | Pendente | Servidor, aluno, terceirizado ou visitante |
| ativo | BOOLEAN | Sim | Preliminar | Indica se o cadastro está ativo |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

Os campos de telefone, e-mail, órgão emissor e UF não fazem parte do núcleo do MVP, salvo necessidade validada.

### 6.2. Veículo

Representa um veículo que entra, sai ou é utilizado pelo campus.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| placa | VARCHAR(10) | Pendente | Confirmado em documento | Placa do veículo |
| tipo | VARCHAR(50) | Pendente | Preliminar | Tipo padronizado |
| identificacao_veiculo | VARCHAR(100) | Pendente | Pendente | Campo “veículo” dos formulários |
| eh_institucional | BOOLEAN | Sim | Preliminar | Indica se é veículo institucional |
| ativo | BOOLEAN | Sim | Preliminar | Indica se está ativo |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

Os campos marca, modelo, cor, identificação patrimonial e número de frota ficam fora do núcleo obrigatório até que sua necessidade seja confirmada.

### 6.3. PessoaVeiculo

Representa a relação entre uma pessoa e um veículo.

Essa entidade é necessária porque:

- Uma pessoa pode estar relacionada a vários veículos.
- Um veículo pode possuir mais de uma pessoa relacionada.
- A relação pode indicar responsabilidades diferentes.
- A relação pode ser temporária.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| pessoa_id | UUID | Sim | Preliminar | Pessoa relacionada |
| veiculo_id | UUID | Sim | Preliminar | Veículo relacionado |
| tipo_relacao | VARCHAR(50) | Sim | Preliminar | Responsável, condutor ou motorista |
| ativo | BOOLEAN | Sim | Preliminar | Indica se a relação está ativa |
| data_inicio | DATE | Não | Pendente | Início da relação |
| data_fim | DATE | Não | Pendente | Fim da relação |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

### 6.4. CategoriaAcesso

Representa a situação ou finalidade geral do acesso veicular.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| nome | VARCHAR(100) | Sim | Preliminar | Nome da categoria |
| descricao | VARCHAR(500) | Não | Preliminar | Descrição |
| ativo | BOOLEAN | Sim | Preliminar | Indica se está disponível |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |

Categorias preliminares:

- Visitante com veículo.
- Terceirizado com veículo.
- Veículo institucional.
- Discente residente.
- Evento.
- Treino ou jogo.
- Caminhada com veículo relacionado.
- Mototáxi.
- Outro acesso autorizado.

A lista definitiva deverá ser validada.

O campo `requer_documento` não será tratado como obrigatório no MVP até que RG ou CPF seja confirmado.

### 6.5. RegistroAcesso

Representa o registro geral de entrada e saída de veículos, principalmente relacionado ao Formulário nº 02.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| veiculo_id | UUID | Sim | Confirmado em documento | Veículo relacionado |
| pessoa_id | UUID | Sim | Confirmado em documento | Condutor relacionado |
| categoria_id | UUID | Sim | Preliminar | Categoria do acesso |
| data | DATE | Sim | Confirmado em documento | Data do acesso |
| horario_entrada | TIME | Sim | Confirmado em documento | Horário de entrada |
| horario_saida | TIME | Não | Confirmado em documento | Horário de saída |
| objetivo | VARCHAR(500) | Sim | Confirmado em documento | Objetivo do acesso |
| status | VARCHAR(50) | Sim | Preliminar | Aberto, encerrado ou pendente |
| criado_por_id | UUID | Sim | Preliminar | Usuário que criou |
| atualizado_por_id | UUID | Não | Preliminar | Usuário da última alteração |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

Os campos de itinerário e quilometragem não fazem parte obrigatoriamente de todo `RegistroAcesso`. Eles pertencem principalmente ao fluxo de veículo institucional.

O campo `observacoes` poderá ser adicionado se houver necessidade validada.

### 6.6. UsoVeiculoInstitucional

Representa a saída e o retorno de veículos institucionais, principalmente relacionado ao Formulário nº 01.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| veiculo_id | UUID | Sim | Confirmado em documento | Veículo utilizado |
| motorista_id | UUID | Sim | Confirmado em documento | Motorista responsável |
| registro_acesso_id | UUID | Não | Preliminar | Registro geral associado, se existir |
| data_saida | DATE | Sim | Confirmado em documento | Data de saída |
| horario_saida | TIME | Sim | Confirmado em documento | Horário de saída |
| quilometragem_saida | INTEGER | Sim | Confirmado em documento | Quilometragem de saída |
| itinerario | VARCHAR(500) | Sim | Confirmado em documento | Itinerário |
| data_entrada | DATE | Não | Confirmado em documento | Data de retorno |
| horario_entrada | TIME | Não | Confirmado em documento | Horário de retorno |
| quilometragem_entrada | INTEGER | Não | Confirmado em documento | Quilometragem de entrada |
| status | VARCHAR(50) | Sim | Preliminar | Em uso, concluído ou pendente |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

O vínculo com `RegistroAcesso` é opcional porque o Formulário nº 01 possui fluxo próprio de saída e retorno.

### 6.7. Usuário

Representa uma pessoa autorizada a acessar o sistema.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| pessoa_id | UUID | Sim | Preliminar | Pessoa vinculada |
| perfil_id | UUID | Sim | Preliminar | Perfil de acesso |
| username | VARCHAR(50) | Sim | Preliminar | Nome de usuário |
| senha_hash | VARCHAR(255) | Sim | Proposta de segurança | Hash da senha |
| ativo | BOOLEAN | Sim | Preliminar | Indica se pode acessar |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

A senha nunca deve ser armazenada em texto puro.

### 6.8. Perfil

Representa o conjunto de permissões de um usuário.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| nome | VARCHAR(100) | Sim | Preliminar | Nome do perfil |
| descricao | VARCHAR(500) | Não | Preliminar | Descrição |
| ativo | BOOLEAN | Sim | Preliminar | Indica se está ativo |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |

Perfis preliminares do MVP:

- Porteiro.
- Vigilante.
- Setor de Transporte.
- Administrador.

Setor de Segurança e SEGAI poderão ser incluídos posteriormente, caso suas necessidades sejam definidas.

### 6.9. Auditoria

Representa o histórico de operações importantes.

| Atributo | Tipo | Obrigatório no MVP | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| entidade | VARCHAR(100) | Sim | Preliminar | Entidade alterada |
| registro_id | UUID | Sim | Preliminar | Registro afetado |
| acao | VARCHAR(50) | Sim | Preliminar | Criação, alteração, correção ou encerramento |
| usuario_id | UUID | Sim | Preliminar | Usuário responsável |
| dados_anteriores | JSON | Não | Preliminar | Estado anterior |
| dados_novos | JSON | Não | Preliminar | Estado posterior |
| data_hora | TIMESTAMP | Sim | Preliminar | Data e hora da operação |

O campo `ip_origem` fica como evolução futura.

## 7. Entidades futuras

As seguintes entidades não fazem parte obrigatoriamente do MVP:

- Evento.
- Mototáxi.
- PermanenciaVeiculo.
- Ocorrencia.
- Permissao.
- PerfilPermissao.

Elas poderão ser adicionadas quando os respectivos fluxos forem validados e priorizados.

## 8. Relacionamentos

| Origem | Destino | Cardinalidade | Descrição |
|---|---|---|---|
| Pessoa | PessoaVeiculo | 1:N | Uma pessoa pode ter relações com vários veículos |
| Veículo | PessoaVeiculo | 1:N | Um veículo pode ter várias pessoas relacionadas |
| Pessoa | RegistroAcesso | 1:N | Uma pessoa pode aparecer em vários acessos |
| Veículo | RegistroAcesso | 1:N | Um veículo pode possuir vários acessos |
| CategoriaAcesso | RegistroAcesso | 1:N | Uma categoria classifica vários acessos |
| Veículo | UsoVeiculoInstitucional | 1:N | Um veículo pode ter várias viagens |
| Pessoa | UsoVeiculoInstitucional | 1:N | Uma pessoa pode conduzir várias viagens |
| RegistroAcesso | UsoVeiculoInstitucional | 0..1:0..1 | Associação opcional |
| Pessoa | Usuário | 1:0..1 | Uma pessoa pode ter uma conta |
| Perfil | Usuário | 1:N | Um perfil pode possuir vários usuários |
| Usuário | Auditoria | 1:N | Um usuário pode gerar vários registros de auditoria |

## 9. Modelo conceitual

```mermaid
erDiagram
    PESSOA ||--o{ PESSOA_VEICULO : "relaciona"
    VEICULO ||--o{ PESSOA_VEICULO : "possui"
    PESSOA ||--o{ REGISTRO_ACESSO : "conduz"
    VEICULO ||--o{ REGISTRO_ACESSO : "possui"
    CATEGORIA_ACESSO ||--o{ REGISTRO_ACESSO : "classifica"
    VEICULO ||--o{ USO_VEICULO_INSTITUCIONAL : "é utilizado em"
    PESSOA ||--o{ USO_VEICULO_INSTITUCIONAL : "conduz"
    REGISTRO_ACESSO ||--o| USO_VEICULO_INSTITUCIONAL : "pode relacionar"
    PESSOA ||--o| USUARIO : "possui"
    PERFIL ||--o{ USUARIO : "define"
    USUARIO ||--o{ AUDITORIA : "realiza"

    PESSOA {
        uuid id PK
        string nome
        string documento_tipo
        string documento_numero
        boolean ativo
    }

    VEICULO {
        uuid id PK
        string placa
        string tipo
        string identificacao_veiculo
        boolean eh_institucional
        boolean ativo
    }

    PESSOA_VEICULO {
        uuid id PK
        uuid pessoa_id FK
        uuid veiculo_id FK
        string tipo_relacao
        boolean ativo
    }

    CATEGORIA_ACESSO {
        uuid id PK
        string nome
        boolean ativo
    }

    REGISTRO_ACESSO {
        uuid id PK
        uuid veiculo_id FK
        uuid pessoa_id FK
        uuid categoria_id FK
        date data
        time horario_entrada
        time horario_saida
        string objetivo
        string status
    }

    USO_VEICULO_INSTITUCIONAL {
        uuid id PK
        uuid veiculo_id FK
        uuid motorista_id FK
        uuid registro_acesso_id FK
        date data_saida
        time horario_saida
        integer quilometragem_saida
        integer quilometragem_entrada
        string itinerario
        string status
    }

    USUARIO {
        uuid id PK
        uuid pessoa_id FK
        uuid perfil_id FK
        string username
        string senha_hash
        boolean ativo
    }

    PERFIL {
        uuid id PK
        string nome
        boolean ativo
    }

    AUDITORIA {
        uuid id PK
        string entidade
        uuid registro_id
        string acao
        uuid usuario_id FK
        timestamp data_hora
    }
```

## 10. Regras de integridade

### 10.1. Identificadores

- Todas as entidades devem possuir identificador único.
- O identificador deverá ser gerado automaticamente.
- UUID é uma decisão preliminar e poderá ser revisada na arquitetura.

### 10.2. Chaves estrangeiras

- `registro_acesso.veiculo_id` deve referenciar um veículo existente.
- `registro_acesso.pessoa_id` deve referenciar uma pessoa existente.
- `registro_acesso.categoria_id` deve referenciar uma categoria existente.
- `pessoa_veiculo.pessoa_id` deve referenciar uma pessoa existente.
- `pessoa_veiculo.veiculo_id` deve referenciar um veículo existente.
- `uso_veiculo_institucional.veiculo_id` deve referenciar um veículo existente.
- `uso_veiculo_institucional.motorista_id` deve referenciar uma pessoa existente.
- `usuario.pessoa_id` deve referenciar uma pessoa existente.
- `usuario.perfil_id` deve referenciar um perfil existente.
- `auditoria.usuario_id` deve referenciar um usuário existente.

### 10.3. Domínio

- A placa deverá possuir formato válido quando a regra for definida.
- A duplicidade de placa deverá ser tratada conforme a política de cadastro definida.
- O username deve ser único.
- A quilometragem de entrada não deve ser inferior à de saída, salvo correção autorizada.
- A data de fim de uma relação não deve ser anterior à data de início.
- Um registro encerrado não deve ser encerrado novamente.
- Uma viagem concluída não deve ser encerrada novamente.
- Um usuário inativo não deve iniciar novas operações.

### 10.4. Exclusão

- Registros históricos não devem ser excluídos fisicamente.
- Veículos com registros associados devem ser inativados.
- Pessoas com registros associados devem ser inativadas.
- Usuários com auditoria associada devem ser inativados.
- Perfis vinculados a usuários não devem ser excluídos fisicamente.

## 11. Estados dos registros

### 11.1. RegistroAcesso

| Estado | Descrição |
|---|---|
| aberto | Entrada registrada e saída ainda não registrada |
| encerrado | Saída registrada |
| pendente | Necessita de conferência ou correção |
| permanencia | Veículo permanece no campus, se o fluxo for incluído |
| recusado | Acesso recusado, se o fluxo for incluído |

### 11.2. UsoVeiculoInstitucional

| Estado | Descrição |
|---|---|
| em_uso | Veículo saiu e ainda não retornou |
| concluido | Veículo retornou |
| pendente_retorno | Saída registrada sem retorno localizado |
| corrigido | Registro sofreu correção autorizada |

### 11.3. Cadastros

| Estado | Descrição |
|---|---|
| ativo | Cadastro disponível |
| inativo | Cadastro não utilizado atualmente |
| pendente | Cadastro necessita de validação |
| bloqueado | Cadastro impedido, se essa regra for aprovada |

## 12. Modelo lógico preliminar

A ordem abaixo respeita as dependências entre tabelas.

```sql
CREATE TABLE pessoa (
    id UUID PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    documento_tipo VARCHAR(10),
    documento_numero VARCHAR(20),
    tipo_vinculo VARCHAR(50),
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE veiculo (
    id UUID PRIMARY KEY,
    placa VARCHAR(10),
    tipo VARCHAR(50),
    identificacao_veiculo VARCHAR(100),
    eh_institucional BOOLEAN NOT NULL DEFAULT FALSE,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE pessoa_veiculo (
    id UUID PRIMARY KEY,
    pessoa_id UUID NOT NULL REFERENCES pessoa(id),
    veiculo_id UUID NOT NULL REFERENCES veiculo(id),
    tipo_relacao VARCHAR(50) NOT NULL,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    data_inicio DATE,
    data_fim DATE,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categoria_acesso (
    id UUID PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao VARCHAR(500),
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE perfil (
    id UUID PRIMARY KEY,
    nome VARCHAR(100) NOT NULL UNIQUE,
    descricao VARCHAR(500),
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE usuario (
    id UUID PRIMARY KEY,
    pessoa_id UUID NOT NULL REFERENCES pessoa(id),
    perfil_id UUID NOT NULL REFERENCES perfil(id),
    username VARCHAR(50) NOT NULL UNIQUE,
    senha_hash VARCHAR(255) NOT NULL,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE registro_acesso (
    id UUID PRIMARY KEY,
    veiculo_id UUID NOT NULL REFERENCES veiculo(id),
    pessoa_id UUID NOT NULL REFERENCES pessoa(id),
    categoria_id UUID NOT NULL REFERENCES categoria_acesso(id),
    data DATE NOT NULL,
    horario_entrada TIME NOT NULL,
    horario_saida TIME,
    objetivo VARCHAR(500) NOT NULL,
    status VARCHAR(50) NOT NULL,
    criado_por_id UUID NOT NULL REFERENCES usuario(id),
    atualizado_por_id UUID REFERENCES usuario(id),
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE uso_veiculo_institucional (
    id UUID PRIMARY KEY,
    veiculo_id UUID NOT NULL REFERENCES veiculo(id),
    motorista_id UUID NOT NULL REFERENCES pessoa(id),
    registro_acesso_id UUID REFERENCES registro_acesso(id),
    data_saida DATE NOT NULL,
    horario_saida TIME NOT NULL,
    quilometragem_saida INTEGER NOT NULL,
    itinerario VARCHAR(500) NOT NULL,
    data_entrada DATE,
    horario_entrada TIME,
    quilometragem_entrada INTEGER,
    status VARCHAR(50) NOT NULL,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE auditoria (
    id UUID PRIMARY KEY,
    entidade VARCHAR(100) NOT NULL,
    registro_id UUID NOT NULL,
    acao VARCHAR(50) NOT NULL,
    usuario_id UUID NOT NULL REFERENCES usuario(id),
    dados_anteriores JSON,
    dados_novos JSON,
    data_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Observações:

- O SQL é lógico e preliminar.
- Não representa uma migração pronta para produção.
- A obrigatoriedade da placa ainda depende de validação.
- A tecnologia do banco ainda não foi definida.
- O tipo `JSON` deverá ser adaptado ao banco escolhido.
- Os domínios deverão ser implementados com validações adequadas.
- O modelo deverá ser revisado antes da criação das tabelas definitivas.

## 13. Dicionário de dados

| Tipo | Descrição |
|---|---|
| UUID | Identificador único universal |
| VARCHAR(n) | Texto variável com limite de tamanho |
| INTEGER | Número inteiro |
| BOOLEAN | Verdadeiro ou falso |
| DATE | Data |
| TIME | Horário |
| TIMESTAMP | Data e horário |
| JSON | Estrutura de dados em formato JSON |

### Domínios preliminares

| Domínio | Valores preliminares |
|---|---|
| tipo_relacao | responsável, condutor, motorista_institucional, passageiro |
| tipo_vinculo | servidor, aluno, terceirizado, visitante, prestador, outro |
| status_registro | aberto, encerrado, pendente |
| status_uso | em_uso, concluido, pendente_retorno, corrigido |
| perfil | porteiro, vigilante, setor_transporte, administrador |

Os valores ainda precisam ser validados.

## 14. Campos por fluxo

### 14.1. Fluxo geral de veículos

| Campo | Entidade | Situação |
|---|---|---|
| data | RegistroAcesso | Manter |
| veículo | Veículo | Manter, significado pendente |
| placa | Veículo | Manter, obrigatoriedade pendente |
| condutor | Pessoa | Manter |
| horário de entrada | RegistroAcesso | Manter |
| horário de saída | RegistroAcesso | Manter |
| objetivo | RegistroAcesso | Manter, formato pendente |
| categoria | CategoriaAcesso | Manter |
| usuário responsável | Usuário | Manter |
| assinatura manual | Auditoria ou autenticação | Avaliar substituição |

### 14.2. Fluxo institucional

| Campo | Entidade | Situação |
|---|---|---|
| veículo | Veículo | Manter |
| placa | Veículo | Manter, obrigatoriedade pendente |
| motorista | UsoVeiculoInstitucional | Manter |
| data de saída | UsoVeiculoInstitucional | Manter |
| horário de saída | UsoVeiculoInstitucional | Manter |
| quilometragem de saída | UsoVeiculoInstitucional | Manter |
| itinerário | UsoVeiculoInstitucional | Manter |
| horário de entrada | UsoVeiculoInstitucional | Manter no retorno |
| quilometragem de entrada | UsoVeiculoInstitucional | Manter no retorno |
| assinatura manual | Auditoria ou autenticação | Avaliar substituição |

### 14.3. Dados pendentes

| Campo ou decisão | Questão | Prioridade |
|---|---|---:|
| RG ou CPF | Será obrigatório? | Alta |
| Tipo de documento | Qual documento será aceito? | Alta |
| Campo “veículo” | Representa tipo, modelo, patrimônio ou frota? | Alta |
| Placa | Será obrigatória em todos os acessos? | Alta |
| Tipo de veículo | Quais opções oficiais serão utilizadas? | Alta |
| Objetivo | Texto, lista ou combinação? | Alta |
| Itinerário | Destino, trajeto ou ambos? | Alta |
| Assinatura | Será substituída por autenticação e auditoria? | Média |
| Patrimônio | Será necessário? | Média |
| Número de frota | Será necessário? | Média |
| Retenção | Qual será o prazo digital? | Alta |

## 15. Dados pessoais e controles de acesso

### 15.1. Dados pessoais

| Dado | Entidade | Classificação | Justificativa |
|---|---|---|---|
| nome | Pessoa | Dado pessoal | Identificação básica |
| RG ou CPF | Pessoa | Dado pessoal de identificação | Somente se necessário |
| tipo de vínculo | Pessoa | Dado pessoal institucional | Classificação do acesso |
| username | Usuário | Dado de autenticação | Acesso ao sistema |
| senha_hash | Usuário | Credencial protegida | Autenticação |

### 15.2. Perfis preliminares

| Perfil | Consultar registros | Registrar entrada/saída | Corrigir | Gerenciar usuários |
|---|---:|---:|---:|---:|
| Porteiro | Sim, dados operacionais | Sim | Não definido | Não |
| Vigilante | Sim, dados operacionais | Sim, conforme validação | Não definido | Não |
| Setor de Transporte | Sim | Conforme validação | Sim, conforme autorização | Não definido |
| Administrador | Conforme política | Conforme política | Conforme política | Sim |

Essa matriz é preliminar e deverá ser validada.

### 15.3. Proteção

- Senhas devem ser armazenadas somente como hash.
- RG ou CPF não deve aparecer em consultas gerais sem necessidade.
- Consultas, correções e exportações devem ser auditáveis.
- Dados pessoais devem ser coletados somente com finalidade definida.
- Usuários devem possuir apenas as permissões necessárias.
- A política de criptografia será definida na arquitetura e no documento de segurança.

## 16. Rastreabilidade

| Requisito ou decisão | Entidade(s) | Status |
|---|---|---|
| Cadastrar veículo | Veículo | Modelado preliminarmente |
| Cadastrar pessoa | Pessoa | Modelado preliminarmente |
| Associar pessoa e veículo | PessoaVeiculo | Modelado preliminarmente |
| Registrar entrada | RegistroAcesso | Modelado preliminarmente |
| Registrar saída | RegistroAcesso | Modelado preliminarmente |
| Registrar objetivo | RegistroAcesso | Modelado preliminarmente |
| Registrar placa | Veículo | Modelado preliminarmente |
| Registrar motorista | UsoVeiculoInstitucional | Modelado preliminarmente |
| Registrar quilometragem | UsoVeiculoInstitucional | Modelado preliminarmente |
| Registrar itinerário | UsoVeiculoInstitucional | Modelado preliminarmente |
| Consultar registros | RegistroAcesso | Modelado preliminarmente |
| Consultar por placa | Veículo e RegistroAcesso | Modelado preliminarmente |
| Consultar por motorista | Pessoa e UsoVeiculoInstitucional | Modelado preliminarmente |
| Consultar veículos sem saída | RegistroAcesso | Modelado preliminarmente |
| Conferir registros | RegistroAcesso e Auditoria | Modelado preliminarmente |
| Controlar perfis | Usuário e Perfil | Modelado preliminarmente |
| Registrar correções | Auditoria | Modelado preliminarmente |

## 17. Impactos do feedback do cliente

O feedback recebido provocou as seguintes decisões de modelagem:

- O modelo deve priorizar o MVP.
- Os campos dos formulários não serão automaticamente obrigatórios.
- As entidades futuras não devem ser implementadas antecipadamente.
- O modelo deve permitir simplificação do processo.
- Dados sem finalidade confirmada devem permanecer pendentes.
- Os Formulários nº 03 a nº 07 não serão modelados integralmente neste momento.
- Eventos, mototáxis, permanências e ocorrências podem ficar para versões posteriores.
- O modelo deve apoiar melhorias, não apenas reproduzir o papel.

## 18. Limitações

- O modelo ainda não foi validado formalmente.
- A obrigatoriedade da placa não foi confirmada por categoria.
- O significado do campo “veículo” ainda está pendente.
- RG ou CPF ainda não foi aprovado como dado obrigatório.
- As permissões definitivas ainda não foram aprovadas.
- O fluxo de veículos de discentes residentes ainda não está detalhado.
- Eventos, mototáxis, permanências e ocorrências ainda não estão consolidados.
- O banco específico ainda não foi escolhido.
- O SQL ainda não é uma migração de produção.
- A arquitetura ainda não foi definida.
- A política de retenção ainda não foi definida.

## 19. Próximas etapas

1. Validar o MVP com a equipe e o cliente.
2. Confirmar os campos mantidos e eliminados.
3. Confirmar a obrigatoriedade de RG ou CPF.
4. Confirmar o significado do campo “veículo”.
5. Confirmar os tipos oficiais de veículos.
6. Confirmar o formato do objetivo.
7. Confirmar o significado do itinerário.
8. Validar perfis e permissões.
9. Criar a Arquitetura Inicial.
10. Consolidar Segurança e Privacidade.
11. Ajustar o modelo conforme a arquitetura.
12. Criar migrações somente após aprovação.
13. Criar testes de integridade.
14. Atualizar a Issue #10.

## 20. Status final

**Documento:** Modelo de Dados — Controle de Acesso de Veículos.

**Versão:** 0.3.

**Status:** Preliminar — revisão técnica pendente de validação.

**Formulários considerados:** 7 de 7.

**Núcleo do MVP:** Formulários nº 01 e nº 02.

**Feedback do cliente:** Favorável à digitalização e à melhoria do processo atual.

**Validação pelo Setor de Transporte:** Pendente.

**Validação pela portaria:** Pendente.

**Validação dos perfis:** Pendente.

**Aprovação do modelo lógico:** Pendente.

**Arquitetura:** Pendente.

**Implementação:** Ainda não iniciada.

**Responsáveis pela documentação:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

A implementação do banco de dados e das migrações deverá aguardar a validação do MVP, do modelo e da arquitetura.

## 21. Mensagem de commit sugerida

```text
docs: align data model with preliminary mvp
```

## 22. Comentário sugerido para a Issue #10

```markdown
## Atualização

O Modelo de Dados foi revisado para refletir o MVP e o feedback recebido na apresentação.

Principais ajustes:

- Priorização dos Formulários nº 01 e nº 02.
- Separação entre entidades do MVP e entidades futuras.
- Revisão dos campos obrigatórios.
- Manutenção de RG ou CPF como pendência.
- Manutenção do significado do campo “veículo” como pendência.
- Inclusão da relação PessoaVeiculo.
- Separação entre RegistroAcesso e UsoVeiculoInstitucional.
- Inclusão de auditoria e histórico de correções.
- Redução de campos não confirmados.
- Inclusão dos impactos do feedback do cliente.
- Atualização da rastreabilidade.
- Atualização do status para modelagem preliminar.

**Versão:** 0.3.

**Status:** Preliminar — revisão técnica pendente de validação.

A implementação do banco de dados deverá aguardar a validação do MVP, dos campos e da arquitetura.
```