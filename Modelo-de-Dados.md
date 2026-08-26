# Modelo de Dados

**Banco:** PostgreSQL 16

**Mapeamento:** Entity Framework Core 10 com Fluent API

**Estado:** persistência inicial na `main`; alinhamento do MVP em revisão no PR #27

**Referências:** Issues #10, #20 e #23

## Escopo

O modelo atende aos dois fluxos prioritários:

- entrada e saída geral de veículos, baseado no Formulário nº 02;
- saída e retorno de veículos institucionais, baseado no Formulário nº 01.

O PR #27 mantém nove entidades no schema `dbo`. Até o merge, as alterações
descritas como “em revisão” ainda não fazem parte da `main`.

## Diagrama de relacionamentos

```mermaid
erDiagram
    PESSOA ||--o{ PESSOA_VEICULO : possui_vinculo
    VEICULO ||--o{ PESSOA_VEICULO : possui_vinculo
    PESSOA ||--o| USUARIO : pode_possuir
    PERFIL ||--o{ USUARIO : classifica
    PESSOA ||--o{ REGISTRO_ACESSO : conduz
    VEICULO ||--o{ REGISTRO_ACESSO : participa
    CATEGORIA_ACESSO ||--o{ REGISTRO_ACESSO : classifica
    USUARIO ||--o{ REGISTRO_ACESSO : cria
    VEICULO ||--o{ USO_VEICULO_INSTITUCIONAL : utiliza
    PESSOA ||--o{ USO_VEICULO_INSTITUCIONAL : dirige
    REGISTRO_ACESSO o|--o{ USO_VEICULO_INSTITUCIONAL : relaciona
    USUARIO ||--o{ USO_VEICULO_INSTITUCIONAL : registra
    USUARIO ||--o{ AUDITORIA : executa
```

As relações de usuário criador e atualizador são FKs separadas. O diagrama
apresenta somente a visão principal para permanecer legível.

## Entidades

### Pessoa — `dbo.pessoas`

| Campo | Obrigatório | Observação |
|---|:---:|---|
| `id` | Sim | Chave inteira gerada pelo banco |
| `nome` | Sim | Nome necessário ao fluxo operacional |
| `documento_tipo` | Não | Deve ser informado junto com o número |
| `documento_numero` | Não | Índice único parcial quando preenchido |
| `tipo_vinculo` | Não | Ex.: servidor, visitante ou terceirizado; valores dependem de validação |
| `email` | Não | Índice único parcial quando preenchido |
| `ativo` | Sim | Exclusão lógica |
| `data_criacao` | Sim | UTC |
| `data_alteracao` | Não | UTC |

Documento não é obrigatório por padrão. Essa decisão aplica minimização de
dados até que necessidade e finalidade sejam validadas institucionalmente.

### Veículo — `dbo.veiculos`

| Campo | Obrigatório | Observação |
|---|:---:|---|
| `id` | Sim | Chave primária |
| `placa` | Condicional | Única quando preenchida |
| `tipo` | Não | Classificação ainda sujeita à validação |
| `identificacao_veiculo` | Condicional | Identificação alternativa à placa |
| `eh_institucional` | Sim | Diferencia veículo institucional |
| `marca`, `modelo`, `cor`, `ano` | Não | Dados complementares |
| `ativo`, `data_criacao`, `data_alteracao` | Conforme padrão | Ciclo de vida |

Placa ou identificação alternativa deve estar presente. Isso evita impedir
registros legítimos quando a placa não for aplicável ou estiver indisponível.

### PessoaVeiculo — `dbo.pessoas_veiculos`

Representa a relação muitos-para-muitos entre pessoa e veículo.

| Campo | Obrigatório | Observação |
|---|:---:|---|
| `pessoa_id`, `veiculo_id` | Sim | Chaves estrangeiras |
| `tipo_relacao` | Sim | Ex.: proprietário, condutor autorizado |
| `data_inicio`, `data_fim` | Não | Vigência; fim não pode anteceder início |
| `ativo`, `data_criacao`, `data_alteracao` | Conforme padrão | Ciclo de vida |

A combinação pessoa, veículo e tipo de relação é única.

