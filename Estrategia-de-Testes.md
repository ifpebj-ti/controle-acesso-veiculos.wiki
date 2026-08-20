# Estratégia de Testes

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.2  
**Status:** Preliminar — pendente de validação pela equipe, pelos professores e pelos responsáveis pelo processo  
**Data de referência:** Agosto de 2026  
**Documentos relacionados:** MVP e Fluxo Digital v0.1; Requisitos e Backlog v0.3; Regras de Negócio v0.1; Modelo de Dados v0.3; Arquitetura de Software — arc42 v0.1; Segurança e Privacidade v0.1  
**Issue relacionada:** #12 — Criar estratégia de testes  

---

## 1. Objetivo

Este documento define a estratégia preliminar de testes para o sistema de Controle de Acesso de Veículos do IFPE Campus Belo Jardim.

O objetivo é orientar como o projeto deverá verificar a qualidade do sistema antes, durante e após a implementação do MVP, considerando os fluxos de entrada e saída de veículos, os veículos institucionais, as consultas, as permissões, a auditoria, a segurança, a privacidade e a contingência.

A estratégia não declara que testes, pipelines, cobertura, ambiente de homologação ou implantação já existem. Ela define o planejamento para que essas práticas sejam adotadas durante a implementação.

---

## 2. Escopo

### 2.1. Incluído no escopo de testes

A estratégia considera os fluxos e componentes previstos para o MVP:

- Autenticação básica.
- Perfis e permissões.
- Cadastro de pessoas relacionadas a veículos.
- Cadastro de veículos.
- Associação entre pessoa e veículo.
- Registro de entrada.
- Registro de saída.
- Consulta por placa.
- Consulta por veículo.
- Consulta por condutor.
- Consulta por motorista institucional.
- Consulta por data e período.
- Consulta de veículos sem saída registrada.
- Registro de veículo institucional.
- Registro de motorista institucional.
- Registro de quilometragem de saída e entrada.
- Registro de itinerário.
- Consulta de veículo institucional sem retorno.
- Correções controladas.
- Auditoria.
- Conferência pelo Setor de Transporte.
- Validação de dados.
- Tratamento de erros.
- Segurança e privacidade.
- Contingência.

### 2.2. Itens condicionais

Os fluxos abaixo devem possuir testes somente se forem aprovados para o MVP ou para um incremento posterior:

- Registro de recusa de acesso.
- Veículo que permanece no campus.
- Mototáxi.
- Evento com veículo.
- Veículo de discente residente.
- Ocorrência associada a acesso.
- Exportação autorizada.
- Relatórios básicos.

### 2.3. Fora do escopo inicial

Não fazem parte dos testes obrigatórios do primeiro incremento:

- Controle geral de pedestres.
- Visitantes sem veículo.
- Caminhadas sem veículo.
- Controle geral de servidores sem relação com veículos.
- Controle geral de terceirizados sem relação com veículos.
- Reconhecimento facial.
- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Integração com catraca ou cancela.
- Liberação automática.
- Controle de vagas.
- Integração com sistemas institucionais.
- Testes de integração com equipamentos físicos.
- Testes de carga em ambiente implantado antes da existência da infraestrutura.

---

## 3. Classificação das informações

| Classificação | Significado |
|---|---|
| Confirmado em documento | Informação identificada diretamente nos formulários ou documentos do projeto |
| Confirmado em reunião | Informação validada verbalmente por responsável pelo processo |
| Informado | Informação relatada por participante, ainda sujeita a confirmação |
| Preliminar | Entendimento inicial usado para orientar o planejamento |
| Proposta | Prática ou solução sugerida para futura implementação |
| Futuro | Atividade prevista para evolução posterior ao MVP |
| Pendente | Informação que precisa ser confirmada antes da implementação definitiva |
| Fora do escopo | Item não pertencente ao núcleo inicial do projeto |

---

## 4. Objetivos de qualidade

A estratégia de testes deve contribuir para os objetivos de qualidade definidos na arquitetura.

| Objetivo | Como será verificado | Classificação |
|---|---|---|
| Usabilidade | Testes manuais dos fluxos de entrada, saída e consulta com foco em clareza e quantidade de passos | Preliminar |
| Integridade | Testes de validação, regras de consistência e auditoria | Proposta |
| Rastreabilidade | Testes de usuário responsável, correções e histórico de alterações | Proposta |
| Segurança | Testes de autenticação, autorização e proteção de dados | Proposta |
| Privacidade | Testes para evitar coleta ou exposição indevida de dados pessoais | Proposta |
| Disponibilidade operacional | Testes de contingência quando o procedimento for definido | Pendente |
| Desempenho | Testes de busca e carga após levantamento de volume e disponibilidade de ambiente | Pendente |
| Manutenibilidade | Testes automatizados, revisão por Pull Request e pipeline | Proposta |

---

