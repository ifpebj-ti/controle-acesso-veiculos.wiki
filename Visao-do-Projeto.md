# Visão do Projeto

## 1. Identificação

**Nome do projeto:** Controle de Acesso de Veículos

**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim

**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança

**Equipe:**

- José Ernandes Gonçalves Costa
- Raíssa Beatriz Marinho dos Santos

**Cliente inicial:** Eurico Lopes

**Status do documento:** Versão preliminar

## 2. Contexto

O IFPE Campus Belo Jardim possui um fluxo de entrada e saída de pessoas e veículos pela portaria. Atualmente, parte desse controle é realizada de forma manual, utilizando pranchetas e registros em papel.

Durante o levantamento inicial realizado com um porteiro da instituição, foram identificados diferentes tipos de registros, incluindo informações de condutores, veículos, horários de entrada e saída, objetivo da visita, terceirizados, terceirizados federais e veículos institucionais.

Também foi observado que a catraca existente na portaria está sem motor e funciona manualmente, sendo levantada pelo responsável pela portaria.

Além de visitantes, outros grupos podem utilizar veículos para acessar o campus, como:

- Discentes.
- Servidores.
- Terceirizados.
- Prestadores de serviço.
- Condutores de veículos institucionais.
- Visitantes e demais pessoas autorizadas.

A participação de cada grupo, suas regras de acesso e suas permissões ainda precisam ser confirmadas com o cliente e com os responsáveis pelo processo.

## 3. Problema

O controle manual por meio de pranchetas pode dificultar:

- A localização de registros antigos.
- A conferência dos horários de entrada e saída.
- A identificação dos veículos presentes no campus.
- A consulta do responsável por determinado veículo.
- O controle de veículos autorizados.
- O tratamento de acessos temporários.
- A identificação de veículos que permanecem no campus além do período esperado.
- A geração de relatórios e informações para a administração.
- A padronização dos registros realizados na portaria.
- A rastreabilidade de alterações ou correções nos registros.

O processo atual também pode dificultar a tomada de decisão em situações nas quais um veículo não esteja previamente cadastrado ou quando seja necessário autorizar uma entrada excepcional.

## 4. Objetivo geral

Desenvolver uma solução para auxiliar o controle de acesso e o cadastro de veículos no IFPE Campus Belo Jardim, apoiando a portaria e os responsáveis pela segurança na organização, consulta e acompanhamento dos registros de entrada e saída.

A solução deverá considerar o processo atual da instituição, a existência de veículos pertencentes a diferentes grupos e a possibilidade de evolução para mecanismos automatizados de identificação de veículos.

## 5. Objetivos específicos

- Registrar pessoas responsáveis por veículos.
- Cadastrar veículos utilizados para acesso ao campus.
- Associar veículos aos seus respectivos responsáveis.
- Diferenciar os tipos de vínculo ou categoria de acesso.
- Registrar entradas e saídas de veículos.
- Registrar horários de entrada e saída.
- Registrar o objetivo ou a finalidade do acesso.
- Controlar veículos de discentes, servidores, terceirizados, visitantes e da instituição.
- Registrar dados específicos de veículos institucionais, incluindo quilometragem, quando confirmado como necessário.
- Permitir autorizações permanentes ou de longa duração.
- Permitir autorizações temporárias para acessos específicos.
- Identificar acessos não previstos ou não cadastrados.
- Apoiar o responsável pela portaria na decisão de liberar ou não um acesso.
- Gerar alertas para situações que necessitem de verificação.
- Facilitar a consulta dos veículos que estão ou estiveram no campus.
- Manter histórico organizado dos registros.
- Considerar segurança, privacidade e controle de acesso aos dados armazenados.
- Permitir evolução futura para integração com câmeras, sensores ou catracas automatizadas.

## 6. Visão preliminar da solução

Como solução preliminar, o sistema poderá utilizar um cadastro de pessoas, veículos e autorizações de acesso.

Veículos pertencentes a discentes, servidores, terceirizados, prestadores ou à própria instituição poderão ser cadastrados previamente. Cada veículo poderá ser associado a uma pessoa responsável, a uma categoria de acesso e a regras específicas de validade ou utilização.

Em uma possível evolução, câmeras poderão ser utilizadas para reconhecer a placa e identificar o tipo geral do veículo que se aproxima da entrada. O sistema poderá consultar a placa reconhecida e verificar se existe uma autorização válida para aquele veículo.

A liberação automática da catraca ou de uma cancela poderá ocorrer somente quando:

