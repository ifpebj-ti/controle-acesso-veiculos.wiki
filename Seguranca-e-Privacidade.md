# Segurança e Privacidade

## LGPD aplicada ao controle de acesso veicular

O DAT registra a circulação de veículos no campus, apoia a gestão da frota e
preserva a autoria das operações. Nome, vínculo, e-mail, placa associada a uma
pessoa e histórico de movimentação podem identificar titulares. Este mapa
descreve os controles incorporados à `main` e orienta a revisão institucional
para o uso de dados reais. A página [Status do Projeto](Status-do-Projeto)
registra a versão conferida na hospedagem.

| Tema | Aplicação no DAT |
| --- | --- |
| Finalidade e necessidade (art. 6º) | Coletar apenas o necessário para identificar o condutor e o veículo, registrar a movimentação ou administrar o acesso ao sistema. Documento pessoal permanece opcional no fluxo geral. A data de nascimento do pré-cadastro requer revisão própria de finalidade, necessidade e retenção. |
| Acesso e segurança (arts. 6º e 46) | Usar contas individuais e permissões por perfil na API. Portaria e Vigilância consultam e registram suas operações. Transporte gerencia cadastros operacionais e tem acesso ao recorte operacional da auditoria. Administração gerencia contas, perfis e credenciais. Acesso técnico segue autorização e separação de papéis. |
| Término, retenção e descarte (arts. 15 e 16) | O plano distingue registros operacionais, logs técnicos e backups. Cinco anos para os registros operacionais é a referência do responsável pelo processo. A tabela de temporalidade e o descarte exigem revisão arquivística e institucional, inclusive para o ciclo das cópias. |
| Transparência e direitos (arts. 9º, 18 e 23) | Antes do uso de dados reais, confirmar a hipótese legal por finalidade, as informações a divulgar no aviso do DAT e o atendimento aos titulares. O IFPE mantém o canal institucional para orientação e exercício de direitos. |

Nos testes e demonstrações, utilize dados fictícios. Evidências de falhas devem
omitir documentos, placas identificáveis, credenciais, tokens e conteúdo de
registros reais. Encaminhe solicitações de titulares e suspeitas de incidente
com dados pessoais pelos canais indicados no portal do IFPE.

