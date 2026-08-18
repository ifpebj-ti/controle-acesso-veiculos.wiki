# Requisitos e Backlog

## 1. Objetivo

Este documento reúne os requisitos preliminares, as histórias de usuário, os critérios de aceite, as prioridades e as pendências identificadas durante o levantamento do processo de controle de acesso e movimentação de veículos do IFPE Campus Belo Jardim.

Os requisitos foram elaborados a partir de:

- Conversa com porteiros da portaria.
- Conversa com uma porteira em início de atividade.
- Reunião com Eurico Lopes, do Setor de Transporte.
- Informações preliminares sobre os formulários utilizados.
- Observações sobre troca de turno, horários de pico e arquivamento.
- Discussões iniciais da equipe sobre possíveis soluções.

Este documento ainda é preliminar e deverá ser atualizado após a análise dos sete formulários e novas validações com os responsáveis pelo processo.

## 2. Escopo dos requisitos

O projeto está direcionado ao controle de acesso e movimentação de veículos.

O sistema deverá considerar pessoas quando elas estiverem relacionadas a um veículo, como:

- Condutor.
- Responsável pelo veículo.
- Passageiro.
- Responsável por uma autorização veicular.
- Responsável por veículo de evento.
- Motorista de veículo institucional.

O sistema não terá como foco principal:

- Controle geral de visitantes que entram a pé.
- Cadastro geral de participantes de caminhadas sem veículo.
- Controle geral de pessoas que entram para jogar bola sem veículo.
- Gestão geral de crachás.
- Controle completo da circulação de pessoas no campus.

## 3. Classificação dos requisitos

| Classificação | Significado |
|---|---|
| Confirmado | Informação validada por um responsável pelo processo. |
| Preliminar | Necessidade identificada, mas ainda sujeita a confirmação. |
| Pendente | Informação que precisa ser esclarecida antes da implementação. |
| Futuro | Possível evolução que não faz parte da primeira versão. |
| Fora do escopo | Item que não pertence ao foco principal do projeto. |

## 4. Prioridades

| Prioridade | Significado |
|---|---|
| Alta | Necessário para resolver o problema principal ou viabilizar o primeiro incremento. |
| Média | Importante, mas pode ser implementado depois do fluxo principal. |
| Baixa | Útil, mas não essencial para a primeira versão. |
| Futuro | Evolução posterior ou dependente de infraestrutura. |

## 5. Requisitos funcionais preliminares

### RF-01 — Registrar entrada de veículo

**Prioridade:** Alta.

**Origem:** Processo atual da portaria.

O sistema deve permitir registrar a entrada de um veículo, associando, quando necessário:

- Condutor.
- Responsável.
- Veículo.
- Placa.
- Tipo de veículo.
- Data e horário.
- Objetivo do acesso.
- Categoria ou situação do acesso.
- Observações.

### RF-02 — Registrar saída de veículo

**Prioridade:** Alta.

**Origem:** Processo atual da portaria.

O sistema deve permitir registrar a saída de um veículo previamente registrado ou localizar o acesso correspondente para encerrá-lo.

### RF-03 — Cadastrar veículo

**Prioridade:** Alta.

O sistema deve permitir cadastrar veículos utilizados para acessar o campus.

Os dados preliminares são:

- Placa.
- Tipo de veículo.
- Identificação do veículo.
- Responsável.
- Situação do cadastro.

### RF-04 — Cadastrar pessoa relacionada ao veículo

**Prioridade:** Alta.

O sistema deve permitir cadastrar uma pessoa quando ela estiver relacionada a um veículo, como condutor, responsável ou passageiro.

O sistema não deverá exigir o cadastro geral de todas as pessoas que entram a pé no campus.

### RF-05 — Associar pessoa e veículo

**Prioridade:** Alta.

O sistema deve permitir associar uma pessoa a um veículo, indicando o tipo de relação existente.

Exemplos:

- Responsável.
- Condutor autorizado.
- Passageiro.
- Motorista institucional.

### RF-06 — Consultar registros

