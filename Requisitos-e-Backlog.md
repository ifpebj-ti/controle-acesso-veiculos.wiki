# Requisitos e Backlog

## 1. Objetivo

Este documento reúne os requisitos preliminares, as histórias de usuário, os critérios de aceite, as prioridades e as pendências identificadas durante o levantamento do processo de controle de acesso e movimentação de veículos do IFPE Campus Belo Jardim.

Os requisitos foram elaborados a partir de:

- Conversas com porteiros da portaria.
- Conversa com uma porteira em início de atividade.
- Reunião com Eurico Lopes, do Setor de Transporte.
- Análise dos sete formulários disponibilizados pelo Setor de Transporte.
- Observações sobre troca de turno, horários de pico e arquivamento.
- Discussões iniciais da equipe sobre possíveis soluções.

Os Formulários nº 01 e nº 02 são a principal referência para os requisitos iniciais do sistema de veículos.

Os Formulários nº 03 a nº 07 representam fluxos relacionados a pessoas sem veículo e serão considerados como contexto, possível expansão ou integração futura.

Este documento ainda é preliminar e deverá ser atualizado após novas validações com os responsáveis pelo processo.

## 2. Escopo dos requisitos

O projeto está direcionado ao controle de acesso e movimentação de veículos.

O sistema deverá considerar pessoas quando elas estiverem relacionadas a um veículo, como:

- Condutor.
- Motorista institucional.
- Responsável pelo veículo.
- Passageiro.
- Responsável por uma autorização veicular.
- Responsável por veículo de evento.

O sistema não terá como foco principal:

- Controle geral de visitantes que entram a pé.
- Cadastro geral de pedestres.
- Cadastro geral de participantes de caminhadas sem veículo.
- Controle geral de pessoas que entram para jogar bola sem veículo.
- Controle independente de servidores sem relação com veículos.
- Controle independente de terceirizados sem relação com veículos.
- Gestão geral de crachás.
- Controle completo da circulação de pessoas no campus.

## 3. Formulários analisados

Foram recebidos e analisados sete formulários:

| Número | Formulário | Relação com o projeto |
|---:|---|---|
| 01 | Controle de saída e entrada dos veículos do campus | Núcleo inicial |
| 02 | Controle geral de entrada e saída de veículos | Núcleo inicial |
| 03 | Controle de entrada e saída de pedestres | Contexto ou expansão futura |
| 04 | Controle de entrada e saída de pedestres para caminhada ou atividade física | Contexto ou expansão futura |
| 05 | Controle de entrada e saída de visitantes | Contexto ou expansão futura |
| 06 | Controle de entrada e saída de servidores | Contexto ou expansão futura |
| 07 | Controle de entrada e saída de terceirizados | Contexto ou expansão futura |

## 4. Classificação dos requisitos

| Classificação | Significado |
|---|---|
| Confirmado em documento | Informação identificada diretamente nos formulários analisados. |
| Confirmado em reunião | Informação validada verbalmente por um responsável pelo processo. |
| Preliminar | Necessidade identificada, mas ainda sujeita a confirmação. |
| Pendente | Informação que precisa ser esclarecida antes da implementação. |
| Futuro | Possível evolução que não faz parte da primeira versão. |
| Fora do escopo | Item que não pertence ao foco principal do projeto. |

## 5. Prioridades

| Prioridade | Significado |
|---|---|
| Alta | Necessário para resolver o problema principal ou viabilizar o primeiro incremento. |
| Média | Importante, mas pode ser implementado depois do fluxo principal. |
| Baixa | Útil, mas não essencial para a primeira versão. |
| Futuro | Evolução posterior ou dependente de infraestrutura e validações adicionais. |

## 6. Requisitos funcionais preliminares

### RF-01 — Registrar data da operação

**Prioridade:** Alta.

**Origem:** Formulários nº 01 a nº 07.

O sistema deve registrar a data da operação ou do formulário correspondente.

### RF-02 — Registrar o usuário responsável pela operação

**Prioridade:** Alta.

**Origem:** Formulários nº 01 a nº 07.

O sistema deve registrar o usuário responsável pelo lançamento ou preenchimento das informações.

