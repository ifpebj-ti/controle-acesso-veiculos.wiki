# Modelo de Dados — Controle de Acesso de Veículos

**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Projeto:** Controle de Acesso de Veículos  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Versão do documento:** 0.2  
**Status:** Preliminar — Revisão técnica pendente de validação  
**Data de referência:** Agosto de 2026  

---

## 1. Objetivo

Este documento define a modelagem de dados inicial do sistema de Controle de Acesso de Veículos do IFPE Campus Belo Jardim.

A modelagem considera:

- O foco inicial no controle de veículos, especialmente os Formulários nº 01 e nº 02.
- Os requisitos preliminares já levantados.
- As regras de negócio documentadas na Wiki.
- A necessidade de rastreabilidade, auditoria e integridade dos registros.
- A proteção de dados pessoais, incluindo nome e eventual RG ou CPF.
- A separação entre dados confirmados, preliminares, propostos e pendentes.

Este modelo servirá como base para:

- Implementação futura do banco de dados.
- Definição da arquitetura.
- Criação de validações.
- Implementação de controles de acesso.
- Definição de testes.

Este documento não representa o modelo físico definitivo nem autoriza a implementação automática de todos os campos apresentados.

## 2. Escopo da modelagem

### 2.1. Incluído no escopo inicial

- Veículos institucionais e externos.
- Placas.
- Condutores e motoristas.
- Relações entre pessoas e veículos.
- Registros de entrada e saída.
- Quilometragem de veículos institucionais.
- Itinerário de veículos institucionais.
- Objetivo do acesso.
- Categorias de acesso.
- Usuários do sistema.
- Perfis e permissões.
- Histórico de alterações.

### 2.2. Contexto ou expansão futura

- Eventos e atividades especiais.
- Mototáxis.
- Veículos que permanecem no campus.
- Ocorrências e recusas.
- Veículos de discentes residentes.
- Integração com os Formulários nº 03 a nº 07.

### 2.3. Fora do escopo inicial

- Controle geral de pedestres sem veículo.
- Reconhecimento facial.
- Automação da catraca ou cancela.
- Reconhecimento automático de placas.
- Controle de vagas.
- Integração com câmeras ou sensores.
- Controle geral de visitantes, servidores e terceirizados sem relação com veículos.

## 3. Classificação das informações

| Classificação | Significado |
|---|---|
| Confirmado em documento | Campo ou informação identificado diretamente nos formulários analisados. |
| Confirmado em reunião | Informação validada verbalmente por responsável pelo processo. |
| Informado | Relato de participante ainda sujeito a confirmação. |
| Preliminar | Decisão de modelagem utilizada para orientar o projeto. |
| Proposta | Solução sugerida, ainda não pertencente ao processo atual. |
| Futuro | Item previsto para evolução posterior. |
| Pendente | Informação que precisa ser confirmada antes da implementação definitiva. |
| Fora do escopo | Item não incluído no núcleo inicial. |

## 4. Entidades principais

As entidades preliminares são:

1. Pessoa.
2. Veículo.
3. PessoaVeículo.
4. CategoriaAcesso.
5. RegistroAcesso.
6. UsoVeiculoInstitucional.
7. Usuário.
8. Perfil.
9. Auditoria.

As entidades Evento, Mototáxi, PermanênciaVeículo e Ocorrência ficam documentadas como futuras ou dependentes da validação do MVP.

## 5. Entidades e atributos

### 5.1. Pessoa

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| nome | VARCHAR(200) | Sim | Confirmado em documento | Nome completo |
| documento_tipo | VARCHAR(10) | Não | Pendente | RG ou CPF, se necessário |
| documento_numero | VARCHAR(20) | Não | Pendente | Número do documento |
| documento_orgao | VARCHAR(20) | Não | Pendente | Órgão emissor, se aplicável |
| documento_uf | CHAR(2) | Não | Pendente | UF do documento |
| tipo_vinculo | VARCHAR(50) | Não | Pendente | Servidor, aluno, terceirizado ou visitante |
| ativo | BOOLEAN | Sim | Preliminar | Indica se o cadastro está ativo |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

Telefone e e-mail não fazem parte do núcleo confirmado e somente deverão ser adicionados se houver finalidade validada.