**Prioridade:** Alta.

O sistema deve permitir consultar registros de acesso por critérios como:

- Pessoa relacionada.
- Veículo.
- Placa.
- Data.
- Período.
- Categoria.
- Situação.
- Entrada ou saída.

### RF-07 — Consultar veículos sem saída registrada

**Prioridade:** Alta.

O sistema deve permitir visualizar veículos que possuem entrada registrada, mas ainda não possuem saída registrada.

### RF-08 — Registrar objetivo do acesso

**Prioridade:** Alta.

O sistema deve permitir informar a finalidade do acesso do veículo.

O formato do campo, texto livre ou opções predefinidas, deverá ser definido após a análise dos formulários.

### RF-09 — Classificar o tipo de acesso

**Prioridade:** Alta.

O sistema deve permitir classificar o acesso veicular conforme a situação correspondente.

Categorias preliminares:

- Visitante com veículo.
- Terceirizado.
- Terceirizado federal.
- Veículo institucional.
- Discente residente.
- Evento.
- Treino ou jogo.
- Caminhada com veículo relacionado.
- Mototáxi.
- Permanência excepcional.
- Outro acesso autorizado.

### RF-10 — Registrar veículo institucional

**Prioridade:** Alta.

O sistema deve permitir registrar a utilização de veículos institucionais.

Os campos preliminares são:

- Veículo.
- Placa.
- Motorista.
- Responsável.
- Horário de saída.
- Horário de retorno.
- Quilometragem.
- Destino.
- Objetivo.
- Observações.

A obrigatoriedade dos campos será confirmada após a análise dos formulários.

### RF-11 — Consultar motorista relacionado a uma viagem

**Prioridade:** Alta.

O sistema deve permitir localizar o motorista relacionado a um veículo ou viagem em determinado período.

Esse requisito foi motivado pela dificuldade relatada para localizar o responsável por uma multa do ano anterior.

### RF-12 — Registrar veículo que permanece no campus

**Prioridade:** Média.

O sistema deve permitir registrar a permanência excepcional de um veículo no campus.

O registro poderá conter:

- Pessoa responsável.
- Veículo.
- Placa.
- Motivo.
- Data de entrada.
- Data prevista de saída.
- Data efetiva de saída.
- Observações.

### RF-13 — Registrar acesso de evento

**Prioridade:** Média.

O sistema deve permitir registrar veículos relacionados a eventos previamente comunicados.

Informações preliminares:

- Evento.
- Responsável.
- Data.
- Horário.
- Veículos autorizados.
- Limite de veículos.
- Área autorizada.
- Observações.

### RF-14 — Registrar acesso de mototáxi

**Prioridade:** Média.

O sistema deve permitir registrar o acesso de mototáxi durante a semana, quando autorizado pelo porteiro.

O registro poderá conter:

- Condutor.
- Passageiro.
- Veículo.
- Placa.
- Objetivo.
- Local de destino.
- Horário de entrada.
- Horário de saída ou encerramento.

### RF-15 — Registrar recusa de acesso

**Prioridade:** Média.

O sistema deve permitir registrar uma tentativa de acesso veicular recusada.

O registro deverá conter, quando aplicável:

- Veículo.
- Condutor.
- Data e horário.
- Motivo da recusa.
- Usuário responsável pela decisão.
- Observações.

### RF-16 — Registrar correção

**Prioridade:** Alta.

O sistema deve permitir corrigir um registro conforme as permissões do usuário.

A correção deverá preservar:

- Usuário responsável.
- Data e horário.
- Campo alterado.
- Valor anterior.
- Novo valor.
- Motivo da correção.

### RF-17 — Controlar situação de pessoas e veículos

**Prioridade:** Média.

O sistema deve permitir indicar se uma pessoa ou veículo relacionado ao processo está:

- Ativo.
- Inativo.
- Bloqueado.
- Pendente.
- Encerrado.

Esse requisito tem como objetivo evitar que listas desatualizadas sejam utilizadas como fonte única de autorização.