Esse registro deverá substituir ou digitalizar a identificação do porteiro presente nos formulários físicos.

### RF-03 — Registrar entrada de veículo

**Prioridade:** Alta.

**Origem:** Formulário nº 02 e processo atual da portaria.

O sistema deve permitir registrar a entrada de um veículo, associando, quando aplicável:

- Condutor.
- Responsável.
- Veículo.
- Placa.
- Tipo ou classificação do veículo.
- Data.
- Horário de entrada.
- Objetivo do acesso.
- Categoria ou situação do acesso.
- Observações.

### RF-04 — Registrar saída de veículo

**Prioridade:** Alta.

**Origem:** Formulários nº 01 e nº 02.

O sistema deve permitir registrar a saída de um veículo previamente registrado ou localizar o acesso correspondente para encerrá-lo.

### RF-05 — Cadastrar veículo

**Prioridade:** Alta.

**Origem:** Formulários nº 01 e nº 02.

O sistema deve permitir cadastrar veículos utilizados para acessar o campus.

Os dados preliminares são:

- Placa.
- Tipo ou classificação.
- Identificação do veículo.
- Responsável.
- Situação do cadastro.

O significado exato do campo “veículo” ainda deve ser confirmado, pois ele pode representar tipo, modelo, identificação patrimonial ou outro identificador.

### RF-06 — Cadastrar pessoa relacionada ao veículo

**Prioridade:** Alta.

**Origem:** Formulário nº 02 e Formulário nº 01.

O sistema deve permitir cadastrar uma pessoa quando ela estiver relacionada a um veículo, como:

- Condutor.
- Motorista institucional.
- Responsável.
- Passageiro.
- Usuário autorizado.

O sistema não deverá exigir o cadastro geral de todas as pessoas que entram a pé no campus.

### RF-07 — Associar pessoa e veículo

**Prioridade:** Alta.

**Origem:** Processo atual e Formulários nº 01 e nº 02.

O sistema deve permitir associar uma pessoa a um veículo, indicando o tipo de relação existente.

Exemplos:

- Responsável.
- Condutor autorizado.
- Motorista institucional.
- Passageiro.
- Responsável por autorização.

### RF-08 — Registrar nome do condutor

**Prioridade:** Alta.

**Origem:** Formulário nº 02.

O sistema deve permitir registrar o nome completo do condutor do veículo.

### RF-09 — Registrar documento do condutor

**Prioridade:** Pendente.

**Origem:** Formulário nº 02.

O sistema poderá registrar RG ou CPF do condutor, caso a necessidade, a finalidade e a forma de tratamento sejam confirmadas pelo cliente e pelo setor responsável.

Esse campo não deve ser implementado como obrigatório antes da validação.

### RF-10 — Registrar veículo e placa

**Prioridade:** Alta.

**Origem:** Formulários nº 01 e nº 02.

O sistema deve permitir registrar:

- Veículo.
- Placa.

O formato e a validação da placa deverão ser definidos conforme as regras do campus.

### RF-11 — Consultar registros

**Prioridade:** Alta.

**Origem:** Setor de Transporte e problema da multa.

O sistema deve permitir consultar registros de acesso por critérios como:

- Pessoa relacionada.
- Motorista.
- Veículo.
- Placa.
- Data.
- Período.
- Itinerário.
- Categoria.
- Situação.
- Entrada ou saída.

### RF-12 — Consultar veículos sem saída ou retorno registrado

**Prioridade:** Alta.

**Origem:** Processo atual da portaria.

O sistema deve permitir visualizar veículos que possuem entrada registrada, mas ainda não possuem saída, ou veículos institucionais que saíram e ainda não registraram retorno.

### RF-13 — Registrar objetivo do acesso

**Prioridade:** Alta.

**Origem:** Formulário nº 02.

O sistema deve permitir registrar a finalidade do acesso do veículo.

O formato do campo, texto livre ou opções predefinidas, deverá ser definido após validação com o Setor de Transporte.

### RF-14 — Classificar o tipo de acesso

**Prioridade:** Alta.

**Origem:** Processo atual e Formulários nº 01 e nº 02.

O sistema deve permitir classificar o acesso veicular conforme a situação correspondente.

