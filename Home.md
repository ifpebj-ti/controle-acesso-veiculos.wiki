# 🚗 Controle de Acesso de Veículos

### 📍 Bem-vindo(a) à Wiki do Projeto Integrador — Controle de Acesso de Veículos

## Sobre o projeto

Sistema para registrar, acompanhar e auditar o acesso de veículos ao IFPE, apoiando:

- o setor de transporte,
- os porteiros,
- os guardas da instituição

na organização dos registros e na segurança do campus.

Esta wiki centraliza toda a documentação do projeto integrador: visão, requisitos, arquitetura, segurança, operação, testes e status das sprints.

> **Estado de referência em 02/11/2026:** a `main` auditada é `34ab8a1`, com os
> PRs #590, #589 e #584 incorporados após #571/#577/#580. Código incorporado, candidato de ensaio e
> hospedagem são estados distintos; merge e checks não atualizam a VM automaticamente.
>
> O candidato integrado [#585](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/585)
> está em `d5a7ba5`, com #474/#494/#567 e a correção de retorno do navegador #592,
> além dos ajustes de infraestrutura #589/#590. Seu frontend foi implantado em
> HTTPS; o backend agora é o candidato `0ca897d` do #599, com o banco preservado. O #585 continua
> draft e não deve receber merge como atalho para os PRs originais.
> Não inclui a prateleira do histórico #568 nem a alteração de perfis #530.
>
> A release estável publicada continua `0.4.0`; a hospedagem agora executa o
> candidato, com Google habilitado e identidades consentidas pré-autorizadas.
> O titular relatou sucesso como Porteiro no primeiro candidato; a vinculação
> externa foi confirmada pela API. No novo frontend, relatou entrada Google,
> continuidade em várias recargas e recuperação por novo login após recargas
> forçadas. Isso não conclui a investigação da saída de sessão nem os demais
> ensaios de dispositivos e autorização. Um snapshot local foi restaurado em banco
> temporário; isso não comprova backup externo ou RTO institucional.
>
> A triagem do backlog separou prioridades, dependências e validações pendentes.
> Quantidade de issues encerradas não mede conclusão do produto. A homologação
> completa do Google, backup externo, piloto observado e produção institucional
> permanecem pendentes. Recargas e recuperação de sessão estão na #591.
> [Status detalhado](Status-do-Projeto) · [Auditoria das 21 páginas](Auditoria-da-Wiki-2026-10-31).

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
- [Referências de produtos e melhorias aplicáveis — pesquisa de 31/10/2026](Referencias-de-Produto-e-Melhorias)

### Arquitetura

- [Arquitetura de Software — arc42](Arquitetura-de-Software)
- [Modelo de Dados](Modelo-de-Dados)
- [Decisão de Stack Tecnológica](Decisão-de-Stack-Tecnológica)
- [Matriz de Ferramentas Técnicas](Matriz-de-Ferramentas-Técnicas)

### Segurança

- [Modelagem de Ameaças](Modelagem-de-Ameaças)
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro)
- [Segurança e Privacidade](Seguranca-e-Privacidade)

### Operação

- [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao)
- [Manual de Uso — produto em construção](Manual-de-Uso)
- [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade)
- [Observabilidade](Observabilidade)

### Qualidade

- [Progresso por área e pendências — 01/11/2026](Progresso-por-Area-2026-11-01)
- [Estratégia de Testes](Estrategia-de-Testes)
- [Auditoria das páginas da Wiki e fontes verificadas](Auditoria-da-Wiki-2026-10-31)
- [Piloto operacional acompanhado — runbook versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/guided-operational-pilot.md)

### Incorporações de 02/11/2026 — #571/#577/#580

O patch do relatório de testes TRX, o roteiro atualizado de preparação e
recuperação isolada da homologação e a revisão do backlog estão na main `e0156b1`.
Consulte a [evidência de preparação](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/e0156b143f88ff05dc975571a13036f6806ddd9d/docs/validation/google-candidate-preflight-2026-11-02.md),
a [triagem do backlog](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/e0156b143f88ff05dc975571a13036f6806ddd9d/docs/development/backlog-review-2026-11-02.md)
e o [estado dos candidatos](Status-do-Projeto#fotografia-atual--02112026).
Sincronização #582: somente documentação, sem alteração de código, conta ou implantação.

### Incorporações de 01/11/2026

Os PRs #547, #551 e #552 estão na main: matrizes e resumo recentes, índice
documental e STRIDE 3.9. A ameaça TM-24 agora está associada ao navegador no
Threat Dragon, sem mudança de pontuação ou declaração de teste real de tablet.
Consulte o [índice documental](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/README.md)
e o [resumo das entregas](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/weekly-review-2026-10-31.md).
Login #474/#494 e perfis #530 continuam candidatos; nenhuma imagem nova foi
implantada nesta sincronização. Rastreabilidade: #553.

### Revisão documental e pesquisa de produto — 31/10/2026

A revisão #545 corrigiu 19 das 21 páginas existentes; a ata e o processo manual
foram preservados como registros históricos. O estado atual está no
[Status do Projeto](Status-do-Projeto), e a evidência da revisão está na
[auditoria](Auditoria-da-Wiki-2026-10-31).

A pesquisa #548 compara seis referências: Senior Ronda, iDSecure, Envoy, Kisi,
Odoo Fleet e Parkalot. A [matriz de melhorias](Referencias-de-Produto-e-Melhorias)
separa funções existentes de hipóteses a validar. Ela não cria requisitos
institucionais, novo módulo de pedestres ou autorização de acesso automático.

O menu lateral foi organizado por produto, arquitetura, segurança, operação e
levantamento histórico. Os incrementos abaixo permanecem como histórico datado;
não substituem o estado vigente nem indicam que uma nova imagem foi implantada.

### Histórico — incrementos de 30/10/2026

Os PRs #531, #533 e #535 removeram a demonstração sem uso do frontend, prepararam
a configuração opcional Google por arquivo e alinharam a contingência aos quatro
perfis. O cliente OAuth foi cadastrado; login real, frontend candidato e promoção
da próxima imagem continuam pendentes. A VM permanece na release `0.4.0`.
Consulte [Status do Projeto](Status-do-Projeto#atualização-de-30102026--prs-531-533-e-535).
Rastreabilidade: Issue #536; nenhum aceite institucional novo foi declarado.