### 5.2. Veículo

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| placa | VARCHAR(10) | Pendente | Confirmado em documento | Placa do veículo |
| tipo | VARCHAR(50) | Pendente | Preliminar | Tipo padronizado do veículo |
| identificacao_veiculo | VARCHAR(100) | Pendente | Pendente | Campo “veículo” dos formulários |
| marca | VARCHAR(100) | Não | Futuro | Marca, se necessária |
| modelo | VARCHAR(100) | Não | Futuro | Modelo, se necessário |
| cor | VARCHAR(50) | Não | Futuro | Cor, se necessária |
| identificacao_patrimonial | VARCHAR(50) | Não | Pendente | Identificação patrimonial institucional |
| numero_frota | VARCHAR(50) | Não | Pendente | Número de frota institucional |
| eh_institucional | BOOLEAN | Sim | Preliminar | Indica se pertence ao campus |
| ativo | BOOLEAN | Sim | Preliminar | Indica se está ativo |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

A obrigatoriedade e o significado de `placa`, `tipo` e `identificacao_veiculo` precisam ser validados.

### 5.3. PessoaVeiculo

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| pessoa_id | UUID | Sim | Preliminar | Pessoa relacionada |
| veiculo_id | UUID | Sim | Preliminar | Veículo relacionado |
| tipo_relacao | VARCHAR(50) | Sim | Preliminar | Responsável, condutor autorizado ou motorista institucional |
| ativo | BOOLEAN | Sim | Preliminar | Indica se a relação está ativa |
| data_inicio | DATE | Não | Pendente | Início da relação |
| data_fim | DATE | Não | Pendente | Fim da relação |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

Essa entidade evita uma relação rígida de Pessoa para Veículo. Uma pessoa pode estar relacionada a vários veículos e um veículo pode estar relacionado a várias pessoas.

### 5.4. CategoriaAcesso

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| nome | VARCHAR(100) | Sim | Preliminar | Nome da categoria |
| descricao | VARCHAR(500) | Não | Preliminar | Descrição da categoria |
| requer_veiculo | BOOLEAN | Sim | Preliminar | Indica se exige veículo |
| requer_documento | BOOLEAN | Não | Pendente | Indica se exige RG ou CPF |
| ativo | BOOLEAN | Sim | Preliminar | Indica se a categoria está ativa |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |

Categorias preliminares: visitante com veículo, terceirizado com veículo, veículo institucional, discente residente, evento, treino ou jogo, caminhada com veículo, mototáxi, permanência excepcional e outro acesso autorizado.

### 5.5. RegistroAcesso

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| veiculo_id | UUID | Sim | Confirmado em documento | Veículo relacionado |
| pessoa_id | UUID | Sim | Confirmado em documento | Condutor relacionado |
| categoria_id | UUID | Sim | Preliminar | Categoria do acesso |
| data | DATE | Sim | Confirmado em documento | Data do registro |
| horario_entrada | TIME | Sim | Confirmado em documento | Horário de entrada |
| horario_saida | TIME | Não | Confirmado em documento | Horário de saída |
| objetivo | VARCHAR(500) | Pendente | Confirmado em documento | Objetivo do acesso |
| itinerario | VARCHAR(500) | Não | Confirmado em documento | Itinerário, quando aplicável |
| quilometragem_saida | INTEGER | Não | Confirmado em documento | Quilometragem institucional |
| quilometragem_entrada | INTEGER | Não | Confirmado em documento | Quilometragem institucional |
| status | VARCHAR(50) | Sim | Preliminar | Entrada, saída, permanência ou recusa |
| observacoes | VARCHAR(1000) | Não | Proposta | Observações adicionais |
| criado_por_id | UUID | Sim | Preliminar | Usuário que criou o registro |
| atualizado_por_id | UUID | Não | Preliminar | Usuário da última atualização |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

O nome e a assinatura do porteiro são representados, no modelo digital, pelo usuário autenticado e pelo histórico da operação. A necessidade de armazenar uma assinatura digital específica ainda é pendente.

### 5.6. UsoVeiculoInstitucional

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| veiculo_id | UUID | Sim | Confirmado em documento | Veículo utilizado |
| motorista_id | UUID | Sim | Confirmado em documento | Motorista responsável |
| registro_acesso_id | UUID | Não | Preliminar | Registro geral associado, quando existir |
| data_saida | DATE | Sim | Confirmado em documento | Data de saída |
| horario_saida | TIME | Sim | Confirmado em documento | Horário de saída |
| quilometragem_saida | INTEGER | Sim | Confirmado em documento | Quilometragem de saída |
| itinerario | VARCHAR(500) | Sim | Confirmado em documento | Itinerário |
| data_entrada | DATE | Não | Confirmado em documento | Data de retorno |
| horario_entrada | TIME | Não | Confirmado em documento | Horário de retorno |
| quilometragem_entrada | INTEGER | Não | Confirmado em documento | Quilometragem de entrada |
| status | VARCHAR(50) | Sim | Preliminar | Em uso, concluído ou pendente de retorno |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |

O vínculo com `RegistroAcesso` é opcional porque o Formulário nº 01 possui fluxo próprio de saída e retorno de veículo institucional.

### 5.7. Usuário

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| pessoa_id | UUID | Sim | Preliminar | Pessoa vinculada ao usuário |
| perfil_id | UUID | Sim | Preliminar | Perfil de acesso |
| username | VARCHAR(50) | Sim | Preliminar | Nome de usuário |
| senha_hash | VARCHAR(255) | Sim | Proposta de segurança | Hash da senha |
| ativo | BOOLEAN | Sim | Preliminar | Indica se pode acessar |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |
| atualizado_em | TIMESTAMP | Sim | Preliminar | Data de atualização |
| ultimo_acesso | TIMESTAMP | Não | Futuro | Último acesso |

A senha nunca deve ser armazenada em texto puro. O campo deve conter somente um hash produzido por algoritmo adequado de derivação de senha. A tecnologia específica será definida na arquitetura.

### 5.8. Perfil

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| nome | VARCHAR(100) | Sim | Preliminar | Nome do perfil |
| descricao | VARCHAR(500) | Não | Preliminar | Descrição |
| ativo | BOOLEAN | Sim | Preliminar | Indica se está ativo |
| criado_em | TIMESTAMP | Sim | Preliminar | Data de criação |

Perfis preliminares: porteiro, vigilante, Setor de Transporte, Setor de Segurança, SEGAI e administrador.

A estrutura definitiva de permissões ainda será definida. Uma entidade `Permissao` e uma tabela associativa `PerfilPermissao` poderão ser criadas futuramente.

### 5.9. Auditoria

| Atributo | Tipo | Obrigatório | Classificação | Descrição |
|---|---|---:|---|---|
| id | UUID | Sim | Preliminar | Identificador único |
| entidade | VARCHAR(100) | Sim | Preliminar | Entidade alterada |
| registro_id | UUID | Sim | Preliminar | Identificador do registro alterado |
| acao | VARCHAR(50) | Sim | Preliminar | Criação, alteração, correção, recusa ou consulta autorizada |
| usuario_id | UUID | Sim | Preliminar | Usuário responsável |
| dados_anteriores | JSON | Não | Preliminar | Estado anterior |
| dados_novos | JSON | Não | Preliminar | Estado posterior |
| data_hora | TIMESTAMP | Sim | Preliminar | Data e hora da ação |
| ip_origem | VARCHAR(50) | Não | Futuro | Origem técnica da operação |

## 6. Entidades futuras

As entidades abaixo não fazem parte obrigatoriamente do primeiro incremento:

- Evento.
- Mototáxi.
- PermanenciaVeiculo.
- Ocorrencia.

Elas poderão ser adicionadas após a validação do MVP e das regras correspondentes.

## 7. Relacionamentos

| Origem | Destino | Cardinalidade | Descrição |
|---|---|---|---|
| Pessoa | PessoaVeiculo | 1:N | Uma pessoa pode ter várias relações com veículos |
| Veículo | PessoaVeiculo | 1:N | Um veículo pode ter várias pessoas relacionadas |
| Pessoa | RegistroAcesso | 1:N | Uma pessoa pode aparecer como condutor em vários registros |
| Veículo | RegistroAcesso | 1:N | Um veículo pode possuir vários registros |
| CategoriaAcesso | RegistroAcesso | 1:N | Uma categoria classifica vários registros |
| Veículo | UsoVeiculoInstitucional | 1:N | Um veículo pode possuir várias viagens institucionais |
| Pessoa | UsoVeiculoInstitucional | 1:N | Uma pessoa pode conduzir várias viagens |
| RegistroAcesso | UsoVeiculoInstitucional | 0..1:0..1 | Associação opcional entre os fluxos |
| Pessoa | Usuário | 1:0..1 | Uma pessoa pode possuir uma conta de usuário |
| Perfil | Usuário | 1:N | Um perfil pode possuir vários usuários |
| Usuário | Auditoria | 1:N | Um usuário pode gerar vários registros de auditoria |

