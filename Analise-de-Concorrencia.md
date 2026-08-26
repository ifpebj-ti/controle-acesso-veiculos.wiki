# Análise de Concorrência

**Projeto:** Controle de Acesso de Veículos  
**Instituição:** Instituto Federal de Pernambuco — Campus Belo Jardim  
**Disciplina:** Projeto Integrador — Práticas Reais de Software e Segurança  
**Equipe:** José Ernandes Gonçalves Costa; Raíssa Beatriz Marinho dos Santos  
**Cliente inicial:** Eurico Lopes — Setor de Transporte  
**Versão:** 0.1  
**Status:** Preliminar — análise inicial pendente de validação  
**Data de referência:** Agosto de 2026  
**Área:** Produto  

---

## 1. Objetivo

Esta análise tem como objetivo identificar soluções, tecnologias e padrões utilizados em sistemas de controle de acesso veicular, portaria, gestão de visitantes e controle de frota.

A análise será utilizada para:

- Comparar funcionalidades existentes.
- Identificar práticas comuns do mercado.
- Avaliar quais recursos fazem sentido para o IFPE Campus Belo Jardim.
- Apoiar a definição do MVP.
- Evitar a criação de funcionalidades desnecessárias.
- Identificar possíveis evoluções futuras.
- Orientar decisões de produto, segurança e arquitetura.

Esta análise não substitui:

- O levantamento realizado na portaria.
- A análise dos sete formulários.
- As Regras de Negócio.
- A validação com o cliente.
- As normas institucionais.
- A definição do escopo do MVP.

Uma funcionalidade encontrada em outra solução não deve ser automaticamente transformada em requisito do nosso sistema.

---

## 2. Contexto do projeto

O IFPE Campus Belo Jardim utiliza atualmente formulários impressos para registrar a entrada, a saída e a movimentação de pessoas e veículos.

O foco inicial do projeto são os veículos, especialmente:

- Formulário nº 01 — controle de saída e entrada dos veículos do campus.
- Formulário nº 02 — controle geral de entrada e saída de veículos.

O cliente orientou que a equipe:

- Digitalize o fluxo atual.
- Melhore o processo quando fizer sentido.
- Avalie o que realmente precisa ser levado para o sistema.
- Não copie automaticamente todos os campos das planilhas.
- Deixe outros fluxos para evoluções futuras.

---

## 3. Escopo da análise

A pesquisa considera soluções e tecnologias relacionadas a:

- Controle de entrada e saída de veículos.
- Gestão de portaria.
- Gestão de visitantes.
- Controle de frota.
- Controle de acesso em empresas.
- Controle de acesso em condomínios.
- Controle de veículos em instituições.
- Reconhecimento automático de placas.
- Leitura de tags RFID.
- Integração com cancelas e catracas.
- Histórico e auditoria.
- Consultas e relatórios.

A análise não pretende escolher um fornecedor ou copiar uma solução existente.

---

## 4. Critérios de comparação

As soluções foram comparadas pelos seguintes critérios:

- Cadastro de veículos.
- Cadastro de pessoas relacionadas.
- Cadastro de visitantes.
- Registro de entrada.
- Registro de saída.
- Consulta por placa.
- Consulta por motorista ou condutor.
- Controle de veículos autorizados.
- Autorizações temporárias.
- Controle de veículos institucionais.
- Quilometragem.
- Itinerário.
- Histórico.
- Auditoria.
- Relatórios.
- Reconhecimento de placas.
- RFID ou tags.
- Integração com câmeras.
- Integração com catracas ou cancelas.
- Alertas.
- Controle de permanência.
- Complexidade.
- Dependência de infraestrutura.
- Adequação ao MVP.
- Privacidade.
- Possibilidade de implantação.

---

## 5. Soluções e referências analisadas

### 5.1. DIMEP — Controle de Acesso Veicular

