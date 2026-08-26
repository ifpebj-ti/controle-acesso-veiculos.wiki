# Controle de Acesso de Veículos

Wiki técnica e funcional do Projeto Integrador do IFPE — Campus Belo Jardim.

O sistema tem como objetivo registrar, acompanhar e auditar a entrada, a saída
e o uso institucional de veículos. A documentação distingue requisitos
validados, decisões técnicas, implementação disponível e trabalho planejado.

## Estado atual

- Backend em ASP.NET Core e .NET 10.
- Persistência com Entity Framework Core 10 e PostgreSQL 16.
- Ambiente local com Docker Compose.
- CI de backend e frontend no GitHub Actions.
- Modelo de dados ampliado e testes de domínio integrados pelo
  [PR #27](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/27).

Consulte [Status do Projeto](Status-do-Projeto) para o detalhamento e as
pendências atuais.

## Produto e processo

- [Visão do Projeto](Visao-do-Projeto)
- [Processo Atual da Portaria](Processo-Atual-da-Portaria)
- [Ata da Reunião com o Setor de Transporte](Ata-da-Reunião-com-o-Setor-de-Transporte)
- [Requisitos e Backlog](Requisitos-e-Backlog)
- [MVP e Fluxo Digital](MVP-e-Fluxo-Digital)
- [Regras de Negócio](Regras-de-Negócio)
- [Análise de Concorrência](Analise-de-Concorrencia)

## Arquitetura e tecnologia

- [Arquitetura de Software](Arquitetura-de-Software)
- [Modelo de Dados](Modelo-de-Dados)
- [Decisão de Stack Tecnológica](Decisão-de-Stack-Tecnológica)
- [Matriz de Ferramentas Técnicas](Matriz-de-Ferramentas-Técnicas)

## Qualidade, segurança e operação

- [Estratégia de Testes](Estrategia-de-Testes)
- [Segurança e Privacidade](Seguranca-e-Privacidade)
- [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao)

Documentos planejados:

- modelagem de ameaças e guia de desenvolvimento seguro —
  [Issue #26](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/26);
- manual de uso — será criado quando os fluxos funcionais estiverem disponíveis.

## Gestão

- [Status do Projeto](Status-do-Projeto)
- [Issues](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues)
- [Pull Requests](https://github.com/ifpebj-ti/controle-acesso-veiculos/pulls)
- [Repositório](https://github.com/ifpebj-ti/controle-acesso-veiculos)

## Responsabilidades

| Integrante | Responsabilidade principal | Apoio |
|---|---|---|
| Raíssa Beatriz | Front-end e UX/UI | DevOps, infraestrutura e QA |
| José Ernandes | Back-end e banco de dados | DevOps, infraestrutura e QA |

## Regra de atualização

Toda mudança relevante deve estar vinculada a uma Issue. A documentação deve
informar se o item está implementado na `main`, em revisão ou apenas planejado.

**Última revisão:** 26 de agosto de 2026 — Issue #8.
