# 🚗 Controle de Acesso de Veículos

### 📍 Bem-vindo(a) à Wiki do Projeto Integrador — Controle de Acesso de Veículos

## Sobre o projeto

Sistema para registrar, acompanhar e auditar o acesso de veículos ao IFPE, apoiando:
- o setor de transporte,
- os porteiros,
- os guardas da instituição

na organização dos registros e na segurança do campus.

Esta wiki centraliza toda a documentação do projeto integrador: visão, requisitos, arquitetura, segurança, operação, testes e status das sprints.

> **Estado em 09/09/2026:** a base técnica, PostgreSQL, containers, CI, testes,
> autenticação, provisionamento de contas, os fluxos operacionais geral e
> institucional, suas consultas históricas, a manutenção controlada dos catálogos de frota e motoristas, a proposta de continuidade, a base de observabilidade OTLP, a proveniência verificável e os SBOMs atestados das imagens OCI estão documentados. O protótipo
> do fluxo geral de veículos está alinhado ao escopo vigente e sua interface já
> integra login, registro de entrada, acessos em aberto, saída manual e histórico
> com a API. Os catálogos ativos da frota e dos motoristas institucionais e as
> autorizações de eventos também estão integrados: Porteiro e Vigilante podem
> consultá-los, enquanto Setor de Transporte e Administrador podem manter os
> registros permitidos pela API. As utilizações de veículos institucionais também
> estão integradas: Porteiro e Vigilante registram saídas e retornos e consultam
> utilizações abertas; Setor de Transporte consulta o histórico; Administrador
> possui ambas as visões conforme a política aplicada pela API. A Visão geral
> consulta o resumo operacional por data, com totais agregados dos acessos gerais,
> da frota institucional e dos eventos, sem expor pessoas ou veículos. O
> Administrador também pesquisa, cria, desativa e reativa contas pela interface,
> conforme o contrato e a autorização da API. Na mesma área administrativa, a
> consulta somente leitura da trilha de auditoria oferece filtros por período,
> ação, entidade, registro, ator e origem, com paginação e estados distintos. A
> entrada geral também oferece um caminho consecutivo que, após o sucesso,
> reinicia o formulário e devolve o foco à placa, além do caminho que abre os
> acessos em aberto. Falhas preservam os dados para correção e não mantêm uma
> confirmação anterior. Esse incremento foi incorporado pelo PR #168. A CI executa 134 testes
> frontend e auditoria automatizada de acessibilidade nos fluxos críticos atuais.
> O aviso global distingue a integração técnica já concluída da homologação e
> da liberação para produção ainda pendentes; resíduos sem uso do scaffold
> inicial foram removidos pelo PR #170.
> A homologação com os quatro perfis e a produção continuam
> em desenvolvimento. O sistema ainda não está pronto para uso real. Consulte o
> [Status do Projeto](Status-do-Projeto) para distinguir entregas concluídas,
> hipóteses que precisam de validação e itens planejados.

---

## 👥 Equipe do projeto

| Nome | Função | Responsabilidades |
|------|--------|-------------------|
| **Raíssa Beatriz** | Front-end / UX/UI e DevOps / Infra / QA | Desenvolvimento da interface, organização da experiência do usuário, apoio na infraestrutura, automação de processos, testes e validação das entregas. |
| **José Ernandes** | Back-end / DB e DevOps / Infra / QA | Desenvolvimento da API, modelagem e integração com o banco de dados, apoio na infraestrutura, automação de processos, testes e validação das entregas. |

---

## 📄 Documentação

### Projeto

- [Visão do Projeto](Visao-do-Projeto)
- [Processo Atual da Portaria](Processo-Atual-da-Portaria)
- [Ata da Reunião com o Setor de Transporte](Ata-da-Reunião-com-o-Setor-de-Transporte)
- [Status do Projeto](Status-do-Projeto)
- [Requisitos e Backlog](Requisitos-e-Backlog)
- [MVP e Fluxo Digital](MVP-e-Fluxo-Digital)
- [Regras de Negócio](Regras-de-Negócio)
- [Instruções compartilhadas para agentes](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/AGENTS.md)
- [Instruções de frontend, UX e acessibilidade](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/src/frontend/AGENTS.md)


### Produto

- [Análise de Concorrência](Analise-de-Concorrencia)

### Arquitetura

- [Arquitetura de Software — arc42](Arquitetura-de-Software)
- [Modelo de Dados](Modelo-de-Dados)
- [Decisão de Stack Tecnológica](Decisão-de-Stack-Tecnológica)
- [Matriz de Ferramentas Técnicas](Matriz-de-Ferramentas-Técnicas)

### Segurança

- [Modelagem de Ameaças](Modelagem-de-Ameacas)
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro)
- [Segurança e Privacidade](Seguranca-e-Privacidade)

### Operação

- [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao)
- [Manual de Uso — produto em construção](Manual-de-Uso)
- [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade)
- [Observabilidade](Observabilidade)

### Qualidade

- [Estratégia de Testes](Estrategia-de-Testes)