A DIMEP apresenta uma solução de controle de acesso veicular com software de gestão, relatórios, histórico, cancelas, totens, reconhecimento automático de placas, leitores RFID e integração com equipamentos físicos.

#### Funcionalidades identificadas

- Gestão de entrada e saída de veículos.
- Relatórios e histórico.
- Reconhecimento automático de placas.
- Integração com cancelas.
- Integração com leitores RFID.
- Uso de equipamentos físicos.
- Controle automatizado do fluxo.

#### Pontos positivos

- Centraliza o controle.
- Reduz a operação manual.
- Pode gerar registros automáticos.
- Possui integração com equipamentos.
- Pode atender organizações com alto volume de veículos.

#### Limitações para o IFPE

- Exige infraestrutura física.
- Pode exigir cancelas, câmeras, leitores ou totens.
- Pode ter custo e complexidade superiores ao MVP.
- Não resolve imediatamente as dúvidas dos formulários atuais.
- Pode automatizar o acesso antes de as regras institucionais estarem validadas.

#### Impacto no projeto

A solução reforça que:

- O reconhecimento de placas é uma evolução possível.
- A integração com equipamentos não deve entrar no primeiro incremento.
- O MVP deve funcionar sem depender de câmera ou cancela.
- O controle básico de registros pode ser desenvolvido antes da automação.