## 8. Modelo conceitual

```mermaid
erDiagram
    PESSOA ||--o{ PESSOA_VEICULO : "relaciona"
    VEICULO ||--o{ PESSOA_VEICULO : "possui"
    PESSOA ||--o{ REGISTRO_ACESSO : "conduz"
    VEICULO ||--o{ REGISTRO_ACESSO : "possui"
    CATEGORIA_ACESSO ||--o{ REGISTRO_ACESSO : "classifica"
    VEICULO ||--o{ USO_VEICULO_INSTITUCIONAL : "é utilizado em"
    PESSOA ||--o{ USO_VEICULO_INSTITUCIONAL : "conduz"
    REGISTRO_ACESSO ||--o| USO_VEICULO_INSTITUCIONAL : "pode originar"
    PESSOA ||--o| USUARIO : "possui"
    PERFIL ||--o{ USUARIO : "define"
    USUARIO ||--o{ AUDITORIA : "realiza"

    PESSOA {
        uuid id PK
        string nome
        string documento_tipo
        string documento_numero
        string tipo_vinculo
        boolean ativo
    }

    VEICULO {
        uuid id PK
        string placa UK
        string tipo
        string identificacao_veiculo
        string identificacao_patrimonial
        string numero_frota
        boolean eh_institucional
        boolean ativo
    }

    PESSOA_VEICULO {
        uuid id PK
        uuid pessoa_id FK
        uuid veiculo_id FK
        string tipo_relacao
        boolean ativo
        date data_inicio
        date data_fim
    }

    CATEGORIA_ACESSO {
        uuid id PK
        string nome
        boolean requer_veiculo
        boolean requer_documento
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
        string username UK
        string senha_hash
        boolean ativo
    }

    PERFIL {
        uuid id PK
        string nome
        string descricao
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

## 9. Regras de integridade

### 9.1. Identificadores

- Todas as entidades devem possuir identificador único.
- O identificador deverá ser gerado automaticamente.
- UUID é uma decisão preliminar de modelagem e poderá ser revisada na arquitetura.

### 9.2. Chaves estrangeiras

- `registro_acesso.veiculo_id` deve referenciar veículo existente.
- `registro_acesso.pessoa_id` deve referenciar pessoa existente.
- `registro_acesso.categoria_id` deve referenciar categoria existente.
- `pessoa_veiculo.pessoa_id` deve referenciar pessoa existente.
- `pessoa_veiculo.veiculo_id` deve referenciar veículo existente.
- `uso_veiculo_institucional.veiculo_id` deve referenciar veículo existente.
- `uso_veiculo_institucional.motorista_id` deve referenciar pessoa existente.
- `usuario.pessoa_id` deve referenciar pessoa existente.
- `usuario.perfil_id` deve referenciar perfil existente.
- `auditoria.usuario_id` deve referenciar usuário existente.

### 9.3. Domínio

- A placa deve possuir formato válido quando a validação for definida.
- A placa não deve possuir duplicidade entre veículos ativos.
- O username deve ser único.
- A data de saída não pode ser anterior à data de entrada no mesmo fluxo.
- O horário de saída não pode ser anterior ao horário de entrada quando ocorrer no mesmo dia.
- A quilometragem de entrada não deve ser inferior à quilometragem de saída, salvo correção autorizada.
- A data de fim da relação PessoaVeiculo não deve ser anterior à data de início.

### 9.4. Exclusão

- Registros históricos não devem ser excluídos fisicamente.
- Veículos com registros associados devem ser inativados, não apagados.
- Pessoas com registros associados devem ser inativadas, não apagadas.
- Usuários com auditoria associada devem ser inativados, não apagados.
- Perfis vinculados a usuários não devem ser apagados fisicamente.

## 10. Estados dos registros

### 10.1. RegistroAcesso

| Estado | Descrição |
|---|---|
| entrada | Veículo entrou e o acesso está aberto |
| saida | Veículo saiu e o acesso foi encerrado |
| permanencia | Veículo permanece no campus |
| recusa | A tentativa de acesso foi recusada |
| pendente | Registro necessita de conferência ou encerramento |

### 10.2. UsoVeiculoInstitucional

| Estado | Descrição |
|---|---|
| em_uso | Veículo saiu e ainda não retornou |
| concluido | Veículo retornou e o registro foi encerrado |
| pendente_retorno | Saída registrada sem retorno localizado |
| corrigido | Registro sofreu correção autorizada |

### 10.3. Veículo e Pessoa

| Estado | Descrição |
|---|---|
| ativo | Cadastro ou relação em uso |
| inativo | Cadastro ou relação não utilizado atualmente |
| bloqueado | Acesso ou utilização impedida, se essa regra for aprovada |
| pendente | Necessita de validação |

## 11. Modelo lógico preliminar

A ordem abaixo respeita as dependências entre tabelas.

```sql
CREATE TABLE pessoa (
    id UUID PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    documento_tipo VARCHAR(10),
    documento_numero VARCHAR(20),
    documento_orgao VARCHAR(20),
    documento_uf CHAR(2),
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
    identificacao_patrimonial VARCHAR(50),
    numero_frota VARCHAR(50),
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
    requer_veiculo BOOLEAN NOT NULL DEFAULT TRUE,
    requer_documento BOOLEAN,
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
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    ultimo_acesso TIMESTAMP
);