### RF-18 — Conferir registros

**Prioridade:** Alta.

O sistema deve permitir ao Setor de Transporte consultar e conferir os registros realizados na portaria.

### RF-19 — Controlar permissões

**Prioridade:** Alta.

O sistema deve permitir diferenciar as permissões dos usuários.

Perfis preliminares:

- Porteiro.
- Vigilante.
- Setor de Transporte.
- Setor de Segurança.
- SEGAI.
- Administrador.

### RF-20 — Registrar usuário responsável pela operação

**Prioridade:** Alta.

O sistema deve registrar qual usuário realizou:

- Criação do registro.
- Alteração.
- Correção.
- Autorização.
- Recusa.
- Encerramento do acesso.

## 6. Requisitos não funcionais preliminares

### RNF-01 — Usabilidade

A interface deve ser simples o suficiente para ser utilizada por porteiros e vigilantes com diferentes níveis de familiaridade com sistemas digitais.

### RNF-02 — Validação

O sistema deve validar os campos antes de confirmar um registro, reduzindo erros de preenchimento.

### RNF-03 — Padronização

O sistema deve utilizar opções padronizadas para informações recorrentes, como tipos de veículo e categorias de acesso.

### RNF-04 — Rastreabilidade

O sistema deve manter histórico das operações importantes e das correções realizadas.

### RNF-05 — Controle de acesso

O sistema deve limitar as operações conforme o perfil do usuário.

### RNF-06 — Segurança

O sistema deve proteger as credenciais e os dados contra acesso não autorizado.

### RNF-07 — Disponibilidade operacional

O projeto deverá considerar procedimentos de contingência para indisponibilidade da rede, do sistema ou da catraca.

### RNF-08 — Desempenho

O sistema deverá responder em tempo adequado durante os horários de pico, conforme o volume de acessos levantado.

### RNF-09 — Manutenibilidade

O sistema deverá ser desenvolvido com organização, testes, documentação e separação adequada de responsabilidades.

### RNF-10 — Privacidade

O sistema deverá coletar e armazenar somente os dados necessários para o controle de veículos e suas finalidades autorizadas.

## 7. Regras de negócio preliminares

### RN-01 — Preenchimento

O porteiro realiza o preenchimento inicial dos registros na portaria.

### RN-02 — Troca de turno

Durante a troca de turno, o vigilante assume a continuidade do processo.

### RN-03 — Conferência

O Setor de Transporte recebe e confere os registros realizados na portaria.

### RN-04 — Arquivamento

Atualmente, os formulários são arquivados pelo Setor de Transporte.

### RN-05 — Tipos de formulário

Existem sete tipos de formulários, relacionados a situações diferentes de acesso e movimentação.

### RN-06 — Mototáxi durante a semana

O mototáxi pode acessar o campus durante a semana mediante autorização do porteiro.

### RN-07 — Mototáxi nos finais de semana

O acesso de mototáxis aos finais de semana é proibido, conforme a orientação informada.

### RN-08 — Objetivo do mototáxi

O mototáxi deve possuir um objetivo específico, como levar ou buscar uma pessoa em local autorizado.

### RN-09 — Permanência do mototáxi

O mototáxi deve permanecer no campus somente durante o tempo necessário para cumprir o objetivo autorizado.

### RN-10 — Veículos que permanecem

Veículos que permanecem no campus por motivo excepcional devem ser registrados com justificativa.

### RN-11 — Veículos institucionais

A utilização de veículos institucionais deve estar relacionada a um motorista ou responsável.

### RN-12 — Eventos

Eventos devem comunicar previamente as pessoas e os veículos necessários.

### RN-13 — Áreas autorizadas

As pessoas e os veículos devem respeitar as áreas definidas para cada evento ou atividade.

### RN-14 — Recusa preliminar

Foi informado que veículos sem placa não podem entrar.

### RN-15 — Capacete

Foi informado que motociclistas sem capacete não podem entrar.

### RN-16 — Correção