- A placa for reconhecida com segurança suficiente.
- O veículo estiver cadastrado.
- A autorização estiver ativa.
- O horário estiver dentro do período permitido.
- Não existir bloqueio ou impedimento registrado.
- As demais regras definidas pelo campus forem atendidas.

Essa integração com câmeras e catracas ainda é uma possibilidade preliminar. Sua adoção dependerá da infraestrutura física, dos equipamentos disponíveis, das regras institucionais, da viabilidade técnica e da validação com o cliente.

## 7. Autorizações permanentes

Os veículos utilizados regularmente por pessoas vinculadas ao campus poderão possuir uma autorização previamente cadastrada.

Exemplos:

- Veículo de discente.
- Veículo de servidor.
- Veículo de terceirizado.
- Veículo institucional.
- Veículo de prestador autorizado.

Uma autorização poderá conter:

- Pessoa responsável.
- Veículo autorizado.
- Placa.
- Tipo de veículo.
- Categoria ou vínculo.
- Finalidade do acesso.
- Data de início.
- Data de término, quando aplicável.
- Horários permitidos, quando necessário.
- Setor responsável pela autorização.
- Situação da autorização.

A existência de uma placa no cadastro não deverá ser suficiente, por si só, para garantir a liberação. A autorização deverá ser analisada de acordo com sua situação, validade e demais regras definidas pelo campus.

## 8. Autorizações temporárias

O sistema poderá permitir o registro de autorizações temporárias para veículos que não possuem acesso permanente.

Esse recurso poderá ser utilizado em situações como:

- Mototáxi ou transporte por aplicativo levando um discente.
- Visitante autorizado.
- Prestador de serviço.
- Entrega de materiais.
- Atendimento emergencial.
- Veículo não cadastrado previamente, mas autorizado por um setor responsável.
- Acesso autorizado pela secretaria, coordenação ou direção.

Uma autorização temporária poderá conter:

- Placa prevista.
- Tipo de veículo.
- Nome do condutor, quando disponível.
- Pessoa ou setor relacionado ao acesso.
- Motivo da entrada.
- Local ou bloco de destino, quando necessário.
- Horário previsto de entrada.
- Horário esperado de saída.
- Prazo de validade.
- Responsável pela autorização.
- Situação da autorização.

O prazo de permanência deverá ser configurável e validado com o cliente. O período de dez minutos é apenas um exemplo inicial para situações de desembarque rápido e não constitui uma regra definitiva do sistema.

## 9. Controle de permanência e alertas

Quando uma autorização temporária possuir horário esperado de saída, o sistema poderá acompanhar a permanência do veículo.

As situações possíveis poderão incluir:

- Autorização agendada.
- Autorização ativa.
- Veículo dentro do prazo.
- Prazo próximo do vencimento.
- Prazo excedido.
- Saída registrada.
- Autorização encerrada.
- Autorização cancelada.
- Situação em análise.

Caso o veículo permaneça no campus além do prazo autorizado, o sistema poderá gerar um alerta para a equipe responsável pela segurança.

O alerta não deverá representar automaticamente uma irregularidade. O responsável poderá:

- Verificar a situação.
- Registrar uma justificativa.
- Prorrogar o prazo.
- Encerrar o alerta.
- Registrar uma ocorrência.
- Encaminhar a situação para outro setor.

## 10. Acessos não cadastrados

Quando um veículo não possuir uma autorização previamente cadastrada, o sistema poderá encaminhar o acesso para análise do responsável pela portaria.

O fluxo preliminar poderá ser:

1. Identificação da placa ou comunicação da chegada do veículo.
2. Verificação de que não existe autorização válida.
3. Notificação ao responsável pela portaria.
4. Identificação do motivo do acesso.
5. Registro dos dados necessários.
6. Confirmação de um responsável ou setor autorizador.
7. Criação de uma autorização excepcional ou temporária.
8. Liberação ou recusa do acesso.
9. Registro da decisão e da justificativa.

Possíveis motivos para uma autorização excepcional:

- Visitante previamente autorizado.
- Atendimento de setor.
- Prestação de serviço.
- Entrega.
- Transporte de discente.
- Emergência.
- Autorização da secretaria.
- Autorização da coordenação.
- Autorização da direção.
- Outro motivo justificado.

As regras de autorização, recusa e exceção ainda precisam ser confirmadas com o cliente.

## 11. Funcionamento da catraca

A catraca da portaria atualmente funciona de forma manual, pois está sem motor. Por isso, a solução deverá considerar dois possíveis modos de funcionamento.

