# Histórico da página inicial até 30/11/2026

[Voltar ao início](Home) · [Estado atual](Status-do-Projeto)

# 🚗 Controle de Acesso de Veículos

### Login e rodapé incorporados

A main ae72a85 reúne o rodapé com versão de build (#783), o layout de
login (#784) e o foco após erro no retorno Google (#787). A composição local
passou em 113 testes focados e no build. A homologação consultada ainda servia
o frontend da 0.5.0, e a release publicada mais recente era a 0.5.1.

### Release publicada em 30/11/2026

A [0.5.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.5.1)
foi publicada a partir de `b97a801`. Os manifests do frontend/backend no GHCR
foram conferidos em AMD64 e ARM64. A conferência pública da homologação ainda
identificou o frontend da 0.5.0 com login e readiness disponíveis.

A main `4f2a75b` inclui mudanças posteriores, entre elas o backend da revisão de
correções (#607) e a configuração inicial de observabilidade (#508). A revisão
precisa da interface #613, validação integrada e plano de migrations.
A observabilidade ainda exige provisionamento e validação na OCI.

O #811 incorporou os testes unitários da revisão de correções na main `056f5aa`.
O código incorporado é idêntico ao candidato `549e8cf`, aprovado na CI Linux
com 825 testes. A medição isolada de Application obteve 91,82% de linhas e
90,70% de ramificações. [Evidência do PR](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/46475601965).

O #809 atualizou a [instalação da 0.5.1](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/README.md#imagens-versionadas) e corrigiu o changelog na main b337069. O reteste público ainda encontrou o frontend da 0.5.0, com login e readiness HTTP 200.

### Incorporação posterior em 30/11/2026

Os PRs #805 e #802 entraram na main `b97a801`. A tag `v0.5.1` aponta para
essa fonte. A [esteira da tag](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/46460939802)
registra a verificação e a publicação das imagens. A última conferência pública
ainda encontrou o frontend da 0.5.0. A promoção à VM tem validação e evidência
próprias.

O PR #803 incorporou a [revisão de arquitetura e o roteiro de homologação](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/architecture-and-homologation-2026-11-30.md) na main 0b4c6ac.

### Situação em 30/11/2026

Main de referência: `bdb62a14`. Os PRs #774, #792, #794 e #776 foram incorporados:
política de referência consistente, atualização da imagem base Nginx, automação
dos badges e atualização da documentação de entrega. Os badges consultados
mostraram 96,7% de linhas e 87,2% de ramificações na medição automatizada do
backend. Consulte a [metodologia no repositório](https://github.com/ifpebj-ti/controle-acesso-veiculos#readme).

A homologação pública respondeu com TLS válido, disponibilidade da API,
provedor Google habilitado e o bundle conhecido da 0.5.0. A proposta 0.5.1
segue em [#802](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/802).
A publicação das imagens e a promoção à VM exigem evidências próprias.

> **Estado confirmado em 18/11/2026 — após #764/#767.** Main `a4ffcc5`.
> Release [v0.5.0](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.5.0)
> publicada e instalada na homologação, fonte `eaccd72`, frontend/backend GHCR
> fixados por digest, AMD64 e 23 migrations. O pipeline de publicação passou
> para AMD64/ARM64. Proveniência assinada e quatro SBOMs conferidos.
> Backup restaurado em banco separado, SQL ensaiado duas vezes e rollback
> preparado. Dados, PostgreSQL, Google e chaveiro preservados. Passaram 46
> verificações HTTPS da API e o roteiro HTTP de redirect, frames e cache.
> O Bastion temporário foi encerrado; a exceção local fictícia expirada não foi
> reaberta. Login Google pelo titular após esta promoção permanece confirmação
> separada; não houve novo tablet, Narrador, carga ou aceite institucional.
> Evidência documental no [registro incorporado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/release-050-rollout-2026-11-18.md),
> após #764/#767. Rótulos internos das imagens: #761; padrão automático das
> notas: #763. Interface de papel, revisão de correções e PDF Google pendentes.
> Consultar [Status do Projeto](Status-do-Projeto).

## Reteste de borda e continuidade — 18/11/2026, 13h23 BRT

A aplicação permanece na release 0.5.0/eaccd72, com os mesmos containers e 23
migrations. Somente Referrer-Policy do Caddy foi alinhada a no-referrer. Backup,
comparação estrutural, validação pelo Caddy instalado e reteste público passaram:
redirect relativo, DENY único, cache e política de referência única. Providers
continua googleEnabled=true; isso não é nova autenticação do titular. Acesso
administrativo temporário encerrado. Evidência candidata no
[PR #774](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/774), sem afirmar
incorporação à main ou aceite do professor.

#769 e #770 estão ready com 20 e 18 checks aprovados nos heads 225c5e4/6213f87.
Ordem: #769, atualizar a base do #770 por merge regular, #770. #773 trata caminhos
controlados de fixtures (15 testes Windows), sem remover catches; o efeito em
Code Quality depende de análise da main incorporada. #776 reconcilia o balanço
acadêmico: 8 critérios atendidos, 8 parciais e 1 pendente, aproximadamente 71% ±5
pontos na régua 1/0,5/0. As novas propostas permanecem identificadas como PRs.

Raíssa relatou tablet físico no #613/d18ebe3, Galaxy Tab S10 FE Plus/Chrome,
com respostas simuladas locais e seis etapas aprovadas. Esse relato não prova
API/HTTPS. A integração #607/#613 continua pendente; preservar autor e snapshot
sem pedir repetição automática. CAV-04/05/06 (#727), demais pendências de relatório,
carga OCI, observabilidade, gestão protegida dos containers e recuperação externa
continuam necessários. O relatório não está integralmente encerrado.

### Complemento de dependências — 18/11/2026

O npm audit independente confirmou 12 HIGH derivados de um único advisory de
picomatch 4.0.7 na cadeia de ferramentas. O audit omit=dev retornou zero.
O frontend final usa Nginx/dist; o risco do build continua na [#765](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/765).
O [advisory oficial](https://github.com/advisories/GHSA-fc5q-39xc-vjpf) ainda
não indicava versão corrigida na consulta. Não foi aplicado downgrade, fork
ou bypass. A consulta ao Dependabot continuou com zero alertas abertos;
isso não invalida o resultado diferente do audit de ferramentas.

### Fotografia histórica — 15/11/2026

> **Estado conferido em 15/11/2026 — após merge #721.** Main `b2b922b`.
> Homologação com frontend candidato `67ad6b8` e backend `f7ee701`, preservado.
> A composição inclui #672/#702/#704/#705/#716/#717/#719 para ensaio integrado.
> Passaram 966 testes frontend, lint/build e a matriz CI Containers AMD64/ARM64,
> incluindo smoke e baseline ZAP. Nove consultas autenticadas HTTPS passaram após
> a promoção. Os ensaios humanos anteriores mantêm seus autores e snapshots.
> Google habilitado, 22 migrations, backup restaurado em banco separado e rollback
> preparado. Uma conta fictícia de Transporte tem janela local até 15/11 às 03h01
> em Brasília, com sete verificações reais da API. Credenciais ficam fora da Wiki.
> A release publicada é `0.4.0`; `0.5.0` permanece draft nas #686/#713.
> O backend de papel #611/c08aff9 acrescenta persistência/API em candidato, com
> 607 testes e cobertura de linhas de 93,60%. Interface #712 e implantação pendentes.
> A revisão de segurança preparou #722 (gate com ensaios reais) e #725
> (redirects, frames e cache no Nginx). A configuração obrigatória do gate e
> a promoção da correção de borda continuam em acompanhamento. O balanço #729
> relaciona os 28 achados e as listas dos professores.
> Consultar [Status do Projeto](Status-do-Projeto) para critérios e dependências.

A main já contém a separação Google/Administrador (#474) e a gestão de perfis
(#530). Retorno por perfil (#567), BFCache (#592) e apresentação mobile/desktop
(#494/#596) também foram incorporados por José. A promoção explícita de 14/11 instalou a composição identificada acima. O histórico
abaixo mantém as fotografias das respectivas datas.

> **Atualização de 11/11/2026 — #677:** backend `812b71e` promovido e runtime
> 10.0.15 conferido na VM; frontend `7dd02a6` e banco preservados. Passaram
> 162/162 verificações HTTPS nos três perfis locais disponíveis, com backup
> restaurado em banco temporário e acesso administrativo temporário encerrado.
> A main inclui #682/#683; Code Quality passou de dois warnings e nove notes
> para nove notes, classificação compatível com Good pela métrica oficial.
> Release estável ainda `0.4.0`; `0.5.0` está apenas em draft na #686.
> Detalhes e limites no [Status do Projeto](Status-do-Projeto).

> **Atualização de 10/11/2026 — #671:** main `dc8a91e`, após #639/#640/#641/#642/#659/#660.
> A hospedagem permanece frontend `7dd02a6` / backend `2689402`; merge não faz deploy
> automático. Correções instaladas, novos candidatos e o balanço para 11/11 estão
> separados no [Status do Projeto](Status-do-Projeto). #664 e #666 estão em revisão;
> #668 é backend candidato de recuperação Local, dependente da interface #669.
> Não houve novo aceite institucional nem encerramento integral do relatório externo.

### 📍 Bem-vindo(a) à Wiki do Projeto Integrador — Controle de Acesso de Veículos

## Sobre o projeto

Sistema para registrar, acompanhar e auditar o acesso de veículos ao IFPE, apoiando:

- o setor de transporte,
- os porteiros,
- os guardas da instituição

na organização dos registros e na segurança do campus.

Esta wiki centraliza toda a documentação do projeto integrador: visão, requisitos, arquitetura, segurança, operação, testes e status das sprints.

> **Fotografia histórica de 10/11/2026:** a main `2689402` incorpora as correções de sessão,
> identidade histórica, filtros, datas e cache (#653/#654/#648/#651/#655).
> O backend dessa fonte foi instalado e conferido na homologação pela #657:
> **162/162 verificações HTTPS aprovadas** nos três perfis locais disponíveis.
> O frontend permanece `7dd02a6`; banco, configuração Google, segredos e chaveiro
> foram preservados. A conta fictícia de Porteiro já estava indisponível antes
> do deploy e não foi alterada. José relatou login Google autorizado e
> continuidade como Porteiro após recarga; é relato do titular, sem observação
> independente do agente ou novo teste de tablet.
>
> Backup foi restaurado em banco temporário isolado no mesmo host, com rollback
> preparado. Isso não comprova backup externo, recuperação institucional ou
> aprovação de produção. O candidato de validação de texto #659 ainda não está
> incorporado nem instalado. Consulte o [Status do Projeto](Status-do-Projeto).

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
e o [estado dos candidatos](Historico-do-Status-ate-2026-11-30#fotografia-atual--02112026).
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
Consulte [Status do Projeto](Historico-do-Status-ate-2026-11-30#atualização-de-30102026--prs-531-533-e-535).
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

### Governança e segurança após os merges — 15/11/2026

Main `2fe61b1` incorpora #722/#725/#729. O gate agora é obrigatório no fluxo
normal, com branch atualizada e revisão preservada; a exceção administrativa
anterior continua explícita. O Nginx corrigido aguarda promoção e reteste do
site na #686. O mapa atualizado das solicitações e CAV-01 a CAV-28 está em
[balanço de entregas e segurança](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/2fe61b1/docs/validation/professor-delivery-security-status-2026-11-15.md).
Projects #43 mantém histórico e privacidade, com visões filtradas para trabalho
ativo. #731 trata três imports de manutenção; não declara nota nova da main.
A hospedagem identificada permanece `67ad6b8`/`f7ee701`. Consulte
[Status do Projeto](Status-do-Projeto) para limites e próximos passos. Refs #732.

### Continuidade de revisão — 15/11/2026

Main `8e6b070` incorpora #731/#733. A consulta atual de Code Quality não apresenta
mais os três notes de manutenção; nove de Reliability permanecem. #672/e7b25c2
recebeu sincronização regular e 68 testes focados, lint/build independentes.
#704/#705 mantêm aceite de Transporte pendente; a espera por CodeQL no filho
empilhado foi diagnosticada na #734/#735, sem retirar o scanner. Nenhum novo
deploy foi feito. Fontes, limites e autoria em [Status do Projeto](Status-do-Projeto).
Refs #734.

### Backend e tooling preparados — 15/11/2026

Main `5056dde` incorpora #735/#672. #704/#705 foram sincronizados por Raíssa;
a revisão independente do filho passou 99 testes. A aceitação autenticada de
Transporte continua pendente. #515 está ready no recorte técnico #736, sem
encerrar a carga OCI #502. Backend de papel #611/a296427 passou 607 testes;
o aceite técnico #737 não substitui UI #712 nem exercício #100. Sem mudança
na VM. Consulte [Status do Projeto](Status-do-Projeto). Refs #736/#737.

### Ensaio de Transporte preparado — 16/11/2026

Main `0253de8` incorpora o tooling k6 #515; carga permanece parcial e OCI segue
na #502. A VM foi identificada diretamente como frontend `67ad6b8`/backend
`f7ee701`, com #704/#705 na composição e 22 migrations. Foi reaberta a janela
autorizada de uma fixture exclusiva de Transporte, com acesso privado e mesmas
imagens, para os ensaios de Raíssa. #745 prepara o contrato Todos de eventos,
com 526 testes Release, ainda sem instalação. Veja [Status do Projeto](Status-do-Projeto).
Refs #743/#744/#686.

### Ensaios revisados e PRs prontos — 17/11/2026

#704 recebeu evidências autenticadas HTTPS e está ready, aguardando atualização
da base e revisão humana. #745 e #611 também foram regularizados para revisão
técnica após os checks. #705 mantém o bloqueio CodeQL no contexto empilhado.
A fixture exclusiva de Transporte foi desativada após expiração/encerramento,
preservando o histórico. Sem novo merge ou versão instalada pelo agente.
Escopo, autoria e pendências em [Status do Projeto](Status-do-Projeto).
Refs #689/#703/#744/#737.

### Pré-cadastro incorporado — 17/11/2026

Main `6e89320` inclui #745/#611/#704. #705 agora está sobre main em f8e66b9,
sem mudança do frontend na sincronização; 99 testes focados, 52 testes CI e
lint/build passaram. Aguarda CodeQL/checks do novo contexto. O site não foi
atualizado pelo merge; fontes e limites em [Status do Projeto](Status-do-Projeto).
Refs #689/#703.

### Transporte incorporado — 17/11/2026

José incorporou #705 na main `506d06f`, após os 19 checks aplicáveis aprovados.
As funções de negócio do Transporte preservam a gestão de contas exclusiva do
Administrador. A última hospedagem identificada permanece `67ad6b8/f7ee701`;
merge não altera automaticamente a VM. O filtro frontend #743, o papel #712 e
a confirmação PDF Google #699 seguem separados. A #747 acompanha cinco novos
apontamentos de Code Quality; a nota Fair ainda não foi declarada corrigida.
Consulte [Status do Projeto](Status-do-Projeto) para o estado e os limites atuais.

### Qualidade e release em preparação — 17/11/2026

Main `202b787` incorpora #750/#749. Cinco apontamentos de qualidade foram
encerrados e a consulta atual conserva nove achados note. #751/#752 receberam
revisão técnica independente. O PR #754 prepara o changelog da 0.5.0 e permanece
draft para fechamento do lote e revisão. A hospedagem identificada continua
`67ad6b8/f7ee701`, com 22 migrations. Consulte [Status do Projeto](Status-do-Projeto).

### Eventos e relatórios incorporados — 18/11/2026

Main `3b9644b` inclui #751/#752/#755. O próximo recorte é #757, seguido das
atualizações de dependências revisadas e do fechamento da preparação #754.
O changelog de 0.5.0 foi reconciliado com os merges. O estado de hospedagem,
retestes públicos e migrations está em [Status do Projeto](Status-do-Projeto).

### Preparação da apresentação de 18/11/2026

Main `1801e0b` inclui os incrementos de eventos, relatórios, isolamento de testes
e dependências. A CI frontend passou 978 testes. Arquitetura, dados, requisitos,
manual, testes, segurança e implantação receberam referências atuais. O quadro
#43 foi reconciliado e a preparação 0.5.0 segue no #754. O
[Status do Projeto](Status-do-Projeto) distingue a main, os candidatos e a hospedagem.

### Release 0.5.0 pronta para revisão humana

O #754/41f49fa está ready e usa Closes #713, com os checks obrigatórios da
preparação aprovados. Sua incorporação aciona o fluxo revisado de tag/publicação.
A conferência das imagens e a promoção seguem na #686. #742 e #759 também
concluíram os checks dos respectivos heads. Consulte [Status do Projeto](Status-do-Projeto).