## 5. Princípios de teste

### ET-01 — Testar antes de concluir

Nenhuma funcionalidade deve ser considerada concluída apenas porque foi desenvolvida. Ela deve ser testada conforme seus critérios de aceite.

**Classificação:** Proposta.

### ET-02 — Priorizar fluxos críticos

Os primeiros testes devem cobrir os fluxos com maior impacto operacional:

- Entrada de veículo.
- Saída de veículo.
- Veículo institucional.
- Quilometragem.
- Itinerário.
- Consulta de acessos abertos.
- Autenticação e autorização.
- Auditoria de correções.

**Classificação:** Preliminar.

### ET-03 — Testar regras aprovadas

Regras institucionais pendentes não devem ser implementadas ou testadas como comportamento definitivo.

Exemplos de regras pendentes:

- Obrigatoriedade de RG ou CPF.
- Obrigatoriedade de placa por categoria.
- Regras oficiais de mototáxi.
- Regras para veículos sem placa.
- Regras para motociclistas sem capacete.
- Procedimento para veículos que permanecem no campus.
- Permissões finais dos perfis.

**Classificação:** Pendente.

### ET-04 — Testar comportamento esperado e inválido

Cada fluxo deve possuir testes positivos e negativos.

Exemplos:

- Registrar entrada com dados válidos.
- Tentar registrar entrada sem campo obrigatório.
- Registrar saída de acesso aberto.
- Tentar registrar saída duplicada.
- Registrar quilometragem válida.
- Tentar registrar quilometragem de entrada inferior à de saída.

**Classificação:** Proposta.

### ET-05 — Rastrear testes

Os testes devem ser relacionados a requisitos, regras de negócio, issues, Pull Requests e demonstrações quando a implementação for iniciada.

**Classificação:** Proposta.

### ET-06 — Automatizar gradualmente

Os testes críticos devem ser automatizados quando a stack for definida e a implementação começar.

Testes exploratórios, de usabilidade e validação com stakeholders continuarão exigindo execução manual.

**Classificação:** Proposta.

---

## 6. Níveis de teste

### 6.1. Testes unitários

Os testes unitários devem verificar componentes isolados, principalmente regras de negócio, validações, casos de uso e serviços.

Exemplos:

- Validar quilometragem de retorno.
- Impedir saída duplicada.
- Verificar se usuário possui permissão.
- Validar campos obrigatórios.
- Validar transição de status de acesso.
- Validar relação entre pessoa e veículo.
- Validar correção com motivo obrigatório.
- Validar criação de auditoria.

**Classificação:** Proposta.

### 6.2. Testes de integração

Os testes de integração devem verificar a comunicação entre componentes, persistência e regras de aplicação.

Exemplos:

- Criar veículo e relacionar pessoa.
- Registrar entrada e persistir registro de acesso.
- Registrar saída e atualizar registro aberto.
- Registrar saída institucional e persistir viagem.
- Registrar retorno e atualizar quilometragem.
- Criar auditoria após correção.
- Consultar por placa e retornar registros permitidos.
- Validar bloqueio de operação sem permissão.

**Classificação:** Proposta.

### 6.3. Testes de API ou camada de aplicação

Quando houver API ou camada de aplicação exposta, devem ser testados:

- Códigos de resposta.
- Validação de requisições.
- Autenticação.
- Autorização.
- Retorno de erros operacionais.
- Persistência correta.
- Auditoria após operação.
- Proteção contra alteração de campos não autorizados.

**Classificação:** Proposta.

### 6.4. Testes de interface

Os testes de interface devem verificar se as telas permitem executar os fluxos de forma clara e sem expor informações desnecessárias.

Exemplos:

- Login.
- Registro de entrada.
- Registro de saída.
- Saída institucional.
- Retorno institucional.
- Consulta por placa.
- Correção autorizada.
- Mensagens de validação.
- Exibição de registros abertos.
- Ocultação de funções não permitidas ao perfil.

**Classificação:** Proposta.

### 6.5. Testes de aceitação

Os testes de aceitação devem verificar se os critérios definidos para cada requisito foram atendidos.

Eles devem ser revisados pela equipe e, quando possível, demonstrados ao cliente ou responsável pelo processo.

**Classificação:** Proposta.

### 6.6. Testes exploratórios

Testes exploratórios devem ser realizados para identificar situações não previstas nos casos automatizados.

Exemplos:

- Fluxo de atendimento em horário de pico.
- Pesquisa rápida por placa.
- Troca de turno.
- Registro com dados incompletos.
- Tentativa de saída sem entrada localizada.
- Tentativa de correção por perfil não autorizado.
- Uso simultâneo por mais de um usuário, quando existir ambiente disponível.

**Classificação:** Proposta.

### 6.7. Testes de segurança

Os testes de segurança devem verificar:

- Autenticação.
- Autorização.
- Controle de sessão, quando definido.
- Proteção de senha.
- Restrição de dados pessoais.
- Auditoria de operações.
- Exposição indevida de dados em erros.
- Proteção de rotas ou operações administrativas.
- Dependências vulneráveis.
- Segredos expostos em código ou configurações.

**Classificação:** Proposta.

### 6.8. Testes de carga e desempenho

Testes de carga devem ser planejados para a etapa em que existir ambiente funcional e o volume de acessos for conhecido.

Os cenários iniciais podem incluir:

- Consulta simultânea por placa.
- Registro de entradas em sequência.
- Registro de saídas em sequência.
- Consulta por período histórico.
- Acesso simultâneo por usuários autorizados.

As ferramentas e metas de execução ainda não foram definidas.

**Classificação:** Futuro e pendente de infraestrutura.

---

## 7. Pirâmide de testes

A estratégia recomendada é priorizar testes unitários e de integração, mantendo uma quantidade menor de testes de interface completos.

```text
            Testes manuais, exploratórios e aceitação
                          ▲
                          │
                  Testes de interface
                          ▲
                          │
                Testes de integração e API
                          ▲
                          │
                    Testes unitários
```

| Nível | Prioridade | Objetivo |
|---|---|---|
| Testes unitários | Alta | Verificar regras e validações isoladas |
| Testes de integração | Alta | Verificar comunicação entre aplicação e persistência |
| Testes de API ou aplicação | Alta | Verificar operações protegidas e respostas |
| Testes de interface | Média | Verificar fluxos críticos e usabilidade |
| Testes de aceitação | Alta | Verificar critérios de aceite aprovados |
| Testes exploratórios | Média | Descobrir falhas não previstas |
| Testes de segurança | Alta | Verificar autenticação, autorização e proteção de dados |
| Testes de carga | Futuro | Verificar comportamento sob volume conhecido |

---

## 8. Fluxos críticos do MVP

### 8.1. Registro de entrada

**Origem:** Formulário nº 02; MVP e Fluxo Digital; Requisitos e Backlog.

**Objetivo do teste:** garantir que um usuário autorizado consiga registrar a entrada de um veículo com dados válidos e que o sistema preserve a rastreabilidade da operação.

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-ENT-01 | Registrar entrada com dados válidos | Registro criado com status aberto ou equivalente | Unitário, integração e aceitação |
| CT-ENT-02 | Registrar entrada sem veículo | Sistema informa erro conforme regra aprovada | Unitário e interface |
| CT-ENT-03 | Registrar entrada sem condutor | Sistema aplica regra de obrigatoriedade aprovada | Unitário e interface |
| CT-ENT-04 | Registrar entrada sem objetivo | Sistema aplica regra de obrigatoriedade aprovada | Unitário e interface |
| CT-ENT-05 | Registrar entrada por usuário não autenticado | Operação bloqueada | Segurança |
| CT-ENT-06 | Registrar entrada por perfil sem permissão | Operação bloqueada | Segurança |
| CT-ENT-07 | Registrar entrada com placa válida | Veículo é localizado ou cadastrado conforme fluxo aprovado | Integração |
| CT-ENT-08 | Registrar entrada duplicada para veículo já presente | Sistema sinaliza ou aplica regra aprovada | Unitário e integração |
| CT-ENT-09 | Registrar entrada e verificar auditoria | Usuário, data e horário ficam registrados | Integração |

### 8.2. Registro de saída

**Origem:** Formulário nº 02; Processo Atual da Portaria; MVP e Fluxo Digital.

**Objetivo do teste:** garantir que um acesso aberto seja localizado e encerrado de forma rastreável.

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-SAI-01 | Registrar saída para acesso aberto | Registro recebe data e horário de saída | Integração e aceitação |
| CT-SAI-02 | Localizar acesso aberto por placa | Sistema retorna o registro correspondente | Integração |
| CT-SAI-03 | Localizar acesso aberto por veículo | Sistema retorna o registro correspondente | Integração |
| CT-SAI-04 | Tentar registrar saída duplicada | Sistema bloqueia ou sinaliza duplicidade | Unitário e integração |
| CT-SAI-05 | Tentar registrar saída sem entrada localizada | Sistema segue procedimento aprovado ou sinaliza pendência | Pendente |
| CT-SAI-06 | Registrar saída por perfil sem permissão | Operação bloqueada | Segurança |
| CT-SAI-07 | Registrar saída e verificar auditoria | Usuário, data e horário ficam registrados | Integração |

### 8.3. Consulta de veículos presentes

**Origem:** Processo Atual da Portaria; Requisitos e Backlog; Regras de Negócio.