**Fonte:** [DIMEP — Controle de acesso veicular](https://www.dimep.com.br/controle-de-acesso-veicular/)

**Data da consulta:** Agosto de 2026.

---

### 5.2. Inex Technologies — Gestão de acesso veicular

A Inex Technologies apresenta soluções de acesso veicular com reconhecimento de placas, gestão de visitantes, veículos autorizados, permissões temporárias, controle de portões e registro de atividades.

#### Funcionalidades identificadas

- Reconhecimento de placas.
- Gestão de visitantes.
- Gestão de veículos autorizados.
- Autorizações temporárias.
- Controle de acesso de funcionários.
- Controle de veículos de visitantes.
- Registro de atividades.
- Controle de permanência.
- Integração com portões e fechaduras.

#### Pontos positivos

- Permite autorizações temporárias.
- Trabalha com veículos de visitantes, funcionários e residentes.
- Possui histórico de atividades.
- Pode controlar acessos diferentes em uma mesma plataforma.
- Possui recursos de permanência e ocupação.

#### Limitações para o IFPE

- O foco é uma solução mais ampla e automatizada.
- Pode exigir integração com portões e dispositivos físicos.
- Não é necessário controlar residentes, visitantes e funcionários de forma completa no MVP.
- A complexidade seria excessiva para a primeira versão.
- A instituição ainda não definiu regras para autorizações temporárias.

#### Impacto no projeto

A solução indica que autorizações temporárias podem ser úteis no futuro, especialmente para:

- Eventos.
- Prestadores.
- Mototáxis.
- Visitantes com veículos.
- Atividades especiais.

No entanto, esse recurso deve ficar fora ou em uma versão posterior do MVP.

**Fonte:** [Inex Technologies — Gated Community Entry System](https://inextechnologies.com/gated-community-entry-system-2/)

**Data da consulta:** Agosto de 2026.

---

### 5.3. Infleet — Controle de entrada e saída de veículos

A Infleet descreve o controle de entrada e saída de veículos como um processo de registro de movimentações, motoristas, horários de saída, destinos e retornos.

#### Funcionalidades identificadas

- Registro de entrada.
- Registro de saída.
- Identificação do motorista.
- Registro de destino.
- Registro de horário de saída.
- Registro de retorno.
- Histórico de movimentação.
- Controle de frota.
- Consulta de informações operacionais.

#### Pontos positivos

- Possui relação direta com o Formulário nº 01.
- Valoriza motorista, destino, horário e retorno.
- Ajuda a localizar responsáveis por viagens.
- É compatível com a necessidade de consultar multas ou ocorrências.
- Reforça a importância da quilometragem e do itinerário institucional.

#### Limitações para o IFPE

- O foco pode estar mais relacionado a frotas empresariais.
- Nem todas as funções de gestão de frota são necessárias no MVP.
- A solução pode incluir recursos que não existem no processo atual.
- Não define as regras institucionais do campus.

#### Impacto no projeto

A análise reforça que o MVP deve incluir:

- Motorista institucional.
- Horário de saída.
- Horário de retorno.
- Itinerário.
- Quilometragem.
- Consulta histórica por veículo e motorista.

**Fonte:** [Infleet — Controle de entrada e saída de veículos](https://infleet.com.br/blog/controle-de-entrada-e-saida-de-veiculos-como-estruturar/)

**Data da consulta:** Agosto de 2026.

---

### 5.4. Sunell — Controle veicular com ANPR

A Sunell apresenta soluções de controle de acesso veicular com análise automatizada, reconhecimento de placas, alertas e integração com barreiras e portões.

#### Funcionalidades identificadas

- Reconhecimento automático de placas.
- Registro automático de entrada e saída.
- Alertas.
- Integração com controle de acesso.
- Integração com barreiras.
- Histórico de movimentação.
- Monitoramento em tempo real.

#### Pontos positivos

- Reduz a operação manual.
- Pode agilizar a passagem.
- Pode identificar veículos automaticamente.
- Pode gerar registros em tempo real.
- Pode apoiar políticas de acesso.

#### Limitações para o IFPE

- Depende de câmeras e infraestrutura.
- Pode exigir adequação da catraca ou cancela.
- Envolve tratamento de imagens e placas.
- Exige análise de privacidade.
- É uma solução futura, não necessária para validar o MVP.

#### Impacto no projeto

O reconhecimento automático de placas deve permanecer como:

```text
Evolução futura — fora do MVP
```

Antes de considerar essa funcionalidade, será necessário definir:

- Infraestrutura.
- Custo.
- Precisão.
- Tratamento de imagens.
- Retenção.
- Controle de acesso aos dados.
- Integração com a catraca.
- Procedimento para erros de reconhecimento.

**Fonte:** [Sunell — Vehicle Access Control Solutions](https://www.sunellsecurity.com/solutions/by-application/vehicle-access-control/)

**Data da consulta:** Agosto de 2026.

---

### 5.5. SEC System — Controle de acesso veicular

A SEC System apresenta controle de entrada e saída com possibilidades de RFID, tags, câmeras LPR, cancelas, portões, laços indutivos e integração com CFTV.

#### Funcionalidades identificadas

- Identificação de veículos.
- Tags RFID.
- Reconhecimento de placas.
- Câmeras.
- Cancelas.
- Portões automáticos.
- Integração com CFTV.
- Histórico de acesso.
- Controle de pessoas, colaboradores e visitantes.

#### Pontos positivos

- Apresenta diferentes formas de identificação.
- Mostra que o controle pode ser automatizado progressivamente.
- Possui integração com equipamentos.
- Reforça a importância da centralização dos registros.

#### Limitações para o IFPE

- Exige investimento em equipamentos.
- Pode depender de estrutura física que o campus não possui atualmente.
- Não é adequado para o primeiro incremento.
- Pode aumentar o escopo para estacionamento e vigilância.
- Não substitui o levantamento do processo atual.

#### Impacto no projeto

A análise reforça a separação entre:

### MVP

- Registro manual digital.
- Consulta.
- Histórico.
- Perfis.
- Veículos institucionais.

### Evolução futura

- RFID.
- Câmeras.
- LPR.
- Catraca.
- Cancela.
- Integração com CFTV.

**Fonte:** [SEC System — Controle de acesso veicular](https://secsystem.com.br/servicos/controle-de-acesso-veicular/)

**Data da consulta:** Agosto de 2026.

---

### 5.6. Placa.AI — Controle por reconhecimento de placas

A Placa.AI apresenta acesso veicular utilizando reconhecimento automático de placas, com registro dos eventos e integração com portões.

#### Funcionalidades identificadas

- Reconhecimento de placas.
- Validação automática.
- Registro de placas reconhecidas.
- Integração com portões.
- Controle de veículos autorizados.
- Redução da necessidade de cartões ou códigos.

#### Pontos positivos

- Automatiza a identificação.
- Reduz interação manual.
- Registra eventos de acesso.
- Pode apoiar veículos autorizados.

#### Limitações para o IFPE

- Exige câmeras.
- Exige boa qualidade de imagem.
- Pode falhar em condições adversas.
- Exige tratamento seguro de imagens.
- Pode aumentar riscos de privacidade.
- Depende de integração física.
- Não resolve as necessidades básicas do MVP.

#### Impacto no projeto

A funcionalidade deve ser considerada futuramente, com avaliação de:

- Precisão.
- Falsos positivos.
- Falsos negativos.
- Veículos com placas ilegíveis.
- Uso indevido de placas.
- Privacidade.
- Retenção de imagens.
- Integração com a portaria.

**Fonte:** [Placa.AI — Access Control](https://www.placa.ai/access-control/)

**Data da consulta:** Agosto de 2026.

---

## 6. Comparação geral

| Solução ou referência | Entrada e saída | Motorista | Quilometragem | Itinerário | Consulta histórica | Placa automática | Equipamentos físicos | Adequação ao MVP |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| DIMEP | Sim | Parcial | Não identificada como foco | Não identificada como foco | Sim | Sim | Sim | Baixa para o MVP; alta para futuro |
| Inex Technologies | Sim | Parcial | Não identificada | Não identificada | Sim | Sim | Sim | Baixa para o MVP; útil como referência futura |
| Infleet | Sim | Sim | Relacionada à gestão de frota | Sim | Sim | Não é foco principal | Não obrigatoriamente | Alta para o fluxo institucional |
| Sunell | Sim | Parcial | Não é foco principal | Não é foco principal | Sim | Sim | Sim | Baixa para o MVP |
| SEC System | Sim | Parcial | Não identificada | Não identificada | Sim | Sim | Sim | Baixa para o MVP |
| Placa.AI | Sim | Parcial | Não identificada | Não identificada | Sim | Sim | Sim | Baixa para o MVP; possível futuro |

---

## 7. Funcionalidades observadas no mercado

### 7.1. Funcionalidades comuns

A análise identificou como comuns:

- Registro de entrada.
- Registro de saída.
- Cadastro de veículos.
- Cadastro de pessoas relacionadas.
- Consulta de históricos.
- Identificação por placa.
- Autorizações.
- Relatórios.
- Auditoria.
- Integração com equipamentos.

### 7.2. Funcionalidades avançadas

Também foram identificadas:

- Reconhecimento automático de placas.
- Câmeras.
- RFID.
- Tags veiculares.
- Cancelas automáticas.
- Alertas em tempo real.
- Controle de permanência.
- Autorizações temporárias.
- Integração com CFTV.
- Controle de ocupação.
- Aplicações móveis.

Essas funcionalidades não devem entrar automaticamente no MVP.

---

## 8. Comparação com a realidade do IFPE

| Necessidade do IFPE | Soluções de mercado | Decisão preliminar |
|---|---|---|
| Registrar entrada de veículo | Recurso comum | Incluir no MVP |
| Registrar saída de veículo | Recurso comum | Incluir no MVP |
| Consultar por placa | Recurso comum | Incluir no MVP |
| Consultar por motorista | Presente em soluções de frota | Incluir no MVP |
| Registrar veículo institucional | Presente em soluções de frota | Incluir no MVP |
| Registrar quilometragem | Presente em controle de frota | Incluir no MVP |
| Registrar itinerário | Presente em controle de frota | Incluir no MVP |
| Identificar veículos sem saída | Presente em sistemas de monitoramento | Incluir no MVP |
| Auditoria | Recurso comum em soluções profissionais | Incluir no MVP |
| Perfis de usuários | Recurso comum | Incluir no MVP |
| RG ou CPF | Pode ser utilizado, mas não é obrigatório em todos os sistemas | Manter pendente |
| Autorizações temporárias | Presente em soluções avançadas | Futuro ou inclusão posterior |
| Mototáxis | Não é necessariamente padrão de mercado | Avaliar conforme processo local |
| Eventos | Presente em sistemas de visitantes | Inclusão posterior |
| Reconhecimento de placas | Recurso avançado | Futuro |
| Câmeras | Recurso avançado | Futuro |
| Catraca ou cancela | Recurso de automação física | Futuro |
| RFID | Recurso de automação física | Futuro |
| Estacionamento | Presente em soluções específicas | Fora do MVP |

---

## 9. Decisões de produto

A análise de concorrência reforça as seguintes decisões:

### DP-01 — Entrada e saída são o núcleo

O MVP deve priorizar registro de entrada, registro de saída e consulta de acessos abertos.

### DP-02 — Veículos institucionais precisam de fluxo próprio

O Formulário nº 01 possui necessidades diferentes do registro geral. O sistema deve manter motorista, quilometragem, itinerário e retorno.

### DP-03 — Consulta histórica é essencial

A consulta por placa, veículo, motorista e período deve fazer parte do MVP.

### DP-04 — Auditoria é uma melhoria importante

O sistema deve manter histórico de correções e alterações.

### DP-05 — Reconhecimento automático de placas fica para o futuro

A tecnologia é relevante, mas depende de infraestrutura, câmeras, privacidade e integração física.

### DP-06 — O MVP não deve depender de equipamentos

O sistema deve funcionar sem catraca automática, câmera, cancela, sensor ou RFID.

### DP-07 — Autorizações temporárias ficam para evolução

A funcionalidade pode ser útil para eventos, visitantes e prestadores, mas depende de regras institucionais.

### DP-08 — O levantamento local é prioritário

As soluções de mercado servem como referência, mas o processo real da portaria e os documentos do IFPE são a principal fonte dos requisitos.

---

## 10. Funcionalidades recomendadas para o MVP

Com base na análise e no levantamento local, o MVP deve conter:

- Login e autenticação básica.
- Perfis de acesso.
- Cadastro de veículos.
- Cadastro de pessoas relacionadas.
- Relação entre pessoas e veículos.
- Registro de entrada.
- Registro de saída.
- Registro de placa.
- Registro de condutor.
- Registro de objetivo.
- Consulta por placa.
- Consulta por veículo.
- Consulta por condutor.
- Consulta por período.
- Consulta de veículos presentes.
- Veículos institucionais.
- Motorista institucional.
- Quilometragem de saída e entrada.
- Itinerário.
- Consulta de viagens sem retorno.
- Correções controladas.
- Auditoria.
- Conferência pelo Setor de Transporte.

---

## 11. Funcionalidades futuras

As funcionalidades abaixo poderão ser analisadas depois:

- Reconhecimento automático de placas.
- Câmeras.
- RFID.
- Tags veiculares.
- Catraca ou cancela integrada.
- Autorizações temporárias.
- Eventos com veículos.
- Mototáxis.
- Permanência excepcional.
- Veículos de discentes residentes.
- Alertas.
- Relatórios avançados.
- Controle de vagas.
- Aplicação móvel.
- Integração com CFTV.
- Integração com sistemas institucionais.

---

## 12. Funcionalidades que não devem ser copiadas automaticamente

A análise identificou recursos que existem no mercado, mas não devem ser incluídos apenas por existirem:

- Reconhecimento facial.
- Controle de ocupação.
- Câmeras em todos os pontos.
- Integração com cancelas.
- RFID.
- Geolocalização.
- Alertas avançados.
- Aplicação móvel.
- Controle completo de estacionamento.
- Gestão de visitantes sem relação com veículos.
- Integração com sistemas externos.

Cada uma dessas funcionalidades deve passar por:

- Análise de necessidade.
- Validação com o cliente.
- Avaliação de custo.
- Avaliação de infraestrutura.
- Avaliação de segurança.
- Avaliação de privacidade.
- Priorização no backlog.

---

## 13. Impacto no Modelo de Dados

A análise de concorrência reforça a necessidade das seguintes entidades do MVP:

- Pessoa.
- Veículo.
- PessoaVeiculo.
- CategoriaAcesso.
- RegistroAcesso.
- UsoVeiculoInstitucional.
- Usuário.
- Perfil.
- Auditoria.

As funcionalidades futuras podem exigir entidades como:

- Evento.
- Mototáxi.
- PermanenciaVeiculo.
- Ocorrencia.
- AutorizacaoTemporaria.
- VeiculoAutorizado.
- Equipamento.
- LeituraPlaca.
- ImagemAcesso.

Essas entidades não devem ser adicionadas ao modelo principal antes da validação de seus respectivos fluxos.

---

## 14. Impacto na Arquitetura

A análise reforça que a arquitetura deve:

- Separar o fluxo geral do fluxo institucional.
- Permitir consultas por diferentes filtros.
- Possuir camada de auditoria.
- Permitir evolução modular.
- Não depender de equipamentos físicos no MVP.
- Permitir futuras integrações com câmeras e placas.
- Possuir controles de acesso.
- Proteger dados pessoais.
- Ser simples o suficiente para o primeiro incremento.

A arquitetura atual em monólito modular com Clean Architecture adaptada continua adequada ao MVP.

---

## 15. Impacto na Segurança e Privacidade

Soluções de mercado mostram que recursos como reconhecimento de placas, câmeras e RFID podem gerar registros detalhados de movimentação.

Caso essas funcionalidades sejam adotadas no futuro, será necessário avaliar:

- Finalidade da coleta.
- Retenção de imagens.
- Retenção de placas.
- Acesso a registros.
- Proteção de dados.
- Segurança de dispositivos.
- Comunicação de rede.
- Segmentação de equipamentos.
- Falsos positivos.
- Falsos negativos.
- Auditoria.
- Controle de exportação.

No MVP, a equipe deve evitar coletar imagens, biometria ou localização sem necessidade validada.

---

## 16. Impacto nos requisitos

A análise reforça os seguintes requisitos:

- Registrar entrada.
- Registrar saída.
- Cadastrar veículo.
- Cadastrar pessoa relacionada.
- Consultar por placa.
- Consultar por motorista.
- Consultar por período.
- Controlar veículo institucional.
- Registrar quilometragem.
- Registrar itinerário.
- Registrar auditoria.
- Controlar permissões.

A análise não justifica, sozinha, a criação de requisitos para:

- Reconhecimento de placas.
- Câmeras.
- Catraca.
- Estacionamento.
- RFID.
- Controle geral de pessoas.

---

## 17. Limitações da análise

Esta análise possui limitações:

- Foi baseada principalmente em páginas públicas de fornecedores.
- Materiais comerciais podem destacar benefícios e não apresentar limitações completas.
- Algumas funcionalidades podem depender de contratação, equipamentos ou configuração adicional.
- Os preços e condições comerciais não foram comparados.
- Não foram realizados testes práticos nas soluções.
- A análise não substitui entrevistas com usuários.
- A análise não define regras institucionais.
- A compatibilidade com a infraestrutura do IFPE ainda não foi avaliada.
- A análise deve ser atualizada quando novas fontes forem consultadas.

---

## 18. Recomendação final

A concorrência indica que sistemas profissionais normalmente valorizam:

- Registro de entrada e saída.
- Identificação de veículos.
- Consulta histórica.
- Auditoria.
- Autorizações.
- Integração com equipamentos.

Para o IFPE, a recomendação é começar com uma solução mais simples:

```text
Cadastro
    ↓
Entrada
    ↓
Saída
    ↓
Consulta
    ↓
Veículo institucional
    ↓
Auditoria
```

O projeto não deve começar por:

```text
Câmeras
    ↓
Reconhecimento de placas
    ↓
Catraca automática
    ↓
Controle de estacionamento
```

Essas tecnologias podem ser evoluções futuras, mas não são necessárias para validar o primeiro produto.

---

## 19. Conclusão

A análise de concorrência confirma que existe espaço para uma solução digital de controle de veículos com:

- Registro centralizado.
- Consulta por placa.
- Identificação de condutores.
- Controle de veículos institucionais.
- Quilometragem.
- Itinerário.
- Auditoria.
- Perfis de acesso.

Entretanto, as soluções mais completas do mercado geralmente dependem de câmeras, RFID, cancelas, reconhecimento de placas e infraestrutura específica.

Por isso, o MVP do IFPE deve permanecer simples e focado no processo real da portaria:

```text
Registrar veículos
    ↓
Registrar condutores
    ↓
Registrar entrada
    ↓
Registrar saída
    ↓
Consultar histórico
    ↓
Controlar veículos institucionais
```

A análise de concorrência apoia a priorização, mas o levantamento local, os sete formulários e a validação com o cliente continuam sendo as principais fontes para definir o produto.

---

## 20. Fontes consultadas

| Fonte | Tema |
|---|---|
| [DIMEP — Controle de acesso veicular](https://www.dimep.com.br/controle-de-acesso-veicular/) | Software, LPR, RFID, cancelas e gestão veicular |
| [Inex Technologies — Gated Community Entry System](https://inextechnologies.com/gated-community-entry-system-2/) | Visitantes, veículos autorizados, permissões temporárias e LPR |
| [Infleet — Controle de entrada e saída de veículos](https://infleet.com.br/blog/controle-de-entrada-e-saida-de-veiculos-como-estruturar/) | Motorista, horários, destino, retorno e controle de frota |
| [Sunell — Vehicle Access Control Solutions](https://www.sunellsecurity.com/solutions/by-application/vehicle-access-control/) | ANPR, alertas, barreiras e controle automatizado |
| [SEC System — Controle de acesso veicular](https://secsystem.com.br/servicos/controle-de-acesso-veicular/) | RFID, LPR, cancelas, portões e CFTV |
| [Placa.AI — Access Control](https://www.placa.ai/access-control/) | Reconhecimento automático de placas e controle de portões |

**Data da consulta:** Agosto de 2026.

---

## 21. Próximas etapas

1. Revisar a análise com a equipe.
2. Verificar se as fontes são suficientes.
3. Adicionar outras soluções, se necessário.
4. Confirmar quais funcionalidades impactam o MVP.
5. Atualizar o documento MVP e Fluxo Digital, se necessário.
6. Atualizar Requisitos e Backlog, se necessário.
7. Revisar o Modelo de Dados, somente se houver mudança aprovada.
8. Registrar decisões no GitHub Project.
9. Publicar a versão revisada na Wiki.
10. Relacionar esta análise à issue correspondente.

---

## 22. Status do documento

**Documento:** Análise de Concorrência.

**Versão:** 0.1.

**Status:** Preliminar — análise inicial concluída, pendente de revisão da equipe.

**Área:** Produto.

**Foco da análise:** Controle de acesso e movimentação de veículos.

**MVP impactado:** Formulários nº 01 e nº 02.

**Implementação:** Não alterada diretamente por esta análise.

**Validação pelo cliente:** Pendente, caso a análise provoque mudança no MVP.

**Responsáveis:**

- José Ernandes Gonçalves Costa.
- Raíssa Beatriz Marinho dos Santos.