Registros incorretos devem poder ser corrigidos de forma controlada, sem apagar o histórico.

### RN-17 — Pessoas fora do campus

Pessoas que não possuem mais vínculo com a instituição não devem permanecer como autorizadas sem uma validação atualizada.

As regras RN-06 a RN-17 ainda deverão ser formalmente confirmadas.

## 8. User stories prioritárias

### US-01 — Registrar entrada

```text
Como porteiro,
quero registrar a entrada de um veículo,
para substituir o preenchimento manual e manter o acesso documentado.
```

### US-02 — Registrar saída

```text
Como porteiro,
quero registrar a saída de um veículo,
para encerrar corretamente o acesso e saber quais veículos permanecem no campus.
```

### US-03 — Consultar veículo

```text
Como porteiro,
quero pesquisar um veículo pela placa ou por dados relacionados,
para localizar rapidamente suas informações durante o atendimento.
```

### US-04 — Conferir registros

```text
Como usuário do Setor de Transporte,
quero consultar e conferir os registros,
para organizar as informações e localizar dados históricos.
```

### US-05 — Identificar motorista

```text
Como usuário do Setor de Transporte,
quero localizar o motorista associado a um veículo em determinada data,
para responder a solicitações relacionadas a multas ou ocorrências.
```

### US-06 — Corrigir registro

```text
Como usuário autorizado,
quero corrigir um registro com justificativa,
para corrigir erros sem perder o histórico da alteração.
```

### US-07 — Registrar veículo institucional

```text
Como responsável pelo registro,
quero registrar a utilização de um veículo institucional,
para relacionar o veículo ao motorista, à viagem e às informações de quilometragem.
```

### US-08 — Registrar acesso especial

```text
Como porteiro,
quero registrar um acesso especial de veículo,
para controlar situações como eventos, mototáxis e permanência excepcional.
```

## 9. Critérios de aceite iniciais

### Registro de entrada

- O usuário autorizado consegue iniciar um registro.
- O sistema identifica a categoria do acesso.
- Os campos obrigatórios são informados.
- O sistema rejeita dados inválidos.
- A data e o horário são registrados.
- O usuário responsável fica registrado.
- O registro pode ser consultado posteriormente.

### Registro de saída

- O usuário consegue localizar um acesso aberto.
- O sistema registra data e horário de saída.
- O sistema impede ou sinaliza encerramento duplicado.
- O registro passa a indicar que o acesso foi encerrado.
- O usuário responsável pela saída fica registrado.

### Consulta

- O usuário autorizado consegue pesquisar por placa.
- O usuário autorizado consegue pesquisar por período.
- O sistema exibe os registros conforme o perfil.
- O sistema não expõe dados para usuários sem permissão.

### Correção

- Apenas usuários autorizados conseguem corrigir.
- O motivo da correção é obrigatório.
- O histórico registra valor anterior e novo valor.
- A data, o horário e o usuário são armazenados.

### Recusa

- O usuário consegue registrar uma tentativa recusada.
- O motivo da recusa é informado.
- O veículo e o condutor são registrados quando possível.
- A decisão fica associada ao usuário responsável.

## 10. Backlog preliminar

### Prioridade alta

- Analisar os sete formulários.
- Atualizar os requisitos após a análise.
- Definir os perfis de usuário.
- Definir o fluxo de entrada.
- Definir o fluxo de saída.
- Cadastrar veículos.
- Cadastrar pessoas relacionadas a veículos.
- Registrar entrada.
- Registrar saída.
- Consultar registros.
- Consultar veículos sem saída.
- Conferir registros pelo Setor de Transporte.
- Registrar correções e histórico.
- Definir a arquitetura preliminar.
- Definir o modelo conceitual de dados.
- Definir a estratégia de segurança.
- Definir a estratégia de testes.

### Prioridade média

- Registrar veículos institucionais.
- Registrar quilometragem.
- Registrar veículos que permanecem no campus.
- Registrar acessos de eventos.
- Registrar acessos de mototáxis.
- Registrar recusas.
- Gerar relatórios.
- Atualizar situação de pessoas e veículos autorizados.
- Criar alertas de permanência.