**Objetivo do teste:** verificar se o sistema permite identificar veículos com entrada registrada e sem saída.

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-PRE-01 | Consultar registros abertos | Sistema lista veículos sem saída registrada | Integração e aceitação |
| CT-PRE-02 | Registrar saída e consultar novamente | Veículo não aparece mais como presente | Integração |
| CT-PRE-03 | Consultar por perfil autorizado | Dados são apresentados conforme permissão | Segurança |
| CT-PRE-04 | Consultar por perfil sem permissão | Dados são ocultados ou acesso é bloqueado | Segurança |

### 8.4. Veículo institucional

**Origem:** Formulário nº 01; Regras de Negócio; Modelo de Dados.

**Objetivo do teste:** garantir que a saída e o retorno institucional mantenham veículo, motorista, quilometragem, horários e itinerário.

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-INS-01 | Registrar saída institucional válida | Viagem institucional é criada com status em uso | Integração e aceitação |
| CT-INS-02 | Registrar saída sem motorista | Sistema bloqueia conforme regra aprovada | Unitário e interface |
| CT-INS-03 | Registrar saída sem quilometragem | Sistema bloqueia conforme regra aprovada | Unitário e interface |
| CT-INS-04 | Registrar saída sem itinerário | Sistema bloqueia conforme regra aprovada | Unitário e interface |
| CT-INS-05 | Registrar retorno válido | Viagem é encerrada como concluída | Integração e aceitação |
| CT-INS-06 | Registrar quilometragem de entrada maior que a saída | Sistema aceita o retorno | Unitário e integração |
| CT-INS-07 | Registrar quilometragem de entrada igual à saída | Sistema aplica regra aprovada | Unitário |
| CT-INS-08 | Registrar quilometragem de entrada menor que a saída | Sistema sinaliza inconsistência ou bloqueia | Unitário e integração |
| CT-INS-09 | Registrar segunda viagem aberta para mesmo veículo | Sistema bloqueia ou sinaliza conforme regra aprovada | Pendente |
| CT-INS-10 | Consultar veículo institucional sem retorno | Sistema lista viagens abertas | Integração e aceitação |
| CT-INS-11 | Consultar motorista por período | Sistema retorna viagens relacionadas | Integração |
| CT-INS-12 | Registrar saída ou retorno por usuário sem permissão | Operação bloqueada | Segurança |

### 8.5. Consulta histórica

**Origem:** Caso da multa; Setor de Transporte; Requisitos e Backlog.

**Objetivo do teste:** garantir que usuários autorizados consigam localizar registros antigos.

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-CON-01 | Consultar por placa | Sistema retorna registros associados à placa | Integração e aceitação |
| CT-CON-02 | Consultar por veículo | Sistema retorna registros associados ao veículo | Integração |
| CT-CON-03 | Consultar por condutor | Sistema retorna registros relacionados | Integração |
| CT-CON-04 | Consultar por motorista | Sistema retorna viagens institucionais relacionadas | Integração |
| CT-CON-05 | Consultar por período | Sistema retorna registros no intervalo solicitado | Integração |
| CT-CON-06 | Consultar por combinação de filtros | Sistema respeita os filtros aplicados | Integração |
| CT-CON-07 | Consultar dados pessoais sem permissão | Sistema limita a visualização | Segurança e privacidade |

### 8.6. Correção controlada e auditoria

**Origem:** Impossibilidade de rasura em formulários físicos; Regras de Negócio; Segurança e Privacidade.

**Objetivo do teste:** garantir que correções preservem rastreabilidade.

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-AUD-01 | Corrigir campo por usuário autorizado | Registro é atualizado e auditoria é criada | Integração e aceitação |
| CT-AUD-02 | Corrigir campo sem motivo | Sistema bloqueia a correção | Unitário e interface |
| CT-AUD-03 | Corrigir campo por usuário sem permissão | Sistema bloqueia a operação | Segurança |
| CT-AUD-04 | Consultar histórico da correção | Valor anterior, novo valor, motivo e usuário são exibidos conforme permissão | Integração |
| CT-AUD-05 | Tentar apagar registro histórico | Sistema bloqueia exclusão física ou aplica exclusão lógica aprovada | Unitário e integração |
| CT-AUD-06 | Verificar auditoria de criação | Usuário, data e hora ficam registrados | Integração |
| CT-AUD-07 | Verificar auditoria de encerramento | Usuário, data e hora ficam registrados | Integração |

---

## 9. Testes de autenticação e autorização

### 9.1. Autenticação

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-AUT-01 | Login com credenciais válidas | Usuário autenticado recebe acesso permitido | Integração |
| CT-AUT-02 | Login com senha inválida | Sistema nega acesso sem expor dados internos | Segurança |
| CT-AUT-03 | Login com usuário inativo | Sistema nega acesso | Segurança |
| CT-AUT-04 | Acesso a rota protegida sem autenticação | Sistema bloqueia acesso | Segurança |
| CT-AUT-05 | Senha persistida | Banco contém somente hash, nunca texto puro | Segurança |
| CT-AUT-06 | Tentativas repetidas de login inválido | Sistema aplica proteção conforme política futura | Pendente |