Categorias preliminares:

- Visitante com veículo.
- Terceirizado com veículo.
- Terceirizado federal com veículo.
- Veículo institucional.
- Discente residente.
- Evento.
- Treino ou jogo.
- Caminhada com veículo relacionado.
- Mototáxi.
- Permanência excepcional.
- Outro acesso autorizado.

### RF-15 — Registrar veículo institucional

**Prioridade:** Alta.

**Origem:** Formulário nº 01.

O sistema deve permitir registrar a utilização de veículos institucionais.

Os dados identificados no formulário são:

- Veículo.
- Placa.
- Motorista.
- Quilometragem de saída.
- Horário de saída.
- Quilometragem de entrada.
- Horário de entrada.
- Itinerário.

O campo “responsável” poderá ser utilizado caso seja diferente do motorista e sua necessidade seja confirmada.

### RF-16 — Registrar quilometragem

**Prioridade:** Alta.

**Origem:** Formulário nº 01.

O sistema deve permitir registrar:

- Quilometragem de saída.
- Quilometragem de entrada.

O sistema deverá verificar, quando aplicável, se a quilometragem de entrada é compatível com a quilometragem de saída.

### RF-17 — Registrar motorista institucional

**Prioridade:** Alta.

**Origem:** Formulário nº 01.

O sistema deve permitir registrar o motorista responsável pela saída e utilização do veículo institucional.

### RF-18 — Registrar itinerário

**Prioridade:** Alta.

**Origem:** Formulário nº 01.

O sistema deve permitir registrar o itinerário relacionado à saída e ao retorno de um veículo institucional.

Ainda precisa ser confirmado se “itinerário” representa:

- Destino.
- Trajeto.
- Lista de locais visitados.
- Motivo ou finalidade da viagem.

### RF-19 — Consultar motorista relacionado a uma viagem

**Prioridade:** Alta.

**Origem:** Setor de Transporte e caso da multa.

O sistema deve permitir localizar o motorista relacionado a um veículo ou viagem em determinado período.

Esse requisito foi motivado pela dificuldade relatada para localizar o responsável por uma multa do ano anterior.

### RF-20 — Registrar veículo que permanece no campus

**Prioridade:** Média.

**Origem:** Processo atual da portaria.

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

### RF-21 — Registrar acesso de evento

**Prioridade:** Média.

**Origem:** Reunião com o Setor de Transporte.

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

### RF-22 — Registrar acesso de mototáxi

**Prioridade:** Média.

**Origem:** Reunião com o Setor de Transporte.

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

### RF-23 — Registrar recusa de acesso

**Prioridade:** Média.

**Origem:** Informação da portaria.

O sistema deve permitir registrar uma tentativa de acesso veicular recusada.

O registro deverá conter, quando aplicável:

- Veículo.
- Condutor.
- Data e horário.
- Motivo da recusa.
- Usuário responsável pela decisão.
- Observações.

### RF-24 — Registrar correção

**Prioridade:** Alta.

**Origem:** Dificuldade de corrigir formulários sem rasura.

O sistema deve permitir corrigir um registro conforme as permissões do usuário.

A correção deverá preservar:

- Usuário responsável.
- Data e horário.
- Campo alterado.
- Valor anterior.
- Novo valor.
- Motivo da correção.

### RF-25 — Controlar situação de pessoas e veículos relacionados

**Prioridade:** Média.

**Origem:** Dificuldade com listas desatualizadas.

O sistema deve permitir indicar se uma pessoa ou veículo relacionado ao processo está:

- Ativo.
- Inativo.
- Bloqueado.
- Pendente.
- Encerrado.

Esse requisito não representa um cadastro geral de todos os funcionários ou visitantes. Ele se aplica às pessoas e aos veículos relacionados ao controle veicular.

### RF-26 — Conferir registros

**Prioridade:** Alta.

**Origem:** Setor de Transporte.

O sistema deve permitir ao Setor de Transporte consultar e conferir os registros realizados na portaria.

### RF-27 — Controlar permissões

**Prioridade:** Alta.

**Origem:** Processo atual e necessidade de segurança.

O sistema deve permitir diferenciar as permissões dos usuários.

Perfis preliminares:

