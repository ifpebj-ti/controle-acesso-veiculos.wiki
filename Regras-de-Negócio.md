# Regras de Negócio

## Autorização de entrada geral em revisão

A [#823](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/823) restringe
a criação de entradas pelo Setor de Transporte e preserva consulta e saída.
A proposta está em validação com frontend e backend. Use a
[matriz versionada de permissões](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/transport-authorization-matrix.md)
e confirme a versão observada no [Status do Projeto](Status-do-Projeto) antes de orientar um ensaio.


## Incremento veicular confirmado em 12/11 e incorporado à main

A main `8b61ccd` contém doze categorias, incluindo Aluno, Terceirizado e Federal.
O rótulo de apresentação de Federal é Servidor federal. Categoria de um acesso e
vínculo cadastral da pessoa possuem finalidades diferentes.

Transporte/Administrador mantêm o cadastro de condutores adultos com nascimento
conferido, nome, vínculo, placa e tipo do veículo. A busca da entrada sugere
cadastros ativos e visitas do próprio operador no dia institucional. A portaria
confirma condutor e objetivo, e a submissão registra um novo movimento. A
sugestão diária expira na meia-noite local, preservando o histórico de movimentos.

Transporte recebe funções de negócio de operação, eventos, relatórios e leitura
de auditoria. Administrador governa contas, perfis e credenciais. A confirmação
PDF de Transporte Google está na #699. As interfaces são os candidatos
#702/#704/#705. O estado de integração e promoção está no [Status](Status-do-Projeto).

> **Revisão de 31/10/2026 — Issue #545:** As RN numeradas preservam o levantamento e suas classificações. Decisões posteriores: Porteiro/Vigilante compartilham operação; Transporte supervisiona e faz correção descritiva; Administrador mantém contas/eventos e relatórios. Google pré-autorizado é a direção para operadores, com Administrador local, sem quinto perfil. Normas de exceção ainda não validadas continuam pendentes.
> Estado consolidado e fontes: [Status do Projeto](Status-do-Projeto) e
> [Auditoria da Wiki](Auditoria-da-Wiki-2026-10-31).

> **Baseline de implementação — 29/08/2026:** os fluxos geral e institucional
> aplicam horário do servidor, usuário autenticado, normalização de placa,
> transações e restrição de um único registro aberto por veículo em cada fluxo.
> Essas decisões técnicas protegem integridade e rastreabilidade, mas categorias,
> campos e permissões continuam preliminares até validação formal com os responsáveis.

## 1. Objetivo

Este documento define as regras de negócio preliminares relacionadas ao controle de acesso e movimentação de veículos do IFPE Campus Belo Jardim.

As regras foram elaboradas com base em:

- Conversas com profissionais da portaria.
- Reunião com Eurico Lopes, do Setor de Transporte.
- Análise dos sete formulários utilizados atualmente.
- Levantamento do processo de entrada, saída, permanência e conferência de veículos.

O documento deve ser utilizado como referência para os requisitos, a modelagem de dados, a arquitetura, a segurança, os testes e o desenvolvimento do sistema.

As regras classificadas como preliminares, informadas ou pendentes não devem ser implementadas como regras institucionais definitivas sem validação formal.

## 2. Status do documento

**Status:** Regras de negócio preliminares.

**Versão:** 0.3.

**Data:** Agosto de 2026.

**Validação pelo cliente:** Pendente.

**Validação institucional formal:** Pendente.

**Formulários analisados:** 7 de 7.

**Foco inicial:** Formulários nº 01 e nº 02, relacionados ao controle de veículos.

## 3. Escopo

Este documento trata das regras relacionadas a:

- Entrada de veículos.
- Saída de veículos.
- Veículos institucionais.
- Condutores e motoristas.
- Veículos e placas.
- Objetivo do acesso.
- Quilometragem.
- Itinerário.
- Eventos com veículos.
- Mototáxis.
- Veículos que permanecem no campus.
- Recusas de acesso.
- Conferência e arquivamento.
- Troca de turno.
- Correções e auditoria.
- Perfis e permissões.

O documento não define o controle geral de pessoas sem relação com veículos.

## 4. Classificação das regras

| Classificação | Significado |
|---|---|
| Confirmado em documento | Regra ou campo identificado diretamente em um formulário analisado. |
| Confirmado em reunião | Informação validada verbalmente por responsável pelo processo. |
| Informado | Informação relatada por participante, mas ainda sujeita a confirmação. |
| Observado | Situação percebida diretamente pela equipe. |
| Preliminar | Entendimento inicial utilizado para orientar o projeto. |
| Pendente | Informação que precisa ser definida antes da implementação definitiva. |
| Proposta | Sugestão de solução futura. |
| Futuro | Possibilidade posterior ao primeiro incremento. |
| Fora do escopo | Item que não pertence ao núcleo inicial do projeto. |

## 5. Regras gerais do processo

### RN-001 — Registro do acesso veicular

**Classificação:** Confirmado em documento e preliminar.

Todo acesso veicular controlado pela portaria deve possuir um registro correspondente ao fluxo ou à situação aplicável.

O registro deve conter os dados definidos para sua categoria.

### RN-002 — Identificação da data

**Classificação:** Confirmado em documento.

Todo registro deve estar associado à data da operação.

A data está presente nos sete formulários analisados.

### RN-003 — Identificação do responsável pelo lançamento

**Classificação:** Confirmado em documento.

O formulário físico identifica o porteiro responsável pelo preenchimento e possui campo de assinatura.

No sistema, o usuário responsável pelo lançamento deve ser registrado por meio de sua conta autenticada.

### RN-004 — Registro de entrada

**Classificação:** Confirmado em documento e preliminar.

Quando um veículo entrar no campus, devem ser registrados os dados exigidos pela categoria do acesso, incluindo, quando aplicável:

- Condutor.
- Veículo.
- Placa.
- Data.
- Horário de entrada.
- Objetivo.
- Categoria do acesso.

### RN-005 — Registro de saída

**Classificação:** Confirmado em documento e preliminar.

Quando um veículo sair do campus, deve ser registrado o horário de saída correspondente.

O registro deve ser associado à entrada correspondente sempre que essa entrada estiver disponível.

### RN-006 — Encerramento do acesso

**Classificação:** Preliminar.

Um acesso deve ser considerado encerrado quando possuir registro de saída.

Um veículo com entrada registrada e sem saída deve ser tratado como veículo ainda presente ou como registro pendente de encerramento.

### RN-007 — Registro de usuário autenticado

**Classificação:** Proposta de implementação baseada no processo atual.

O sistema deve armazenar o usuário que criou, alterou, corrigiu, autorizou, recusou ou encerrou um registro.

### RN-008 — Integridade do registro

**Classificação:** Proposta de implementação.

Um registro não deve ser excluído diretamente quando já tiver sido utilizado para controle operacional, conferência, ocorrência, multa ou auditoria.

Quando necessário, o registro deve ser cancelado ou corrigido com justificativa e histórico.

## 6. Regras dos formulários

### RN-009 — Formulários veiculares principais

**Classificação:** Confirmado em documento.

Os Formulários nº 01 e nº 02 são os documentos principais relacionados ao controle de veículos.

### RN-010 — Formulário nº 01

**Classificação:** Confirmado em documento.

O Formulário nº 01 controla a saída e a entrada de veículos do campus.

Ele possui campos para:

- Data.
- Porteiro.
- Assinatura do porteiro.
- Veículo.
- Placa.
- Quilometragem de saída.
- Horário de saída.
- Quilometragem de entrada.
- Horário de entrada.
- Motorista.
- Itinerário.

### RN-011 — Formulário nº 02

**Classificação:** Confirmado em documento.

O Formulário nº 02 controla a entrada e a saída geral de veículos no campus.

Ele possui campos para:

- Data.
- Porteiro.
- Assinatura do porteiro.
- Nome completo do condutor.
- Número de RG ou CPF.
- Veículo.
- Placa.
- Horário de entrada.
- Horário de saída.
- Objetivo.

### RN-012 — Formulários não veiculares

**Classificação:** Confirmado em documento e fora do núcleo inicial.

Os Formulários nº 03 a nº 07 não possuem campos específicos de veículo ou placa.

Eles representam fluxos relacionados a:

- Pedestres.
- Caminhadas e atividades físicas.
- Visitantes.
- Servidores.
- Terceirizados.

A implementação desses fluxos não faz parte do primeiro incremento do sistema veicular, salvo decisão posterior do cliente.

## 7. Regras de veículos e pessoas

### RN-013 — Cadastro de veículo

**Classificação:** Preliminar.

Um veículo poderá ser cadastrado para permitir sua identificação em registros posteriores.

O cadastro poderá conter:

- Placa.
- Tipo ou classificação.
- Identificação do veículo.
- Situação do cadastro.
- Responsável relacionado.

### RN-014 — Cadastro de pessoa relacionada

**Classificação:** Preliminar.

Uma pessoa deve ser cadastrada quando possuir relação direta com um veículo ou com uma operação veicular.

A pessoa poderá ser:

- Condutor.
- Motorista institucional.
- Responsável pelo veículo.
- Passageiro.
- Responsável por evento.
- Responsável por autorização.

### RN-015 — Associação entre pessoa e veículo

**Classificação:** Preliminar.

Uma pessoa poderá estar associada a um veículo com uma relação específica.

A relação deve indicar, quando aplicável:

- Responsável.
- Condutor autorizado.
- Motorista institucional.
- Passageiro.
- Responsável temporário.

### RN-016 — Identificação da placa

**Classificação:** Confirmado em documento e preliminar.

Os Formulários nº 01 e nº 02 possuem campo para placa.

A obrigatoriedade da placa em todas as categorias de acesso ainda deve ser confirmada.

### RN-017 — Significado do campo veículo

**Classificação:** Pendente.

O significado exato do campo “veículo” ainda precisa ser definido.

Ele pode representar:

- Tipo de veículo.
- Modelo.
- Identificação patrimonial.
- Número de frota.
- Outra identificação utilizada pelo campus.

O sistema não deve fixar esse significado sem validação do Setor de Transporte.

## 8. Regras de condutor e documento

### RN-018 — Nome do condutor

**Classificação:** Confirmado em documento.

O Formulário nº 02 possui campo para o nome completo do condutor.

O sistema deverá permitir registrar o nome do condutor no acesso geral de veículos.

### RN-019 — Documento do condutor

**Classificação:** Confirmado em documento e pendente quanto à obrigatoriedade.

O Formulário nº 02 possui campo para RG ou CPF.

Ainda precisa ser validado:

- Se o documento deve ser coletado em todos os acessos.
- Se RG e CPF serão aceitos indistintamente.
- Se apenas um tipo de documento deve ser informado.
- Quem poderá consultar esse dado.
- Qual será o prazo de retenção.

### RN-020 — Minimização de dados

**Classificação:** Proposta baseada em segurança e privacidade.

O sistema deve coletar apenas os dados necessários para a finalidade do controle veicular.

RG ou CPF não deve ser obrigatório até que sua necessidade seja confirmada.

## 9. Regras de objetivo e categoria

### RN-021 — Objetivo do acesso

**Classificação:** Confirmado em documento.

O Formulário nº 02 possui campo para registrar o objetivo do acesso.

O sistema deve permitir o registro dessa informação.

### RN-022 — Formato do objetivo

**Classificação:** Pendente.

Ainda precisa ser definido se o objetivo será:

- Texto livre.
- Lista de opções.
- Texto livre com opções predefinidas.
- Categoria associada a uma observação.

### RN-023 — Categoria do acesso

**Classificação:** Preliminar.

O sistema poderá classificar os acessos por situação, como:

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

A lista oficial deve ser validada.

## 10. Regras de veículos institucionais

### RN-024 — Registro de veículo institucional

**Classificação:** Confirmado em documento.

O uso de veículo institucional deve ser registrado por meio das informações previstas no Formulário nº 01.

### RN-025 — Motorista institucional

**Classificação:** Confirmado em documento.

O registro do veículo institucional deve identificar o motorista responsável pela utilização.

### RN-026 — Quilometragem de saída

**Classificação:** Confirmado em documento.

A quilometragem de saída deve ser registrada quando o veículo institucional deixar o campus.

### RN-027 — Quilometragem de entrada

**Classificação:** Confirmado em documento.

A quilometragem de entrada deve ser registrada quando o veículo institucional retornar ao campus.

### RN-028 — Horário de saída institucional

**Classificação:** Confirmado em documento.

O horário de saída do veículo institucional deve ser registrado.

### RN-029 — Horário de entrada institucional

**Classificação:** Confirmado em documento.

O horário de entrada ou retorno do veículo institucional deve ser registrado.

### RN-030 — Itinerário

**Classificação:** Confirmado em documento e pendente quanto ao significado.

O Formulário nº 01 possui campo para itinerário.

O sistema deve permitir registrar essa informação, mas a definição exata deve ser validada.

### RN-031 — Consistência da quilometragem

**Classificação:** Proposta de validação.

Quando houver quilometragem de saída e de entrada, a quilometragem de entrada não deve ser inferior à quilometragem de saída, salvo correção autorizada e justificada.

### RN-032 — Associação com multas e ocorrências

**Classificação:** Informado e preliminar.

O registro do motorista, veículo, placa, data, horário e itinerário deve permitir apoiar consultas futuras relacionadas a multas ou ocorrências.

A forma oficial de vinculação entre uma multa e o registro da viagem ainda precisa ser definida.

## 11. Regras de veículos de discentes residentes

### RN-033 — Relação com o SEGAI

**Classificação:** Informado.

O controle dos veículos utilizados por discentes residentes está relacionado ao SEGAI.

### RN-034 — Autorização de veículo de residente

**Classificação:** Pendente.

Ainda precisa ser definido:

- Quem cadastra o aluno.
- Quem cadastra o veículo.
- Quem autoriza o acesso.
- Qual é a validade da autorização.
- Se existe limite de veículos por aluno.
- Como são registradas ocorrências.

### RN-035 — Comunicação entre setores

**Classificação:** Pendente.

Ainda precisa ser definido como SEGAI, Setor de Transporte e portaria compartilham informações sobre veículos de residentes.

## 12. Regras de eventos e atividades

### RN-036 — Comunicação prévia do evento

**Classificação:** Informado.

O responsável pelo evento deve comunicar previamente as necessidades de acesso.

### RN-037 — Dados do evento

**Classificação:** Preliminar.

A autorização ou registro de evento poderá conter:

- Nome do evento.
- Responsável.
- Contato operacional do responsável, em formato de e-mail ou telefone.
- Data.
- Horário.
- Local.
- Área autorizada.
- Estacionamento: A definir, Interno ou Externo.
- Veículos autorizados.
- Limite de veículos.
- Observações.

O estacionamento orienta a operação, mas não representa autorização automática
de entrada. Eventos anteriores podem permanecer com contato ausente e
estacionamento **A definir**, sem que o sistema invente informações.

### RN-038 — Limite de veículos

**Classificação:** Informado e pendente de formalização.

Alguns eventos podem possuir limite de veículos.

O exemplo de trinta veículos foi mencionado durante o levantamento, mas o limite deve ser definido para cada evento autorizado.

### RN-039 — Áreas autorizadas

**Classificação:** Informado.

Os veículos devem permanecer nas áreas autorizadas para o evento ou atividade.

### RN-040 — Treinos e jogos

**Classificação:** Informado.

Treinos e jogos realizados na quadra devem ser comunicados previamente à portaria quando houver controle de acesso veicular.

### RN-041 — Caminhadas

**Classificação:** Fora do escopo principal para pessoas sem veículo.

O controle de pessoas que participam de caminhadas sem veículo não pertence ao núcleo inicial do projeto.

Veículos relacionados à atividade poderão ser registrados quando houver necessidade de controle veicular.

## 13. Regras de mototáxi

### RN-042 — Acesso durante a semana

**Classificação:** Informado e preliminar.

Mototáxis podem acessar o campus durante a semana mediante autorização do porteiro.

Essa regra precisa ser formalizada quanto aos dias e horários.

### RN-043 — Objetivo específico

**Classificação:** Informado.

O acesso do mototáxi deve possuir finalidade específica, como:

- Levar aluno.
- Buscar aluno.
- Levar funcionário.
- Buscar funcionário.
- Deslocar pessoa até área autorizada.

### RN-044 — Registro do mototáxi

**Classificação:** Preliminar.

Quando aplicável, devem ser registrados:

- Condutor.
- Passageiro.
- Veículo.
- Placa.
- Objetivo.
- Local de destino.
- Horário de entrada.
- Horário de saída ou encerramento.

### RN-045 — Permanência temporária

**Classificação:** Informado.

O mototáxi não deve permanecer no campus após concluir o deslocamento autorizado.

### RN-046 — Finais de semana

**Classificação:** Informado e preliminar.

Foi informado que o acesso de mototáxis nos finais de semana é proibido.

Essa regra ainda precisa ser formalmente confirmada, incluindo exceções.

## 14. Regras de permanência excepcional

### RN-047 — Registro de permanência

**Classificação:** Informado.

Veículos que permanecerem no campus por motivo excepcional devem ser registrados.

### RN-048 — Motivo da permanência

**Classificação:** Preliminar.

O registro deve informar o motivo da permanência, como pane ou outra situação excepcional.

### RN-049 — Responsável pelo veículo

**Classificação:** Preliminar.

O registro deve identificar a pessoa responsável pelo veículo que permanecer no campus.

### RN-050 — Prazo de permanência

**Classificação:** Pendente.

Ainda precisa ser definido por quanto tempo um veículo poderá permanecer no campus.

### RN-051 — Retirada do veículo

**Classificação:** Pendente.

Ainda precisa ser definido quem autoriza, acompanha e registra a retirada do veículo.

## 15. Regras de recusa de acesso

### RN-052 — Registro de recusa

**Classificação:** Preliminar.

Uma tentativa de acesso recusada deve poder ser registrada com:

- Data e horário.
- Veículo.
- Placa, quando disponível.
- Condutor, quando disponível.
- Motivo.
- Usuário responsável.
- Observações.

### RN-053 — Veículo sem placa

**Classificação:** Informado e preliminar.

Foi informado que veículos sem placa não podem entrar.

A regra deve ser validada para cada categoria de acesso e para possíveis exceções institucionais.

### RN-054 — Motociclista sem capacete

**Classificação:** Informado e preliminar.

Foi informado que motociclistas sem capacete não podem entrar.

A regra deve ser validada formalmente.

### RN-055 — Motivo da recusa

**Classificação:** Pendente.

Ainda precisa ser definida a lista oficial de motivos de recusa.

### RN-056 — Exceção à recusa

**Classificação:** Pendente.

Ainda precisa ser definido quem pode autorizar uma exceção e como essa autorização será registrada.

## 16. Regras de troca de turno

### RN-057 — Continuidade do processo

**Classificação:** Informado.

Durante a troca de turno, o vigilante assume a continuidade do processo realizado pelo porteiro.

### RN-058 — Registros em andamento

**Classificação:** Preliminar.

O sistema deve permitir identificar registros ainda não encerrados durante a troca de turno.

### RN-059 — Veículos presentes

**Classificação:** Preliminar.

O sistema deve permitir consultar os veículos que possuem entrada registrada e ainda não possuem saída.

### RN-060 — Responsabilidade pelo registro

**Classificação:** Confirmado para o MVP.

Durante a cobertura da portaria, o Vigilante possui as mesmas operações gerais do
Porteiro e usa sua própria conta para preservar a autoria.

## 17. Regras de conferência e arquivamento

### RN-061 — Recebimento pelo Setor de Transporte

**Classificação:** Informado.

Os registros realizados na portaria são encaminhados ao Setor de Transporte.

### RN-062 — Conferência

**Classificação:** Informado.

O Setor de Transporte realiza a conferência dos registros.

### RN-063 — Arquivamento físico

**Classificação:** Informado.

Após a conferência, os formulários são arquivados.

### RN-064 — Prazo atual

**Classificação:** Informado e pendente.

Foi informado que os documentos permanecem arquivados por cinco anos.

A origem e a obrigatoriedade desse prazo ainda precisam ser confirmadas.

### RN-065 — Retenção digital

**Classificação:** Pendente.

O prazo de retenção digital deve ser definido formalmente antes da implantação definitiva.

### RN-066 — Consulta histórica

**Classificação:** Confirmado para o MVP.

O sistema deve permitir consultar registros históricos conforme o perfil e a finalidade do usuário. O Setor de Transporte consulta os históricos geral e institucional em modo somente leitura.

## 18. Regras de correção e auditoria

### RN-067 — Correção controlada

**Classificação:** Proposta de implementação baseada no problema atual.

O sistema deve permitir corrigir dados incorretos sem exigir a recriação completa do registro.

### RN-068 — Motivo obrigatório

**Classificação:** Proposta.

Toda correção deve possuir um motivo informado pelo usuário autorizado.

### RN-069 — Histórico da correção

**Classificação:** Proposta.

O histórico deve registrar:

- Usuário.
- Data.
- Horário.
- Campo alterado.
- Valor anterior.
- Novo valor.
- Motivo.

### RN-070 — Preservação do registro original

**Classificação:** Proposta.

O sistema não deve apagar silenciosamente o valor original de um campo sujeito a auditoria.

### RN-071 — Conferência posterior

**Classificação:** Confirmado para o MVP.

Registros corrigidos devem permanecer identificáveis para conferência posterior pelo Setor de Transporte, quando aplicável.

## 19. Regras de perfis e permissões

### RN-072 — Acesso por perfil

**Classificação:** Preliminar.

O acesso às funcionalidades deve ser controlado conforme o perfil do usuário.

### RN-073 — Porteiro

**Classificação:** Preliminar.

O porteiro poderá, conforme validação:

- Registrar entradas.
- Registrar saídas.
- Consultar dados necessários ao atendimento.
- Registrar objetivos.
- Registrar recusas.
- Registrar acessos temporários.

### RN-074 — Vigilante

**Classificação:** Preliminar.

O Vigilante pode, durante a cobertura da portaria:

- Registrar entradas e saídas como o Porteiro.
- Continuar registros durante a troca de turno.
- Registrar veículos presentes.
- Registrar ocorrências.
- Consultar informações necessárias à segurança.

### RN-075 — Setor de Transporte

**Classificação:** Confirmado para o MVP.

O Setor de Transporte poderá, conforme validação:

- Consultar registros.
- Conferir registros.
- Consultar históricos.
- Consultar o histórico geral em modo somente leitura.
- Gerenciar os catálogos autorizados de frota e motoristas.
- Consultar autorizações de eventos em modo somente leitura.
- Consultar motoristas e viagens.

### RN-076 — Setor de Segurança

**Classificação:** Preliminar.

O Setor de Segurança poderá consultar informações relacionadas a eventos, restrições, áreas autorizadas e ocorrências, conforme sua necessidade.

### RN-077 — SEGAI

**Classificação:** Preliminar.

O SEGAI poderá consultar ou gerenciar informações relacionadas aos veículos de discentes residentes, conforme definição institucional.

### RN-078 — Administrador

**Classificação:** Proposta.

O administrador poderá gerenciar usuários, perfis, configurações e parâmetros do sistema. A decisão institucional registrada em setembro de 2026 reserva ao perfil Administrador a criação, alteração e o cancelamento de autorizações de eventos.

### RN-079 — Menor privilégio

**Classificação:** Proposta de segurança.

Cada usuário deve possuir somente as permissões necessárias para executar suas atividades.

## 20. Regras de segurança e privacidade

### RN-080 — Finalidade dos dados

**Classificação:** Proposta baseada em privacidade.

Os dados devem ser utilizados para finalidades relacionadas ao controle de acesso, movimentação, segurança, conferência e responsabilização administrativa de veículos.

### RN-081 — Coleta mínima

**Classificação:** Proposta.

O sistema deve coletar apenas os dados necessários para cada categoria de acesso.

### RN-082 — Acesso a documentos pessoais

**Classificação:** Pendente.

O acesso a RG ou CPF deve ser limitado aos perfis que possuírem necessidade operacional ou administrativa validada.

### RN-083 — Registro de operações

**Classificação:** Proposta.

Operações relevantes devem possuir registro de usuário, data e horário.

### RN-084 — Backup e recuperação

**Classificação:** Proposta.

Os registros digitais devem possuir mecanismos de backup e recuperação, conforme a infraestrutura definida para o sistema.

### RN-085 — Exportação

**Classificação:** Pendente e proposta.

A exportação de registros deve depender de autorização e possuir controle sobre o usuário que realizou a operação.

## 21. Regras de contingência

### RN-086 — Indisponibilidade do sistema

**Classificação:** Pendente.

Ainda precisa ser definido o procedimento quando o sistema estiver indisponível.

As possibilidades incluem:

- Uso temporário dos formulários físicos.
- Registro posterior no sistema.
- Comunicação ao Setor de Transporte.
- Registro da indisponibilidade.

### RN-087 — Indisponibilidade da rede

**Classificação:** Pendente.

Ainda precisa ser definida a forma de operação quando a portaria estiver sem conexão de rede.

### RN-088 — Catraca quebrada

**Classificação:** Informado.

A catraca está sem motor, empenada e quebrada.

O sistema não deve depender da automação da catraca para funcionar na primeira versão.

### RN-089 — Integração futura

**Classificação:** Futuro.

A integração com catraca, cancela, sensores ou câmeras deverá ser tratada como evolução posterior, condicionada à infraestrutura e à aprovação institucional.

## 22. Regras fora do escopo inicial

Os itens abaixo não serão tratados como regras funcionais do primeiro incremento:

- Controle geral de pedestres.
- Controle geral de visitantes sem veículo.
- Controle geral de caminhadas sem veículo.
- Controle geral de servidores sem veículo.
- Controle geral de terceirizados sem veículo.
- Gestão de crachás.
- Reconhecimento facial.
- Reconhecimento automático de placas.
- Vigilância completa do campus.
- Liberação automática da catraca.
- Controle jurídico definitivo de multas.
- Aplicação automática de punições.

## 23. Regras pendentes para validação

As seguintes regras devem ser confirmadas antes da implementação definitiva:

- Obrigatoriedade do RG ou CPF no acesso veicular.
- Tipo de documento aceito.
- Significado do campo “veículo”.
- Tipos oficiais de veículos.
- Obrigatoriedade da placa em cada categoria.
- Formato do campo objetivo.
- Significado do itinerário.
- Regras para terceirizados e terceirizados federais.
- Regras para veículos de discentes residentes.
- Regras para eventos.
- Limites de veículos por evento.
- Regras de mototáxis.
- Proibição de mototáxis nos finais de semana.
- Regras para veículos sem placa.
- Regras para motociclistas sem capacete.
- Motivos oficiais de recusa.
- Autoridade para aprovar exceções.
- Procedimento de veículo sem saída.
- Procedimento de veículo que permanece no campus.
- Permissões dos vigilantes.
- Permissões do Setor de Segurança.
- Permissões do SEGAI.
- Prazo oficial de retenção.
- Necessidade de impressão.
- Política de contingência.
- Necessidade de mais de uma portaria.

## 24. Rastreabilidade

| Origem | Regras relacionadas |
|---|---|
| Formulário nº 01 | RN-002, RN-003, RN-009, RN-010, RN-024 a RN-032 |
| Formulário nº 02 | RN-002, RN-003, RN-009, RN-011, RN-018 a RN-023 |
| Formulários nº 03 a nº 07 | RN-012 e regras fora do escopo inicial |
| Processo da portaria | RN-001, RN-004, RN-005, RN-006, RN-057 a RN-060 |
| Setor de Transporte | RN-061 a RN-066, RN-075 |
| Caso de multa | RN-032, RN-066, RN-071, RN-075 |
| Mototáxis | RN-042 a RN-046 |
| Eventos | RN-036 a RN-041 |
| Veículos permanentes | RN-047 a RN-051 |
| Recusa de acesso | RN-052 a RN-056 |
| Troca de turno | RN-057 a RN-060 |
| Erros e rasuras | RN-067 a RN-071 |
| Listas desatualizadas | RN-025, RN-034, RN-072 a RN-079 |
| Catraca quebrada | RN-088 e RN-089 |
| Segurança e privacidade | RN-080 a RN-085 |

## 25. Critérios para validação das regras

Uma regra deverá ser considerada validada quando:

- Possuir origem identificada.
- Estiver associada a um formulário, entrevista, reunião ou norma institucional.
- Tiver o responsável pela confirmação identificado.
- Não possuir contradição com o processo observado.
- Estiver separada de propostas de solução.
- Estiver relacionada a um requisito ou fluxo correspondente.
- Possuir impacto conhecido no sistema.

## 26. Próximas etapas

Após a revisão deste documento, a equipe deverá:

1. Validar as regras com o Setor de Transporte.
2. Validar as regras com a portaria.
3. Confirmar as regras de segurança com o Setor de Segurança.
4. Confirmar as regras de discentes residentes com o SEGAI.
5. Identificar quais regras pertencem ao MVP.
6. Transformar as regras aprovadas em requisitos e critérios de aceite.
7. Atualizar o backlog.
8. Criar o modelo conceitual de dados.
9. Definir os perfis e permissões definitivos.
10. Atualizar a estratégia de segurança e privacidade.
11. Criar casos de teste para as regras aprovadas.

## 27. Status final do documento

**Documento:** Regras de Negócio.

**Versão:** 0.3.

**Status:** Preliminar.

**Formulários considerados:** 7 de 7.

**Núcleo inicial:** Formulários nº 01 e nº 02.

**Validação pelo Setor de Transporte:** Pendente.

**Validação pela portaria:** Pendente.

**Validação pelo Setor de Segurança:** Pendente.

**Validação pelo SEGAI:** Pendente.

**Aprovação formal:** Pendente.

**Responsáveis pela documentação:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

Este documento deve ser atualizado após as validações com os responsáveis pelo processo. As regras classificadas como preliminares, informadas, propostas ou pendentes não devem ser tratadas como regras institucionais definitivas antes da aprovação formal.