### 9.2. Autorização

| Código | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| CT-PER-01 | Porteiro registra entrada | Operação permitida conforme perfil aprovado | Integração |
| CT-PER-02 | Porteiro tenta alterar perfil de usuário | Operação bloqueada | Segurança |
| CT-PER-03 | Setor de Transporte consulta histórico | Operação permitida conforme perfil aprovado | Integração |
| CT-PER-04 | Usuário sem permissão tenta corrigir registro | Operação bloqueada | Segurança |
| CT-PER-05 | Usuário sem permissão tenta exportar dados | Operação bloqueada | Segurança |
| CT-PER-06 | Usuário autorizado consulta auditoria | Dados exibidos conforme política aprovada | Pendente |
| CT-PER-07 | Usuário tenta acessar dados pessoais restritos | Sistema limita visualização conforme política | Pendente |

---

## 10. Testes de segurança e privacidade

### 10.1. Dados pessoais

| Código | Cenário | Resultado esperado | Classificação |
|---|---|---|---|
| CT-PRI-01 | Cadastro de pessoa sem RG/CPF aprovado | Sistema não exige documento enquanto pendente | Proposta |
| CT-PRI-02 | Usuário não autorizado consulta documento | Sistema bloqueia ou oculta o dado | Pendente |
| CT-PRI-03 | Consulta geral de registros | Sistema não exibe RG/CPF sem necessidade aprovada | Proposta |
| CT-PRI-04 | Exportação de registros | Sistema respeita perfil e minimização de dados | Pendente |
| CT-PRI-05 | Erro de validação | Sistema não expõe dado pessoal ou informação técnica sensível | Proposta |

### 10.2. Integridade

| Código | Cenário | Resultado esperado | Classificação |
|---|---|---|---|
| CT-INT-01 | Alterar registro diretamente sem permissão | Sistema bloqueia operação | Proposta |
| CT-INT-02 | Corrigir registro autorizado | Sistema cria auditoria | Proposta |
| CT-INT-03 | Tentar remover pessoa com registros associados | Sistema aplica inativação ou bloqueio conforme regra aprovada | Proposta |
| CT-INT-04 | Tentar remover veículo com registros associados | Sistema aplica inativação ou bloqueio conforme regra aprovada | Proposta |
| CT-INT-05 | Tentar encerrar acesso já encerrado | Sistema bloqueia duplicidade | Proposta |

### 10.3. Segredos e dependências

| Código | Cenário | Resultado esperado | Classificação |
|---|---|---|---|
| CT-SEG-01 | Verificar código e configurações | Senhas, tokens e strings de conexão não estão expostos | Proposta |
| CT-SEG-02 | Executar varredura de segredos | Nenhum segredo conhecido é identificado | Futuro |
| CT-SEG-03 | Verificar dependências | Vulnerabilidades conhecidas são identificadas e avaliadas antes da implantação | Proposta |
| CT-SEG-04 | Verificar imagens de container | Imagem é analisada quando a conteinerização existir | Futuro |

---

## 11. Testes de interface e usabilidade

### 11.1. Objetivo

Os testes de interface devem verificar se o sistema reduz a complexidade do processo atual, especialmente para porteiros e vigilantes em horários de pico.

### 11.2. Cenários iniciais

| Código | Cenário | Resultado esperado |
|---|---|---|
| CT-UI-01 | Usuário inicia registro de entrada | Fluxo apresenta campos necessários de forma clara |
| CT-UI-02 | Usuário pesquisa veículo pela placa | Busca é fácil de localizar e retorna resultado compreensível |
| CT-UI-03 | Usuário registra saída | Registro aberto é localizado sem exigir consulta manual em papel |
| CT-UI-04 | Usuário registra retorno institucional | Campos de quilometragem e itinerário são apresentados no fluxo correto |
| CT-UI-05 | Usuário preenche campo inválido | Mensagem explica o problema e como corrigir |
| CT-UI-06 | Usuário sem permissão acessa função restrita | Interface não permite ou informa acesso negado |
| CT-UI-07 | Vigilante assume turno | Registros em aberto podem ser identificados conforme perfil |
| CT-UI-08 | Setor de Transporte realiza consulta histórica | Filtros necessários estão disponíveis e compreensíveis |

### 11.3. Validação com usuários

Antes da implantação, os fluxos principais devem ser demonstrados para representantes da portaria e do Setor de Transporte, quando possível.

O objetivo é validar:

- Clareza dos campos.
- Quantidade de passos.
- Termos utilizados.
- Facilidade de consulta.
- Adequação aos horários de pico.
- Utilidade das mensagens de validação.
- Necessidade real de cada campo.

**Classificação:** Proposta.

---

## 12. Testes de contingência

### 12.1. Indisponibilidade de rede