- Porteiro.
- Vigilante.
- Setor de Transporte.
- Setor de Segurança.
- SEGAI.
- Administrador.

### RF-28 — Registrar usuário responsável pela operação

**Prioridade:** Alta.

**Origem:** Formulários nº 01 a nº 07.

O sistema deve registrar qual usuário realizou:

- Criação do registro.
- Alteração.
- Correção.
- Autorização.
- Recusa.
- Encerramento do acesso.
- Conferência, quando aplicável.

### RF-29 — Validar campos antes do registro

**Prioridade:** Alta.

**Origem:** Erros nos formulários físicos.

O sistema deve validar os campos obrigatórios e informar inconsistências antes da confirmação do registro.

### RF-30 — Padronizar tipos de veículos

**Prioridade:** Média.

**Origem:** Dificuldade relatada pela porteira e campo livre do Formulário nº 02.

O sistema deverá permitir classificar o tipo de veículo utilizando opções padronizadas, após a definição dos tipos oficiais pelo cliente.

## 7. Requisitos não funcionais preliminares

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

### RNF-11 — Integridade

O sistema deve preservar a integridade dos registros, impedindo alterações não autorizadas ou exclusões indevidas.

### RNF-12 — Auditoria

O sistema deve registrar operações relevantes para permitir a identificação de quem criou, alterou, corrigiu, autorizou ou encerrou um registro.

## 8. Regras de negócio preliminares

### RN-01 — Preenchimento

O porteiro realiza o preenchimento inicial dos registros na portaria.

### RN-02 — Troca de turno

Durante a troca de turno, o vigilante assume a continuidade do processo.

### RN-03 — Conferência

O Setor de Transporte recebe e confere os registros realizados na portaria.

### RN-04 — Arquivamento

Atualmente, os formulários são arquivados pelo Setor de Transporte.

### RN-05 — Identificação do responsável pela operação

Os formulários físicos possuem identificação do porteiro e assinatura. No sistema, o usuário responsável pelo lançamento deverá ser registrado.

### RN-06 — Formulários veiculares

Os Formulários nº 01 e nº 02 são os documentos principais relacionados ao controle de veículos.

### RN-07 — Formulários não veiculares

Os Formulários nº 03 a nº 07 estão relacionados a pedestres, visitantes, servidores e terceirizados sem campos específicos de veículos.

### RN-08 — Mototáxi durante a semana

O mototáxi pode acessar o campus durante a semana mediante autorização do porteiro.

### RN-09 — Mototáxi nos finais de semana

O acesso de mototáxis aos finais de semana é proibido, conforme a orientação informada.

### RN-10 — Objetivo do mototáxi

O mototáxi deve possuir um objetivo específico, como levar ou buscar uma pessoa em local autorizado.

### RN-11 — Permanência do mototáxi

O mototáxi deve permanecer no campus somente durante o tempo necessário para cumprir o objetivo autorizado.

### RN-12 — Veículos que permanecem

Veículos que permanecem no campus por motivo excepcional devem ser registrados com justificativa.

### RN-13 — Veículos institucionais

A utilização de veículos institucionais deve estar relacionada a um motorista.

### RN-14 — Quilometragem

Para veículos institucionais, devem ser registradas as quilometragens de saída e entrada, conforme o Formulário nº 01.

### RN-15 — Itinerário

Para veículos institucionais, deve ser registrado o itinerário informado no Formulário nº 01.

### RN-16 — Eventos

Eventos devem comunicar previamente as pessoas e os veículos necessários.

### RN-17 — Áreas autorizadas

Os veículos devem respeitar as áreas definidas para cada evento ou atividade.

### RN-18 — Recusa preliminar

Foi informado que veículos sem placa não podem entrar.

### RN-19 — Capacete

Foi informado que motociclistas sem capacete não podem entrar.

### RN-20 — Correção

Registros incorretos devem poder ser corrigidos de forma controlada, sem apagar o histórico.

### RN-21 — Pessoas ou veículos inativos

Pessoas ou veículos que não estejam mais autorizados não devem permanecer com situação ativa sem validação atualizada.

### RN-22 — Data e responsável