Consulte o [plano de retenção e continuidade do DAT](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/data-retention-and-continuity.md),
o [contrato do pré-cadastro](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/development/campus-driver-registry-contract.md),
a [Lei nº 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm),
o [guia da ANPD para o poder público](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_tratamento_de_dados_pessoais_pelo_poder_publico)
e o [portal de proteção de dados do IFPE](https://portal.ifpe.edu.br/acesso-a-informacao/protecao-de-dados-lgpd/).

## Triagem de 04/12/2026

Os alertas #11, #13 e #14 do Dependabot foram baixados após #814 e #826.
As consultas de Dependabot e Code Scanning retornaram zero alertas abertos.
O verificador público confirmou TLS válido e prontidão da homologação. A
automação de renovação continua na [#509](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/509).
Para estado de implantação e privacidade operacional, consulte o [Status do Projeto](Status-do-Projeto).


## Estado de referência em 18/11/2026

Os endpoints consultados em 18/11 retornaram zero alertas abertos de
Code Scanning e Dependabot. Code Quality conserva nove apontamentos note;
a nota visual do portal exige conferência própria. CAV-04/05/06 seguem na #727.
Recuperação de contas #668/#672 e matriz do Transporte #705 estão incorporadas.
A confirmação de exportação para identidade Google continua na #699.

O reteste público confirmou login/readiness 200 e Google habilitado. Redirect
/api para HTTP/8080, cache e política de referência ainda aguardam a promoção
da configuração revisada. O relatório sanitizado versionado acompanha os 28 IDs.

Consulte [Status do Projeto](Status-do-Projeto) e o
[balanço documental em revisão](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/759).

Os trechos datados abaixo conservam o levantamento e as evidências históricas.

## Cadastro e autorização — main 8b61ccd, revisão de 13/11/2026

O nascimento conferido é utilizado no cadastro do condutor para a regra de
maioridade. Listas, sugestões e payload de auditoria omitem esse campo. A
conferência do responsável não constitui validação automática de documento/CNH.
A política de retenção desse dado cadastral precisa ser revisada com o responsável
institucional antes de uso real. A retenção de movimentos por cinco anos não
define automaticamente a retenção de todos os dados cadastrais.

Sugestões de visitas do dia são limitadas ao operador. A expiração da sugestão
preserva o histórico persistido. As transações preservam cadastro/vínculo/auditoria
em conjunto. A ampliação do Transporte mantém a gestão de contas exclusiva do
Administrador e a confirmação PDF compatível com o método atual. A confirmação
federada está na #699. [Contratos e ameaças](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/threat-model.md).

> **Atualização de 10/11/2026 — #658:** a main `2689402` e o backend instalado
> incorporam vínculo do JWT à família ativa, buscas literais, proteção da
> identidade referenciada, datas válidas e no-store. Os 162 testes HTTPS da #657
> passaram nos três perfis locais disponíveis; a conta fictícia de Porteiro é
> pendência anterior. José relatou login Google e continuidade após recarga;
> não é observação independente do agente nem aceite institucional.
> Auditoria original é material restrito. Snapshots históricos, credenciais,
> borda e retestes adicionais continuam necessários. [Estado atual](Status-do-Projeto).

> **Revisão de 31/10/2026 — Issue #545:** Modelo STRIDE 3.8 incorporado pelo #541. Cadastro Google e regressões de protocolo não comprovam login real; ausência de alertas Dependabot em 31/10 não comprova ausência de vulnerabilidades. Não foram reduzidos escores de risco nem declarados aceites institucionais.
> Estado consolidado e fontes: [Status do Projeto](Status-do-Projeto) e
> [Auditoria da Wiki](Auditoria-da-Wiki-2026-10-31).

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 2.4<br>
**Status:** Controles técnicos do MVP implementados; validações institucionais, infraestrutura e operação de produção pendentes<br>
**Data de referência:** 31 de outubro de 2026<br>
**Documentos relacionados:** MVP e Fluxo Digital; Arquitetura de Software — arc42; Modelo de Dados; Regras de Negócio; Requisitos e Backlog<br>

---

> **Baseline de segurança — atualizada em 28/10/2026:** a modelagem STRIDE e o guia seguro foram
> publicados como documentos complementares. Consulte [Modelagem de Ameaças](Modelagem-de-Ameaças)
> e [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro).
> A fonte versionada foi integrada pelo PR #32. JWT, contas individuais,
> bloqueio de login, rate limiting, autorização preliminar e identificação do ator nos fluxos
> geral e institucional estão implementados. O fluxo de eventos preserva a
> leitura para os quatro perfis e restringe criação, alteração e cancelamento ao
> Administrador, conforme a política aplicada no servidor. Ele valida estado, período,
> contato operacional, estacionamento, placa e cota dentro da transação e serializa
> o consumo concorrente. O contato é limitado à finalidade de atendimento do
> evento e não deve aparecer em logs ou mensagens técnicas. A auditoria registra
> identificadores, estado operacional, presença de contato, opção controlada de
> estacionamento e quantidades, sem copiar nome do evento, responsável, valor do
> contato, área, observação ou placa. O resumo operacional diário é autorizado para os quatro
> perfis do MVP e retorna somente totais agregados, limites UTC e o fuso aplicado;
> não inclui nomes, documentos, placas, motoristas, itinerários ou observações.
> O servidor possui access token curto, sessão renovável por refresh token opaco
> em cookie `HttpOnly`, rotação, revogação, proteção CSRF, logout e atualização
> progressiva de hashes compatíveis obsoletos. O Nginx local aplica CSP,
> bloqueio de frames, proteção contra MIME sniffing, política de referência e
> permissões mínimas, verificados pela CI. O frontend integra restauração,
> renovação transparente, logout e coordenação entre abas sem persistir ou
> compartilhar tokens. Após 15 minutos sem atividade humana, a interface encerra
> o acesso local; o servidor também impõe limite absoluto de 12 horas. Requisições
> automáticas, renovação e sincronização entre abas não prolongam a atividade.
> O ciclo de contas usa credencial temporária aleatória,
> expirável e de uso único, troca obrigatória antes das operações e redefinição
> administrativa auditada com revogação de sessões. O Administrador não escolhe
> nem conhece a senha permanente do titular. Dois Administradores funcionais e a
> entrega direta da credencial temporária ao titular foram definidos para o MVP.
> O key ring usado pelos cookies e tokens antifalsificação agora persiste em
> armazenamento compartilhável, usa um nome de aplicação estável e mantém os XML
> criptografados com certificado X.509 externo; testes automatizados e um ensaio
> de substituição do contêiner confirmam a continuidade. HTTPS com certificado
> público confiável está ativo na homologação; provisionamento definitivo desse
> armazenamento e dos segredos na OCI, matriz final, backup protegido de
> produção e implantação institucional permanecem pendentes. A proposta de continuidade está em
> [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade).
> O Compose versionado na `main` não injeta mais senha do PostgreSQL, connection string,
> chave JWT ou segredo Google OIDC em variáveis de ambiente: os valores são
> fornecidos por arquivos somente leitura, com falha fechada para ausência,
> ambiguidade, conteúdo inválido, link simbólico e permissões Unix inseguras.
> Testes automatizados e ensaio descartável comprovaram ausência dos valores no
> `docker inspect` e nos logs, além de rotação e rollback. Arquivos protegidos
> reduzem exposição, mas não equivalem a um secret manager institucional. A
> implantação dessa migração na VM ainda precisa ser comprovada na próxima
> promoção; a release `0.4.0` não contém automaticamente commits posteriores.
> O backend não possui porta pública, aceita somente hosts explícitos e confia
> no protocolo encaminhado por um salto do proxy privado. O Nginx propaga apenas
> `http` ou `https`; valores arbitrários não são encaminhados. O callback
> `/signin-google` possui rota técnica dedicada na `main`, aguardando promoção
> para a imagem implantada. O Google OIDC permanece
> desabilitado até a configuração e a validação do provedor real.

---

## 1. Objetivo

Este documento define diretrizes preliminares de segurança e privacidade para o sistema de Controle de Acesso de Veículos do IFPE Campus Belo Jardim.

O objetivo é orientar a futura implementação do sistema para que os registros de veículos, condutores, motoristas, usuários, viagens institucionais e alterações sejam tratados de forma controlada, rastreável e proporcional à finalidade do processo.

O documento não substitui normas institucionais, políticas formais de segurança, orientações jurídicas ou decisões administrativas. As medidas classificadas como propostas, preliminares ou pendentes deverão ser validadas antes da implementação definitiva.

---

## 2. Escopo

### 2.1. Incluído no escopo

Este documento considera a proteção de dados e operações relacionadas ao MVP:

- Autenticação de usuários internos.
- Perfis e permissões.
- Registros de entrada e saída de veículos.
- Veículos institucionais.
- Motoristas e condutores relacionados a veículos.
- Placas.
- Objetivos de acesso.
- Quilometragem e itinerário de veículos institucionais.
- Consultas operacionais e históricas.
- Correções controladas.
- Auditoria.
- Backup e recuperação.
- Retenção de dados.
- Contingência.
- Exportação autorizada.
- Registros técnicos e operacionais relevantes.

### 2.2. Itens condicionais

Os itens abaixo só deverão receber controles específicos caso entrem no MVP ou sejam aprovados posteriormente:

- RG ou CPF.
- Registro de recusa de acesso.
- Veículos que permanecem no campus.
- Mototáxis.
- Eventos com veículos.
- Ocorrências.
- Veículos de discentes residentes.
- Exportação de relatórios.
- Integrações com sistemas institucionais.

### 2.3. Fora do escopo inicial

- Reconhecimento facial.
- Reconhecimento automático de placas.
- Integração com câmeras.
- Integração com sensores.
- Automação da catraca ou cancela.
- Gestão geral de crachás.
- Controle geral de pedestres.
- Controle geral de visitantes sem veículo.
- Controle completo de servidores ou terceirizados sem relação com veículo.
- Vigilância completa do campus.

---

## 3. Classificação das informações

| Classificação | Significado |
|---|---|
| Confirmado em documento | Informação identificada diretamente nos formulários analisados ou nos documentos do projeto. |
| Confirmado em reunião | Informação validada verbalmente por responsável pelo processo. |
| Informado | Informação relatada por participante, ainda sujeita a confirmação adicional. |
| Preliminar | Entendimento inicial usado para orientar o projeto. |
| Proposta | Medida de solução sugerida para futura implementação. |
| Futuro | Possibilidade de evolução posterior ao MVP. |
| Pendente | Informação que precisa ser confirmada antes da implementação definitiva. |
| Fora do escopo | Item não pertencente ao núcleo inicial do projeto. |

---

## 4. Contexto de segurança

O sistema será utilizado para substituir ou apoiar o controle manual de veículos atualmente registrado em formulários físicos.

O processo atual possui riscos relacionados a:

- Consulta demorada de documentos físicos.
- Dificuldade para localizar registros históricos.
- Dificuldade para identificar motoristas associados a veículos institucionais.
- Possibilidade de preenchimento incompleto ou ilegível.
- Necessidade de refazer formulários quando ocorre erro.
- Ausência de histórico digital de alterações.
- Dependência de listas e planilhas que podem estar desatualizadas.
- Troca de turno entre porteiro e vigilante.
- Possível exposição indevida de dados pessoais em formulários e consultas.
- Ausência de controles digitais consolidados de acesso, auditoria e permissões.

A solução digital deve reduzir esses riscos sem coletar dados desnecessários ou transformar hipóteses em regras institucionais definitivas.

---

## 5. Princípios de segurança e privacidade

### SP-01 — Finalidade

Os dados devem ser utilizados somente para finalidades relacionadas ao controle de acesso, movimentação, consulta, conferência, segurança operacional e responsabilização administrativa de veículos.

**Classificação:** Proposta.

### SP-02 — Minimização de dados

O sistema deve coletar somente os dados necessários para cada fluxo aprovado no MVP.

Campos sem finalidade identificada não devem ser incluídos apenas porque existem em formulários físicos ou planilhas antigas.

**Classificação:** Proposta.

### SP-03 — Menor privilégio

Cada usuário deve possuir apenas as permissões necessárias para executar suas atividades.

**Classificação:** Proposta.

### SP-04 — Rastreabilidade

Operações relevantes devem poder ser relacionadas ao usuário responsável, à data, ao horário e ao registro afetado.

**Classificação:** Proposta.

### SP-05 — Integridade

Registros operacionais e históricos não devem ser alterados ou removidos silenciosamente.

Correções devem preservar histórico conforme permissão e justificativa.

**Classificação:** Proposta.

### SP-06 — Segurança por padrão

A implementação deve iniciar com configurações restritivas, acesso autenticado, perfis mínimos, validação de dados e registro de operações relevantes.

**Classificação:** Proposta.

### SP-07 — Privacidade desde a concepção

A necessidade de cada campo deve ser analisada antes de sua inclusão no banco, na interface, em consultas ou em relatórios.

**Classificação:** Proposta.

### SP-08 — Contingência controlada

A indisponibilidade da rede, do sistema ou do dispositivo não deve levar à perda de registros ou à ausência completa de rastreabilidade.

**Classificação:** Pendente.

---

## 6. Dados tratados

### 6.1. Dados do núcleo inicial

| Dado | Entidade ou fluxo relacionado | Finalidade preliminar | Classificação |
|---|---|---|---|
| Nome da pessoa relacionada | Pessoa; RegistroAcesso; UsoVeiculoInstitucional | Identificar condutor, motorista ou responsável | Confirmado em documento |
| Placa | Veículo; RegistroAcesso | Identificar e consultar veículo | Confirmado em documento |
| Veículo | Veículo; RegistroAcesso | Identificar veículo conforme definição futura do campo | Confirmado em documento e pendente |
| Horário de entrada | RegistroAcesso | Registrar início do acesso | Confirmado em documento |
| Horário de saída | RegistroAcesso | Registrar encerramento do acesso | Confirmado em documento |
| Objetivo | RegistroAcesso | Registrar finalidade do acesso | Confirmado em documento |
| Motorista | UsoVeiculoInstitucional | Identificar responsável por veículo institucional | Confirmado em documento |
| Quilometragem de saída | UsoVeiculoInstitucional | Registrar saída de veículo institucional | Confirmado em documento |
| Quilometragem de entrada | UsoVeiculoInstitucional | Registrar retorno de veículo institucional | Confirmado em documento |
| Itinerário | UsoVeiculoInstitucional | Registrar informação de deslocamento institucional | Confirmado em documento e pendente |
| Usuário responsável | Usuário; Auditoria | Rastrear operação no sistema | Proposta |
| Perfil de acesso | Perfil; Usuário | Controlar permissões | Proposta |
| Histórico de alterações | Auditoria | Rastrear correções e mudanças | Proposta |

### 6.2. Dados pessoais pendentes de confirmação

| Dado | Situação atual | Decisão necessária |
|---|---|---|
| RG | Campo presente no Formulário nº 02 | Confirmar necessidade, finalidade, obrigatoriedade, acesso e retenção |
| CPF | Campo presente no Formulário nº 02 | Confirmar necessidade, finalidade, obrigatoriedade, acesso e retenção |
| Tipo de vínculo | Pode ser útil em fluxos específicos | Confirmar se é necessário no MVP |
| Identificação institucional | Pode ser necessária para alguns perfis ou fluxos | Confirmar finalidade e origem |
| Telefone | Não identificado como necessário no núcleo inicial | Não coletar sem finalidade aprovada |
| E-mail | Não identificado como necessário no núcleo inicial | Não coletar sem finalidade aprovada |
| Marca, modelo e cor | Não são campos confirmados dos formulários veiculares | Não coletar sem finalidade aprovada |
| Identificação patrimonial | Pode ser relevante para veículo institucional | Confirmar existência e necessidade |
| Número de frota | Pode ser relevante para veículo institucional | Confirmar existência e necessidade |

### 6.3. Dados de autenticação

| Dado | Finalidade | Diretriz |
|---|---|---|
| Username ou identificador de usuário | Identificar conta autenticada | Deve ser único |
| Senha | Autenticação | Nunca armazenar em texto puro |
| Senha hash | Validação de senha | Deve ser armazenada usando algoritmo adequado de derivação de senha |
| Credencial temporária | Primeiro acesso ou redefinição | Texto claro somente na resposta de exibição única; banco mantém apenas hash e estado mínimo |
| Versão da credencial | Revogação imediata | Invalida access tokens emitidos antes de troca ou redefinição |
| Perfil | Autorização | Deve definir permissões operacionais |
| Situação do usuário | Controle de acesso | Usuários inativos não devem acessar o sistema |
| Último acesso | Auditoria operacional futura | Pode ser incluído após validação |

---

## 7. Autenticação

### 7.1. Uso de contas individuais

Cada operação relevante deve ser realizada por um usuário autenticado individualmente.

Não deve haver compartilhamento de credenciais entre porteiros, vigilantes, Setor de Transporte ou administradores.

**Classificação:** Implementada no backend; uso individual ainda depende de validação operacional.

### 7.2. Armazenamento de senha

As senhas nunca devem ser armazenadas em texto puro.

O sistema deve armazenar somente um hash de senha produzido por mecanismo adequado de derivação de senha.

A implementação atual utiliza o `PasswordHasher<TUser>` do ASP.NET Core Identity e persiste somente o hash.

**Classificação:** Implementada.

### 7.3. Política de senha

A política técnica exige senha permanente individual de 12 a 128 caracteres e impede reutilizar a credencial atual. Ajustes operacionais ainda dependem de validação institucional.

Os controles atuais exigem:

- Senha individual.
- Tamanho mínimo adequado.
- Proibição de senhas comuns ou fracas, quando suportado.
- Alteração de senha por mecanismo autenticado.
- Armazenamento exclusivo de hash.
- Proteção contra tentativa excessiva de login.

**Classificação:** Controle técnico implementado; política institucional final pendente.

### 7.4. Bloqueio e recuperação de acesso

A implementação bloqueia a conta por 15 minutos após cinco tentativas consecutivas
com senha inválida. Login bem-sucedido e transição para bloqueio geram auditoria
na mesma transação da conta. Os detalhes registram apenas o resultado e, quando
aplicável, o fim do bloqueio; senha, token e e-mail não são duplicados na auditoria.

Administradores podem pesquisar, desativar e reativar contas. A API impede
auto-desativação, serializa mudanças concorrentes para preservar ao menos um
Administrador ativo e audita somente a transição do estado. Conta ou perfil
inativo rejeita inclusive um JWT emitido anteriormente na requisição seguinte.

Criação administrativa e bootstrap também geram auditoria na mesma transação
de pessoa e conta. A criação HTTP exige Administrador autenticado; o bootstrap
usa ator nulo e origem explícita de sistema, sem atribuição falsa e sem copiar
nome, e-mail, senha ou hash.

Na criação HTTP, o Administrador informa nome, e-mail e perfil, mas não escolhe
a senha permanente. O servidor gera uma credencial temporária com fonte
criptograficamente segura, validade padrão de 30 minutos e uso único. O texto
claro é devolvido somente uma vez com resposta não armazenável; o banco mantém
apenas o hash e os estados mínimos. O primeiro login consome a credencial
atomicamente e restringe a conta à troca da senha ou ao logout.

Somente o Administrador pode redefinir a credencial temporária de outra conta
ativa, com motivo categorizado. A operação invalida a credencial anterior,
incrementa a versão, revoga sessões e grava auditoria transacional sem senha,
hash ou token. Porteiro, Vigilante e Setor de Transporte não recebem essa
permissão.

A decisão institucional registrada na Issue #220 definiu dois Administradores
funcionais como responsáveis pela redefinição e a entrega direta da credencial
temporária ao titular. Ainda precisa ser definido ou observado:

- Como o procedimento de entrega direta funciona no ambiente real e se a validade padrão de 30 minutos precisa de ajuste.
- Como encerrar uma sessão específica sem revogar todas as sessões da conta.
- Se tentativas inválidas adicionais podem ser registradas com segurança sem permitir enumeração de contas.
- Se haverá autenticação institucional integrada no futuro.

**Classificação:** Ciclo técnico de sessão, credencial temporária, troca obrigatória e redefinição administrativa implementados e integrados; responsáveis e entrega direta definidos para o MVP; autenticação institucional e observação operacional permanecem na Issue #162.

---

## 8. Autorização e perfis

### 8.1. Perfis preliminares

| Perfil | Operações preliminares | Classificação |
|---|---|---|
| Porteiro | Registrar entrada, registrar saída e consultar dados operacionais necessários | Confirmado para o MVP |
| Vigilante | Operar integralmente a portaria durante a cobertura e realizar correção descritiva | Confirmado para o MVP |
| Setor de Transporte | Operar fluxos de negócio, manter cadastros/eventos e consultar relatórios/auditoria | Matriz e interface incorporadas; contas e perfis exclusivos do Administrador |
| Setor de Segurança | Consultar informações relacionadas a atividades, restrições e ocorrências, se aprovadas | Preliminar |
| SEGAI | Consultar ou gerenciar dados de veículos de residentes, se esse fluxo for aprovado | Preliminar |
| Administrador | Gerenciar contas, perfis, autorizações de eventos, parâmetros e configurações técnicas | Confirmado para a manutenção de eventos; demais responsabilidades em validação |

### 8.2. Matriz preliminar de permissões

| Operação | Porteiro | Vigilante | Setor de Transporte | Setor de Segurança | SEGAI | Administrador |
|---|---:|---:|---:|---:|---:|---:|
| Registrar entrada | Sim | Sim | Não | Não definido | Não definido | Sim |
| Registrar saída | Sim | Sim | Não | Não definido | Não definido | Sim |
| Registrar veículo institucional | Conforme validação | Conforme validação | Sim, conforme validação | Não definido | Não definido | Sim |
| Consultar registros operacionais | Sim | Sim | Sim | Conforme necessidade | Conforme necessidade | Sim |
| Consultar histórico | Conforme necessidade | Conforme necessidade | Sim | Conforme necessidade | Conforme necessidade | Sim |
| Corrigir registros | Sim, campos descritivos | Sim, campos descritivos | Sim, campos descritivos e de forma supervisionada | Não definido | Não definido | Sim, conforme política |
| Conferir registros | Não | Não | Sim | Não definido | Não definido | Sim |
| Consultar autorizações de eventos | Sim | Sim | Sim | Não definido | Não definido | Sim |
| Criar, alterar ou cancelar autorizações de eventos | Não | Não | Não | Não definido | Não definido | Sim |
| Gerenciar pessoas e veículos | Conforme necessidade | Conforme necessidade | Conforme validação | Não definido | Conforme fluxo | Sim |
| Gerenciar usuários e perfis | Não | Não | Não definido | Não | Não | Sim |
| Exportar registros | Não definido | Não definido | Conforme autorização | Não definido | Não definido | Conforme autorização |

Esta matriz não representa permissões institucionais definitivas. Ela deverá ser validada com os responsáveis pelo processo.

### 8.3. Princípio do menor privilégio

A autorização deve ser concedida conforme a necessidade operacional do usuário.

Exemplos:

- O porteiro não deve possuir acesso administrativo sem necessidade.
- O Setor de Transporte pode corrigir somente os campos descritivos aprovados,
  sempre com justificativa e auditoria; entrada, saída, encerramento excepcional,
  identidade, placa, horários, situação e autoria original permanecem fora dessa
  permissão.
- RG ou CPF, se aprovados, não devem ficar visíveis para todos os perfis.
- A exportação de dados deve ser limitada a usuários autorizados.
- Usuários inativos não devem realizar operações.

**Classificação:** Proposta.

---

## 9. Proteção de dados pessoais

### 9.1. Nome

O nome do condutor ou motorista é necessário para identificar pessoas relacionadas a acessos e viagens institucionais.

A visualização deve ser limitada aos usuários que necessitam da informação para operação, consulta, conferência ou responsabilização administrativa.

**Classificação:** Confirmado em documento.

### 9.2. RG e CPF

RG ou CPF aparecem no Formulário nº 02, mas sua necessidade no fluxo digital ainda não foi confirmada.

Antes de incluir esses dados, deve ser validado:

- Se o documento é realmente necessário para o controle veicular.
- Se RG, CPF ou ambos devem ser aceitos.
- Em quais categorias de acesso ele será necessário.
- Quem poderá visualizar o dado.
- Quem poderá exportar esse dado.
- Qual será o prazo de retenção.
- Qual justificativa operacional ou institucional fundamenta a coleta.

Enquanto essas questões não forem aprovadas, RG e CPF não devem ser exigidos como campo obrigatório no MVP.

**Classificação:** Confirmado em documento e pendente.

### 9.3. Placas de veículos

A placa é um dado necessário para identificar e consultar veículos, conforme os Formulários nº 01 e nº 02.

A obrigatoriedade da placa em todas as categorias ainda precisa ser confirmada, especialmente para possíveis exceções institucionais.

**Classificação:** Confirmado em documento e pendente quanto à obrigatoriedade.

### 9.4. Itinerário e quilometragem

O itinerário, a quilometragem e o motorista são dados relacionados aos veículos institucionais.

Esses dados devem ser acessíveis apenas a usuários que necessitem deles para operação, conferência, consulta histórica ou responsabilização administrativa.

O significado detalhado de “itinerário” ainda precisa ser validado.

**Classificação:** Confirmado em documento e pendente quanto ao significado do itinerário.

### 9.5. Dados não aprovados

Os seguintes dados não devem ser coletados no MVP sem finalidade validada:

- Telefone.
- E-mail.
- Endereço.
- Marca.
- Modelo.
- Cor.
- Documento adicional.
- Foto.
- Imagem de câmera.
- Dados biométricos.
- Localização em tempo real.
- Informações sem relação direta com o controle veicular.

**Classificação:** Proposta baseada em minimização de dados.

---

## 10. Auditoria e rastreabilidade

### 10.1. Operações auditáveis

O sistema deve registrar auditoria para operações relevantes, incluindo:

- Criação de registro de entrada.
- Encerramento de registro por saída.
- Criação de uso de veículo institucional.
- Registro de retorno de veículo institucional.
- Alteração de dados relevantes.
- Correção de registro.
- Cancelamento, se essa funcionalidade for aprovada.
- Criação, inativação ou alteração de usuário.
- Alteração de perfil ou permissão.
- Exportação de dados, se aprovada.
- Consulta de dados pessoais restritos, se aprovada.

**Classificação:** Proposta.

### 10.2. Dados da auditoria

O registro de auditoria deve conter, quando aplicável:

- Usuário responsável.
- Data e horário.
- Entidade ou registro alterado.
- Tipo de ação.
- Valor anterior.
- Novo valor.
- Motivo da correção.
- Identificação técnica da origem, se definida pela arquitetura.

**Classificação:** Proposta.

### 10.3. Correções controladas

Erros não devem exigir a exclusão silenciosa do registro original.

A correção deve:

1. Ser realizada por usuário autorizado.
2. Exigir justificativa.
3. Preservar o valor anterior.
4. Registrar o novo valor.
5. Registrar data, horário e usuário.
6. Permitir conferência posterior pelo Setor de Transporte, quando aplicável.

**Classificação:** Proposta.

### 10.4. Consulta de auditoria

A consulta do histórico de auditoria deve ser restrita a perfis autorizados.

No MVP, a política dedicada `audits:read` restringe `GET /audits` a Administrador.
A consulta usa período padrão de 30 dias, máximo de 90 dias, páginas de até 100
eventos e filtros que distinguem ator humano de origem de sistema. Ela não faz
junções com pessoas, contas ou veículos. A matriz permanece revisável na homologação.

**Classificação:** Pendente.

---

## 11. Integridade e validação

### 11.1. Integridade de registros

O sistema deve evitar ou sinalizar:

- Registro de saída duplicada.
- Encerramento de acesso já encerrado.
- Quilometragem de entrada menor que quilometragem de saída.
- Datas e horários inconsistentes.
- Veículo institucional com múltiplas viagens em aberto, salvo regra validada.
- Alteração de registro sem auditoria.
- Usuário inativo realizando operações.
- Acesso a operações sem permissão.

**Classificação:** Proposta.

### 11.2. Validações pendentes

As validações abaixo dependem de confirmação:

- Obrigatoriedade da placa por categoria.
- Obrigatoriedade de RG ou CPF.
- Formato aceito para RG ou CPF.
- Significado do campo “veículo”.
- Tipos oficiais de veículos.
- Formato do objetivo.
- Significado do itinerário.
- Regras oficiais para veículos sem placa.
- Regras oficiais para motociclistas sem capacete.
- Procedimento para registro sem entrada correspondente.
- Procedimento para veículo que permanece no campus.

**Classificação:** Pendente.

### 11.3. Validação no servidor

As validações importantes não devem depender apenas da interface.

A camada de aplicação deve validar regras de negócio e autorização antes de persistir os dados.

**Classificação:** Proposta.

---

## 12. Proteção de dados em trânsito e em repouso

### 12.1. Dados em trânsito

Quando o sistema for implantado em ambiente acessível por rede, a comunicação entre navegador e aplicação deve utilizar conexão protegida.

A tecnologia definitiva dependerá do ambiente de implantação, mas a proposta é utilizar HTTPS com certificado válido.

**Classificação:** Proposta.

### 12.2. Dados em repouso

O banco de dados deve possuir controles de acesso restritos ao ambiente necessário para execução da aplicação e administração autorizada.

A estratégia de criptografia de dados sensíveis em repouso dependerá da infraestrutura e da necessidade de armazenamento de RG ou CPF.

**Classificação:** Proposta.

### 12.3. Segredos e configurações

Senhas, chaves, tokens, strings de conexão e outros segredos não devem ser
gravados no código-fonte, commits, Wiki, imagens ou arquivos públicos.

No Compose de produção, senha do PostgreSQL, connection string, chave JWT e
segredo Google OIDC são lidos de arquivos montados somente leitura. O backend
rejeita configuração direta e por arquivo simultâneas, arquivos ausentes,
vazios, excessivos, simbólicos, executáveis ou graváveis por grupo/terceiros,
sem incluir o conteúdo em mensagens. O PostgreSQL usa o contrato oficial
`POSTGRES_PASSWORD_FILE`. Rotação e rollback foram ensaiados com valores
fictícios em stack descartável.

Essa implementação não concede acesso aos arquivos por consoles públicas e não
deve ser descrita como equivalente a OCI Vault, Docker Swarm secrets ou outro
cofre gerenciado. A escolha institucional definitiva e sua operação continuam
pendentes.

**Classificação:** Implementado no PR #518 para o Compose versionado; gestão
institucional definitiva pendente.

### 12.4. Dependências

As dependências utilizadas no projeto devem ser acompanhadas para evitar vulnerabilidades conhecidas.

O projeto deve observar alertas do Dependabot e corrigir vulnerabilidades altas ou críticas antes da implantação.

**Classificação:** Confirmado em documento da disciplina.

### 12.5. Limites de requisição

A API aplica janela fixa em memória, sem fila, com limite padrão de 300
requisições por minuto por usuário autenticado ou endereço da conexão. O login
possui limite específico de 30 por minuto por endereço. Excesso retorna HTTP 429
em `ProblemDetails`, com correlação e `Retry-After`; health checks são isentos.

Os valores são configuráveis e precisam ser calibrados com observabilidade e
teste de carga. O controle atual é por instância e não confia em
`X-Forwarded-For`; proxy conhecido e rate limiting distribuído permanecem
necessários antes de uma implantação horizontal.

**Classificação:** Implementado na Issue #69; calibração de produção pendente.

---

## 13. Backup, recuperação e retenção

### 13.1. Backup

O sistema deve possuir uma estratégia de backup para preservar cadastros,
registros de acesso, viagens institucionais, usuários, perfis e auditoria. O
ambiente local já comprova dump lógico, manifesto SHA-256, verificação anterior
ao PostgreSQL e restauração isolada. A CI exercita o caminho válido e rejeita uma
cópia adulterada.

O checksum detecta corrupção enquanto o manifesto permanece íntegro, mas não
autentica a origem e não protege a confidencialidade. O PR #313 aprovou como
direção Object Storage privado, chave gerenciada no OCI Vault, instance principal,
MFA e grupos IAM separados para upload, recuperação, chaves e auditoria.

Backups usarão janela móvel de 35 dias, alerta de ausência ou falha e exercício
trimestral. Desenvolvedores e orientadores terão autorização por IAM/Vault; não
receberão nem compartilharão arquivos de chave. O provisionamento e a restauração
externa permanecem na Issue #311.

**Classificação:** Ensaio local implementado; arquitetura de produção aprovada e
ainda não provisionada.

### 13.2. Recuperação

Em caso de falha de banco de dados, servidor, exclusão indevida ou incidente, a equipe deve possuir procedimento documentado para recuperar os dados a partir de cópia válida.

O RPO-alvo de produção é de até uma hora e o RTO-alvo é de até quatro horas no
período com suporte. O dump diário atual entrega apenas RPO técnico de até 24
horas. A Issue #312 implementará e provará WAL/PITR; o primeiro exercício real
está previsto para a segunda unidade.

**Classificação:** Metas aprovadas; capacidade de produção e tempos ainda não
comprovados.

### 13.3. Retenção

O responsável pelo processo definiu cinco anos para acessos, usos, eventos,
auditorias e formulários físicos reconciliados. Pessoas, veículos e a identidade
mínima das contas permanecem enquanto forem necessários a registros retidos.
Logs técnicos usam 90 dias e backups usam 35 dias, porque backup não substitui
arquivo histórico.

Cinco anos constituem decisão operacional, não interpretação jurídica. A
referência arquivística ou de proteção de dados ainda deve confirmar o
enquadramento antes do descarte automático.

**Classificação:** Direção operacional aprovada; revisão arquivística e expurgo
seguro pendentes.

### 13.4. Descarte e anonimização

Quando houver política institucional de descarte ou expiração de dados, o processo deve considerar:

- Retenção necessária para finalidade operacional e administrativa.
- Necessidade de preservação de auditoria.
- Necessidade de backup.
- Exclusão lógica ou física conforme regra aprovada.
- Anonimização, quando aplicável.
- Registro da operação de descarte, quando necessário.

**Classificação:** Pendente.

---

## 14. Exportação e relatórios

### 14.1. Exportação de dados

A exportação de registros deve ocorrer somente quando houver necessidade operacional ou administrativa aprovada.

A exportação deve considerar:

- Perfil autorizado.
- Finalidade da solicitação.
- Dados mínimos necessários.
- Registro do usuário responsável.
- Data e horário.
- Tipo de informação exportada.
- Proteção do arquivo gerado, quando aplicável.

**Classificação:** Proposta.

### 14.2. Dados pessoais em exportações

RG ou CPF, caso sejam aprovados futuramente, não devem ser incluídos em relatórios ou exportações gerais sem necessidade validada.

**Classificação:** Proposta.

### 14.3. Relatórios avançados

Relatórios gerenciais avançados não fazem parte obrigatória do MVP.

Consultas básicas por placa, veículo, condutor, motorista e período possuem prioridade maior.

**Classificação:** Fora do escopo inicial para relatórios avançados.

---

## 15. Logs e monitoramento

### 15.1. Logs de aplicação

A aplicação deve registrar erros técnicos relevantes para facilitar diagnóstico e manutenção.

Os logs não devem registrar senhas, hashes de senha, tokens, documentos pessoais completos ou outros dados sensíveis sem necessidade.

**Classificação:** Logging HTTP mínimo implementado; centralização pendente.

### 15.2. Monitoramento

A API já oferece métricas HTTP/runtime e traces ASP.NET Core por OTLP quando
explicitamente habilitada. A implantação deve considerar monitoramento de:

- Disponibilidade da aplicação.
- Erros técnicos.
- Uso de recursos.
- Falhas de autenticação.
- Falhas de backup.
- Eventos de segurança relevantes.

Collector, armazenamento, logs centralizados, painéis e alertas ainda não foram
definidos. A integração não exporta logs, corpos, credenciais ou SQL; valores de
query permanecem redigidos e health checks não geram traces.

**Classificação:** Instrumentação implementada; plataforma externa pendente.

### 15.3. Alertas

Alertas técnicos poderão ser configurados futuramente para:

- Indisponibilidade da aplicação.
- Falha de backup.
- Erros recorrentes.
- Tentativas excessivas de autenticação.
- Falhas de banco de dados.
- Espaço insuficiente de armazenamento.

**Classificação:** Futuro.

---

## 16. Contingência

### 16.1. Indisponibilidade de rede

O procedimento definitivo para falta de rede ainda precisa ser validado com a portaria e o Setor de Transporte.

A proposta preliminar é:

```text
Falha de rede identificada
    ↓
Porteiro ou vigilante utiliza procedimento temporário aprovado
    ↓
Registro é realizado em meio definido pela instituição
    ↓
Ocorrência é comunicada quando necessário
    ↓
Uma pessoa digita e outra confere posteriormente
    ↓
Reconciliação registra horário observado, autoria, justificativa e auditoria
```

Os endpoints atuais registram horário e ator do servidor; não devem ser usados
para recriar fatos antigos. A Issue #100 deverá criar o fluxo idempotente e
auditável depois da validação institucional da Issue #30.

**Classificação:** Proposta documentada; homologação e implementação da reconciliação pendentes.

### 16.2. Indisponibilidade do sistema

O procedimento de contingência deve considerar:

- Registro temporário aprovado.
- Comunicação ao responsável técnico ou Setor de Transporte.
- Registro posterior dos dados.
- Identificação da indisponibilidade.
- Auditoria do lançamento posterior.
- Verificação de dados duplicados após retorno do sistema.

**Classificação:** Pendente.

### 16.3. Catraca quebrada

A catraca está sem motor, empenada e quebrada.

O MVP não deve depender da automação da catraca para registrar acessos ou operar o controle veicular.

**Classificação:** Informado.

### 16.4. Falha de dispositivo

Ainda precisa ser confirmado:

- Se haverá computador ou tablet disponível na portaria.
- Se haverá dispositivo alternativo.
- Quem será responsável pelo suporte.
- Como o operador deve agir em caso de falha do dispositivo.

**Classificação:** Pendente.

---

## 17. Gestão de incidentes

### 17.1. Incidentes considerados

Exemplos de incidentes que deverão ser considerados futuramente:

- Acesso indevido a conta de usuário.
- Perda ou exposição de dados.
- Alteração não autorizada de registros.
- Indisponibilidade do sistema.
- Falha de backup.
- Uso indevido de exportação.
- Comprometimento de credenciais.
- Vulnerabilidade alta ou crítica identificada em dependência.

**Classificação:** Proposta.

### 17.2. Procedimento preliminar

O procedimento de resposta a incidentes deverá ser definido antes da implantação e pode incluir:

1. Identificar o incidente.
2. Registrar data, horário e responsável pelo registro.
3. Conter o problema quando possível.
4. Preservar evidências necessárias.
5. Comunicar responsáveis técnicos e institucionais.
6. Corrigir ou recuperar o serviço.
7. Avaliar impacto nos registros e dados.
8. Registrar lições aprendidas e ações preventivas.

**Classificação:** Proposta.

### 17.3. Responsáveis

Os responsáveis formais por resposta a incidentes ainda precisam ser definidos.

A equipe do projeto não deve assumir automaticamente responsabilidades institucionais de segurança, infraestrutura ou proteção de dados sem definição formal.

**Classificação:** Pendente.

---

## 18. Desenvolvimento seguro

### 18.1. Princípios de implementação

A implementação futura deve considerar:

- Validação de dados no servidor.
- Controle de autorização em cada operação protegida.
- Armazenamento de senha somente como hash.
- Proteção de segredos e variáveis de ambiente.
- Tratamento seguro de erros.
- Registro de auditoria.
- Proteção contra alteração indevida de registros.
- Revisão por Pull Request.
- Testes antes de merge.
- Dependabot e análise de vulnerabilidades.
- Uso de branch protegida.
- Pipeline de CI/CD conforme evolução do projeto.

**Classificação:** Proposta e confirmado em documento da disciplina.

### 18.2. Revisão de código

Toda alteração de código relacionada a autenticação, autorização, auditoria, acesso a dados ou exportação deve passar por Pull Request e revisão antes do merge na branch principal.

**Classificação:** Confirmado em documento da disciplina.

### 18.3. Testes de segurança

A estratégia de testes futura deve incluir, quando aplicável:

- Testes de autenticação.
- Testes de autorização por perfil.
- Testes de acesso indevido.
- Testes de validação de entrada.
- Testes de correção e auditoria.
- Testes de exposição de dados pessoais.
- Testes de exportação autorizada.
- Testes de contingência.
- Testes de vulnerabilidades em dependências.
- Testes de recuperação de backup, quando a infraestrutura existir.

**Classificação:** Proposta.

---

## 19. Riscos de segurança e privacidade

| Risco | Impacto | Mitigação preliminar | Classificação |
|---|---|---|---|
| RG ou CPF coletado sem finalidade validada | Exposição desnecessária de dado pessoal | Não exigir documento até validação | Pendente |
| Credenciais compartilhadas | Perda de rastreabilidade | Exigir contas individuais | Proposta |
| Senha armazenada em texto puro | Comprometimento de contas | Armazenar apenas hash | Proposta |
| Perfil com permissão excessiva | Alteração ou consulta indevida | Aplicar menor privilégio | Proposta |
| Correções sem histórico | Perda de integridade e rastreabilidade | Auditoria com motivo e valores anterior/novo | Proposta |
| Falha de rede | Interrupção dos registros digitais | Homologar e exercitar a contingência proposta | Proposta documentada |
| Falha de backup | Perda de dados históricos | Implantar backup externo e testar recuperação real | Ensaio local implementado; produção pendente |
| Exportação sem controle | Exposição de informações | Restringir exportação e registrar operação | Proposta |
| Dependência vulnerável | Risco técnico conhecido | Monitorar Dependabot e atualizar dependências | Confirmado em documento da disciplina |
| Catraca quebrada | Dependência indevida de automação | MVP independente de equipamento físico | Informado |
| Registros físicos antigos | Dificuldade de migração e consulta | Não assumir migração completa no MVP | Preliminar |
| Infraestrutura não confirmada | Proteções técnicas inadequadas | Validar ambiente antes de implantação | Pendente |

---

## 20. Pendências para validação

As questões abaixo precisam ser confirmadas antes da implementação definitiva:

### 20.1. Dados e privacidade

- RG ou CPF será necessário no fluxo veicular?
- Qual documento será aceito: RG, CPF ou ambos?
- Em quais situações o documento será obrigatório?
- Quem poderá visualizar documentos pessoais?
- Qual é o prazo de retenção desses dados?
- O campo “veículo” representa tipo, modelo, identificação patrimonial, número de frota ou outra informação?
- A placa será obrigatória em todas as categorias?
- Telefone, e-mail, marca, modelo, cor, patrimônio ou frota possuem finalidade no MVP?

### 20.2. Perfis e permissões

- O vigilante terá as mesmas permissões do porteiro?
- Quem poderá criar usuários?
- Quem poderá inativar usuários?
- Quem poderá redefinir senhas?
- Quem poderá corrigir registros?
- Quem poderá consultar históricos?
- Quem poderá consultar auditoria?
- Quem poderá exportar dados?
- Quais permissões serão atribuídas ao Setor de Segurança?
- Quais permissões serão atribuídas ao SEGAI?

### 20.3. Retenção, backup e contingência

- O prazo atual de cinco anos é obrigatório?
- Qual será o prazo de retenção digital?
- O sistema substituirá completamente os formulários físicos?
- Qual será o procedimento de backup?
- Quem será responsável por verificar backups?
- Como será testada a recuperação?
- Como a portaria atuará sem rede?
- Como a portaria atuará se o sistema estiver indisponível?
- Há dispositivo alternativo disponível na portaria?
- Quem será responsável pelo suporte técnico?

### 20.4. Implantação e resposta a incidentes

- Onde o sistema será implantado?
- Haverá servidor institucional, VM ou nuvem pública?
- Como será garantido o acesso seguro por HTTPS?
- Quem responderá a incidentes de segurança?
- Quem será responsável por monitorar vulnerabilidades e dependências?
- Quais logs deverão ser armazenados?
- Qual será a política de exportação e compartilhamento de dados?

---

## 21. Critérios de validação

Este documento poderá ser considerado validado quando:

- As informações de segurança forem revisadas pela equipe.
- Os professores validarem as diretrizes técnicas aplicáveis ao projeto.
- O Setor de Transporte confirmar os dados necessários ao processo.
- A portaria confirmar a viabilidade operacional dos controles propostos.
- A necessidade de RG ou CPF for confirmada ou descartada.
- A matriz de perfis e permissões for definida.
- A política de retenção digital for orientada pela instituição.
- O procedimento de contingência for definido.
- A estratégia de backup e recuperação for definida conforme a infraestrutura.
- A stack e o ambiente de implantação forem escolhidos.
- As medidas aprovadas forem transformadas em requisitos, tarefas, testes e controles de implementação.

---

## 22. Status, validação e próximas etapas

**Documento:** Segurança e Privacidade  
**Versão:** 2.4<br>
**Status:** Controles técnicos do MVP implementados; validações institucionais, infraestrutura e operação de produção pendentes<br>
**Núcleo considerado:** Formulários nº 01 e nº 02  
**MVP:** Preliminar  
**Stack tecnológica:** React, ASP.NET Core/.NET 10, EF Core e PostgreSQL
**Infraestrutura:** Homologação OCI com HTTPS/WAF e origem privada; produção institucional, backup externo, renovação e monitoramento operado pendentes<br>
**Implementação:** Fundação técnica, autenticação, sessão renovável com encerramento por inatividade humana, credenciais temporárias, troca obrigatória e ciclo administrativo de contas com auditoria transacional, autorização preliminar, controles HTTP e rate limiting implementados; validações institucionais e produção pendentes
**Issues relacionadas:** #11, #258, #260, #261, #268 e #279

### Principais decisões documentadas

- Coletar somente dados necessários ao fluxo veicular.
- Não tornar RG ou CPF obrigatório antes da validação.
- Utilizar autenticação com contas individuais.
- Armazenar senha somente como hash.
- Não permitir que o Administrador escolha a senha permanente de outra pessoa.
- Exibir credencial temporária somente uma vez e exigir sua substituição antes das operações.
- Aplicar autorização por perfil e menor privilégio.
- Manter auditoria de operações relevantes e correções.
- Não permitir alteração silenciosa de registros importantes.
- Restringir exportações e consultas de dados pessoais.
- Não depender de catraca, câmera, sensor ou reconhecimento de placas no MVP.
- Aplicar retenção de cinco anos aos registros operacionais e ao papel reconciliado, 90 dias aos logs e 35 dias aos backups.
- Proteger backups por Object Storage privado, Vault, instance principal, MFA e separação IAM, ainda pendentes de provisionamento.

## Pendências antes do encerramento

- Validar necessidade de RG ou CPF.
- Definir matriz final de perfis e permissões.
- Observar a entrega direta da credencial temporária e definir o identificador principal das contas.
- Confirmar o enquadramento arquivístico e implementar descarte seguro.
- Provisionar backup e PITR nas Issues #311 e #312 e exercitar a recuperação na segunda unidade.
- Homologar a contingência operacional e então implementar a reconciliação da Issue #100.
- Confirmar infraestrutura e ambiente de implantação.
- Validar diretrizes com equipe, professores e responsáveis pelo processo.

## Google e contingência — atualização de 30/10/2026

O PR #533 implementa a configuração opt-in do provedor com segredo em arquivo
montado somente leitura, fora do repositório e sem seu valor no ambiente do
contêiner. O cadastro externo do cliente web já foi concluído, mas não comprova
login real, revogação, negação ou habilitação na VM. Os testes integrados seguem
na Issue #448; código, release e configuração do provedor são evidências distintas.

O PR #535 retira a recomendação obsoleta de Administrador mestre e LocalEmergency.
Existem quatro perfis: Administrador Local e operadores Google. Indisponibilidade
do provedor não concede acesso, não converte contas e não autoriza compartilhamento
de credenciais. O acesso administrativo conserva as permissões da API; continuidade
manual e reconciliação dependem da governança e dos gates das Issues #30/#100/#162.

Fontes: [configuração segura](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/google-oidc-setup.md)
e [contingência vigente](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/google-identity-contingency.md).
Sincronização: Issue #536, sem declaração de homologação institucional.

## Evidência adicional do protocolo OIDC — PR #538

Sete regressões exercitam o middleware real com provedor fictício e sem tráfego
externo: challenge com PKCE S256 e escopos mínimos; cookies protegidos; callback
sem state válido ou correlação; recusa do provedor e sua repetição; conclusão
sem identidade externa. Nenhum desses caminhos pode emitir sessão da aplicação.
A regressão selecionada encerrou com 77/77 testes aprovados, não a suíte completa.

O PR também corrigiu mensagens de negação e resumos Google com acentuação
quebrada. Não mudou permissões, configuração do provedor ou implantação. A
validação real de token, nonce e replay de código bem-sucedido permanece pendente
na #448. Fonte: [documentação versionada](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/authentication.md#evidência-automatizada-do-protocolo-google--issue-448).
Sincronização após merge: Issue #539, em 31/10/2026.

## Contrato administrativo e estado dos riscos — 31/10/2026

O PR #543 corrige `authenticationMethod` textual na listagem de contas, com DTO
na API e sem conversor JSON global. O contrato usa `Local`/`Google` e um booleano
`externalIdentityLinked`, nunca o subject Google. A regressão verifica ambos os
métodos e o conjunto de propriedades, sem expor hash, senha ou token. Essa
correção está na main e ainda não foi promovida à hospedagem 0.4.0.

O PR #541 incorpora a modelagem 3.8, preservando risco residual e pontuações.
HTTPS válido não comprova renovação automática; configuração Google não comprova
login real; chamadas HTTP autenticadas não equivalem a aceite de acessibilidade.
Fonte: [contrato e evidências](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/authentication.md),
PRs #543/#541 e Issue #544.

## Validação assinada no callback OIDC — 01/11/2026

O PR #563 foi incorporado na main `6a787c3` e complementa a evidência histórica
do #538. Sete cenários usam uma chave RSA efêmera e um provedor fictício em
memória: identidade válida; assinatura, emissor, audiência, expiração e nonce
inválidos; e-mail não verificado. O token request também deve apresentar um
verificador PKCE correspondente ao desafio inicial. Não há conexão externa ou
consulta ao banco nesses cenários.

O conjunto focado OIDC passou com 29 testes. Aceitar o token válido emite apenas
o cookie externo temporário, sem conceder perfil, autorizar conta ou emitir a
sessão operacional. A validação com o Google real e o replay de código após
sucesso permanecem fora desta evidência e pendentes na #448. A hospedagem
continua 0.4.0, com Google desabilitado na última consulta. Sincronização #564.