O procedimento definitivo ainda é pendente, mas os testes futuros devem verificar o fluxo aprovado.

Exemplo de cenário preliminar:

```text
1. Rede fica indisponível.
2. Usuário identifica a indisponibilidade.
3. Usuário segue procedimento temporário aprovado.
4. Dados são registrados no meio definido pela instituição.
5. Sistema retorna.
6. Usuário autorizado registra os dados posteriormente.
7. Sistema registra justificativa e auditoria do lançamento posterior.
```

**Classificação:** Pendente.

### 12.2. Indisponibilidade do sistema

Os testes futuros devem verificar:

- Registro da indisponibilidade.
- Procedimento alternativo aprovado.
- Recuperação da operação.
- Registro posterior sem duplicidade.
- Auditoria dos lançamentos posteriores.

**Classificação:** Pendente.

### 12.3. Falha de backup e recuperação

Quando a infraestrutura existir, devem ser realizados testes de:

- Execução de backup.
- Restauração de dados.
- Validação da integridade após restauração.
- Tempo necessário para recuperação.
- Proteção de acesso ao backup.

**Classificação:** Futuro.

---

## 13. Testes de desempenho e carga

### 13.1. Objetivo

Verificar se o sistema mantém comportamento adequado durante períodos com maior movimentação de veículos e consultas.

### 13.2. Dependências

Antes de definir metas de desempenho, é necessário confirmar:

- Volume aproximado de acessos por dia.
- Horários de pico.
- Número de usuários simultâneos.
- Infraestrutura disponível.
- Ambiente de homologação ou implantação.
- Banco de dados escolhido.
- Stack tecnológica.

**Classificação:** Pendente.

### 13.3. Cenários futuros

| Cenário | Objetivo | Ferramenta ou abordagem |
|---|---|---|
| Registros de entrada em sequência | Verificar capacidade de atendimento em pico | A definir |
| Consultas simultâneas por placa | Verificar resposta de busca | A definir |
| Consultas por período histórico | Verificar desempenho de filtros | A definir |
| Acessos simultâneos | Verificar estabilidade da aplicação | A definir |
| Teste básico de carga | Verificar comportamento sob carga no ambiente disponível | Ferramenta a definir |

As metas de desempenho, a ferramenta de carga e o momento de execução ainda não foram definidos.

**Classificação:** Futuro.

---

## 14. Ambientes de teste

### 14.1. Ambiente local

O ambiente local será utilizado inicialmente para:

- Desenvolvimento.
- Execução de testes unitários.
- Execução de testes de integração.
- Verificação manual dos fluxos.
- Demonstração inicial para a equipe.

**Classificação:** Proposta.

### 14.2. Ambiente de homologação

Antes da implantação para uso real, recomenda-se um ambiente de homologação para:

- Validar funcionalidades integradas.
- Executar testes manuais.
- Demonstrar o incremento.
- Validar com professores e stakeholders.
- Executar testes de segurança básicos.
- Executar testes de carga quando viável.

A existência desse ambiente depende da infraestrutura e da implantação futura.

**Classificação:** Futuro e pendente de confirmação.

### 14.3. Ambiente de produção

O ambiente de produção somente deverá existir após:

- Validação dos requisitos.
- Definição de stack.
- Definição de infraestrutura.
- Configuração de autenticação e autorização.
- Configuração de backup.
- Configuração de conexão protegida.
- Execução de testes necessários.
- Aprovação da equipe e dos responsáveis.

**Classificação:** Futuro.

---

## 15. Dados de teste

### 15.1. Princípios

Dados de teste não devem utilizar informações pessoais reais sem autorização e necessidade.

A equipe deve utilizar dados fictícios ou anonimizados para desenvolvimento, testes e demonstrações.

**Classificação:** Proposta.

### 15.2. Exemplos de dados fictícios

| Tipo | Exemplo |
|---|---|
| Condutor | Ana Souza |
| Motorista institucional | João Silva |
| Veículo | Veículo institucional 01 |
| Placa fictícia | ABC1D23 |
| Objetivo | Entrega de material |
| Itinerário | Belo Jardim — Recife |
| Usuário porteiro | porteiro.teste |
| Usuário transporte | transporte.teste |

Os exemplos devem ser ajustados conforme os formatos escolhidos, sem utilizar dados reais de servidores, alunos, visitantes ou motoristas.

### 15.3. Dados pessoais

RG ou CPF não devem ser incluídos em massa de testes enquanto sua necessidade estiver pendente.

Caso a coleta seja aprovada futuramente, dados de teste devem continuar sendo fictícios ou anonimizados.

**Classificação:** Proposta.

---

## 16. Critérios de entrada e saída dos testes

### 16.1. Critérios de entrada

Uma funcionalidade poderá iniciar testes quando:

- Possuir issue vinculada.
- Possuir descrição clara.
- Possuir objetivo compreensível.
- Possuir requisito ou user story relacionado.
- Possuir critérios de aceite.
- Possuir regras de negócio identificadas.
- Possuir dependências conhecidas.
- Possuir dados de teste definidos.
- Possuir ambiente disponível para o tipo de teste.
- Não possuir dúvidas críticas não registradas.

Esses critérios estão alinhados à Definition of Ready do projeto.

### 16.2. Critérios de saída

Uma funcionalidade poderá ser considerada testada quando:

- Os cenários críticos previstos forem executados.
- Os critérios de aceite forem verificados.
- Os testes unitários e de integração aplicáveis forem executados.
- Não houver falhas críticas conhecidas sem registro.
- Falhas encontradas estiverem corrigidas, aceitas ou registradas como pendência.
- A revisão por Pull Request for realizada, quando aplicável.
- A pipeline estiver aprovada, quando existir.
- A documentação estiver atualizada.
- O incremento puder ser demonstrado localmente ou no ambiente disponível.
- A issue estiver atualizada com evidências necessárias.

Esses critérios estão alinhados à Definition of Done do projeto.

---

## 17. Cobertura de testes

### 17.1. Meta preliminar

A equipe adotará uma meta preliminar de cobertura de 70% para componentes e fluxos críticos, sujeita à validação dos professores e às possibilidades da stack escolhida.

A meta deve ser aplicada principalmente a:

- Autenticação.
- Autorização.
- Registro de entrada.
- Registro de saída.
- Veículo institucional.
- Quilometragem.
- Consulta de registros abertos.
- Correção controlada.
- Auditoria.
- Validações de integridade.

**Classificação:** Proposta.

### 17.2. Limitações atuais

Ainda não existe:

- Stack definida.
- Ferramenta de cobertura escolhida.
- Código implementado.
- Pipeline configurada.
- Métrica real de cobertura.
- Ambiente de homologação confirmado.

Portanto, este documento não afirma que 70% de cobertura já foi atingida.

**Classificação:** Confirmado.

---

## 18. Integração com GitHub e qualidade

### 18.1. Issues

Cada funcionalidade implementada deve estar relacionada a uma issue com:

- Objetivo.
- Critérios de aceite.
- Requisitos associados.
- Regras de negócio relacionadas.
- Cenários de teste principais.
- Responsável.
- Dependências.
- Evidências de conclusão.

**Classificação:** Proposta alinhada ao processo do projeto.

### 18.2. Pull Requests

Quando a implementação começar, Pull Requests devem incluir:

- Referência à issue.
- Descrição da alteração.
- Testes adicionados ou executados.
- Resultado da pipeline, quando existir.
- Evidências de execução local ou em homologação.
- Riscos ou pendências conhecidas.
- Atualização de documentação, quando necessária.

**Classificação:** Proposta.

### 18.3. Pipeline

A pipeline futura deve considerar progressivamente:

```text
lint
    ↓
build
    ↓
testes
    ↓
análise de qualidade
    ↓
análise de dependências
    ↓
build de imagem, quando aplicável
    ↓
análise de imagem, quando aplicável
    ↓
publicação de imagem, quando definida
```

A pipeline ainda não foi criada.

**Classificação:** Futuro.

### 18.4. Evidências

As evidências esperadas durante a implementação incluem:

- Link da issue.
- Pull Request.
- Resultado da pipeline, quando existir.
- Testes executados.
- Relatório de cobertura, quando disponível.
- Demonstração na review ou weekly.
- Capturas ou registros de homologação, quando aplicável.
- Atualização da documentação.

**Classificação:** Proposta.

---

## 19. Rastreabilidade entre requisitos e testes

| Área ou requisito | Fluxos de teste relacionados |
|---|---|
| Registro de entrada | CT-ENT-01 a CT-ENT-09 |
| Registro de saída | CT-SAI-01 a CT-SAI-07 |
| Veículos sem saída | CT-PRE-01 a CT-PRE-04 |
| Veículos institucionais | CT-INS-01 a CT-INS-12 |
| Consultas históricas | CT-CON-01 a CT-CON-07 |
| Correções e auditoria | CT-AUD-01 a CT-AUD-07 |
| Autenticação | CT-AUT-01 a CT-AUT-06 |
| Perfis e permissões | CT-PER-01 a CT-PER-07 |
| Privacidade | CT-PRI-01 a CT-PRI-05 |
| Integridade | CT-INT-01 a CT-INT-05 |
| Segredos e dependências | CT-SEG-01 a CT-SEG-04 |
| Interface e usabilidade | CT-UI-01 a CT-UI-08 |
| Contingência | Cenários descritos na seção 12 |
| Desempenho e carga | Cenários descritos na seção 13 |

---

## 20. Riscos e limitações