Cada registro deve estar associado à data da operação e ao usuário responsável pelo lançamento.

As regras RN-08 a RN-22 ainda deverão ser formalmente confirmadas, salvo as informações diretamente identificadas nos formulários.

## 9. User stories prioritárias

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
para relacionar o veículo ao motorista, à viagem, à quilometragem e ao itinerário.
```

### US-08 — Registrar acesso especial

```text
Como porteiro,
quero registrar um acesso especial de veículo,
para controlar situações como eventos, mototáxis e permanência excepcional.
```

### US-09 — Conferir quilometragem

```text
Como usuário do Setor de Transporte,
quero consultar as quilometragens de saída e entrada,
para acompanhar a utilização dos veículos institucionais.
```

### US-10 — Consultar itinerário

```text
Como usuário do Setor de Transporte,
quero consultar o itinerário associado a uma viagem,
para obter informações sobre a utilização do veículo institucional.
```

## 10. Critérios de aceite iniciais

### Registro de entrada

- O usuário autorizado consegue iniciar um registro.
- O sistema identifica o tipo de acesso.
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

### Veículo institucional

- O usuário consegue informar o veículo.
- O usuário consegue informar a placa.
- O usuário consegue informar o motorista.
- O usuário consegue informar a quilometragem de saída.
- O usuário consegue informar o horário de saída.
- O usuário consegue informar a quilometragem de entrada.
- O usuário consegue informar o horário de entrada.
- O usuário consegue informar o itinerário.
- O registro pode ser consultado posteriormente.

### Consulta

- O usuário autorizado consegue pesquisar por placa.
- O usuário autorizado consegue pesquisar por motorista.
- O usuário autorizado consegue pesquisar por veículo.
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

### Quilometragem

- O sistema permite registrar quilometragem de saída.
- O sistema permite registrar quilometragem de entrada.
- O sistema sinaliza, quando aplicável, uma quilometragem de entrada inferior à de saída.
- O registro fica associado ao veículo e ao motorista.

### Itinerário

- O sistema permite registrar o itinerário.
- O itinerário fica associado ao veículo institucional.
- O itinerário fica associado ao motorista e à viagem.
- O itinerário pode ser consultado por usuário autorizado.

## 11. Backlog preliminar

### Prioridade alta — Levantamento e definição

- Atualizar os requisitos após a análise dos sete formulários.
- Definir o escopo inicial com o cliente.
- Definir os perfis de usuário.
- Definir o fluxo de entrada.
- Definir o fluxo de saída.
- Definir os campos obrigatórios do Formulário nº 01.
- Definir os campos obrigatórios do Formulário nº 02.
- Definir o significado do campo “veículo”.
- Confirmar a necessidade do RG ou CPF no fluxo veicular.
- Definir a arquitetura preliminar.
- Definir o modelo conceitual de dados.
- Definir a estratégia de segurança.
- Definir a estratégia de testes.

### Prioridade alta — Primeiro incremento

- Cadastrar veículos.
- Cadastrar pessoas relacionadas a veículos.
- Associar pessoas e veículos.
- Registrar entrada.
- Registrar saída.
- Registrar motorista.
- Registrar quilometragem de saída e entrada.
- Registrar itinerário.
- Consultar registros.
- Consultar veículos sem saída ou retorno.
- Conferir registros pelo Setor de Transporte.
- Registrar correções e histórico.
- Controlar permissões.

### Prioridade média

- Registrar veículos que permanecem no campus.
- Registrar acessos de eventos.
- Registrar acessos de mototáxis.
- Registrar recusas.
- Gerar relatórios.
- Atualizar situação de pessoas e veículos autorizados.
- Criar alertas de permanência.
- Registrar ocorrências relacionadas a veículos.
- Criar filtros avançados de consulta.

### Prioridade futura

- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Integração com catraca ou cancela.
- Liberação automática.
- Controle de vagas.
- Aplicação para solicitação de autorização.
- Integração com outros sistemas institucionais.
- Expansão para os Formulários nº 03 a nº 07.

## 12. Itens fora do escopo inicial

- Controle geral de pessoas que entram a pé.
- Cadastro geral de visitantes sem veículo.
- Controle geral de participantes de caminhadas sem veículo.
- Gestão de crachás.
- Reconhecimento facial.
- Vigilância completa do campus.
- Definição jurídica de responsabilidade sobre veículos.
- Automação obrigatória da catraca.
- Reconhecimento automático de placas na primeira versão.
- Implementação dos Formulários nº 03 a nº 07 na primeira versão.
- Controle geral de servidores sem relação com veículos.
- Controle geral de terceirizados sem relação com veículos.

## 13. Questões pendentes

### Formulários e campos

- O campo “veículo” representa tipo, modelo, identificação patrimonial ou outra informação?
- Quais campos são obrigatórios no Formulário nº 01?
- Quais campos são obrigatórios no Formulário nº 02?
- O objetivo deve ser texto livre ou opções predefinidas?
- O itinerário representa destino, trajeto ou ambos?
- RG ou CPF é realmente necessário no registro de veículos?
- Quais documentos devem ser aceitos?

### Regras e permissões

- Quem pode criar autorizações?
- Quem pode aprovar autorizações?
- Quem pode corrigir registros?
- O vigilante terá as mesmas permissões do porteiro?
- Quem atualiza as pessoas e os veículos autorizados?
- Como pessoas desligadas são desativadas?
- Quais são os motivos oficiais de recusa?
- Como será tratado um veículo sem placa?
- Como será tratado um motociclista sem capacete?

### Operação

- Como funciona o controle de veículos de discentes residentes?
- Qual é a finalidade exata da quilometragem?
- Quais relatórios o Setor de Transporte precisa?
- Haverá mais de uma portaria?
- Qual é o volume de acessos nos horários de pico?
- A instituição possui computador, tablet ou rede disponíveis na portaria?
- Como funcionará o sistema em caso de falha de rede?
- A catraca será reparada ou substituída?

### Retenção e evolução

- Qual é o prazo oficial de retenção digital?
- O prazo atual de cinco anos é obrigatório?
- O sistema substituirá totalmente os formulários físicos?
- Será necessária impressão de relatórios?
- Existem câmeras adequadas para uma futura integração?
- O objetivo inclui controle de estacionamento?
- Os Formulários nº 03 a nº 07 serão integrados futuramente?

## 14. Rastreabilidade preliminar

| Origem | Requisitos relacionados |
|---|---|
| Formulário nº 01 | RF-01, RF-02, RF-05, RF-07, RF-15, RF-16, RF-17, RF-18, RF-28 |
| Formulário nº 02 | RF-01, RF-03, RF-04, RF-05, RF-08, RF-09, RF-10, RF-13, RF-14 |
| Formulários nº 03 a nº 07 | Contexto, limite de escopo e possível expansão futura |
| Setor de Transporte | RF-11, RF-19, RF-26, RF-27, RF-28 |
| Troca de turno | RF-01, RF-02, RF-12, RNF-07 |
| Caso da multa | RF-11, RF-17, RF-18, RF-28 |
| Eventos | RF-21, RF-23 |
| Mototáxis | RF-22, RN-08, RN-09, RN-10, RN-11 |
| Veículos permanentes | RF-20, US-08 |
| Porteira em início de atividade | RF-05, RF-25, RF-29, RF-30, RNF-01, RNF-02, RNF-03 |
| Catraca quebrada | RNF-07 e escopo de contingência |
| Formulários analisados | RF-01, RF-02, RF-15, RF-16, RF-17, RF-18, RF-28 |

## 15. Definition of Ready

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
- Forma de validação definida.

## 16. Definition of Done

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
- As pendências conhecidas estiverem registradas.

## 17. Status do documento

**Status:** Requisitos preliminares atualizados após análise dos sete formulários.

**Versão:** 0.2.

**Formulários analisados:** 7 de 7.

**Foco inicial:** Formulários nº 01 e nº 02.

**Validação pelo cliente:** Pendente.

**Definição final do MVP:** Pendente.

Este documento será atualizado após:

- Validação com o Setor de Transporte.
- Validação com a portaria.
- Definição do MVP.
- Priorização das user stories.
- Confirmação dos campos obrigatórios.
- Escolha da arquitetura e da stack tecnológica.
- Criação dos critérios de aceite definitivos.