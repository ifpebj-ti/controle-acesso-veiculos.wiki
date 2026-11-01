# Referências de produto e melhorias aplicáveis

**Consulta:** 31/10/2026. **Rastreabilidade:** Issue #548.<br>
**Estado do projeto comparado:** main `ad54c41`; hospedagem conhecida `0.4.0`.

## O que foi pesquisado

Esta revisão compara seis produtos existentes para aprender com decisões de
fluxo, hierarquia de informação e organização operacional. Foram consultados
sites e manuais oficiais; não houve acesso a ambientes pagos, teste prático,
contratação ou avaliação de desempenho. Descrição do fornecedor não comprova
usabilidade, segurança ou conformidade no IFPE.

A pesquisa base de agosto está em [Análise de Concorrência](Analise-de-Concorrencia).
Este complemento revalida aspectos específicos de três referências existentes
e acrescenta três produtos. Não representa uma nova verificação integral de
todas as empresas do levantamento anterior.

| Produto e fonte primária | Evidência identificada na fonte | Ideia útil para o IFPE | Limite da comparação |
| --- | --- | --- | --- |
| [Senior Ronda — recepção veicular](https://documentacao.senior.com.br/seniorxplatform/manual-do-usuario/ronda/gestao-portarias/portaria-veiculos/recepcao-veiculos.htm) e [agendamento](https://documentacao.senior.com.br/seniorxplatform/manual-do-usuario/ronda/gestao-portarias/portaria-veiculos/agendamento-veiculos.htm) | Separa chegada imediata de visita futura; organiza situações e reutiliza dados de veículo cadastrado | Manter atendimento rápido separado da configuração de eventos e destacar a próxima ação | Não copiar cadastro de todos os ocupantes, credenciais físicas ou múltiplas portarias sem necessidade local |
| [Control iD iDSecure — cadastros](https://www.controlid.com.br/docs/idsecure-pt/cadastros/) | Relaciona veículo e responsável; visitante possui validade e regras; estacionamento é módulo próprio | Distinguir pessoa, veículo, vínculo e autorização vigente | Placa encontrada não equivale a permissão; sem biometria, controle de vagas ou novos documentos pessoais por conveniência |
| [Envoy Visitors — pré-registro](https://envoy.com/features/visitor-pre-registration) | Pré-registro, preenchimento de informações existentes e visão de convidados esperados para a recepção | Reduzir redigitação e tornar eventos do dia fáceis de localizar | É referência de recepção de visitantes; não introduz controle de pedestres no nosso MVP |
| [Kisi — visitantes](https://help.kisi.io/visitor_management/) e [recursos de auditoria/relatórios](https://www.getkisi.com/pricing) | Lista registros de visitantes, auditoria de usuário e relatórios de eventos; parte da solução integra hardware | Separar tela operacional de investigação administrativa e usar filtros orientados à pergunta do gestor | Preços não foram comparados; relatórios de ocupação e presença dependem de semântica/sensores que não podemos presumir |
| [Odoo Fleet 19 — veículos](https://www.odoo.com/documentation/19.0/applications/hr/fleet/new_vehicle.html) | Cadastro central de veículo, condutor e última leitura de odômetro | Manter frota própria separada do acesso geral e dar contexto de quilometragem ao operador | Gestão de contratos, custos, manutenção e RH não faz parte do MVP |
| [Parkalot — perguntas frequentes](https://parkalot.io/faq/) e [cenário de campus](https://parkalot.io/campus-parking-lots/) | Reserva e organização de vagas, áreas para visitantes e instruções de chegada | Evidenciar estacionamento interno/externo no evento e instruções já aprovadas | Reserva de vaga, cobrança e capacidade física são problemas diferentes de registrar entrada/saída; não adotar automaticamente |

O texto do Odoo foi recuperado pela busca oficial indexada; a abertura integral
da página apresentou timeout. Não foram atribuídas ao produto funcionalidades
que não constam no material recuperado. As demais fontes também representam
somente as páginas consultadas na data, não todas as edições do produto.

## O que o nosso sistema já tem

A comparação foi confrontada com contratos e código, para não transformar
funcionalidades existentes em novas tarefas:

| Padrão observado | Evidência no nosso projeto | Classificação |
| --- | --- | --- |
| Buscar veículo/condutor e reutilizar cadastro | Issues #213/#214; `GET /access-records/entry-candidates` e seleção explícita no registro de entrada | Implementado; observar descoberta e uso no piloto |
| Atendimento consecutivo com poucos campos | Entrada geral, objetivos rápidos, tipo de veículo, detalhes adicionais e “Registrar e continuar” | Implementado; não criar outro formulário paralelo |
| Informação antecipada de evento | Autorização opcional com período, responsável, contato, estacionamento e regras de veículo | Implementado; apresentação pode ser refinada sem conceder acesso automaticamente |
| Situação atual com ação de saída | Lista de acessos em aberto e confirmação; histórico separado | Implementado; nenhum encerramento automático por permanência |
| Administração e investigação separadas | Contas, auditoria e relatórios administrativos protegidos pelo backend | Implementado na main; interface nova de perfis #530 ainda candidata |
| Frota institucional própria | Catálogos, motoristas autorizados, saída/retorno e quilometragem | Implementado; indicadores agregados adicionais continuam na #422 |
| Gráficos e relatórios úteis | Resumo diário e agregados administrativos; relatórios gerais/frota e PDF | Implementado; novas fórmulas e aceites ficam nas #422/#489/#443/#496 |

A Issue #163 é uma investigação de presença de servidores/terceirizados sem
veículo. Não é a dependência da busca veicular #213/#214 e permanece fora do
escopo atual. Vínculo cadastral ativo não autoriza entrada por si só: o servidor
revalida a seleção, a operação, o evento e o conflito de acesso aberto.

## Melhorias propostas, sem inflar o escopo

Os itens abaixo são **hipóteses de produto**, não critérios já aceitos pelo
cliente. O objetivo é aperfeiçoar o que existe antes de acrescentar módulos.

| Prioridade | Adaptação proposta | Como validar | Destino existente |
| --- | --- | --- | --- |
| P1 | Conferir se a busca por placa/nome é percebida como caminho mais rápido para recorrentes; após selecionar, mostrar confirmação curta e opção clara de trocar | Comparar digitação manual e seleção com os mesmos cenários fictícios; medir tempo, erros e ajuda necessária; nenhum registro duplicado | #162; referência #213/#214 já encerrada, sem reabertura automática |
| P1 | Exibir o contexto do evento selecionado perto da confirmação: nome, vigência, contato e estacionamento, usando os campos existentes | Operador consegue explicar por que está vinculando o evento e para onde orientar o veículo; seleção continua explícita | #162 e eventual incremento frontend separado após o login |
| P1 | Validar lista operacional por tarefa: encontrar placa, confirmar condutor e registrar uma saída; deixar edição/investigação no contexto apropriado | Concluir por toque e teclado sem alternar várias páginas; após erro preservar contexto e não repetir a mutação | #162; lista compacta e proteção contra duplicação já existem |
| P1 | Homologar relatórios a partir de perguntas: “quais movimentos?”, “quem registrou?”, “qual período?”; distinguir tabela web e folha impressa | Conferir filtros, vazio, autoria e layout representativo com Transporte/professor | #443/#496; não criar CSV/XLSX/DOCX nesta pesquisa |
| P2 | Antes de criar gráfico novo, definir pergunta, fórmula, fuso e dado de origem de duração/distância/utilização da frota | Resultado conferível por conjunto fictício, sem calcular indicadores pela página atual do histórico | #422/#489; sem ranking pessoal ou previsão de retorno |
| Futuro | Investigar pré-agendamento individual, reservas ou instruções automáticas somente se o piloto demonstrar necessidade diferente da autorização de evento | Evidência de problema recorrente, decisão de quem autoriza e análise de dados necessários | Proposta posterior, sem issue de implementação antecipada |

Não propomos novos atalhos de teclado globais, atualizações em tempo real,
painéis adicionais ou outra estrutura de menus sem medir a necessidade. Uma
única tarefa bem resolvida é mais útil à portaria do que reproduzir todas as
funções de um sistema comercial de segurança física.

## Cenários de avaliação derivados da pesquisa

Usar somente dados fictícios e registrar versão/dispositivo. Não preencher
resultados antecipadamente:

1. Veículo recorrente com dois condutores vinculados: selecionar a pessoa certa,
   sem assumir que o último condutor é quem chegou agora.
2. Primeiro acesso: seguir pelo formulário manual sem depender de pré-cadastro.
3. Seleção que ficou inativa: backend rejeita de forma segura e a interface
   preserva o trabalho para correção, sem confirmar uma entrada inexistente.
4. Entrada em evento: escolher explicitamente a autorização adequada e localizar
   responsável/estacionamento; testar também veículo incompatível e evento vencido.
5. Mesmo veículo já dentro: impedir nova entrada sem apagar o registro aberto.
6. Horário de pico fictício: registrar sequência de chegadas e saídas com
   interrupção; observar tempo, toques, erros e pedidos de ajuda.
7. Troca Porteiro/Vigilante: usar contas individuais; as tarefas operacionais
   são equivalentes e não justificam um privilégio extra para um deles.
8. Falha de rede após confirmar: consultar o estado antes de tentar novamente;
   não gerar automaticamente uma segunda operação.
9. Frota própria: selecionar motorista autorizado, registrar quilometragem e
   retorno no fluxo institucional, sem misturar com visitante.
10. Professor como Administrador: consultar relatório filtrado e auditoria,
    distinguindo dado confirmado, ausência de registros e falha de consulta.

Medir conclusão da tarefa, tempo, erros, retrabalho, consultas ao papel e ajuda
necessária. Os números do primeiro ensaio formam a baseline; não inventar meta
de “dois cliques” ou tempo máximo sem observação. A coordenação cabe ao protocolo
de piloto e às Issues #162/#443.

## Organização e próximas decisões

O trabalho de login de Raíssa (#474/#494) e a homologação do #530 têm prioridade
sobre uma nova remodelação de telas. A pesquisa serve como pauta após a entrega
atual; qualquer alteração efetiva exige issue de escopo próprio, critérios e
revisão de contrato. Ideias que dependem de regra institucional continuam
hipóteses até decisão dos responsáveis. Câmeras, LPR, pedestres, cobrança e
cancelas continuam fora do MVP, mesmo quando aparecem nos produtos consultados.