| Risco ou limitação | Impacto | Tratamento preliminar | Classificação |
|---|---|---|---|
| Stack não definida | Ferramentas de teste ainda não podem ser escolhidas | Definir após discussão técnica | Pendente |
| Infraestrutura não confirmada | Testes de implantação e carga ficam adiados | Validar ambiente antes da implantação | Pendente |
| Regras institucionais pendentes | Casos de teste podem mudar | Manter cenários condicionais e não implementar como regra definitiva | Pendente |
| Volume de acessos não medido | Metas de desempenho não podem ser definidas | Levantar horários de pico e volume | Pendente |
| RG/CPF pendente | Testes de privacidade podem precisar de ajuste | Não exigir documento até aprovação | Pendente |
| MVP pode crescer excessivamente | Aumento de cenários e atraso | Manter fluxos condicionais fora do núcleo | Preliminar |
| Catraca quebrada | Não permite testes de integração física | Não depender de automação no MVP | Informado |
| Não há ambiente de homologação confirmado | Limita testes integrados e demonstrações | Planejar ambiente após definir infraestrutura | Pendente |
| Código ainda não implementado | Não há execução real de testes | Usar este documento como planejamento inicial | Confirmado |
| Pipeline ainda não criada | Não há execução automatizada em CI | Planejar configuração após definição da stack | Confirmado |
| Cobertura ainda não medida | Não há indicador real de testes | Medir somente após implementação e escolha de ferramenta | Confirmado |

---

## 21. Pendências para validação

- Qual stack será utilizada?
- Quais ferramentas de testes unitários, integração e interface serão escolhidas?
- Qual ferramenta de cobertura será utilizada?
- Qual ambiente será utilizado para homologação?
- Haverá ambiente de produção durante a disciplina?
- Qual será a infraestrutura de banco de dados?
- Qual será a política de backup e recuperação?
- Como será o procedimento de contingência?
- Qual será o volume de acessos nos horários de pico?
- Quais regras serão oficialmente aprovadas para placa, RG/CPF, mototáxi, permanência e recusas?
- Quais perfis terão permissão para corrigir registros?
- Quais perfis poderão consultar auditoria?
- Quais perfis poderão exportar dados?
- Qual será a política de retenção digital?
- Como serão gerados dados fictícios para os testes?
- Em qual momento serão planejados os testes de carga?
- Quais ferramentas serão adotadas para lint, build, testes e pipeline?

---

## 22. Status, validação e próximas etapas

**Documento:** Estratégia de Testes  
**Versão:** 0.2  
**Status:** Preliminar — pendente de validação pela equipe, pelos professores e pelos responsáveis pelo processo  
**Núcleo considerado:** Formulários nº 01 e nº 02  
**MVP:** Preliminar  
**Issue relacionada:** #12 — Criar estratégia de testes  
**Stack tecnológica:** Não definida  
**Ferramentas de teste:** Não definidas  
**Pipeline:** Ainda não criada  
**Cobertura real:** Ainda não medida  
**Ambiente de homologação:** Ainda não existe ou não foi confirmado  
**Testes de carga:** Futuros  
**Implementação:** Ainda não iniciada  

### Principais alterações da versão 0.2

- Corrigida a meta de cobertura: 70% passa a ser uma meta preliminar da equipe, sujeita à validação dos professores e às possibilidades da stack escolhida.
- Atualizada a referência da issue para **#12 — Criar estratégia de testes**, identificada no GitHub.
- Reforçado que pipeline, cobertura, ferramentas de teste, homologação, testes de carga e implementação ainda não existem ou não foram confirmados.
- Mantida a estrutura de testes unitários, integração, API, interface, aceitação, exploratórios, segurança, privacidade, contingência e desempenho.
- Mantido o foco do MVP nos Formulários nº 01 e nº 02.
- Mantidos os Formulários nº 03 a nº 07 como contexto ou expansão futura.
- Mantida a distinção entre testes previstos para o MVP, testes condicionais, testes futuros e itens fora do escopo.

### Próxima etapa recomendada

A próxima etapa recomendada é:

```text
Consolidar o planejamento do primeiro incremento de implementação
```

Antes de iniciar o desenvolvimento, ainda será necessário:

1. Confirmar o MVP com o Setor de Transporte e os responsáveis pelo processo.
2. Confirmar os campos necessários dos Formulários nº 01 e nº 02.
3. Definir a stack tecnológica com a equipe e os professores.
4. Definir o ambiente de desenvolvimento.
5. Confirmar e manter vinculada a Issue #12 de Estratégia de Testes.
6. Definir o primeiro incremento de implementação.
7. Planejar a configuração inicial de lint, build, testes e pipeline.
8. Criar as primeiras issues técnicas de implementação.
9. Definir como ocorrerão revisão por Pull Request, execução local e demonstração.
10. Iniciar a implementação somente após a validação das decisões críticas.


Foi revisado o documento preliminar **Estratégia de Testes — versão 0.2**.
