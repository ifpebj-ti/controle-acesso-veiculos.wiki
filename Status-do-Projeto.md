# Status do Projeto

## 1. Identificação

**Projeto:** Controle de Acesso de Veículos

**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim

**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança

**Equipe:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

**Cliente inicial:** Eurico Lopes — Setor de Transporte.

**Data de referência:** Agosto de 2026.

**Status geral:** Levantamento e documentação preliminar concluídos em parte; validação formal e definição da arquitetura pendentes.

## 2. Situação atual

O projeto está na fase de consolidação do levantamento, análise documental, definição preliminar do escopo e organização da documentação técnica.

A equipe já avançou da etapa de coleta inicial de informações para a elaboração de documentos estruturados sobre:

- Processo atual.
- Visão do projeto.
- Requisitos e backlog.
- Regras de negócio.
- Modelo de dados.
- Organização da Wiki.
- Acompanhamento das atividades no GitHub.

O projeto ainda não entrou na fase de implementação do sistema. As decisões documentadas continuam preliminares até serem validadas pelo cliente e pelos setores envolvidos.

## 3. Atividades concluídas

### 3.1. Organização do repositório

- Repositório criado no GitHub.
- Branch principal identificada.
- Branch de documentação `docs/update` identificada.
- Proteção da branch principal configurada, conforme informado.
- README estruturado.
- Licença adicionada ao repositório.
- Issues iniciais criadas.
- GitHub Project configurado.
- Wiki criada.
- Página inicial da Wiki organizada por categorias.

### 3.2. Levantamento do processo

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

### 3.3. Formulários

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

### 3.4. Documentação criada ou atualizada

Foram criados ou atualizados os seguintes documentos:

- Processo Atual da Portaria — versão 0.4.
- Visão do Projeto — versão 0.2.
- Requisitos e Backlog — versão 0.2.
- Regras de Negócio — versão 0.1.
- Modelo de Dados — versão 0.2.
- Status do Projeto.
- Ata da Reunião com o Setor de Transporte.
- Documentos preliminares de segurança.
- Documentos preliminares de testes.
- Documentos operacionais existentes na Wiki.

### 3.5. Regras de negócio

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

### 3.6. Modelo de dados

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
- Regras de integridade.
- Estados dos registros.
- Dicionário de dados.
- Campos pendentes.
- Controles preliminares de acesso.
- Rastreabilidade com requisitos e regras de negócio.

O Modelo de Dados ainda não representa o banco implementado. Ele permanece pendente de validação.

## 4. Escopo atual

### 4.1. Núcleo inicial

O núcleo inicial está concentrado nos Formulários nº 01 e nº 02 e deverá considerar:

- Cadastro de veículos.
- Cadastro de pessoas relacionadas a veículos.
- Relação entre pessoas e veículos.
- Registro de entrada.
- Registro de saída.
- Registro de placa.
- Registro de condutor.
- Registro de motorista institucional.
- Registro de objetivo.
- Registro de quilometragem de saída e entrada.
- Registro de itinerário.
- Consulta por veículo.
- Consulta por placa.
- Consulta por motorista.
- Consulta por período.
- Identificação de veículos sem saída ou retorno.
- Conferência pelo Setor de Transporte.
- Correções controladas.
- Histórico de alterações.
- Perfis e permissões.

### 4.2. Fora do escopo inicial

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
- Controle de vagas.
- Vigilância completa do campus.

## 5. Principais problemas identificados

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

## 6. Principais descobertas

### 6.1. Formulário nº 01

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

### 6.2. Formulário nº 02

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

### 6.3. Campos pendentes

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

## 7. Status dos documentos

| Documento | Versão | Situação |
|---|---:|---|
| Processo Atual da Portaria | 0.4 | Atualizado após análise dos sete formulários |
| Visão do Projeto | 0.2 | Atualizada com foco nos veículos |
| Requisitos e Backlog | 0.2 | Atualizado após análise dos formulários |
| Regras de Negócio | 0.1 | Criado e publicado na Wiki |
| Modelo de Dados | 0.2 | Criado, preliminar e pendente de validação |
| Status do Projeto | Atual | Em atualização contínua |
| Arquitetura inicial | Pendente | Próxima etapa |
| Segurança e Privacidade | Preliminar | Pendente de consolidação |
| Estratégia de Testes | Preliminar | Pendente de consolidação |

## 8. Issues do projeto

As issues iniciais do projeto incluem:

| Issue | Tema | Situação |
|---:|---|---|
| #5 | Levantar requisitos preliminares | Desenvolvida na documentação; situação no GitHub deve ser confirmada |
| #6 | Listar perguntas em aberto para o cliente | Pendente de consolidação e validação |
| #7 | Criar regras de negócio iniciais | Concluída após criação do documento na Wiki |
| #8 | Estruturar a Wiki do projeto | Em andamento |
| #9 | Definir arquitetura inicial | Próxima etapa recomendada |
| #10 | Modelar entidades de dados | Modelo preliminar criado; validação pendente |
| #11 | Criar documento de segurança e privacidade | Pendente de consolidação |

O estado formal das issues deve ser confirmado diretamente no GitHub antes de encerrar ou alterar alguma delas.

## 9. Atividades em andamento