CREATE TABLE registro_acesso (
    id UUID PRIMARY KEY,
    veiculo_id UUID NOT NULL REFERENCES veiculo(id),
    pessoa_id UUID NOT NULL REFERENCES pessoa(id),
    categoria_id UUID NOT NULL REFERENCES categoria_acesso(id),
    data DATE NOT NULL,
    horario_entrada TIME,
    horario_saida TIME,
    objetivo VARCHAR(500),
    itinerario VARCHAR(500),
    quilometragem_saida INTEGER,
    quilometragem_entrada INTEGER,
    status VARCHAR(50) NOT NULL,
    observacoes VARCHAR(1000),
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
    data_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    ip_origem VARCHAR(50)
);
```

Observações:

- O SQL é lógico e preliminar; não representa ainda uma migração pronta para produção.
- A nulabilidade de placa, objetivo e horário deverá ser ajustada após validação dos fluxos.
- A implementação deve definir o banco de dados e o tipo JSON compatível.
- Restrições específicas de formato e unicidade deverão ser definidas na arquitetura.

## 12. Dicionário de dados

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
| tipo_relacao | responsável, condutor_autorizado, motorista_institucional, passageiro |
| tipo_vinculo | servidor, aluno, terceirizado, visitante, prestador, outro |
| status_registro | entrada, saida, permanencia, recusa, pendente |
| status_uso | em_uso, concluido, pendente_retorno, corrigido |
| perfil | porteiro, vigilante, setor_transporte, setor_seguranca, segai, administrador |

Os domínios ainda precisam ser validados com o cliente.

## 13. Campos obrigatórios e opcionais

### 13.1. Formulário nº 01

| Campo do formulário | Modelo preliminar | Obrigatoriedade atual |
|---|---|---|
| data | RegistroAcesso ou UsoVeiculoInstitucional | Confirmada no documento |
| porteiro | Usuario e auditoria | Confirmada no documento |
| assinatura do porteiro | Auditoria ou campo específico | Pendente |
| veículo | Veiculo.identificacao_veiculo | Confirmado, significado pendente |
| placa | Veiculo.placa | Confirmado, obrigatoriedade pendente |
| quilometragem de saída | UsoVeiculoInstitucional.quilometragem_saida | Confirmada no documento |
| horário de saída | UsoVeiculoInstitucional.horario_saida | Confirmada no documento |
| quilometragem de entrada | UsoVeiculoInstitucional.quilometragem_entrada | Confirmada no documento, preenchimento no retorno |
| horário de entrada | UsoVeiculoInstitucional.horario_entrada | Confirmada no documento, preenchimento no retorno |
| motorista | UsoVeiculoInstitucional.motorista_id | Confirmada no documento |
| itinerário | UsoVeiculoInstitucional.itinerario | Confirmado, significado pendente |

### 13.2. Formulário nº 02

| Campo do formulário | Modelo preliminar | Obrigatoriedade atual |
|---|---|---|
| data | RegistroAcesso.data | Confirmada no documento |
| porteiro | RegistroAcesso.criado_por_id | Confirmada no documento |
| assinatura do porteiro | Auditoria ou campo específico | Pendente |
| nome completo do condutor | RegistroAcesso.pessoa_id | Confirmada no documento |
| RG ou CPF | Pessoa.documento_tipo e documento_numero | Pendente |
| veículo | Veiculo.identificacao_veiculo | Confirmado, significado pendente |
| placa | Veiculo.placa | Confirmado, obrigatoriedade pendente |
| horário de entrada | RegistroAcesso.horario_entrada | Confirmada no documento |
| horário de saída | RegistroAcesso.horario_saida | Confirmada no documento, preenchimento na saída |
| objetivo | RegistroAcesso.objetivo | Confirmado, formato pendente |

## 14. Dados pendentes de confirmação

| Dado ou decisão | Questão | Prioridade |
|---|---|---:|
| documento_tipo e documento_numero | RG ou CPF é obrigatório no acesso veicular? | Alta |
| identificacao_veiculo | O campo “veículo” significa tipo, modelo, frota ou patrimônio? | Alta |
| placa | A placa é obrigatória em todas as categorias? | Alta |
| tipo | Quais são os tipos oficiais de veículos? | Alta |
| objetivo | Será texto livre, lista ou combinação? | Alta |
| itinerario | Representa destino, trajeto ou ambos? | Alta |
| identificacao_patrimonial | Veículos institucionais possuem identificação patrimonial? | Média |
| numero_frota | Existe número de frota? | Média |
| assinatura | Será necessário armazenar assinatura digital? | Média |
| tipo_vinculo | Quais vínculos serão necessários no MVP? | Média |
| retenção | Qual será o prazo de retenção digital? | Alta |
| permissões | Quais perfis poderão consultar, corrigir e exportar? | Alta |

## 15. Dados pessoais e controles de acesso

### 15.1. Dados pessoais identificados

| Dado | Entidade | Classificação | Justificativa |
|---|---|---|---|
| nome | Pessoa | Dado pessoal | Identificação básica |
| RG ou CPF | Pessoa | Dado pessoal de identificação | Identificação do condutor, se necessário |
| tipo de vínculo | Pessoa | Dado pessoal institucional | Classificação relacionada ao acesso |
| username | Usuário | Dado de autenticação | Acesso ao sistema |
| senha_hash | Usuário | Credencial protegida | Autenticação, sem senha em texto puro |

Telefone e e-mail não fazem parte do núcleo confirmado e não devem ser coletados sem finalidade validada.

### 15.2. Controles preliminares

| Perfil | Nome | RG/CPF | Editar registros | Exportar |
|---|---:|---:|---:|---:|
| Porteiro | Sim | Conforme necessidade validada | Registro operacional | Não definido |
| Vigilante | Sim | Conforme necessidade validada | Registro operacional | Não definido |
| Setor de Transporte | Sim | Conforme autorização | Conferência e correção | Conforme autorização |
| Setor de Segurança | Conforme necessidade | Não definido | Não definido | Não definido |
| SEGAI | Conforme necessidade | Conforme autorização | Dados de residentes, se aprovado | Não definido |
| Administrador | Sim | Conforme política | Administração técnica | Conforme autorização |

Essa matriz é preliminar. O acesso deve observar o princípio do menor privilégio.

### 15.3. Medidas de proteção

- Senhas nunca devem ser armazenadas em texto puro.
- O campo de documento deve ter acesso restrito.
- RG ou CPF não deve aparecer em consultas gerais sem necessidade.
- Operações de consulta, alteração e exportação devem ser auditáveis.
- A exportação deve ser restrita a perfis autorizados.
- A política definitiva de criptografia será definida na arquitetura e segurança.

## 16. Rastreabilidade

### 16.1. Requisitos

| Requisito | Entidade(s) | Status |
|---|---|---|
| Cadastrar veículo | Veiculo | Modelado preliminarmente |
| Cadastrar pessoa | Pessoa | Modelado preliminarmente |
| Associar pessoa e veículo | PessoaVeiculo | Modelado preliminarmente |
| Registrar entrada | RegistroAcesso | Modelado preliminarmente |
| Registrar saída | RegistroAcesso | Modelado preliminarmente |
| Registrar motorista | UsoVeiculoInstitucional | Modelado preliminarmente |
| Registrar quilometragem | UsoVeiculoInstitucional | Modelado preliminarmente |
| Registrar itinerário | UsoVeiculoInstitucional | Modelado preliminarmente |
| Registrar objetivo | RegistroAcesso | Modelado preliminarmente |
| Registrar placa | Veiculo | Modelado preliminarmente |
| Consultar registros | RegistroAcesso | Modelado preliminarmente |
| Consultar por placa | Veiculo e RegistroAcesso | Modelado preliminarmente |
| Consultar por motorista | Pessoa e UsoVeiculoInstitucional | Modelado preliminarmente |
| Consultar por período | RegistroAcesso | Modelado preliminarmente |
| Consultar veículos sem saída | RegistroAcesso | Modelado preliminarmente |
| Conferir registros | RegistroAcesso e Auditoria | Modelado preliminarmente |
| Controlar permissões | Usuário e Perfil | Modelado preliminarmente |
| Registrar correções | Auditoria | Modelado preliminarmente |

### 16.2. Regras de negócio

| Regra | Entidade(s) | Status |
|---|---|---|
| Porteiro realiza preenchimento inicial | Usuário e RegistroAcesso | Modelado preliminarmente |
| Vigilante assume continuidade | Usuário e RegistroAcesso | Modelado preliminarmente |
| Setor de Transporte confere registros | RegistroAcesso e Auditoria | Modelado preliminarmente |
| Veículo institucional possui motorista | UsoVeiculoInstitucional | Modelado preliminarmente |
| Veículo institucional possui quilometragem | UsoVeiculoInstitucional | Modelado preliminarmente |
| Veículo institucional possui itinerário | UsoVeiculoInstitucional | Modelado preliminarmente |
| Correções preservam histórico | Auditoria | Modelado preliminarmente |
| Controle por perfil | Usuário e Perfil | Modelado preliminarmente |

## 17. Limitações do modelo

- O modelo ainda não foi validado formalmente pelo Setor de Transporte.
- As regras de documentos pessoais ainda estão pendentes.
- A obrigatoriedade da placa ainda precisa ser confirmada por categoria.
- O significado do campo “veículo” ainda precisa ser definido.
- O tratamento de eventos, mototáxis, permanências e ocorrências ainda é preliminar ou futuro.
- A relação com veículos de discentes residentes ainda não está detalhada.
- O modelo físico dependerá da arquitetura e da tecnologia escolhida.
- As permissões definitivas ainda não foram aprovadas.
- O SQL apresentado é lógico e preliminar, não uma migração de produção.

## 18. Próximas etapas

1. Revisar o modelo com a equipe.
2. Validar entidades e atributos com o Setor de Transporte.
3. Confirmar os campos obrigatórios dos Formulários nº 01 e nº 02.
4. Confirmar as regras de RG, CPF, placa, veículo e itinerário.
5. Validar perfis e permissões.
6. Atualizar a Issue #10.
7. Definir a arquitetura inicial.
8. Ajustar o modelo conforme a tecnologia escolhida.
9. Criar migrações somente após a aprovação do modelo lógico.
10. Criar testes de integridade e validação.

## 19. Status final

**Documento:** Modelo de Dados — Controle de Acesso de Veículos.

**Versão:** 0.2.

**Status:** Preliminar — Revisão técnica pendente de validação.

**Formulários considerados:** 7 de 7.

**Núcleo inicial:** Formulários nº 01 e nº 02.

**Validação pelo Setor de Transporte:** Pendente.

**Validação pela portaria:** Pendente.

**Validação dos perfis:** Pendente.

**Aprovação do modelo lógico:** Pendente.

**Responsáveis pela documentação:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

## 20. Mensagem de commit sugerida

```text
docs: add preliminary data model v0.2
```

## 21. Comentário sugerido para a Issue #10

```markdown
## Atualização

O Modelo de Dados preliminar foi elaborado e revisado tecnicamente.

O documento contempla:

- Entidades principais do MVP.
- Pessoas e veículos.
- Relação entre pessoas e veículos.
- Registros de entrada e saída.
- Veículos institucionais.
- Quilometragem e itinerário.
- Categorias de acesso.
- Usuários e perfis.
- Auditoria.
- Relacionamentos e cardinalidades.
- Regras de integridade.
- Modelo conceitual em Mermaid.
- Modelo lógico preliminar.
- Dicionário de dados.
- Dados pessoais e controles de acesso.
- Rastreabilidade com requisitos e regras de negócio.
- Pendências de validação.

**Versão:** 0.2.

**Status:** Preliminar — revisão técnica pendente de validação.

A implementação do banco de dados e das migrações deve aguardar a validação do modelo com o Setor de Transporte e a definição da arquitetura.
```