### 11.1. Modo manual

No modo manual:

1. O sistema analisa ou registra o acesso.
2. O sistema informa ao responsável se o acesso está autorizado, pendente ou bloqueado.
3. O responsável pela portaria realiza a liberação física.
4. A passagem pode ser confirmada manualmente.
5. O sistema registra a decisão e, quando possível, a confirmação da passagem.

### 11.2. Modo automatizado

Em uma evolução futura:

1. A câmera identifica o veículo.
2. O sistema consulta a autorização.
3. A autorização é aprovada.
4. O sistema envia um comando ao equipamento de controle.
5. A catraca ou cancela é liberada.
6. Um sensor ou confirmação do operador registra a passagem.

A automação física dependerá da instalação de motor, sensores, controlador, rede e demais equipamentos compatíveis.

O sistema também deverá considerar procedimentos de contingência para situações como:

- Falha da câmera.
- Falha de conexão.
- Falha do sistema.
- Falta de energia.
- Falha da catraca.
- Necessidade de liberação emergencial.
- Operação manual autorizada.

## 12. Termo de responsabilidade

Como possibilidade de controle administrativo, o sistema poderá registrar a ciência do responsável pelo veículo em relação às regras de acesso, circulação, estacionamento e segurança do campus.

O termo poderá estar relacionado a:

- Pessoa responsável.
- Veículo.
- Versão do documento.
- Data e hora do aceite.
- Validade do aceite.
- Situação do termo.
- Forma de registro do aceite.

O conteúdo jurídico do termo deverá ser elaborado e validado pelo setor competente da instituição.

O termo não deverá ser utilizado para afirmar previamente que toda responsabilidade por qualquer ocorrência será automaticamente atribuída ao proprietário ou responsável pelo veículo. As responsabilidades aplicáveis dependerão das regras institucionais e da legislação pertinente.

Uma formulação preliminar para o projeto é:

> O responsável pelo veículo deverá declarar ciência das normas de acesso, circulação, estacionamento e segurança do campus, conforme termo aprovado pela instituição e observada a legislação aplicável.

## 13. Categorias preliminares

As categorias abaixo foram identificadas ou levantadas preliminarmente:

- Discente.
- Servidor.
- Terceirizado.
- Terceirizado federal.
- Visitante.
- Prestador de serviço.
- Veículo institucional.
- Outro acesso autorizado.

A diferença entre terceirizado e terceirizado federal ainda precisa ser confirmada.

Também deverá ser confirmado se a categoria representa:

- O vínculo da pessoa com o campus.
- O tipo de veículo.
- O motivo do acesso.
- O tipo de autorização.
- Ou uma combinação dessas informações.

## 14. Escopo preliminar

### 14.1. Possível escopo inicial

A primeira versão do sistema poderá contemplar:

- Cadastro de pessoas.
- Cadastro de veículos.
- Associação entre pessoas e veículos.
- Cadastro de categorias de acesso.
- Cadastro de autorizações.
- Registro de entrada.
- Registro de saída.
- Registro de finalidade do acesso.
- Autorizações temporárias.
- Consulta de veículos no campus.
- Alertas de permanência excedida.
- Registro de decisões da portaria.
- Registro de ocorrências.
- Registro de quilometragem para veículos institucionais, caso confirmado.
- Controle de usuários e permissões.

### 14.2. Possíveis evoluções

Como evoluções futuras, poderão ser avaliados:

- Reconhecimento automático de placas.
- Classificação auxiliar do tipo de veículo.
- Integração com catraca ou cancela.
- Sensores de passagem.
- QR Code ou crachá.
- Aplicação para solicitação de autorização.
- Controle de vagas.
- Relatórios gerenciais.
- Integração com câmeras existentes.
- Observabilidade e monitoramento operacional.

## 15. Limites preliminares

O sistema não deverá ser considerado, inicialmente, como:

- Um sistema de vigilância completa do campus.
- Um sistema de reconhecimento facial.
- Um substituto para as decisões administrativas da instituição.
- Uma garantia absoluta de identidade do condutor.
- Uma solução jurídica definitiva para responsabilidade sobre veículos.
- Um mecanismo automático de punição.
- Um sistema que dependa obrigatoriamente de câmera ou catraca motorizada para funcionar.

A solução deverá apoiar a tomada de decisão dos responsáveis e manter alternativas manuais para situações de exceção ou falha.

## 16. Segurança e privacidade

O sistema poderá tratar dados como:

- Nome.
- Matrícula ou identificação institucional.
- Placa.
- Tipo de veículo.
- Horários de entrada e saída.
- Finalidade do acesso.
- Dados de autorização.
- Registros de ocorrências.
- Imagens, caso a integração com câmeras seja adotada.

O tratamento desses dados deverá observar:

- Finalidade definida.
- Coleta mínima.
- Controle de acesso por perfil.
- Proteção das credenciais.
- Registro de ações relevantes.
- Política de retenção.
- Proteção contra acesso indevido.
- Uso restrito das imagens, caso sejam armazenadas.
- Revisão das permissões dos usuários.
- Procedimentos de backup e recuperação.

A necessidade de armazenar imagens, documentos pessoais e outros dados deverá ser confirmada antes da implementação.

## 17. Premissas

- O processo atual utiliza registros manuais na portaria.
- A catraca atualmente funciona de forma manual.
- Existem veículos utilizados por discentes.
- Existem veículos institucionais.
- Existem diferentes categorias de pessoas e acessos.
- O cliente ainda precisa validar o processo e as regras.
- A stack tecnológica ainda não foi definida.
- A integração com câmeras é uma possibilidade, não uma decisão final.
- A integração com a catraca depende da infraestrutura física disponível.
- O sistema deverá possuir uma alternativa manual ou de contingência.

## 18. Restrições

- O projeto depende da validação dos responsáveis pelo processo.
- A infraestrutura da portaria pode limitar a automação.
- A catraca está sem motor.
- O volume diário de acessos ainda não foi levantado.
- As regras de autorização ainda não foram formalizadas.
- A diferença entre terceirizado e terceirizado federal ainda não foi esclarecida.
- A necessidade de armazenamento de RG ou CPF ainda não foi confirmada.
- A disponibilidade e a qualidade das câmeras ainda não foram verificadas.
- A stack e o ambiente de implantação ainda não foram definidos.

## 19. Questões em aberto

- O objetivo principal será controlar a entrada, o estacionamento ou ambos?
- Discentes poderão entrar com carros e motos?
- Discentes precisarão de autorização prévia?
- Um discente poderá cadastrar mais de um veículo?
- Um veículo poderá ser associado a mais de uma pessoa?
- A autorização será permanente, periódica ou deverá ser renovada?
- Visitantes poderão estacionar?
- Como funcionará o acesso de mototáxis e transportes por aplicativo?
- O prazo de permanência temporária será configurável?
- Quem poderá criar uma autorização temporária?
- Quem poderá autorizar uma exceção?
- Quais setores poderão autorizar acessos não cadastrados?
- Quais situações permitem recusar uma entrada?
- Como será confirmada a saída do veículo?
- O que acontecerá se o veículo sair sem registrar a saída?
- Haverá mais de uma portaria?
- Quem poderá consultar os registros?
- Quem poderá editar ou corrigir um registro?
- Será necessário armazenar RG ou CPF?
- Será necessário armazenar imagens das câmeras?
- As câmeras existentes possuem qualidade suficiente para reconhecimento de placas?
- A instituição possui orçamento ou infraestrutura para automação?
- A catraca poderá receber motor e integração?
- Qual será o prazo de retenção dos registros?
- O termo de responsabilidade será obrigatório?
- Qual setor deverá validar o conteúdo do termo?

## 20. Resultado esperado

Espera-se que o projeto resulte em uma solução capaz de organizar e apoiar o controle de acesso de veículos no IFPE Campus Belo Jardim.

A solução deverá permitir maior visibilidade sobre:

- Quem está associado ao veículo.
- Quais veículos estão autorizados.
- Quais veículos entraram e saíram.
- Quais acessos são temporários.
- Quais autorizações estão ativas ou expiradas.
- Quais veículos permanecem além do prazo esperado.
- Quais acessos exigiram decisão ou intervenção da portaria.

A solução deverá ser desenvolvida de forma incremental, permitindo começar com o registro digital e evoluir posteriormente para reconhecimento de placas, alertas avançados e integração com equipamentos físicos.

## 21. Status do documento

Este documento representa uma visão preliminar do projeto e foi elaborado a partir:

- Do material apresentado na disciplina.
- Das primeiras informações levantadas com o porteiro.
- Das discussões iniciais da equipe.
- Das hipóteses de solução debatidas antes da validação formal com o cliente.

As informações deste documento não devem ser consideradas requisitos definitivos até serem validadas com o cliente, o coordenador do projeto e os responsáveis pelo processo de controle de acesso.

O documento deverá ser atualizado após as próximas entrevistas, reuniões, demonstrações e validações.