- Validação dos documentos com a equipe.
- Validação dos requisitos com o cliente.
- Validação das regras de negócio.
- Revisão do Modelo de Dados.
- Organização dos links da Wiki.
- Organização das issues.
- Definição do MVP.
- Preparação da apresentação semanal.
- Definição da arquitetura inicial.
- Consolidação das pendências.
- Definição dos perfis e permissões.
- Planejamento da segurança e privacidade.

## 10. Pendências

### 10.1. Processo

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

### 10.2. Dados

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

### 10.3. Arquitetura

- Definir arquitetura inicial.
- Escolher banco de dados.
- Escolher stack do backend.
- Escolher tecnologia da interface.
- Definir ambiente de implantação.
- Definir autenticação.
- Definir estratégia de auditoria.
- Definir contingência.
- Definir estratégia de backup.
- Definir integração futura, se aplicável.

### 10.4. Segurança e privacidade

- Confirmar se RG ou CPF será armazenado.
- Definir perfis e permissões.
- Definir política de retenção.
- Definir proteção dos documentos.
- Definir política de exportação.
- Definir logs e auditoria.
- Definir backup e recuperação.
- Definir procedimento para incidentes.

### 10.5. Testes

- Criar estratégia de testes.
- Criar testes para entrada.
- Criar testes para saída.
- Criar testes para veículos institucionais.
- Criar testes para quilometragem.
- Criar testes para itinerário.
- Criar testes de permissões.
- Criar testes de auditoria.
- Criar testes de validação de dados.
- Criar testes de contingência.

## 11. Próximo marco

O próximo marco do projeto será consolidar a arquitetura inicial e validar a documentação produzida antes do início da implementação.

A sequência recomendada é:

1. Preparar e realizar a apresentação de evolução.
2. Revisar os comentários recebidos dos professores.
3. Confirmar o escopo do MVP.
4. Definir a arquitetura inicial.
5. Validar o Modelo de Dados.
6. Consolidar Segurança e Privacidade.
7. Atualizar o backlog.
8. Criar critérios de aceite definitivos.
9. Definir a stack tecnológica.
10. Planejar o primeiro incremento de implementação.

## 12. Apresentação semanal

A apresentação deve demonstrar a evolução do projeto, não um sistema pronto.

A narrativa recomendada é:

```text
Começamos com um processo manual pouco estruturado.
Realizamos entrevistas e uma reunião com o Setor de Transporte.
Recebemos e analisamos os sete formulários.
Identificamos os problemas operacionais.
Definimos o foco inicial nos veículos.
Atualizamos a documentação.
Criamos as regras de negócio.
Criamos um modelo de dados preliminar.
Agora precisamos validar as decisões e definir a arquitetura inicial.
```

A equipe deve deixar claro que:

- O levantamento avançou.
- Os documentos foram estruturados.
- O escopo foi reduzido para o núcleo veicular.
- A implementação ainda não começou.
- A validação com o cliente ainda é necessária.
- O Modelo de Dados ainda é preliminar.
- A arquitetura ainda será definida.

## 13. Ideias futuras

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

Esses itens não devem ser tratados como requisitos obrigatórios do primeiro incremento.

## 14. Riscos atuais

- Regras institucionais ainda não formalizadas.
- Campos dos formulários ainda sem obrigatoriedade definida.
- Dependência da validação do cliente.
- Infraestrutura da portaria ainda não confirmada.
- Catraca quebrada.
- Possível indisponibilidade de rede.
- Risco de ampliação excessiva do escopo.
- Risco de implementar prematuramente regras não validadas.
- Dificuldade de migração dos documentos físicos antigos.
- Necessidade de proteção de dados pessoais.
- Dependência de definição dos perfis e permissões.
- Dependência de escolha tecnológica.

## 15. Indicadores de evolução

Os seguintes indicadores podem ser utilizados para acompanhar o projeto:

- Sete de sete formulários analisados.
- Cinco documentos principais produzidos ou atualizados.
- Dois formulários definidos como núcleo do MVP.
- Regras de negócio documentadas.
- Modelo de dados preliminar criado.
- Wiki criada e organizada.
- Issues criadas para acompanhamento.
- Pendências classificadas.
- Validação formal ainda não concluída.
- Implementação ainda não iniciada.

## 16. Próximas atualizações

Este documento deverá ser atualizado após:

- A apresentação semanal.
- Feedback dos professores.
- Reunião com o cliente.
- Validação dos requisitos.
- Validação das regras de negócio.
- Validação do Modelo de Dados.
- Definição da arquitetura.
- Definição da stack.
- Início da implementação.
- Alteração do escopo.

## 17. Status final

**Status geral:** Levantamento e documentação preliminar avançados.

**Versão do documento:** 0.2.

**Formulários analisados:** 7 de 7.

**Foco inicial:** Formulários nº 01 e nº 02.

**Regras de Negócio:** Documento criado e publicado na Wiki.

**Modelo de Dados:** Documento preliminar criado, versão 0.2.

**Validação pelo cliente:** Pendente.

**Validação institucional:** Pendente.

**Arquitetura inicial:** Pendente.

**Segurança e Privacidade:** Pendente de consolidação.

**Estratégia de Testes:** Pendente de consolidação.

**Implementação:** Ainda não iniciada.

**Próximo passo:** Apresentar a evolução do projeto, consolidar o feedback e iniciar a definição da arquitetura.

**Responsáveis pela documentação:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.

Este documento representa o estado conhecido do projeto até o momento. As informações preliminares e pendentes deverão ser atualizadas conforme forem validadas pelos responsáveis pelo processo.