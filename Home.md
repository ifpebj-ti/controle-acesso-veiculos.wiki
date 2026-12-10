# Controle de Acesso de Veículos

Projeto Integrador de Práticas Reais de Software e Segurança do **IFPE — Campus
Belo Jardim**. O DAT registra entradas e saídas gerais e acompanha a frota
institucional, os motoristas autorizados e os acessos vinculados a eventos.
A equipe continua desenvolvendo e validando o sistema após a entrega da disciplina.

[Homologação HTTPS](https://dat.ernandescosta.me/login) ·
[Manual de Uso](Manual-de-Uso) ·
[Estado do Projeto](Status-do-Projeto) ·
[Evidências da Unidade 2](Evidencias-da-Unidade-2)

## Sobre o projeto

Na portaria, os registros de veículos eram preenchidos em papel. Em cada troca
de turno, Porteiro e Vigilante repassavam os acessos em andamento. O Setor de
Transporte recebia as folhas para conferência e consulta. O fluxo digital preserva
os horários, a autoria e o histórico de entrada e saída. A
[análise do processo manual](Processo-Atual-da-Portaria) e a
[ata da reunião com Transporte](Ata-da-Reunião-com-o-Setor-de-Transporte)
documentam o ponto de partida.

| Perfil | Uso no fluxo |
| --- | --- |
| Porteiro | Registra entradas e saídas, encontra acessos abertos e consulta o histórico. |
| Vigilante | Assume as tarefas operacionais de portaria durante o turno. |
| Setor de Transporte | Consulta e encerra acessos gerais, acompanha a operação e gerencia os cadastros e relatórios de negócio. |
| Administrador | Atua nos fluxos de negócio e administra contas, perfis e credenciais. |

A entrada Google exige pré-autorização na aplicação. O Administrador dispõe de
acesso local separado. Para testar, siga o [manual](Manual-de-Uso) e use dados
fictícios na homologação. Consulte a [matriz de permissões](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/transport-authorization-matrix.md).

## Equipe do projeto

| Integrante | Responsabilidade principal |
| --- | --- |
| [Raíssa Beatriz Marinho dos Santos](https://github.com/Raissa-Beatriz) | Frontend, experiência de uso, interface e acessibilidade. |
| [José Ernandes Gonçalves Costa](https://github.com/ErnandesCosta) | Backend, API, modelagem e persistência do banco de dados. |

DevOps, infraestrutura, testes e homologação são responsabilidades compartilhadas.
O cliente inicial é Eurico Lopes, do Setor de Transporte.

## Apresentação e continuidade

- A main `b0e96a1` inclui a referência de recuperação do banco (#929) e novos
  testes do cadastro de condutores (#930), incorporados após a tag.
  Também foram incorporados a validação da restauração (#933), os testes
  de relatórios (#934) e a atualização das imagens no README (#936).
- A main `f388317` incorpora a [correção de segurança do .NET](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/952)
  e os [badges do README](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/947). A v0.7.3 está em revisão.
- A release [v0.7.2](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.7.2), fonte `29043cf`, inclui as correções de imagem
  backend (#923), acessos em aberto (#915) e frota (#918 e #920). As
  imagens para AMD64 e ARM64 foram conferidas no registro. A última
  implantação identificada na VM é a **v0.6.1**. Veja o
  [Estado do Projeto](Status-do-Projeto).
- A Segunda Unidade está em **80,0% na régua interna de 35 critérios**. O
  [índice acadêmico](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/academic-delivery-index.md)
  organiza materiais das duas unidades e evidências para a apresentação.

## Encontre a documentação

| Quero... | Onde consultar |
| --- | --- |
| Entender o piloto e os fluxos | [Visão do projeto](Visao-do-Projeto), [MVP](MVP-e-Fluxo-Digital), [regras de negócio](Regras-de-Negócio) |
| Acompanhar decisões e entregas | [Backlog](Requisitos-e-Backlog), [issues abertas](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues) |
| Conferir a entrega acadêmica | [Evidências da Unidade 2](Evidencias-da-Unidade-2) |
| Entender o código e os dados | [Arquitetura](Arquitetura-de-Software), [modelo de dados](Modelo-de-Dados), [índice versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/README.md) |
| Operar ou recuperar a aplicação | [Deploy e operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao), [backup e continuidade](Retencao-Backup-e-Continuidade), [observabilidade](Observabilidade) |
| Conferir segurança e testes | [Segurança e privacidade](Seguranca-e-Privacidade), [ameaças](Modelagem-de-Ameaças), [estratégia de testes](Estrategia-de-Testes) |
| Consultar análise de produto | [Análise de concorrência](Analise-de-Concorrencia), [referências e melhorias](Referencias-de-Produto-e-Melhorias) |
| Consultar decisões antigas | [Histórico da Home](Historico-da-Pagina-Inicial-ate-2026-11-30), [histórico do status](Historico-do-Status-ate-2026-11-30) |
