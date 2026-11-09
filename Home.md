# 🚗 Controle de Acesso de Veículos

### 📍 Bem-vindo(a) à Wiki do Projeto Integrador — Controle de Acesso de Veículos

## Sobre o projeto

Sistema para registrar, acompanhar e auditar o acesso de veículos ao IFPE, apoiando:

- o setor de transporte,
- os porteiros,
- os guardas da instituição

na organização dos registros e na segurança do campus.

Esta wiki centraliza toda a documentação do projeto integrador: visão, requisitos, arquitetura, segurança, operação, testes e status das sprints.

> **Estado de referência em 08/11/2026:** a `main` é `202a913`, após
> #599, #595/#635/#532/#512/#517 e #627/#568/#629, preservando #621/#625 e
> #619/#608/#616/#614. Tela cheia ainda não está no frontend hospedado.
> A seleção explícita de conta Google está na main;
> a promoção foi explícita, não automática pelo merge. A release publicada permanece
> `0.4.0`; hospedagem conhecida: frontend candidato `7dd02a6` (#568 sobre 83492f7) e backend
> candidato `5fa21bb` (promoção #628 verificada), com Google habilitado e banco preservado.
>
> A auditoria executou 631 testes do frontend e 381 do backend candidato.
> Doze de treze consultas reais passaram nos schemas; a lista de usuários
> falhou por incompatibilidade tratada no #530 e depois instalada na composição 83492f7.
> Essa incompatibilidade e sua classificação motivaram a #603; o complemento abaixo registra a correção instalada.
> Seis consultas estavam vazias, portanto não comprovam itens populados.
>
> José relatou entrada Google como Porteiro, continuidade em recargas e entrada
> administrativa pela interface. Negação real de outra identidade, troca de
> conta e homologação completa dos quatro perfis continuam pendentes.
> Exportações PDF passaram nas verificações HTTP/formato; aparência não foi
> revisada nessa auditoria. O ensaio de restauração no mesmo host não equivale
> a backup externo ou RTO institucional.
>
> A organização #605 classificou as 39 issues e os 17 PRs da fotografia em
> [MVP veicular](https://github.com/ifpebj-ti/controle-acesso-veiculos/milestone/1),
> [Unidade 2](https://github.com/ifpebj-ti/controle-acesso-veiculos/milestone/2) e
> [evoluções futuras](https://github.com/ifpebj-ti/controle-acesso-veiculos/milestone/3).
> A tarefa de organização não foi contada no inventário inicial. Não houve
> encerramento fictício, merge ou deploy por organização.
>
> Atualização de candidatos: o backend #607/1751960 implementa solicitação e
> revisão de correções, com 431 testes completos aprovados. Ainda não está na
> main ou na VM; exige interface compatível. O #609 preserva a autoria da saída
> nesse candidato. Na composição #530/#608 foi reproduzido cancelamento de
> mutação sem bloqueio de nova tentativa; correção e integração seguem pendentes.
> O ajuste visual #596/97bf735 foi revisado no código, sem novo aceite visual.
>
> **Atualização de 04/11:** os quatro perfis fictícios dos professores passaram
> em login, resumo, CSRF/renovação e logout na API HTTPS. Cookies Secure/HttpOnly
> preservados; operadores negados em `/users`, Administrador permitido. José
> relatou entrada do Porteiro pela tela. Três contas operacionais sintéticas
> possuem exceção local temporária até 00h de 05/11 (Brasília); contas reais
> continuam Google. Credenciais permanecem privadas. Runtime 10.0.14, Trivy sem
> HIGH/CRITICAL e SBOM SPDX gerado. A avaliação é controlada, não produção.
>
> #530/da663dc corrigiu o cancelamento incerto com 78 testes focados na revisão
> local com #608; a composição completa 83492f7 passou em 735 testes e foi instalada. #613 é a interface candidata de revisão
> de correções, dependente do backend #607 e de ensaio integrado. José confirmou
> lista/Nova conta/Alterar perfil após atualizar a tela. Consulte o status.
>
> [Perguntas e decisões pendentes](Pendencias-e-Decisoes-2026-11-03) ·
> [Status detalhado](Status-do-Projeto). O #585 continua somente ensaio, sem merge.

## 👥 Equipe do projeto

| Nome               | Função                                  | Responsabilidades                                                                                                                                      |
| ------------------ | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Raíssa Beatriz** | Front-end / UX/UI e DevOps / Infra / QA | Desenvolvimento da interface, organização da experiência do usuário, apoio na infraestrutura, automação de processos, testes e validação das entregas. |
| **José Ernandes**  | Back-end / DB e DevOps / Infra / QA     | Desenvolvimento da API, modelagem e integração com o banco de dados, apoio na infraestrutura, automação de processos, testes e validação das entregas. |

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

### Sincronização após merges de 04/11/2026 — #617

José incorporou #616 e #614. A main c620c88 agora inclui o runtime 10.0.14 e a
exceção temporária das contas sintéticas. O site já usava esses incrementos no
candidato backend 04d102b; o merge não provocou nova implantação. Frontend 83492f7,
release v0.4.0 e banco preservados. O prazo operacional sintético permanece 00h de
05/11 em Brasília; usuários reais continuam Google. Demais PRs de frontend seguem
seus próprios critérios, sem homologação institucional inferida.

### Balanço e preparação para avaliação — 04/11/2026, #618

O ensaio HTTPS dos quatro perfis passou em 111/111 verificações e foi repetido
com o mesmo resultado após a limpeza autorizada. Foram removidos dois acessos
fictícios e os cadastros operacionais correspondentes sem referências. As 12
contas e toda a auditoria anterior foram preservadas, com novos eventos de
manutenção. Backup restrito restaurado e limpeza ensaiada em banco temporário
antes da execução; isso não equivale a backup externo gerenciado.

O #608 foi incorporado por José; o merge não alterou as imagens hospedadas.
O #607/c13155d passou em 448 testes com PostgreSQL isolado após sincronizar main,
mas continua candidato sem a integração observada da interface #613.
O [relatório proposto no #619](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/619)
identifica versões, matriz e limites. Não houve novo teste Google com titular
ou avaliação humana completa de UI/acessibilidade neste ciclo. Para futuros
professores, usar Google exato previamente autorizado; exceção sintética atual
sem prorrogação, até 00h de 05/11 em Brasília.

### Revisão e nova janela de avaliação — 06/11/2026, #623/#624

#621/dc3dc0d foi revisado independentemente: 637 testes/58 arquivos, lint/build
passaram. O controle de fullscreen é candidato, não botão já instalado no site;
#622 é convite opcional separado. #530/9a037c2 atualizou a base e os checks de
Python sem desativá-los; continua draft por tarefas humanas de contas.

A nova solicitação explícita do professor foi atendida pela #623: três contas
operacionais sintéticas existentes reaproveitadas até **12/11 às 23h59 em Brasília**,
sem alterar imagens, banco ou allowlist. Administrador local preservado e Google
permanece o fluxo de usuários reais. Nova verificação HTTPS passou 111/111 casos.
O prazo antigo expirou normalmente; esta não é uma renovação automática.

O [PR #625](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/625) propõe
atualizar a régua funcional de 14 capacidades para 11,5/14 (82% ±8 pontos): só o
papel passou de zero para parcial por domínio/aplicação candidatos. A Unidade 2
mantém 11/17 (65% ±5), faltando critérios de medição/operação. Nada disso equivale
a nota garantida, segurança absoluta ou liberação institucional.

### Candidato integrado do histórico — 06/11/2026, #566/#568

O frontend hospedado foi atualizado explicitamente para 7dd02a6, acrescentando
#568/b40d2ed à base 83492f7. Backend 04d102b e banco preservados; não houve merge
do PR ou nova release. Passaram 739 testes, lint/build, integridade da imagem,
Trivy sem HIGH/CRITICAL, SBOM e 111 verificações HTTPS após a troca.

A massa autorizada QA #566 possui 26 registros fictícios encerrados, nove
categorias e duas páginas. Ensaio dos serviços/hook/componente com API real
conferiu contagens, filtros, página/categoria, vazio e até três contagens paralelas;
a indisponibilidade foi provocada somente no transporte do cliente. A tarefa
completa no navegador autenticado e os ensaios de dispositivo continuam com
Raíssa. #568 permanece draft/Refs #566. A branch de composição não é atalho de
incorporação. Fontes e limites estão no
[comentário de entrega](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/568#issuecomment-6696659969).

### Complemento de revisão e segurança — 07/11/2026

O frontend registrou a tarefa autenticada do histórico no candidato 7dd02a6:
26 registros QA, paginação 25/1, contagens 3/2, vazio, indisponibilidade controlada
e recuperação. O #568/b40d2ed passou para ready / Closes #566; os relatos de
tablet/Narrador continuam atribuídos ao cenário local anterior. O texto de entrega
de 06/11 acima registra o estado anterior ao complemento. Não houve novo merge
ou aceite institucional.

O PR #627 corrige APT/libapt para o USN-8996-1, sem relaxar o scanner. A imagem
AMD64 completa e o runtime ARM64 passaram no scan local, com versões corrigidas.
O artefato local associado à última implantação backend 04d102b recebeu dois
achados HIGH em um novo scan; isso não é consulta atual da VM. A promoção e a
verificação operacional estão na #628, sem deploy implícito. Fontes, limites e
estado do projeto estão no [Status do Projeto](Status-do-Projeto).

O #627/89490ad terminou os 19 check-runs sem falha e está ready / Closes #626.
Na #628, a imagem de promoção 5fa21bb foi construída preservando toda a árvore
backend da referência 04d102b, com dependências declaradas equivalentes, scan,
SBOM e nove verificações locais aprovadas. Não houve merge nem deploy.
Inventário atual, backup, rollback e conferência da configuração da VM continuam
necessários antes da promoção. A branch de ensaio não substitui os PRs originais.

### Merges e sincronização — 08/11/2026

José incorporou #627 e #568, encerrando #626 e #566; main c3c6e52.
A correção de pacotes agora está na fonte oficial, sem deploy automático.
O #629 foi sincronizado por merge normal no SHA e9a7748, preservando a feature
de tela cheia aprovada em aaaf490. Passaram 674 testes locais, lint/build,
Prettier e diff check; os scans do novo SHA são acompanhados no próprio PR.
Não houve nova validação física ou implantação. A #628 mantém a promoção
do backend e a nova conferência do servidor pendentes.

### Complemento após o merge #629 — 08/11/2026

Main 58670be contém o convite/atalho de tela cheia; o frontend hospedado
identificado anteriormente continua 7dd02a6, sem essa promoção. Cinco recortes
de testes/documentação estão prontos para revisão (#595, #635, #532, #512,
#517); as operações e homologações correspondentes continuam pendentes.
CodeQL já fornece SAST, enquanto o ZAP executa baseline DAST passivo.

A autorização Oracle foi renovada, mas a conexão ao Bastion expirou antes do
SSH: nenhum deploy ou novo inventário da VM ocorreu. O acesso temporário
adicionado foi retirado. A promoção de segurança permanece na #628.
Consulte [Status do Projeto](Status-do-Projeto) para fontes e limites.

### Continuidade após os cinco merges — 08/11/2026

José incorporou #595, #635, #532, #512 e #517; main 5db1022. O mapa de
[SAST/DAST e componentes](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/security-analysis.md)
agora está na fonte oficial. Propostas e roteiros não significam TLS renovado,
ferramenta instalada ou homologação concluída.

Os candidatos #607 e #611 foram atualizados e passaram, respectivamente, 449 e
467 testes backend. A composição local #607/#613 passou 714 testes frontend e
13 verificações de interface com API/PostgreSQL reais e descartáveis. Isso
não é novo deploy ou aceite humano. #599 foi sincronizado e teve 415 testes
aprovados; o recorte técnico é #636 e a observação real continua na #593.
Consulte [Status do Projeto](Status-do-Projeto) para fontes e pendências.

### Hospedagem verificada — 08/11/2026, 22h45 de Brasília

A atualização de segurança #628 foi concluída: backend 5fa21bb, frontend
7dd02a6 e PostgreSQL preservados. Nova varredura sem HIGH/CRITICAL, backup
restaurado em banco temporário e 111/111 verificações HTTPS aprovadas. Nenhuma
migration ou registro operacional foi alterado pelo rollout. O erro do túnel
anterior foi identificado e corrigido para a porta SSH dos metadados Oracle.

A evidência e a atualização das matrizes estão no
[PR #637](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/637).
#613/3a5b00f recebeu revisão independente, mas sua interface continua candidata.
O site não recebeu revisão de correções nem papel. Backup externo, TLS operado,
observabilidade, carga e aceite institucional continuam separados.