### CategoriaAcesso — `dbo.categorias_acesso`

Contém nome único, descrição opcional, validade opcional em dias, situação e
timestamps. Validade negativa não é aceita.

### Perfil — `dbo.perfis`

Contém nome único, descrição opcional, situação e timestamps. A entidade prepara
o modelo para autorização, mas as permissões ainda não foram implementadas.

### Usuario — `dbo.usuarios`

Relaciona uma pessoa a um perfil e armazena e-mail único e `senha_hash`. Senha
em texto simples não faz parte do modelo. A estratégia de autenticação e hash
ainda deve ser definida antes de uso real.

### RegistroAcesso — `dbo.registros_acesso`

Registra veículo, condutor, categoria, entrada, saída opcional, objetivo,
status, observação e usuários responsáveis pela criação e atualização.

Estados:

```text
Aberto ── registrar saída ──> Encerrado
  └────── marcar pendência ─> Pendente
```

Invariantes implementadas no domínio:

- IDs obrigatórios devem ser positivos;
- objetivo é obrigatório;
- saída não pode anteceder entrada;
- registro encerrado não pode ser encerrado novamente;
- alteração registra o usuário responsável.

### UsoVeiculoInstitucional — `dbo.usos_veiculos_institucionais`

Registra veículo institucional, motorista, saída, quilometragem inicial,
itinerário, retorno opcional e usuários responsáveis. Pode ser relacionado a um
registro de acesso.

Estados:

```text
EmUso ── registrar retorno ──> Concluido
  └──── marcar pendência ────> PendenteRetorno
```

O retorno não pode anteceder a saída e a quilometragem final não pode ser menor
que a inicial.

### Auditoria — `dbo.auditorias`

Registra data/hora, tipo de ação, entidade, ID afetado, usuário, detalhes e os
estados anterior e posterior em `jsonb`. A tabela existe como fundação; o
mecanismo automático de geração da trilha ainda não está implementado.

Tipos de ação: inclusão, alteração, exclusão, consulta, login e logout.

## Integridade e índices

- chaves estrangeiras explícitas para relações do domínio;
- índices únicos para nomes de perfil e categoria;
- índices únicos parciais para placa, e-mail e documento quando preenchidos;
- índices para status e datas usados em consultas operacionais;
- restrições para pares de documento e identificação do veículo;
- exclusão de cadastros representada por `ativo`, quando aplicável;
- timestamps armazenados como `timestamp with time zone`.

Os detalhes físicos definitivos permanecem nas classes `*Configuration` e nas
migrations versionadas, que são a fonte executável do schema.

## Migrations

| Migration | Estado | Finalidade |
|---|---|---|
| `InitialCreate` | Na `main` | Persistência inicial da Issue #20 |
| `AlignMvpDataModel` | PR #27 | Evolução para o modelo dos Formulários nº 01 e nº 02 |

A migration de alinhamento:

- preserva pessoas, veículos e vínculos existentes;
- transforma o vínculo direto antigo em `pessoas_veiculos`;
- cria uso institucional e novos relacionamentos;
- interrompe se existirem registros de acesso legados, pois objetivo e usuários
  responsáveis não podem ser inferidos sem risco de corrupção semântica.

Antes de aplicar em banco compartilhado, deve existir backup e plano de
regularização para registros legados. Migrations já aplicadas não devem ser
editadas retroativamente.

## Dados pessoais e retenção

- coletar documento somente quando a finalidade estiver validada;
- nunca usar dados pessoais reais em testes ou exemplos;
- restringir consultas e exportações por autorização futura;
- definir retenção e descarte com responsáveis institucionais;
- não registrar documento, senha ou connection string em logs;
- manter trilha de correções sem expor dados desnecessários.

## Pendências

- validar tipos de vínculo, veículo e relação;
- definir obrigatoriedade do documento por categoria;
- definir permissões por perfil;
- implementar casos de uso e validações na Application;
- automatizar auditoria;
- criar testes de integração com PostgreSQL;
- definir retenção, backup e recuperação.

**Última revisão:** 26 de agosto de 2026 — Issue #8 e PR #27.