### Prioridade futura

- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Integração com catraca ou cancela.
- Liberação automática.
- Controle de vagas.
- Aplicação para solicitação de autorização.
- Integração com outros sistemas institucionais.

## 11. Itens fora do escopo inicial

- Controle geral de pessoas que entram a pé.
- Cadastro geral de visitantes sem veículo.
- Controle geral de participantes de caminhadas sem veículo.
- Gestão de crachás.
- Reconhecimento facial.
- Vigilância completa do campus.
- Definição jurídica de responsabilidade sobre veículos.
- Automação obrigatória da catraca.
- Reconhecimento automático de placas na primeira versão.

## 12. Questões pendentes

- Quais são os sete formulários?
- Qual é a finalidade de cada um?
- Quais campos são obrigatórios?
- Quais campos podem ser unificados?
- Qual é o prazo oficial de retenção digital?
- Quem pode criar autorizações?
- Quem pode aprovar autorizações?
- Quem pode corrigir registros?
- O vigilante terá as mesmas permissões do porteiro?
- Quais são as regras oficiais para terceirizados federais?
- Quais são as regras oficiais para mototáxis?
- Quais são os motivos oficiais de recusa?
- Como será tratado um veículo sem placa?
- Como será tratado um motociclista sem capacete?
- Como funciona o controle de veículos de discentes residentes?
- Qual é a finalidade exata da quilometragem?
- Quais relatórios o Setor de Transporte precisa?
- Haverá mais de uma portaria?
- Qual é o volume de acessos nos horários de pico?
- A instituição possui computador, tablet ou rede disponíveis na portaria?
- A catraca será reparada ou substituída?
- Existem câmeras adequadas para uma futura integração?

## 13. Rastreabilidade preliminar

| Origem | Requisitos relacionados |
|---|---|
| Formulário geral | RF-01, RF-02, RF-03, RF-06, RF-08 |
| Setor de Transporte | RF-06, RF-10, RF-11, RF-16, RF-18 |
| Troca de turno | RF-01, RF-02, RF-07, RNF-07 |
| Veículos institucionais | RF-10, RF-11, US-05, US-07 |
| Eventos | RF-13, RF-15 |
| Mototáxis | RF-14, RN-06, RN-07, RN-08, RN-09 |
| Veículos permanentes | RF-12, US-08 |
| Porteira novata | RF-03, RF-17, RNF-01, RNF-02, RNF-03 |
| Catraca quebrada | RNF-07 e escopo de contingência |
| Sete formulários | Pendência para revisão de todos os requisitos |

## 14. Definition of Ready

Uma tarefa ou requisito poderá entrar em uma sprint quando possuir:

- Descrição clara.
- Objetivo compreensível.
- Origem identificada.
- Critérios de aceite.
- Prioridade.
- Responsável.
- Dependências conhecidas.
- Escopo definido.
- Dúvidas importantes registradas.

## 15. Definition of Done

Uma tarefa será considerada concluída quando:

- O trabalho estiver implementado ou documentado.
- O código tiver sido revisado por Pull Request, quando aplicável.
- Os testes tiverem sido executados.
- A pipeline tiver sido aprovada, quando aplicável.
- A documentação estiver atualizada.
- O trabalho tiver sido executado ou demonstrado localmente.
- A tarefa estiver vinculada à issue correspondente.
- O resultado puder ser apresentado na review ou weekly.
- Os critérios de aceite tiverem sido atendidos.

## 16. Status do documento

**Status:** Requisitos preliminares.

**Versão:** 0.1.

**Validação pelo cliente:** Pendente.

**Análise dos sete formulários:** Pendente.

Este documento será atualizado após:

- Recebimento dos sete formulários.
- Análise dos campos.
- Validação com o Setor de Transporte.
- Validação com a portaria.
- Definição do MVP.
- Priorização das user stories.
- Escolha da arquitetura e da stack tecnológica.