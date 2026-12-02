# Histórico do status até 30/11/2026

[Voltar ao estado atual](Status-do-Projeto)

# Status do Projeto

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

**Versão do documento:** 1.75<br>
**Data de referência:** 28 de novembro de 2026<br>
**Main de referência:** `fccc58b` — após #769/#770<br>
**Release estável publicada:** [v0.5.0](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.5.0), fonte `eaccd72`, publicação CI 44234320324 concluída<br>
**Hospedagem confirmada:** frontend/backend GHCR 0.5.0, fonte `eaccd72`, AMD64, módulo `/assets/index-B66Y0A-1.js`, 23 migrations; promoção em 18/11 às 01h28 BRT<br>
**Situação:** MVP técnico integrado e implantado em homologação técnica; piloto observado e produção institucional permanecem pendentes

Esta página é a referência canônica do estado atual. Os documentos detalhados
preservam decisões e evolução acadêmica, mas, quando um trecho histórico divergir
do estado implementado, prevalecem esta página, o código da `main`, as migrations
versionadas e os checks do GitHub Actions.

## Atualização de 28/11/2026

#769 e #770 foram incorporados. O bundle público conferido em 28/11
corresponde ao registro da release 0.5.0; o verificador HTTP voltou a aprovar
redirecionamento, frames, cache, recurso estático ausente e Referrer-Policy.

A CI da main fccc58b mediu 93,67% das linhas escritas à mão e 87,25% de
ramificações no Cobertura mesclado, que inclui código gerado. O relatório
separado dos professores indica 95,7% de linhas e 84,6% de ramificações.
Percentuais e recortes estão detalhados no
[balanço em revisão](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/776).

O candidato [#792](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/792)
com Nginx 1.30.8 passou os scans AMD64/ARM64 e o smoke integrado. Os PRs
#783/#793 (versão da interface), #794 (badges) e #795 (testes de sessão)
são incrementos da próxima entrega. A primeira publicação dos badges
depende de uma execução verde da main com #794 incorporado.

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

## Continuidade após #764/#767 — 18/11/2026

Os documentos da promoção e o exemplo Compose 0.5.0 foram incorporados.
A hospedagem mantém a release eaccd72: esses merges não fizeram novo deploy.
O #769 implementa metadados OCI da aplicação; o #770 mantém notas resumidas
revisáveis e confere manifests antes da publicação. Ambos são candidatos para
próxima entrega, ainda sujeitos aos checks/revisão; não alteram a 0.5.0.

Builds locais AMD64 de backend/frontend em 73dacf4 conferiram os novos rótulos;
a CI do head final comprova as arquiteturas separadamente. A automação passou
66 testes dos helpers de CI e uma leitura real dos manifests 0.5.0, sem mutações.
A correção #613/d18ebe3 continua draft por integração HTTPS. O relato posterior
de tablet local/simulado está identificado no complemento atual acima.
Não houve nova aceitação institucional ou aumento automático dos percentuais.

## Release publicada e promovida — 18/11/2026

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

Backend digest: `sha256:1534ee794f47772299d85f396257f9e7043ba0151678fdb72fbb1a4397abb2f8`.
Frontend digest: `sha256:805b4585ef3568f9b797ece0cf784b6db0500da4e11812498752609758e973c8`.
Os digests e a proveniência assinada identificam a fonte; rótulos internos
herdados das bases não são prova da versão da aplicação. A #761 registra a
correção para próxima versão. Notas públicas seguem o padrão resumido anterior
com ambos os comandos Docker, sem mover a tag ou as imagens.

A régua provisória permanece em 13/15 capacidades equivalentes, cerca de
87% ±8 pontos, e 12/17 critérios da Unidade 2, cerca de 71% ±5 pontos. A
promoção não encerra backup externo, PITR, observabilidade operada, renovação
TLS, carga OCI ou piloto observado. Nenhuma nova aceitação foi inferida.

### Complemento de dependências — 18/11/2026

O npm audit independente confirmou 12 HIGH derivados de um único advisory de
picomatch 4.0.7 na cadeia de ferramentas. O audit omit=dev retornou zero.
O frontend final usa Nginx/dist; o risco do build continua na [#765](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/765).
O [advisory oficial](https://github.com/advisories/GHSA-fc5q-39xc-vjpf) ainda
não indicava versão corrigida na consulta. Não foi aplicado downgrade, fork
ou bypass. A consulta ao Dependabot continuou com zero alertas abertos;
isso não invalida o resultado diferente do audit de ferramentas.

## Fotografia anterior — preparação 0.5.0 pronta para revisão em 18/11/2026


O #754/41f49fa foi regularizado para ready/Closes #713, com 11 checks aprovados
e dois skips no head da preparação. O lote escolhido corresponde ao código
incorporado da main 1801e0b. O changelog foi reconciliado e datado de 18/11.
A publicação das imagens continua condicionada ao pipeline da tag, com promoção
na #686. O #742/bbfb67f passou 14 checks e o #759/03b287b passou dez checks.

A ordem sugerida prioriza #754 para iniciar a publicação da versão revisada,
seguida das atualizações opcionais #742/#759, observando as proteções de base.
A execução de containers da main ainda tinha frontend ARM64 em andamento na
conferência registrada; os demais builds/scans e smoke já haviam passado.
A regularização da preparação não foi apresentada como conclusão dessa matriz.

## Apresentação, dependências e documentação — 18/11/2026

#757/#738/#739 foram incorporados por José. A CI frontend da main 1801e0b
passou 978 testes em 80 arquivos. O backend da main é byte-equivalente à fonte
13b5fd5 aprovada no CI Backend. As execuções de containers canceladas em fontes
anteriores foram substituídas por uma execução da fonte mais recente.

O #742 foi sincronizado em bbfb67f e concluiu seus 14 checks com sucesso,
incluindo a regressão de histórico que havia falhado. A preparação #754 foi
atualizada para incorporar o lote e as entradas de dependências no changelog.
A documentação de prontidão é revisada no #759. O inventário mecânico leu
105 Markdown do repositório e os 26 Markdown desta Wiki em UTF-8. A revisão
semântica priorizou as páginas atualizadas, preservando os registros históricos.

O Projects #43 teve cinco classificações reconciliadas com as issues. A #703
passou para Done e quatro encerramentos não planejados foram classificados
como Not planned. As visões ativas preservam o histórico separado.

## Eventos e filtros de relatórios incorporados — 18/11/2026

José incorporou #751, #752 e #755 na main 3b9644b. O filtro Todos envia
status=all e os relatórios preservam filtros próprios por tipo, compartilhando
o período. Suas evidências locais conservam os respectivos snapshots e autores.
A preparação #754 foi sincronizada por merge normal e reconciliada em 107849e,
com as entradas incorporadas na seção 0.5.0. Mantém draft pelo fechamento do lote.

A correção de isolamento de testes #757 passou os checks no snapshot 2f34c55 e
recebeu sincronização em 238bd0d com esta main, mantendo o mesmo código backend.
O novo contexto precisa concluir seus checks. Depois de incorporá-la, atualizar
os Dependabot selecionados por merge normal, incluindo o #742 que registrou a
falha de contagem 3/4 da fixture. A ordem de revisão segue #757, dependências
prontas e preparação #754. #740/#741 requerem migração coordenada para .NET 11.

O reteste público de 18/11 registrado no #755 confirmou login/readiness 200 e
Google habilitado. O bundle conserva o hash identificado. Redirect /api para
HTTP/8080, cache e política de referência continuam acompanhados na promoção
#686. A conferência administrativa de imagens/banco mantém a última identidade
67ad6b8/f7ee701 e 22 migrations. O plano da próxima promoção considera 23.

## Qualidade corrigida e preparação de release — 17/11/2026

José incorporou #750 e #749 na main 202b787. A análise posterior encerrou os
cinco apontamentos de qualidade tratados na #747. Permanecem nove achados note
na consulta da API de Code Quality. A nota visual deve ser conferida no painel.
A correção passou 612 testes backend/PostgreSQL e 52 testes CI antes do merge.

#704/#705 já estão incorporados. A interface do filtro Todos #751/916e2b2 e
os filtros próprios de relatórios #752/ba5555f receberam revisão técnica
independente, com 27 e 23 testes focados aprovados respectivamente. Lint/build
e diff passaram em ambos; a formatação dos seis arquivos do #752 foi conferida.
Os ensaios completos e de navegador publicados por Raíssa mantêm sua autoria,
fonte e limites. Incorporação continua sujeita à revisão humana.

O workflow de preparação 44226073859 gerou a proposta 0.5.0 em d6bf1b5,
PR #754 draft, a partir da main 202b787 e com changelog datado de 17/11/2026.
Novos merges devem ser reconciliados antes de fechar a composição e a revisão.
O merge dessa preparação aciona o fluxo existente de tag imutável e publicação
condicionada das imagens. Publicação e promoção seguem acompanhadas na #686.

A última hospedagem identificada continua 67ad6b8/f7ee701, com 22 migrations.
A main contém o backend de papel e sua migration aditiva, cuja promoção exige
revisar o avanço para 23 migrations, backup e recuperação. A interface de papel
#712, a confirmação PDF Google #699 e a revisão #607/#613 seguem em andamento.
CAV-04/05/06 continuam na #727. O complemento documental está no PR #755.

Os parágrafos seguintes conservam as fotografias históricas.

## Revisão de prontidão — 17/11/2026

Os relatos humanos e a execução HTTPS de Raíssa foram conferidos separadamente
dos ensaios locais. #704/8f492b4 passou para ready/Closes #689, com 20 checks
aprovados/seis skips e escopo técnico aceito para revisão. O candidato observado
foi 67ad6b8/f7ee701, não a implantação do head inteiro. Privacidade para dados
reais permanece na revisão institucional. O PR está BEHIND porque não contém
main 0253de8; sincronizar após o lote coordenado e conferir o novo contexto.

#705/dba7d0b preserva draft/Refs #703 pela análise CodeQL ausente na base do pai.
Os ensaios HTTPS registraram relatórios preenchidos, auditoria, acesso negado a
contas, eventos e logout. Ciclos completos não executados não foram declarados
aprovados, nem transformados em nova exigência implícita deste recorte. Depois
de o pai aceito/incorporado, retarget para main, sincronização normal e checks.

#745/18ac17e e #611/abcbb6c agora estão ready/Closes #744 e #737, respectivamente.
Foram conferidos os checks dos SHAs atuais: 20/6 e 19/6 sucessos/skips, sem
falha ou pendência. Os 526 testes Release do contrato e 607 do backend de papel
conservam as fontes já registradas; não foram repetidos apenas para regularizar
metadados. #743 continua para frontend do filtro, #100/#712 para contingência
integrada e observada. Nada foi incorporado ou implantado pelo agente.

A janela dedicada de Transporte expirou após os testes, e a fixture exclusiva
foi desativada pelo endpoint administrativo com leitura de confirmação. Histórico
e contas reais/compartilhadas preservados. A credencial antiga não deve ser usada.
Os problemas #743 e #746 conservam tarefas próprias; não foram ocultados pelo
aceite do recorte de permissões. A main permanece 0253de8 e a última hospedagem
identificada permanece 67ad6b8/f7ee701 com 22 migrations.

## Conferência de 16/11/2026

José incorporou #515. A evidência local k6 está na main: carga passa a parcial,
com 8 critérios atendidos, 8 parciais e 1 pendente na matriz de 17; 12/17 ou
70,6% ±5 pontos. Não houve carga na OCI, medição de pico real ou conclusão da
#502. A régua funcional provisória continua 87% ±8 pontos.

A identificação direta da VM confirmou frontend `67ad6b8`, backend `f7ee701`,
22 migrations, imagens saudáveis e Google habilitado. O SHA-256 do módulo público
index-Dqbj1ol2.js foi igual ao arquivo do container. As interfaces de #704/#705
estão na composição; os heads novos dos PRs não foram apresentados como instalados.
Por autorização explícita, foi reaberta uma janela de duas horas para uma fixture
Local fictícia exclusiva de Transporte, até 17/11 às 00h40 BRT. Somente o backend
foi recriado com a mesma imagem e configuração limitada; demais containers,
mounts e variáveis preservados. Credencial entregue em arquivo privado, sem
identidade/credencial no GitHub. Não houve nova versão ou migration na VM.

A API validou autenticação de Transporte, pré-cadastro, acessos abertos, auditoria
e os dois relatórios com 200; gestão de contas recebeu 403. Raíssa conserva a
responsabilidade pelo ensaio HTTPS da interface. Os resultados anteriores dela
foram locais e identificaram o defeito Todos de eventos na #743.

#744/#745 prepara representação explícita `status=all`, preservando active/default,
totais e paginação; combinações ambíguas recebem 400. A suíte Release passou
526 testes com PostgreSQL e build estrito. O contrato ainda não está implantado;
a #743 continua para a integração frontend. #611 foi sincronizado com main
0253de8, preservando o backend testado, e aguarda checks atuais antes da
regularização técnica da #737. #100/#712 e #607/#613 conservam seus limites.

## Continuidade após os merges — 15/11/2026

José incorporou #735/#672; reativação Local/Google e diagnóstico da base CodeQL
estão na main. #704/8f492b4 recebeu a main atual por merge regular e passou
959 testes/77 arquivos segundo Raíssa, lint/build e checks consultados. Mantém
draft por aceite autenticado de Transporte. #705/dba7d0b recebeu o pai e preservou
a reativação na resolução de AdminPage. Revisão independente passou 99 testes
em cinco arquivos; a análise CodeQL do filho continua bloqueada por sua base
não protegida. Não incorporar o pai prematuramente para produzir verde.

#515/32a9438 separa a entrega técnica k6 na #736 da execução OCI na #502. O
head passou 52 testes CI, seis guardas PowerShell e quatro inspeções nativas
sem tráfego; 16 checks aprovados/dois skips. Está ready para revisão técnica.
A carga local anterior mantém fonte 8b61ccd e 975 requisições; não é teste na
nuvem. A matriz candidata propõe carga parcial, 12/17 ou 71% ±5 pontos; a
fotografia da main permanece a anterior até a incorporação dessa evidência.

#611/a296427 recebeu main 5056dde preservando o backend byte-equivalente.
A repetição completa passou 607/607 após iniciar Docker. O ensaio inicial com
Docker desligado falhou na criação das fixtures; não foi escondido nem tratado
como regressão comprovada. #737 separa aceite técnico, enquanto #100/#712
conservam tela, integração, exercício e promoção. Nenhuma migration foi aplicada
na VM. A composição anterior com correções d23ed42 conserva sua evidência própria.

#731/#733 foram incorporados e a #661 foi encerrada após os critérios de gate
e documentação efetiva. #672 foi sincronizado com a main por merge normal no
head `e7b25c2`, preservando todos os arquivos frontend; 68 testes focados, lint
e build passaram independentemente. A suíte completa anterior 908/72 é de
Raíssa em `53ead9b`. Os checks do novo SHA ainda executavam na última consulta.

#704/569648f permanece draft por aceitação de Transporte. #705/5cd9f5e recebeu
sua base atualizada, mas o Quality Gate terminou por ausência de CodeQL: default
setup não analisa PR para base de feature não protegida. #734/#735 acrescenta
diagnóstico imediato e mantém o bloqueio. Não é um scanner aprovado nem achado
de vulnerabilidade; o filho precisa do pai aceito/incorporado, retarget para main
e análise do novo contexto. Não usar bypass ou merge prematuro como solução.

José incorporou #722/#725/#729. A proteção efetiva exige `Quality Gate` do
GitHub Actions (`app_id=15368`) e branch atualizada (`strict=true`). A revisão
obrigatória e demais regras foram preservadas. Administradores ainda possuem a
exceção anterior (`enforce_admins=false`); não confundir o fluxo normal protegido
com eliminação de toda possibilidade de bypass. Rastreabilidade #661/#732.

O Nginx corrigido está na main pelo #725: redirect relativo, único DENY no CSRF,
cache explícito e 404 de asset ausente. As validações locais e da CI passaram;
a promoção ao site e o reteste público continuam na #686. A hospedagem
identificada permanece frontend `67ad6b8` e backend `f7ee701`.

O #729 incorporou o mapa de 17 solicitações dos professores e CAV-01 a CAV-28.
A #727 acompanha limites de tentativas/recuperação. Code Quality agora retorna somente nove
notes de Reliability. Os três imports de manutenção tratados no #731 foram
incorporados e não aparecem mais na consulta atual. Os dois indicadores
estão Good na captura fornecida por José. Isso não é declaração de ausência de
vulnerabilidades nem aceite do critério acadêmico acima de Good.

O Projects #43 permanece privado, com visões de trabalho aberto separadas do
histórico completo. O inventário inicial tinha 400 itens e 43 abertos, sem
itens encerrados nas colunas de execução. Nada foi apagado para reduzir a
contagem e nenhum aceite institucional foi inferido. Rastreabilidade #732.

José incorporou #717/#716/#719/#702, com main atual `8e223d3`. O catálogo visual
de categorias, o cabeçalho de troca obrigatória, o destino após troca de senha e
a orientação do Google estão incorporados. #672/#704/#705 continuam em revisão.
A composição hospedada segue frontend `67ad6b8` e backend `f7ee701`.

Consulta autenticada em 15/11 retornou zero alertas abertos nos endpoints de
Dependabot e code scanning. A classificação acadêmica de Code Quality mantém
sua conferência própria no portal.

José incorporou #668 e #711. A main 2fdcbfc contém reativação Local segura e a
matriz documental atualizada. O #672 continua em revisão para concluir sua
aceitação na UI. A composição instalada 67ad6b8 já inclui os dois lados do fluxo,
com backend f7ee701 e 22 migrations. A release publicada continua 0.4.0.

A composição frontend `67ad6b8` acrescentou #716/#717/#719 aos candidatos
#672/#702/#704/#705. Foram 966 testes em 79 arquivos, lint/build e CI Containers
com matriz AMD64/ARM64, smoke integrado e baseline ZAP concluídos com sucesso.
As imagens locais AMD64 receberam Trivy sem HIGH/CRITICAL e SBOM externo.
Após a promoção, nove verificações autenticadas HTTPS de contratos passaram.
Backup de 110106 bytes foi restaurado separadamente, com 22 migrations e 13
tabelas de negócio. Essa restauração no mesmo host não comprova backup externo/PITR.

A pedido de José, foi preparada uma conta fictícia exclusiva de Transporte com
janela local de duas horas, até 15/11 às 03h01 BRT. Sete verificações reais passaram,
incluindo troca inicial de senha, relatórios, auditoria e negação da gestão de
contas. O cadastro normal continua criando operadores Google; a fixture recebeu
preparação de manutenção auditada, restrita ao endereço sintético autorizado.
Contas compartilhadas e perfis reais foram preservados. A validação UI por Raíssa
continua pendente. O acesso temporário de infraestrutura foi encerrado.

O #611/c08aff9 recebeu incidentes/proveniência persistidos, importação transacional,
conferência independente, fila paginada, endpoints autenticados, DI e migration
aditiva. A branch foi sincronizada com a main por merge regular. Passaram 607
testes completos com PostgreSQL descartável, zero falhas/skips. Cobertura local
consolidada de linhas escritas à mão foi 9488/10137, 93,60%, com migrations geradas
excluídas. A meta crítica de branches/frontend continua na #499/#507.

Replay, concorrência, falha de auditoria, evento/quota pelo horário observado,
saída normal durante pendência e impedimento de autoaprovação foram exercitados.
Upgrade/downgrade/upgrade passou em banco separado com cadastro preexistente.
A migration de papel permanece candidata; o servidor continua com 22 migrations.
A interface está na #712. Divergências de horário/pessoa/placa e a composição com
revisão #607/#613 continuam acompanhadas. A recusa conserva fatos e evidência.

Raíssa concluiu o ensaio autenticado de categorias no #702, agora ready/Closes
#688 no mesmo 2f208ba. Sua observação de interface mantém autor e snapshot f7ee701.
Os #704/#705/#672 conservam seus critérios integrados pendentes. As correções
independentes #716/#717/#719 estão em revisão, com ensaios locais atribuídos.
O novo #705/d9b355a concentra auditoria na rota dedicada e recebeu composição de
ensaio com a reativação, preservando ambos os comportamentos.

O draft de release 0.5.0 foi atualizado para a referência de preparação 2fdcbfc.
A #713 prepara o lote e o changelog revisados. O #672 é contrapartida necessária
do backend incorporado. Outros incrementos podem entrar conforme seu aceite;
papel e revisão completa podem seguir em versões posteriores. Publicação GHCR e
promoção versionada permanecem na #686. Nenhuma tag foi publicada neste ciclo.

## Candidato HTTPS instalado — 14/11/2026 (#686/#710)

Sobre main `6c435d4`, foi composta e instalada a fonte
`f7ee70136251631edf7fe29f1ec8f8496f37acd4`, com #668/#672/#702/#704/#705.
A composição usa branch própria de ensaio e os PRs originais seguem com revisão
individual. Há pré-cadastro veicular, doze categorias, funções do Transporte e
reativação administrativa integrada. O Google está habilitado e a entrada local
do Administrador foi exercitada após a atualização.

As imagens AMD64 foram verificadas por ID e SHA-256 na transferência. Trivy
0.76.1 retornou zero HIGH/CRITICAL e SBOMs externos foram gerados. Antes das duas
migrations aditivas, um backup foi restaurado em banco separado, confirmando 20
migrations e 13 tabelas de negócio. A hospedagem tem agora 22 migrations, três
serviços saudáveis e rollback identificado. O acesso Bastion/IP temporários da
tarefa foram removidos. Backup externo/PITR segue pendente.

Na composição passaram 961 testes frontend/78 arquivos, 521 backend, 25 ensaios
locais dos serviços reais de categorias/cadastro/Transporte e 17 de reativação
com API/PostgreSQL. No site passaram nove verificações autenticadas dos serviços
TypeScript, incluindo doze contagens com concorrência máxima três. O módulo
público é `/assets/index-DvRIV1l-.js`. Também passaram 15 verificações HTTPS de
reativação Local/Google com contas fictícias dedicadas, incluindo revogação,
uso único e troca obrigatória. Os fixtures ficaram inativos ao final. Essas
execuções são evidências de serviços/API, com tarefas UI ainda pendentes.

Raíssa relatou tablet/Narrador locais nos snapshots dos quatro PRs frontend.
As tarefas autenticadas na interface HTTPS continuam pendentes. A ferramenta
para controlar o navegador falhou na inicialização nesta revisão. A janela
operacional local anterior continuou expirada, com nova autorização/configuração
tratadas separadamente. As contas compartilhadas foram preservadas.

Sequências para revisão final, respeitando os critérios de cada proposta,
#668 → #672 e #702 → #704 → #705. O backend #668 está ready/Closes #663 com
integração identificada. Frontends continuam draft para completar as tarefas UI.
A matriz da composição f7ee701 terminou com sucesso na execução
[43594096107](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/43594096107),
incluindo scans backend/frontend AMD64/ARM64 e smoke integrado. O PR documental
#711/45f52bb passou nove checks aplicáveis e ficou ready/Closes #710.

A release publicada permanece `0.4.0`. O draft `0.5.0` precisa da composição
incorporada, changelog revisado, publicação GHCR e promoção explícita. A régua
funcional provisória mantém 13/15 capacidades equivalentes, cerca de 87% ±8
pontos. Unidade 2 mantém 11,5/17, cerca de 68% ±5 pontos, com evidências de
operação, cobertura crítica, qualidade, carga e homologação pendentes.

A sincronização desta Wiki usa a main já incorporada após #709. O relatório
versionado é proposto separadamente no #711/#710. As seções seguintes preservam
os estados históricos e a atribuição dos ensaios anteriores.

## Login e contas incorporados — 13/11/2026

Os PRs #530 e #474 foram incorporados por José, seguidos da revisão documental
#707. A main contém gestão de contas/perfis e a entrada Google separada da
entrada administrativa local. José também incorporou retorno por perfil (#567),
BFCache (#592), mobile (#494) e composição desktop (#596), chegando à main
`267c133`. Reativação #668/#672 permanece separada e candidata.

A hospedagem continua identificada pelos componentes indicados no cabeçalho.
Não houve deploy, publicação de tag ou novo ensaio Google nesta sincronização.
A composição e promoção da release continuam na #686. Os ensaios humanos
anteriores mantêm fonte, snapshot e autor; os frontends #702/#704/#705 ainda não
foram testados em tablet físico/Narrador, conforme confirmação de José.

## Conferência após os merges — #708

Foram executados 10 testes de integração do resumo diário com PostgreSQL
fictício descartável e 21 testes focados de dashboard/serviço: todos passaram.
São testes automatizados, não novo ensaio de navegador, tablet, Narrador ou
sessão hospedada. A árvore frontend da main é idêntica à do #596/6bb9be0,
cuja suíte de 805 testes permanece evidência da revisão anterior.

O ZAP da execução [43502824579](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/43502824579)
percorreu seis URLs da stack pública descartável de CI, sem login: zero alertas
altos/médios, um baixo e três informativos. Os avisos permanecem visíveis conforme
política; não se declarou pentest completo ou ausência de vulnerabilidades.
Os cancelamentos antigos da CI são compatíveis com concorrência entre revisões;
eles não apagam commits nem substituem aprovação dos checks aplicáveis da fonte
atual. Nenhuma execução antiga foi repetida para apenas colorir o histórico.

## Contratos e gates incorporados — 13/11/2026 (#706)

A main incorpora os PRs #696 (doze categorias), #695 (pré-cadastro veicular e
sugestões), #700 (funções do Transporte), #697 (cobertura backend) e #701
(automação revisável de releases). O código da API e os contratos correspondentes
estão disponíveis para a integração. A promoção da hospedagem exige a composição
final e revisão na #686.

Transporte e Administrador mantêm condutores vinculados e veículos particulares.
O cadastro exige nascimento conferido e idade mínima de 18 anos para o condutor.
Maioridade não comprova CNH. A data de nascimento é omitida das listas e da
auditoria desse cadastro. O vínculo Federal significa Servidor federal.
A pessoa e o objetivo continuam sujeitos à confirmação da portaria.
Sugestões de visita diária pertencem ao operador e expiram na meia-noite
institucional. Os movimentos históricos ficam preservados.

O Transporte recebe operação de acessos, manutenção de eventos e consulta de
relatórios/auditoria. Gestão de contas/perfis/credenciais é exclusiva do
Administrador. A confirmação de exportação PDF para conta Google é acompanhada
na #699. A navegação do frontend é tratada na #703/#705.

A execução backend [43343801016](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/43343801016)
passou na main `8b61ccd`, com 88 testes Domain, 141 Application e 285 de integração.
O resumo de cobertura, artefato `13999454597`, mede **8938/9559 linhas (93,50%)**
com três relatórios únicos. O piso consolidado é 70%, excluindo testes e código
EF gerado. O recorte crítico de 90% e o frontend continuam na #499/#507.

O Projects privado existente #43 foi reconciliado na #692, preservando os 380
itens originais. A #701 prepara proposta de versão/changelog com revisão humana,
tag imutável e release após os manifests verificados. A primeira execução real
está na #686. A presença da automação na main não publica uma versão por si só.

A revisão local conjunta inclui #474/#494/#596/#567/#592/#530 e os três novos
frontends #702/#704/#705. Passaram 893 testes em 73 arquivos, lint e build.
Foram executadas 25 verificações dos serviços reais do frontend contra a API
main com PostgreSQL descartável. O conector de navegador estava indisponível.
A execução comprova contratos/serviços, e o ensaio autenticado pela interface
HTTPS, tablet e Narrador mantém suas pendências e atribuições específicas.

A #668 foi sincronizada com a main e passou 292 testes de integração no candidato.
A recuperação Local ainda depende da interface #672 e da validação integrada.
Correções revisadas #607/#613, papel #611, backup externo/PITR, observabilidade,
carga e renovação automática de TLS continuam com seus critérios próprios.

A matriz da Unidade 2 foi reavaliada em 13/11 com 8 itens atendidos, 7 parciais
e 2 pendentes. Pelo peso 1/0,5/0, são 11,5 de 17 equivalentes, **67,6% (~68% ±5)**.
A classificação dos indicadores como parcial utiliza a conferência #684. O
critério acadêmico acima de Good ainda requer confirmação no portal. Essa
é uma estimativa das entregas da matéria.

## Runtime instalado e qualidade após os merges — 11/11 (#677/#684)

José incorporou #682/#683, e a main é `812b71e`. A promoção #677 instalou o
backend dessa fonte com ASP.NET Core/.NET 10.0.15, APT/libapt 2.8.4ubuntu0.1 e UID 1654. ID conferido: `sha256:05afe7c4580b4e215d58aad61f4ccef0a00f9d83fc70e3b80e1619be9b97d1f0`.
Frontend `7dd02a6` e PostgreSQL não foram recriados. Configuração protegida,
Google, janela de contas fictícias, proxy, key ring e hardening preservados.
Não foram aplicadas migrations nem redefinidas contas ou credenciais.

Imagem AMD64 analisada por Trivy 0.76.1 sem HIGH/CRITICAL, SBOM SPDX externo de
134 pacotes. Backup local de 101.023 bytes restaurado em banco temporário,
conferindo 20 migrations e 14 tabelas; não é backup externo. O rollback chegou
a ser acionado por uma conferência excessiva dos metadados de versão do runtime
e funcionou; a conferência foi corrigida sem dispensar validações do ambiente
da aplicação, e a nova promoção foi concluída. Túnel/sessão Bastion temporários
e endereço cliente adicional foram encerrados e conferidos.

Passaram 162/162 verificações HTTPS nos três perfis locais disponíveis:
Vigilante, Transporte e Administrador. Foram testados sessão, CSRF, renovação,
logout/reuso, autorização, consultas, limites e PDFs. Porteiro local permanece
indisponível pela mudança de método pré-existente; não foi alterado para fabricar
o ensaio. Não houve novo teste manual Google, tablet ou Narrador pelo agente.
José confirmou em 11/11 que continuou como Porteiro após login Google autorizado
e uma recarga, no frontend `7dd02a6` / backend `812b71e`. É relato do titular,
não observação independente do agente ou teste de carga; não comprova outros
cenários OAuth. Não declarar os quatro perfis locais validados.

A conferência #684 registra análise CodeQL C# da main e inventário oficial de
Code Quality com nove notes de Reliability, sem os dois warnings #25/#26. Pela
métrica oficial, isso corresponde a Good; não é observação visual do painel nem
certificação de segurança. Nenhum finding foi descartado ou regra suprimida.

A release estável continua `0.4.0`; `0.5.0` foi preparada somente em draft,
sem tag criada, na #686. A hospedagem continua identificada por imagens
operacionais candidatas. A release conjunta precisa concluir a composição
revisada do frontend Google/contas, ausente da main; não substituir o frontend
hospedado cegamente. Critérios operacionais e percentuais mantidos: cerca de
82% ±8 pontos funcionais e 65% ±5 pontos da Unidade 2.

Os trechos seguintes preservam fotografias anteriores à promoção atual.

## Após os merges de segurança — 11/11 (#685)

José incorporou #676 à branch do #675 e depois #675 à main `3481afa`.
Runtime 10.0.15 e refresh APT estrito com tentativas limitadas estão no código
incorporado. A hospedagem identificada continua frontend `7dd02a6` / backend
`2689402`, com runtime 10.0.14 como último conferido; #677 ainda precisa promover
e verificar a imagem no servidor. Não houve nova release nesta tarefa.

A limpeza #679 removeu 99 referências locais incorporadas e preservou 40
pastas de worktree no mesmo SHA. Nenhuma pasta ou volume foi apagado. Branches
remotas de PRs em andamento e commits não incorporados foram preservados;
`delete_branch_on_merge` já estava habilitado e foi reconfirmado. O GitHub
removeu automaticamente a branch remota do #675 após a incorporação.

O #682 corrige ownership/descarte de duas fábricas dos testes OIDC: 21 testes
locais e build passaram, sem mudar regras de autenticação. A API de Code Quality
tinha dois warnings e nove notes de Reliability. A nota Good ainda não foi
observada; a conferência após incorporação e novo scan está na #684.

O #683 reconcilia o changelog desde v0.4.0 e propõe releases menores e frequentes.
O lote funcional acumulado propõe `0.5.0`, seguido de patches quando adequados.
Isso ainda não publica tag ou imagens. A main não contém toda a interface
Google/contas presente no candidato hospedado: promover ambos os serviços
cegamente causaria regressão. A correção urgente de runtime permanece separada
da composição final da release. Os PRs #682/#683 ainda aguardam incorporação e
checks no SHA final; isso não altera os percentuais de referência.

Os trechos abaixo preservam o contexto e os snapshots anteriores.

## Delta de segurança e continuidade — 11/11 (#678)

A main incorporou #664/#666/#670. O backend #668 foi sincronizado por merge
regular em `3e057ade`, com 477 testes finais aprovados. O #530 recebeu main sem
conflitos em `4c99a442`, com 749 testes, lint e build aprovados; 16 arquivos de
código/teste do recorte permanecem idênticos ao snapshot anterior. Seus ensaios
humanos mantêm a autoria e o ambiente originais. Novos checks são independentes
dos antigos; o #530 está temporariamente draft pelos gates da base.

O novo #672/`dd5cf90` prepara a reativação Local/Google, mas ainda não a monta
na tela administrativa enquanto o contrato do #530 não estiver incorporado.
Revisão independente: 48 testes focados aprovados; não é ensaio API ou UI
hospedada. #668/#672 continuam draft pela integração restante.

A varredura atual da imagem AMD64 com runtime 10.0.14 identificou três HIGH
no Trivy: CVE-2026-114146, CVE-2026-114147 e CVE-2026-114149. A Microsoft
publicou o patch 10.0.15 em 10/11. O advisory 114146 é Critical na fonte do
fornecedor e trata SignalR; a busca estática limitada não encontrou esse fluxo
no backend. Inventário não comprova exploração. Esse delta não reclassifica
retroativamente os 28 itens do relatório externo.

O [#675](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/675) atualiza
o runtime: imagem AMD64 construída, usuário 1654, scanner sem HIGH/CRITICAL e
SBOM SPDX de 134 pacotes. O [#676](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/676)
trata refresh APT estrito e limitado, empilhado explicitamente sobre #675; a
composição AMD64 também passou no scanner. O ensaio offline falhou como esperado
após três tentativas, antes da instalação, sem reduzir TLS ou versões mínimas.
CI de ambas arquiteturas e aceite dos PRs devem ser conferidos no SHA correto.

A falha anterior do smoke #672 e a inicialização fictícia do #530 tiveram DNS
comprovado na consulta aos repositórios Ubuntu. Não são defeitos de frontend
inferidos. Não atribuir todas as falhas históricas a essa causa sem seus logs.

**A hospedagem continua backend `2689402` / frontend `7dd02a6`, com runtime
10.0.14 como último identificado. O patch candidato não foi implantado.** A
promoção protegida está na [#677](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/677),
com preservação de banco, frontend, configuração, backup e rollback. Primeiro
incorporar a correção revisada, depois promover e retestar. Não ignorar os gates
para liberar os candidatos anteriores. Percentuais de referência mantidos:
82% ±8 pontos funcionais e 65% ±5 pontos na Unidade 2; não são escores de segurança.

## Preparação de 11/11 — sincronização #671

A main já recebeu os merges de manutenção, validação textual e registro da
promoção citados acima. Isso **não** alterou automaticamente o site: backend
instalado `2689402` e frontend `7dd02a6` continuam sendo as últimas fontes
identificadas. A extensão NUL da #659 ainda não foi promovida nesta tarefa.

O #664 está ready para revisão após 470 testes e checks aprovados; o #666 está
ready no recorte de orientação de conflito de veículo, com testes e ensaios
locais atribuídos. O #645 ainda depende da consulta autenticada em candidato
HTTPS. O #668/`99e6846` implementa recuperação segura na reativação Local, com
465 testes finais aprovados, mas permanece draft por depender da interface #669;
nenhuma conta compartilhada foi alterada. Esses totais pertencem a fontes
diferentes e não devem ser somados.

O [balanço semanal proposto no #670](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/670)
separa avanços desde 04/11, relatório externo sanitizado e pendências. Roteiro
privado de apresentação preparado sem credenciais. A estimativa funcional
permanece cerca de 82% ±8 pontos; Unidade 2, 65% ±5 pontos. A diferença para os
79% anteriores vem do crédito parcial do papel na matriz, não da contagem de
commits de segurança.

A verificação pública de 10/11 às 23h38 (UTC−3) recebeu 200 no login, readiness e
provedores, com TLS verificado e Google habilitado. Não foi novo teste de login
ou aceite institucional. Restam correções/retestes do relatório, integração dos
candidatos e evidências operacionais de backup externo, recuperação, carga,
monitoramento e renovação TLS. O parecer favorável não encerra os 28 itens.

## Segurança e promoção — 10/11/2026

Os PRs #653, #654, #648, #651 e #655 foram incorporados por José. A main
`2689402` passou Backend, Containers, Dados fictícios e CodeQL. A composição
local anterior passou 444 testes; não somar esse total aos testes das branches.

A promoção backend-only #657 instalou a mesma fonte, imagem AMD64
`sha256:92687203f8d3617ebc0f20c4ad7edd21906af10eb840fd8ff66690f0786f1c8e`.
O artefato passou no Trivy sem HIGH/CRITICAL e possui SBOM externo. Frontend
`7dd02a6`, PostgreSQL, variáveis e montagens protegidas foram preservados.
Não houve migration, nova release estável nem atualização dos candidatos visuais.

As 162 verificações HTTPS cobriram Vigilante, Transporte e Administrador,
autorização, CSRF/refresh/logout, revogação de access token após logout/reuso,
isolamento de famílias, filtros literais, datas extremas e no-store. A conta
fictícia de Porteiro já recusava login local antes da atualização; permanece
uma pendência separada. Após a promoção, José relatou login com sua conta Google
previamente autorizada e continuidade como Porteiro após uma recarga. Esse
relato do titular não é observação independente do agente nem conclusão de todo
o roteiro OIDC.

Backup foi criado e restaurado em banco temporário separado, com 20 migrations
e 14 tabelas conferidas. O banco da aplicação não foi restaurado nem limpo.
Rollback foi preparado, não exercitado. Backup externo, RPO/RTO e operação
institucional continuam pendentes.

A proteção da identidade é contenção: impede renomear placa/identificação com
vínculos, mas não implementa snapshots completos nem reconstrói fatos antigos.
O #659/#656 acrescenta validação NUL em fronteiras delimitadas, com 458 testes
locais aprovados; ainda é candidato e não está nesta hospedagem. Controles de
credenciais, borda e demais achados seguem no plano, sem afirmar segurança 100%.

Os PRs de revisão de correções #607/#613, papel #611 e a pilha visual/login
#474/#494/#596 permanecem entregas distintas. Não foram incorporados no rollout.
O relatório externo original continua restrito; a Wiki contém apenas síntese
sanitizada e evidências técnicas. Rastreamento desta sincronização: #658.

## Histórico preservado

As seções datadas abaixo descrevem fotografias anteriores. Para o estado atual,
prevalecem o cabeçalho e a promoção de 10/11 acima.

## Merges conferidos — 08/11/2026

José incorporou o #627 no merge `3cb5e65` e o #568 no merge `c3c6e52`.
As issues #626 e #566 foram encerradas por esses merges. O #627 tinha os
checks aplicáveis concluídos sem falha, incluindo backend AMD64/ARM64 e smoke
integrado. Isso confirma a correção na fonte; não confirma implantação na VM.

A faixa de nove categorias já estava no frontend 7dd02a6 e está na main.
A promoção #628 foi concluída: backend 5fa21bb com código de produção idêntico
aos quatro diretórios da main 202a913, pacote corrigido e artefato identificado.
Backup restaurado em banco temporário separado e 111 verificações HTTPS
passaram. Frontend e PostgreSQL não foram recriados; a release segue 0.4.0.
José incorporou #599 no merge 202a913, encerrando a entrega técnica #636;
a experiência Google real continua na #593.

O #629 foi incorporado por José no merge `58670be`, encerrando a #622.
O convite e o atalho de tela cheia estão na main, mas não no último frontend
hospedado identificado, 7dd02a6. Antes do merge, sua sincronização e os 674
testes locais foram registrados no SHA e9a7748. Os ensaios humanos conservam
snapshot e autoria; o merge não prova novo tablet, Narrador ou deploy.

### Organização e análise de segurança — 08/11

José incorporou os cinco recortes preparados: #595 (regressões de sessão),
#635 (mapa dos controles), #532 (roteiro de relatórios), #512 (proposta TLS) e
#517 (proposta de administração protegida). As issues técnicas #630–#634
foram encerradas pelos respectivos merges. A investigação #591, a homologação
#443 e as operações #509/#501 continuam abertas: documentação/testes não
comprovam implementação dessas operações. O ensaio #585 foi encerrado sem
merge, preservando fontes e evidências. O agente não incorporou PRs.

CodeQL já está configurado como SAST no GitHub; não dependemos somente de DAST.
O ZAP atual é baseline passivo sem autenticação, em ambiente descartável.
Trivy e Dependency Review examinam componentes, sem substituir os dois anteriores.
A consulta autenticada deste ciclo retornou zero alertas abertos de code scanning;
isso não certifica ausência de falhas nem substitui a avaliação autenticada.

### Promoção de segurança #628 — concluída em 08/11

O diagnóstico anterior foi corrigido: o comando usava 443, enquanto os metadados
SSH autenticados indicam 22. O túnel estrito na porta correta funcionou; não
foi aberto SSH público na VM. Autenticação oficial renovada e inventário real
confirmado. O candidato 5fa21bb foi instalado somente no backend após scan
novo, backup restaurável e preparação do rollback.

No host: APT/libapt 2.8.4ubuntu0.1 e runtime 10.0.14. IDs dos containers frontend
e PostgreSQL, ambiente, secrets/proxy/chaveiro e hardening foram preservados;
nenhuma migration aplicada. O novo Trivy 0.76.1 teve zero HIGH/CRITICAL no
artefato identificado. O ID Docker e o config digest do scanner foram associados
por manifesto, hash do arquivo e igualdade das camadas, sem tratá-los como
identificadores intercambiáveis.

O dump restaurou em banco temporário separado com 20 migrations e 14 tabelas;
o banco da aplicação não foi restaurado. 111/111 verificações HTTPS passaram,
com os quatro perfis fictícios, negações, PDFs, CSRF, refresh e logout. Nenhum
registro operacional foi criado/excluído; sessões/auditoria esperadas podem
ser geradas por esses ensaios. Não houve novo login Google com titular.

Backup no mesmo host não comprova backup externo/PITR/RPO/RTO. Rollback foi
preparado, mas não executado como exercício. Evidência versionada em revisão
no [PR #637](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/637).

### Candidatos de backend e ensaio integrado local — 08/11

- #607/b220177: main 5db1022 incorporada por merge regular; 449 testes backend
  passaram, sem falhas/skips, build Release sem avisos/erros e format aprovados.
- #611/1aad5fb: base atualizada; papel usa ADR 0011, sem colidir com TLS/contas/
  administração. Suíte completa 467/467, sem skips. Persistência/API do papel
  permanecem ausentes; testes de outros fluxos no PostgreSQL não provam esse store.
- Composição local c4f8520 de #607 + #613/680ba83 + main: 714 testes frontend,
  lint/build e 13 verificações Edge → API real → PostgreSQL descartável passaram.
  Houve solicitação pela tela, saída pendente, aprovação por outro perfil e
  persistência canônica. Quatro conflitos frontend foram resolvidos somente
  no ensaio, preservando tela cheia e contagens; Raíssa ainda precisa atualizar
  a branch de origem. HTTP/Testing local não comprova HTTPS/Google/tablet/Narrador.
- #599/8f0c377: sincronizado sem conflitos, 415 testes backend, build e format
  aprovados. #636 separa a correção técnica do protocolo da homologação real
  #593. A consulta final teve 19 checks aplicáveis verdes, sem pendências; PR ready /
  Closes #636. A tela do titular não oferece Cancelar; esse teste não foi inventado.

Os candidatos continuam sem nova implantação. O banco descartável e os processos
locais foram parados; contas e registros da hospedagem não foram alterados.
O reencontro de bases elimina conflitos textuais conhecidos, mas os critérios
humanos e operacionais continuam explícitos. Não usar a composição de ensaio
como atalho para incorporar os PRs originais.

## Candidato do histórico instalado — 06/11, #566/#568

**Complemento de 07/11:** o #568/b40d2ed está ready for review / Closes #566.
O frontend registrou a tarefa autenticada no candidato 7dd02a6: 26 resultados,
paginação 25/1, contagens 3/2, ausência de recontagem ao paginar/selecionar,
vazio, indisponibilidade controlada no cliente e recuperação. São evidências
do agente do frontend, relidas nesta atualização; não nova observação independente
de José, ensaio físico ou aceite institucional. A comparação sintética com main
b49b287 não encontrou conflito textual. Os critérios e o encaminhamento estão no
[complemento de validação](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/568#issuecomment-6697956758).
A incorporação do PR continua com José; os relatos históricos abaixo preservam
o estado anterior à conclusão dessa tarefa.

URL autenticada: https://dat.ernandescosta.me/acessos/historico. Frontend
**7dd02a6464ae150a3397acb43d0b2d5227f80b43**, com #568/b40d2ed sobre a base
83492f7. Backend preservado **04d102b7beabad6faa2a4c6d450d307b09126d9f**.
A composição preserva o login/contas anterior; não inclui novos #621/#613/#611/#607.
Não houve merge de PR nem nova release. A branch test/issue-566-history-hml-candidate
é ensaio, não atalho para incorporação dos PRs originais.

Passaram 739 testes completos, lint/build, Prettier/diff. Imagem AMD64 conferida
por revision/ID e arquivo transferido por SHA-256/tamanho. Trivy final sem
HIGH/CRITICAL, SBOM gerado e rollback para frontend anterior registrado.
Módulo público /assets/index-DGXv63l5.js coincide por hash com a imagem.
Backend e banco conservaram IDs; proxy e configuração de autenticação preservados,
incluindo a janela #623 até 12/11 às 23h59 em Brasília. Após a troca passaram
111/111 verificações HTTPS, sem alegar novo login Google do titular.

José autorizou 26 registros explicitamente fictícios, todos encerrados, com
identificador de condutor QA #566. O filtro retorna 25 itens na página 1 e um na
página 2, três em cada uma das oito primeiras categorias e dois em Outro acesso
autorizado. Registros anteriores e contas compartilhadas foram preservados.

Serviços/schemas/hook/componente do candidato foram exercitados em jsdom com
API HTTPS real: nove contagens, filtros, categoria, paginação, vazio e ausência
de recarga das contagens ao paginar/trocar categoria passaram. Máximo observado:
três contagens paralelas. Uma falha controlada no transporte do cliente produziu
indisponibilidade/null, nunca zero; não foi queda real da API. As nove leituras
continuam sem atomicidade. Isso não substitui a tarefa completa na página do
navegador, tablet ou Narrador. Naquela entrega, #568 estava draft/Refs #566;
critérios humanos não foram concluídos por inferência. O roteiro foi entregue a Raíssa pelo canal
privado; evidência sanitizada no
[comentário do PR](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/568#issuecomment-6696659969).
Nenhum percentual foi elevado pela instalação do ensaio.

## Correção candidata da cadeia de pacotes — 07/11, #626/#627

O PR #627, fonte `89490ad544d411c769e63c29d7d74fd4aa808ed7`, atualiza APT e
libapt para a correção do [USN-8996-1](https://ubuntu.com/security/notices/USN-8996-1).
Também protege o bootstrap com HTTPS e retries desabilitados, sem exceção de CVE
ou redução dos gates. A imagem AMD64 completa e a camada de runtime ARM64
passaram em Trivy 0.76.1 sem HIGH/CRITICAL; os pacotes estão em 2.8.4ubuntu0.1.
Isso não equivale, por si só, ao build completo ARM64 ou à conclusão do CI.
Nove verificações locais de Compose passaram; SBOM externo AMD64 tem 134 pacotes.
O ensaio não contém migrations ou contas de negócio e não é homologação funcional.

**Complemento de prontidão:** os 19 check-runs do #627/89490ad terminaram,
com 16 sucessos e três skips esperados, incluindo build/scan completos backend
AMD64/ARM64 e smoke integrado. O PR está ready for review / Closes #626;
a issue permanece aberta até eventual incorporação por José. Os resultados
locais do parágrafo anterior mantêm o seu alcance; o CI é evidência separada.

Na #628, foi preparada a fonte de ensaio
`5fa21bb304a642ee5363c52adc0175824f5ed9b5`, a partir de main b49b287, da referência
backend 04d102b e do patch #627. Toda a árvore `src/backend` coincide com 04d102b
e o Dockerfile coincide com #627. As 30 bibliotecas declaradas em `.deps.json`
e o runtime target coincidem com a imagem de referência, sem alegar igualdade
binária das imagens. A nova imagem AMD64 tem usuário 1654, apt/libapt corrigidos,
Trivy sem HIGH/CRITICAL, SBOM externo com 134 pacotes e arquivo/hash registrados.
Nove verificações locais com essa imagem passaram; os containers foram parados.
É uma composição de ensaio, sem PR de incorporação ou implantação na VM.
O inventário atual do servidor, backup, rollback e promoção continuam pendentes
na #628; se a referência instalada mudou, essa composição deve ser reavaliada.

A cópia local do artefato associado à última implantação backend 04d102b,
ID `sha256:30299cfd4a78cb0f1dc74af36f982a68395ccf687fcfe7a7c19d96e8c74165c6`,
foi reexaminada: dois achados HIGH de apt/libapt 2.8.3, CVE-2026-109518.
Trata-se de exame do artefato, não de nova leitura do inventário da VM.
Resultados anteriores sem achados continuam datados e não substituem esse scan.
A promoção compatível, rollback e verificação do container efetivamente instalado
estão na #628; nenhum deploy foi realizado nesta atualização. Não substituir o
backend candidato por uma imagem de main sem conferir as correções já instaladas.

Na main, o controle de tela cheia do #621 e a matriz do #625 foram incorporados.
O frontend hospedado 7dd02a6 ainda não inclui o controle de tela cheia.
Estimativas da matriz mantidas: 11,5/14 capacidades, aproximadamente 82% ±8;
Unidade 2, 11/17, aproximadamente 65% ±5. Corrigir um pacote candidato não
representa novo aceite operacional nem aumenta automaticamente esses números.

## Etapa anterior de 06/11 — revisão e acessos dos professores

A hospedagem segue frontend 83492f7/backend 04d102b; não houve nova imagem ou
migration neste ciclo. A pedido explícito de José, a #623 aplicou uma nova janela
restrita às três contas operacionais sintéticas existentes até
2026-11-13T02:59:00Z (**12/11 às 23h59 em Brasília**). O prazo anterior expirou;
não há renovação automática. Contas, allowlist, imagens e banco foram preservados,
configuração anterior guardada para rollback e 111/111 verificações HTTPS
passaram com quatro logins, negativas por perfil, CSRF/refresh/logout e PDFs.
Usuários reais continuam Google; Administrador continua local. Credenciais não
integram a Wiki. A consulta atual tem um acesso de teste posterior à limpeza;
ele foi preservado, sem nova exclusão de dados.

#621/dc3dc0d implementa tela cheia opcional. Revisão independente: 637/637 testes
em 58 arquivos, lint/build aprovados; sem defeito técnico bloqueante encontrado.
Relatos locais de computador/tablet são atribuídos à solicitante; não houve novo
ensaio nativo/humano pela revisão. PR pronto para revisão, ainda sem merge/deploy.
#622 é convite separado após login, dependente de #621; não amplia esse PR.
#530/9a037c2 apenas sincroniza main e preserva código de contas; Python voltou a
passar sem remoção do analisador. Continua draft pelos critérios autenticados,
tablet/leitor de tela da gestão de contas, não pelo check antigo.

Em 06/11 a API autenticada do GitHub retornou zero alertas abertos de Dependabot
e code scanning. Isso não comprova indicadores Maintainability/Reliability ou
zero bugs. A proposta documental [#625](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/625)
mantém 17 critérios acadêmicos: 8 atendidos, 6 parciais, 3 pendentes = 11/17
(**65% ±5 pontos**, cerca de 35% restante). Escopo funcional mantém 14 capacidades:
11,5/14 (**82% ±8**, cerca de 18% restante), alterando só o papel de zero para
parcial por #611; store/API/tela continuam faltando. Não é porcentagem de
segurança, nota garantida ou previsão de horas. A produção institucional ainda
exige backup/recuperação externos, monitoramento/alertas, TLS automático e piloto.

## Balanço HTTPS e limpeza controlada — 04/11, #618

A main recebeu #608 por José. As fontes efetivamente instaladas continuam
frontend 83492f7 e backend 04d102b, sem nova imagem ou migration neste ciclo.
A avaliação por API aprovou 111/111 verificações dos quatro perfis antes da
limpeza e as mesmas 111/111 depois, sem somar como casos distintos: autenticação,
autorização, validação, consultas, PDFs, CSRF/refresh e logout. Negativas de
criação de usuário/concessão administrativa por operadores foram confirmadas.
TLS 1.3 e readiness 200; certificado com 81 dias restantes na verificação.

A pedido de José, removeram-se os dois acessos fictícios anteriores e apenas os
dois vínculos/veículos/condutores sem outras referências. As 12 contas foram
preservadas; não houve reset de senhas ou perda da auditoria anterior. Dois
registros de manutenção foram acrescentados. Backup restrito, restauração e
ensaio isolados antecederam a transação efetiva. Banco temporário removido;
backup no mesmo host não substitui o destino externo protegido pendente.

Histórico e acessos em aberto ficaram vazios, assim como as consultas de frota,
motoristas e eventos neste snapshot. Isso não comprova todos os contratos com
itens populados. PDF foi verificado por formato/headers, não por revisão visual.
Não houve novo login Google do titular, tablet, Narrador ou carga. Os achados
não autorizam produção institucional e não recalculam os percentuais históricos.

O #607 está em c13155d após merge normal com main: build sem avisos, formatação e
448 testes completos com cobertura/TRX e PostgreSQL passaram. Continua draft
por integração #613 e critérios humanos. O #611/dab9d96 tem domínio e aplicação
candidatos (96 Domain e 137 Application), sem store/API/DI ou importação no site.
[Relatório documental proposto #619](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/619).
Professores usarão e-mails Google consentidos e previamente autorizados; a
exceção dos operadores fictícios mantém 00h de 05/11 em Brasília, sem extensão.

## Merges de 04/11 — #616 e #614

A main c620c88 incorpora o runtime corrigido e o acesso sintético temporário.
São os mesmos incrementos já presentes no backend hospedado 04d102b, que também
preserva o callback candidato #599. Não houve nova promoção, migration, troca de
contas ou execução de testes de interface nesta sincronização. O frontend segue
83492f7 e a release estável v0.4.0. Os checks dos PRs incorporados e o relato de
uso não encerram as pendências de homologação observada dos outros incrementos.

O #608/fbe8e35 foi regularizado por Raíssa como ready para o recorte técnico do
classificador. Ele não comprova toda a gestão autenticada #530. O #530 ainda
precisa dos seus critérios e da atualização de base; #607/#613 e #611 não estão
no site. A sincronização pós-merge é rastreada em #617.

## Atualização de 04/11 — Usuários e permissões

O frontend `83492f77c6ca89b4c2284b9107d8726a6730d282` compõe #530/da663dc e
#608/fbe8e35 sobre o login hospedado d5a7ba5. Foi instalado sem substituir backend
04d102b ou banco, preservando o acesso temporário dos professores. O único conflito
na composição foi de imports de teste; AxiosError e waitFor foram preservados.
As branches da autora não foram alteradas e não houve merge de PR pelo agente.

Validações: 735 testes completos de 61 arquivos, lint/build, imagem AMD64 com
Trivy sem HIGH/CRITICAL e SBOM. A resposta real da consulta de usuários passou
no schema corrigido. Criação de conta sintética (201), mudança de perfil (200)
e desativação (204) foram exercitadas por API; as respostas passaram nos schemas.
A conta de ensaio ficou inativa, sem alterar os perfis compartilhados ou o titular
Google autorizado. Nenhum payload com identidade/credencial foi publicado.

O módulo público `/assets/index-DpfjJeXx.js` foi conferido por hash contra o
instalado. Rollback do frontend anterior registrado. José relatou que a lista,
Nova conta e Alterar perfil apareceram após Ctrl+F5. Isso confirma esse passo da
interface, não tablet/Narrador ou todos os fluxos de gestão por observação humana.

O erro conhecido da lista e a mensagem enganosa de rede foram tratados nesta
composição. #530/#608 continuam sujeitos aos critérios próprios de revisão e
homologação. #596, #607/#613 e #611 não foram instalados. Usuários reais continuam
Google; a exceção local dos três operadores sintéticos segue até 00h de 05/11,
com os limites de sessão descritos abaixo. Naquela implantação, a release estável e a main não mudaram; os merges posteriores estão no complemento acima.

## Etapa anterior do ensaio dos professores — 03/11 e 04/11/2026

O backend `04d102b7beabad6faa2a4c6d450d307b09126d9f` foi promovido explicitamente
na VM de homologação. Inclui o acesso temporário #614, o runtime corrigido #616
e preserva o callback #599. Nenhum desses PRs foi incorporado pelo agente. O
frontend `d5a7ba5` e o banco foram preservados, sem migration.

A regra definitiva continua Google pré-autorizado para usuários reais. A pedido
de José, somente três contas operacionais fictícias exatas recebem exceção local
até `2026-11-05T03:00:00Z` (00h de 05/11 em Brasília). Configuração desabilitada por
padrão e recusada em Production; host de testes usa Homologation explicitamente,
com cookies Secure. Sessão/refresh têm prazo limitado; tokens já emitidos conservam
validade curta normal. Não existe alegação de revogação instantânea por flag.

Os quatro perfis passaram por login, resumo, CSRF/refresh e logout HTTPS. Porteiro,
Vigilante e Transporte foram negados em `/users` (403); Administrador recebeu 200.
José relatou entrada pela tela como Porteiro. Esse relato não substitui ensaio
observado de todas as telas. Google continuou habilitado com callback HTTPS exato,
escopos mínimos e seleção de conta; não se declarou novo login Google do titular.

O candidato de aplicação passou em 414 testes completos. A imagem inicialmente
construída com runtime 10.0.12 em cache foi rejeitada pelo Trivy; a imagem instalada
informa ASP.NET/NETCore 10.0.14, zero HIGH/CRITICAL e SBOM SPDX 2.3 com 134 pacotes.
Artefato conferido por SHA-256 e ID da imagem, com rollback registrado. Não é uma
nova release estável ou garantia de ausência de todas as vulnerabilidades.

**Limitações:** frontend #530/#608/#613/#596 não foi instalado. A falha conhecida
na tela de contas persiste; revisão de correções e reconciliação em papel ainda
não são fluxos entregues no site. #530/da663dc passou na revisão local junto com
#608: 37 testes focados e mais 41 do classificador/reprodução. #613/680ba83 depende
da composição com #607, testes reais e acessibilidade humana da interface nova.

[Relatório técnico versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/72b9f65/docs/validation/professor-homologation-access-2026-11-03.md).
Credenciais, e-mails de titulares e dados de sessão não foram publicados. Divulgar
como avaliação controlada com dados fictícios, preservando produção institucional
como pendência. As fotografias abaixo são históricas e mantêm os SHAs de cada data.

## Fotografia — 03/11/2026

O merge #601 implementou `prompt=select_account` no backend da main, sem ampliar
escopos, usar domínio como permissão ou ativar outro cliente OAuth. Essa mudança
não foi implantada automaticamente: backend hospedado continua `0ca897d` (#599).

O #604 incorporou testes de autorização ampliados e o registro da auditoria.
Foram 631 testes no frontend candidato e 381 no backend candidato. Os 222 testes
de integração da matriz ampliada do #604 pertencem a outro snapshot e se
sobrepõem aos anteriores; não somar como testes únicos. As três funções
operacionais são impedidas de consultar contas, alterar perfis de terceiros e
consultar/exportar relatórios administrativos.

Na API hospedada, 12 de 13 consultas passaram nos schemas reais do frontend.
A lista de usuários respondeu 200, mas foi rejeitada pelos campos
`authenticationMethod` e `externalIdentityLinked`. O #530 contém a adequação,
mas ainda está fora do candidato hospedado. A classificação de erro como rede
foi reproduzida e registrada na #603. Dez negativas/filtros passaram; dois PDFs
responderam com assinatura, tipo e headers seguros, sem inspeção visual.
Seis consultas retornaram listas vazias: sua compatibilidade de itens não foi
comprovada. Controle do navegador indisponível não foi tratado como teste manual.

A #605 organiza todas as 39 issues e os 17 PRs da fotografia inicial em três
milestones, com [perguntas consolidadas](Pendencias-e-Decisoes-2026-11-03).
As respostas de José confirmam contingência em papel e lançamento posterior;
autorizam implementar solicitação/aprovação de correções com original preservado;
e mantêm o nome pendente. A implementação desses fluxos ainda não foi entregue
por essa organização. José depois definiu: Porteiro/Vigilante digitam o papel;
Transporte confere diariamente, sem bloquear o atendimento. Acesso aberto
permite saída enquanto aguarda conferência. Recusa conserva fatos e encaminha
correção justificada; conferir exige pessoa distinta. Exercício e aceite
observado permanecem pendentes.

O corpo da #581 foi reconciliado com sete critérios técnicos comprovados;
o critério de ensaio integrado permanece aberto. O login administrativo pela
interface foi relatado por José e os prints demonstraram a falha de contas e
a consulta de relatório, sem comprovar logout/troca de conta. As fotos e os
endereços das contas não foram publicados.

A seguir, o registro de 02/11 preserva os detalhes operacionais de implantação.
Ele é histórico; a referência da main em seu conteúdo não substitui a fotografia
atual e tampouco prova que os novos merges estejam em produção.

## Candidatos revisados após #606 — sem implantação

- **#607/1751960 (Refs #451/#609):** backend de pedidos/revisão, original e
  proposta preservados, revisão autorizada sem autoaprovação, consultas por escopo,
  idempotência e transação com auditoria. Duas migrations não aplicadas. Preserva
  autoria do encerramento após correção, com recuperação legada somente quando a
  auditoria é inequívoca. Suítes completas: 100 Domain, 90 Application e 241
  integração PostgreSQL/API aprovadas. Regressão primeiro reproduziu a autoria
  incorreta e passou após correção. Backend/contrato testados não significam
  interface disponível: #607 continua draft e depende da composição com Raíssa
  (#610). Uma falha de ordem na CI foi corrigida isolando os registros da fixture;
  o comando completo com cobertura passou localmente com 431/431 em 1751960.
  Os checks remotos do novo SHA não foram aguardados ou presumidos verdes.
- **#530/6e2de43 + #608/fbe8e35:** reprodução controlada identificou que
  CanceledError pode deixar nova confirmação disponível sem reconciliar uma
  mutação anterior; serviço mockado recebeu duas chamadas. Não é relato de
  alteração duplicada na VM. Revisão publicada e prompt preparado; manter draft.
- **#596/97bf735:** quatro arquivos de apresentação/documentação revisados;
  botão Google limitado a 18rem e coluna desktop ajustada. Sem bloqueio técnico
  no diff; evidências de zoom e testes são da autora, não nova observação
  independente. Versão ainda não hospedada nem aprovada visualmente neste ciclo.

O fluxo #100 em papel tem diretriz autorizada e ainda não foi implementado.
Não foi feita mudança de banco, conta, nuvem ou versão hospedada neste ciclo.

## Registro técnico — 02/11/2026

Esta fotografia atualiza os resumos anteriores. As seções datadas ao final
permanecem históricas: suas pendências de sincronização não substituem os SHAs
conferidos abaixo. Fontes: merges confirmados no GitHub, arquivos da main
`34ab8a1`, PRs e inspeção do candidato via OCI/Bastion. O primeiro sucesso Google
foi relatado pelo titular no candidato anterior e a vinculação foi confirmada
pela API. No frontend atualizado, o titular também confirmou entrada Google,
continuidade em várias recargas e recuperação por nova autenticação depois de
recargas forçadas. É relato do titular, sem captura de credenciais ou sessão.

### Main, candidato e hospedagem

| Camada                     | Referência conferida                                                                                                                                                                                              | Limite da evidência                                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Main                       | `34ab8a1`                                                                                                                                                                                                         | Inclui #570/#571/#574/#577/#580 e #590/#589/#584; não implica implantação                                                     |
| Candidato integrado        | [#585](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/585), `d5a7ba5f6582639287934d8413d0008922b61db8`, draft, relacionado à [#581](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/581) | Compõe main e #474/#494/#567/#592 e ajustes #589/#590; não substitui revisões individuais nem inclui #568, #530, #507 ou #572 |
| Frontend hospedado         | Imagem candidata AMD64 da fonte `d5a7ba5`; módulo público `/assets/index-BvBNlPTd.js`                                                                                                                             | Implantação verificada e sucesso/recargas relatados pelo titular; cenários negativos e dispositivos pendentes                 |
| Backend e banco hospedados | Backend candidato `0ca897d4518dafb3c7ab127259a0dd26f71a25f1` (#599), .NET 10.0.14; Google habilitado                                                                                                              | Atualização somente do backend; banco e frontend preservados, rollback para o backend anterior preparado                      |

Transferência e integridade das imagens, snapshot com restauração isolada,
leitura protegida dos segredos, ativação e rollback foram registrados. As
identidades consentidas foram pré-autorizadas como Google/Porteiro. O primeiro
sucesso real do titular não conclui negação de identidade não autorizada, troca
de conta, recarga e homologação dos quatro perfis. A política de contas locais
operacionais muda com Google habilitado; o Administrador local foi preservado.

A correção #590 encaminha a conclusão Google ao backend, evitando SPA/404.
A política WAF #589 separa tentativas interativas de consultas e renovação:
31 casos de escopo passaram e 35 consultas de provedores retornaram 200.
Proteções de conteúdo e limites da API foram preservados; reconciliar o pacote
do Resource Manager antes de novo plano/apply para não restaurar a regra antiga.

A composição corrigida passou em 131 testes focados de cinco arquivos, lint e
build. A imagem frontend foi verificada com Trivy 0.76.1, sem HIGH/CRITICAL na
consulta, e SBOM SPDX. A implantação exigiu os checks pertinentes ao frontend
AMD64 e ao smoke integrado; uma execução de outra arquitetura em andamento não
foi apresentada como concluída nem utilizada na VM. Após a atualização, o smoke
Administrativo confirmou login, consulta, CSRF, refresh, logout e negação após
logout. Esses testes não substituem Google real ou aceitação institucional.

A perda de resposta após rotação foi reproduzida em banco descartável na #591:
o cookie antigo é rejeitado, a família revogada e um novo login recupera acesso.
Sete testes passaram; isso não prova a causa de toda saída de sessão relatada.
O PR #595 preserva a política de replay e segue draft enquanto a causa exata do
incidente real não estiver atribuída; o relato HTTPS já foi registrado separadamente.

### Atualização controlada do backend — #593/#599

O backend `0ca897d` foi implantado preservando frontend `d5a7ba5`, banco e
key ring. Um snapshot lógico com restauração descartável foi repetido antes da
atualização; permanece uma salvaguarda no mesmo host, não backup externo.
A imagem .NET 10.0.14 foi conferida por ID e SHA-256 do arquivo, com zero
HIGH/CRITICAL no Trivy e SBOM SPDX de 134 pacotes. Um primeiro build com runtime
10.0.12 do cache local foi rejeitado antes de implantação; a CI já usa pull da
base, e a reconstrução local utilizou `--pull`. Não se sobrescreveu release.

Passaram 35 testes OIDC e todos os 213 testes de integração. Na borda HTTPS,
um retorno `access_denied` com estado/correlação válidos redirecionou ao login;
repetição e falta de estado retornaram 401. Isso é ensaio de protocolo com o
middleware real, sem autenticar no Google. O Administrador local, CSRF/refresh,
logout e rejeição após logout foram revalidados. O cancelamento na tela real do
Google, a mensagem acessível e a nova tentativa com titular continuam pendentes;
#599 permanece draft. A inspeção não substitui homologação institucional.

### Incorporações confirmadas nesta revisão

- #590 incorpora o proxy exato de `/auth/google/complete` e o smoke contra
  fallback indevido para a SPA; #589 incorpora o escopo de limitação interativa
  do WAF e seus testes JMESPath; #584 documenta permissões de leitura de segredos
  para o usuário não root da aplicação. A main está em `34ab8a1`. Os merges não
  substituem os componentes já identificados na hospedagem nem publicam release.
- Uma consulta administrativa somente leitura na janela do ensaio da #591
  encontrou quatro eventos `TokenReuseDetected` e dois `LoginSucceeded`, em
  evidência agregada sem identidade. Isso confirma o acionamento da revogação
  por reutilização e é compatível com o relato de recuperação, mas não identifica
  qual recarga, aba ou interrupção originou cada reapresentação. O #595 foi
  sincronizado com a main e continua separado da implantação.
- O cancelamento de consentimento que apresenta JSON está na #593; a correção
  backend do PR draft #599 foi implantada como candidato 0ca897d. O visual desktop #596 é
  separado, também não implantado, e não comprova correção do cancelamento ou
  validação completa dos fluxos Google.

- [#571](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/571), merge
  `8fe47c6`: atualiza Microsoft.Testing.Extensions.TrxReport de 2.5.1 para 2.5.2
  nos três projetos de teste. Não acrescenta fluxo funcional nem comprova aumento
  da cobertura por si só.
- [#577](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/577), merge
  `b4c34bd`: incorpora o
  [roteiro OIDC](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/e0156b143f88ff05dc975571a13036f6806ddd9d/docs/operations/google-oidc-setup.md)
  e a evidência de preparação/recuperação. A restauração isolada confirmou
  20 migrations e 13 tabelas; o banco temporário foi removido e o banco
  operacional foi preservado. O exercício no mesmo host não conclui o
  [backup externo #311](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/311),
  PITR ou RTO institucional. Para novas contas operacionais Google, o backend
  candidato deve estar habilitado e a resposta da API deve confirmar método
  Google; habilitar o provedor não converte contas locais antigas.
- [#580](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/580), merge
  `e0156b1`: incorpora a
  [triagem datada do backlog e workspace](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/e0156b143f88ff05dc975571a13036f6806ddd9d/docs/development/backlog-review-2026-11-02.md),
  as convenções de contribuição e ajustes de ignore. P1/P2/P3 indica sequência
  de trabalho, não percentual funcional. Encerramento como não planejado não
  representa implementação; arquivos locais arquivados não integram o produto.

### PRs de frontend ainda separados

| PR                                                                     | SHA conferido                              | Estado e dependência                                             |
| ---------------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------- |
| [#474](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/474) | `89170750f8818548beb455a1d9321b33042c4cfc` | Draft, base main; Google real pendente                           |
| [#494](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/494) | `b1b3f5f6c33e9c7d2765d47407a1b724aa2e383c` | Ready somente no escopo visual, empilhado em #474                |
| [#567](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/567) | `a515f87ec093046223550b8173400bc53923c78f` | Draft, empilhado em #474; aceite integrado de navegação pendente |
| [#568](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/568) | `b40d2ed30ecc5b55e19755905bc7c780a106166c` | Draft, base main; fora do #585, com validação própria pendente   |

A correção revisada de foco #570 está na ancestralidade desses candidatos.
Os resultados da reprodução #569 e do candidato atualizado foram registrados
na [#555](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/555);
isso não estabelece causa única para todas as falhas históricas.
As evidências de tablet/Narrador reportadas por Raíssa e os ensaios de zoom do
login mantêm sua atribuição e snapshot original; não são observação independente
nova nem aceite da prateleira #568.

Google real requer titular presente, conta exata ativa e pré-autorizada na
aplicação, perfil retornado pela API e observação de sucesso, negação, refresh,
logout e Administrador local. Consentimento ou domínio não concedem acesso.
Backup externo, operação monitorada e homologação institucional permanecem
pendentes. Esta revisão não altera percentuais acadêmicos ou funcionais.
Rastreabilidade: [#582](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/582).

## Resumo executivo

O projeto digitaliza o controle de acesso de **veículos** do IFPE Campus Belo
Jardim. O MVP técnico possui frontend React, API ASP.NET Core em .NET 10,
PostgreSQL 16, Entity Framework Core, containers e integração contínua.

Estão integrados os fluxos autenticados de entrada e saída geral, acessos em
aberto, histórico, correção descritiva, encerramento excepcional auditado, frota,
motoristas autorizados, utilizações institucionais, autorizações de eventos,
resumo diário, administração de contas e consulta restrita da auditoria.

As superfícies de autenticação, navegação, operação, supervisão e administração
usam o sistema visual semântico modernizado. O painel administrativo apresenta
somente agregados reais da API — fluxo horário, categorias de acesso, tipos de
veículo e série de 14 dias — sem fabricar valores quando não há registros. Os temas Claro, Escuro e Automático estão implementados desde o PR #436; a aceitação institucional do desenho permanece separada.

A autenticação usa access token curto e renovação no servidor por cookie
protegido, com rotação, revogação, proteção CSRF, logout, credencial temporária
expirável e troca obrigatória no primeiro acesso. A autorização é aplicada pela
API; esconder um botão no frontend não concede nem remove permissão.

As chaves que protegem cookies e tokens antifalsificação persistem em um key ring
durável compartilhável, criptografado com certificado X.509 externo. A
substituição do contêiner foi validada tecnicamente. A homologação na OCI usa
armazenamento persistente para o key ring e segredos montados somente leitura; a
gestão definitiva por serviço institucional de segredos permanece pendente.

O PR #518 removeu senha do banco, connection string, chave JWT e segredo Google
OIDC das variáveis de ambiente no Compose versionado da `main`. No código novo,
esses valores são lidos de arquivos somente leitura com validação de tamanho, conteúdo,
ambiguidade, links simbólicos e permissões Unix. A CI Linux, 13 testes focados e
um ensaio descartável validaram falha fechada, ausência de vazamento, rotação e
rollback. A medida reduz a superfície de exposição, mas não substitui um cofre
institucional nem autoriza produção. A migração dessa configuração para a VM
continua condicionada à próxima release; o ensaio descartável não prova sua
implantação no ambiente compartilhado.

O PR #491 integrou a identidade gerenciada usada pelo OCI Run Command. A
política permite somente que a instância de homologação consuma suas próprias
execuções; o agente opera como usuário isolado sem Docker, `sudo` ou acesso aos
arquivos protegidos. Administração da stack permanece reservada ao OCI Bastion
com sessão curta e operador individual.

No dispositivo compartilhado da portaria, somente interação humana válida
renova a atividade local. A interface encerra a sessão após 15 minutos de
inatividade e o servidor mantém o limite absoluto de 12 horas, sem permitir que
polling, renovação em segundo plano ou sincronização entre abas prolonguem o uso.

A aplicação ainda **não está liberada para produção institucional**. A
homologação observada dos quatro perfis, as regras finais de identidade, o
provisionamento do backup externo, o exercício de contingência, a renovação
automática do certificado e a operação monitorada continuam registrados como
pendências. Retenção, papéis e
metas de continuidade já possuem direção operacional no PR #313. O PR #389
acrescentou um protocolo versionado para treinamento, observação paralela e
piloto controlado, sem autorizar dados reais ou substituição das planilhas.

A ADR 0004, incorporada pelo PR #392, registrou a alternativa inicial. Ela foi
substituída antes da implantação pela ADR 0006, que inclui WAF e Load Balancer
com origem privada. O ambiente técnico foi
provisionado com VM Ubuntu privada, entrada pública somente pelo Load Balancer
HTTPS protegido pelo WAF e administração temporária pelo OCI Bastion. PostgreSQL,
backend, Docker e interfaces administrativas não possuem exposição pública.

O hostname temporário `dat.ernandescosta.me` usa certificado público confiável.
O backend aceita somente hosts explicitamente configurados, processa o protocolo
HTTPS encaminhado pelo proxy privado e permanece sem porta publicada. Em
28/10/2026, readiness, login fictício, CSRF, refresh e logout foram validados de
ponta a ponta. O callback `/signin-google` possui encaminhamento implementado
na `main`, que precisa entrar na próxima imagem implantada. A autenticação
Google possui cliente OAuth web e consentimento externo cadastrados em 30/10/2026, com segredo sob guarda restrita fora do Git. A habilitação no runtime e os testes reais do provedor continuam pendentes. A base do WAF está provisionada; sua homologação operacional continua
na Issue #468.

A VM ainda executa as imagens `0.4.0` com ajuste temporário de Nginx montado
somente leitura. A próxima promoção precisa substituir esse ajuste pela
configuração da imagem, preparar os arquivos de segredos e validar o conjunto
de configurações do rollback. O PR #527 registra esse procedimento no
[guia de implantação](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/versioned-container-deployment.md#primeira-promoção-após-os-ajustes-de-https).

O [preflight da homologação OCI](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/oci-homologation-preflight.md),
incorporado pelo PR #395, tornou essa verificação reproduzível e sanitizada. Os
gates de leitura, plano e aplicação autorizada foram executados antes do
provisionamento. Evidências públicas não incluem IPs, OCIDs, credenciais nem
identificadores da conta.

## Estado confirmado na `main`

| Área                      | Evidência atual                                                                                                                                                                                                                                                                                                        | Situação                                                                                                                                                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Backend                   | .NET 10, Clean Architecture adaptada e 368 testes aprovados no backend na execução 41217458021 (SHA a82c75e)                                                                                                                                                                                                           | Implementado e validado na CI                                                                                                                                                                                                                              |
| Frontend                  | React, TypeScript, Vite, sistema visual semântico, carregamento sob demanda por rota, acessibilidade automatizada e 572 testes em 54 arquivos (execução local na main ad54c41)                                                                                                                                         | Implementado e validado na CI; aceitação institucional continua evolutiva                                                                                                                                                                                  |
| Banco                     | PostgreSQL 16, 13 entidades e 20 migrations versionadas na main                                                                                                                                                                                                                                                        | Banco ativo na homologação; aplicação das 20 migrations na VM não reaferida nesta auditoria; produção pendente                                                                                                                                             |
| Segurança                 | STRIDE, autenticação renovável, key ring persistente protegido por X.509, segredos de runtime por arquivos somente leitura, RBAC no servidor, auditoria, rate limiting, CodeQL, Dependency Review, Trivy, SBOM, proveniência, ZAP passivo, Push Protection e correções automáticas do Dependabot                       | Controles técnicos implementados; cofre institucional, provisionamento de produção e risco operacional residual permanecem pendentes                                                                                                                       |
| Governança do repositório | `SECURITY.md`, `CONTRIBUTING.md`, CODEOWNERS para roteamento por área, revisão obrigatória por pares, invalidação de aprovação obsoleta, resolução de conversas e actions fixadas por SHA                                                                                                                              | Implementado; não substitui governança operacional do ambiente institucional                                                                                                                                                                               |
| Recuperação de dados      | Dump custom, manifesto SHA-256, restauração isolada, rejeição de adulteração e baseline Terraform para bucket privado, Vault, IAM e alerta                                                                                                                                                                             | Ensaio e configuração reproduzível implementados; recursos OCI e restauração externa ainda não comprovados                                                                                                                                                 |
| Continuidade              | Cinco anos para registros/papel, 90 dias para logs, 35 dias para backups, RPO-alvo de 1 hora e RTO-alvo de 4 horas                                                                                                                                                                                                     | Direção aprovada; OCI, PITR e exercício pendentes nas Issues #311 e #312                                                                                                                                                                                   |
| Containers                | Imagens de backend e frontend para AMD64 e ARM64, smoke test e publicação no GHCR                                                                                                                                                                                                                                      | Cadeia técnica implementada                                                                                                                                                                                                                                |
| Execução versionada       | Compose de produção consome imagens versionadas do GHCR sem recompilar no servidor                                                                                                                                                                                                                                     | Implantado na homologação técnica; promoção continua manual e controlada                                                                                                                                                                                   |
| Topologia OCI             | VM Ubuntu privada, hostname temporário com certificado público confiável, OCI Load Balancer HTTPS, WAF, OCI Bastion e serviços internos não publicados, conforme a [ADR 0006](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/decisions/0006-oci-waf-protected-homologation-edge.md) | Provisionada para homologação técnica; renovação automática do certificado, backup externo e operação monitorada permanecem pendentes                                                                                                                      |
| Documentação da API       | OpenAPI nativo e Swagger UI com Bearer JWT, identificadores, resumos e agrupamentos verificados, restritos a `Development`                                                                                                                                                                                             | Implementado para desenvolvimento e QA; indisponível em produção                                                                                                                                                                                           |
| Release                   | [`v0.4.0`](https://github.com/ifpebj-ti/controle-acesso-veiculos/releases/tag/v0.4.0) com imagens AMD64/ARM64 no GHCR e SBOM/proveniência verificáveis no GitHub Artifact Attestations                                                                                                                                 | Release técnica implantada em homologação, não produção                                                                                                                                                                                                    |
| Homologação e piloto      | Ambiente técnico saudável, roteiro dos quatro perfis e [protocolo acompanhado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/guided-operational-pilot.md) disponíveis                                                                                                                | Sessão formal observada, uso de dados reais e autorização de cada fase permanecem pendentes nas Issues [#162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162) e [#388](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/388) |

## Fluxos do MVP

### Acesso geral

- busca ou cadastro mínimo de pessoa e veículo;
- registro de entrada com placa, condutor, categoria e objetivo;
- vínculo opcional com autorização de evento;
- consulta de acessos em aberto e registro normal de saída;
- histórico filtrado e correção descritiva auditada;
- encerramento excepcional com motivo e observação quando a saída não foi registrada no momento correto;
- horário observado opcional: quando não há fonte confiável, o sistema registra “horário desconhecido” e nunca cria uma estimativa.

### Frota institucional

- manutenção controlada de veículos e motoristas autorizados;
- registro de saída e retorno, itinerário e quilometragem;
- consultas de utilizações abertas e históricas;
- separação entre cadastro de pessoa e autorização para conduzir.

### Apoio e supervisão

- autorizações de eventos com período, regras e cotas protegidas contra consumo concorrente;
- resumo operacional diário sem exposição desnecessária de pessoas;
- administração de contas e credenciais temporárias;
- auditoria consultável somente por perfil autorizado.

## Perfis atuais

| Perfil              | Responsabilidade vigente no MVP                                                                                                                                                                |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Porteiro            | Opera os fluxos gerais e institucionais da portaria e consulta as informações necessárias ao atendimento                                                                                       |
| Vigilante           | Possui o mesmo fluxo operacional do Porteiro quando o substitui                                                                                                                                |
| Setor de Transporte | Supervisiona, consulta históricos, corrige objetivo, categoria e observação com justificativa e auditoria e mantém frota e motoristas; não registra entrada, saída ou encerramento excepcional |
| Administrador       | Gerencia contas, autorizações de eventos e operações técnicas excepcionais permitidas pela API                                                                                                 |

A matriz continua revisável durante a homologação. O Administrador não deve ser
usado como conta compartilhada da operação cotidiana.

## Classificação das informações

| Classe                        | Significado neste projeto                                     | Exemplos                                                                                     |
| ----------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Implementado                  | Existe na `main` e possui evidência técnica                   | fluxos do MVP, autenticação, migrations, CI e containers                                     |
| Confirmado institucionalmente | Decisão registrada a partir das conversas com os responsáveis | foco inicial em veículos; Vigilante substitui o Porteiro; Transporte supervisiona o processo |
| Hipótese em validação         | Solução reversível levada ao usuário para avaliação           | nomes de categorias, opções rápidas e organização de algumas telas                           |
| Pendente institucional        | Exige responsável, regra ou infraestrutura do IFPE            | identidade institucional, retenção, backup externo, contingência e ambiente final            |
| Futuro                        | Não pertence ao MVP atual                                     | pedestres, bicicletas, câmera, LPR, catraca e automação física                               |

## Documentos canônicos

Esta é a única tabela de versões vigente. Se um rodapé histórico mencionar uma
versão anterior, ele registra a evolução e não substitui esta relação.

| Documento                                                                                            | Versão vigente | Situação                                                                                                          |
| ---------------------------------------------------------------------------------------------------- | -------------: | ----------------------------------------------------------------------------------------------------------------- |
| [Visão do Projeto](Visao-do-Projeto)                                                                 |            0.3 | Visão consolidada; regras detalhadas continuam revisáveis                                                         |
| [Processo Atual da Portaria](Processo-Atual-da-Portaria)                                             |            0.5 | Levantamento dos formulários e do trabalho atual                                                                  |
| [Requisitos e Backlog](Requisitos-e-Backlog)                                                         |            0.5 | Requisitos sincronizados com o MVP; backlog vivo permanece nas Issues                                             |
| [MVP e Fluxo Digital](MVP-e-Fluxo-Digital)                                                           |            0.2 | Recorte inicial preservado como baseline de produto                                                               |
| [Regras de Negócio](Regras-de-Negócio)                                                               |            0.3 | Regras preliminares e rastreáveis                                                                                 |
| [Análise de Concorrência](Analise-de-Concorrencia)                                                   |            0.6 | Base histórica e complemento de seis produtos em 31/10; não cria requisito sem validação                          |
| [Arquitetura de Software — arc42](Arquitetura-de-Software)                                           |            2.5 | Arquitetura implementada, fundação técnica do frontend e topologia de homologação documentadas; produção pendente |
| [Modelo de Dados](Modelo-de-Dados)                                                                   |            1.3 | Modelo físico e histórico conceitual separados                                                                    |
| [Decisão de Stack Tecnológica](Decisão-de-Stack-Tecnológica)                                         |            0.6 | Stack implementada; implantação institucional pendente                                                            |
| [Matriz de Ferramentas Técnicas](Matriz-de-Ferramentas-Técnicas)                                     |            0.4 | Ferramentas técnicas e cadeia de entrega documentadas                                                             |
| [Segurança e Privacidade](Seguranca-e-Privacidade)                                                   |            2.4 | Controles técnicos, continuidade aprovada e riscos residuais documentados                                         |
| [Modelagem de Ameaças](Modelagem-de-Ameaças)                                                         |            3.9 | TM-24 associada ao navegador; 27 ameaças sem redução de escores                                                   |
| [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro)   |            1.2 | Baseline segura de desenvolvimento                                                                                |
| [Estratégia de Testes](Estrategia-de-Testes)                                                         |           0.36 | Suítes, contraste semântico e barreiras da CI documentados                                                        |
| [Guia de Execução, Configuração, Deploy e Operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao) |           0.32 | Local, CI, release, preflight OCI e direção de continuidade documentados; produção pendente                       |
| [Manual de Uso](Manual-de-Uso)                                                                       |            2.7 | Uso do MVP técnico e correção supervisionada documentados; não autoriza operação real                             |
| [Retenção, Backup e Continuidade](Retencao-Backup-e-Continuidade)                                    |       contínuo | Direção operacional aprovada; provisionamento e exercício pendentes                                               |
| [Observabilidade](Observabilidade)                                                                   |       contínuo | Instrumentação disponível; operação externa pendente                                                              |

## Evidências da Unidade 1

### Engenharia de Software

| Entrega exigida                            | Evidência verificável                                                                                                                                                                                                                                                                                                  | Avaliação                                                |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Documento de Visão do Projeto              | [Visão do Projeto](Visao-do-Projeto)                                                                                                                                                                                                                                                                                   | Atendido                                                 |
| Análise de Concorrência                    | [Análise de Concorrência](Analise-de-Concorrencia)                                                                                                                                                                                                                                                                     | Atendido                                                 |
| Backlog do Produto e requisitos no Project | [Requisitos e Backlog](Requisitos-e-Backlog), [Issues](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues) e [Projects da organização](https://github.com/orgs/ifpebj-ti/projects)                                                                                                                           | Atendido; Project exige acesso compatível da organização |
| Arquitetura e Modelagem de Dados           | [arc42](Arquitetura-de-Software), [Modelo de Dados](Modelo-de-Dados), [solução backend](https://github.com/ifpebj-ti/controle-acesso-veiculos/tree/main/src/backend) e [migrations](https://github.com/ifpebj-ti/controle-acesso-veiculos/tree/main/src/backend/ControleAcessoVeiculos.Infrastructure/Data/Migrations) | Atendido e superior ao mínimo documental                 |

### Segurança

| Entrega exigida                                         | Evidência verificável                                                                                                                                                                                                                                                                                         | Avaliação                                                                                                              |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Modelagem de Ameaças                                    | [Documento STRIDE](Modelagem-de-Ameaças), [fonte revisável](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/threat-model.md) e [modelo Threat Dragon](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/controle-acesso-veiculos-threat-model.json) | Atendido                                                                                                               |
| Guia de Boas Práticas de Desenvolvimento Seguro         | [Guia na Wiki](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro) e [fonte revisável](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/secure-development-guide.md)                                                                                                                | Atendido                                                                                                               |
| Zero vulnerabilidades críticas aferidas pelo Dependabot | [Dependabot](https://github.com/ifpebj-ti/controle-acesso-veiculos/security/dependabot) e [Dependency Review](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/workflows/dependency-review.yml)                                                                                                  | Atendido na fotografia autenticada de 31/10/2026: 0 alertas abertos; evidência deve ser conferida novamente na entrega |

### Infraestrutura

| Entrega exigida                                                       | Evidência verificável                                                                                                                                                                                                                                                                                                                                                                                                            | Avaliação                                                                               |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Aplicação conteinerizada                                              | [Dockerfiles e Compose](https://github.com/ifpebj-ti/controle-acesso-veiculos/tree/main/infrastructure/docker)                                                                                                                                                                                                                                                                                                                   | Atendido                                                                                |
| Guia de execução, configuração e operação                             | [Guia de Execução](Guia-de-Execucao-Configuracao-Deploy-e-Operacao) e [README](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/README.md)                                                                                                                                                                                                                                                                        | Atendido                                                                                |
| Início da esteira CI/CD: lint, build, testes, imagem, scan e registry | [Workflows](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions), [CI backend](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/.github/workflows/ci-backend.yml), [CI frontend](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/.github/workflows/ci-frontend.yml) e [containers](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/.github/workflows/ci-containers.yml) | Atendido e ampliado com Trivy, SBOM, proveniência, multi-arquitetura, smoke test e GHCR |

**Conclusão acadêmica:** pelas evidências versionadas, os itens documentais e
técnicos solicitados para a Unidade 1 estão atendidos. Essa conclusão não equivale
a homologação operacional nem a autorização de produção.

A versão detalhada e revisável desta matriz está no repositório em
[`docs/validation/unit-1-readiness.md`](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/unit-1-readiness.md).

## Evidências da Unidade 2

A auditoria de **31/10/2026** preserva a classificação dos 17 itens obrigatórios da fotografia de 26/10, sem contabilizar drafts ou revisão documental como implantação. Cada
item recebe `1` quando atendido, `0,5` quando parcial e `0` quando pendente:

- **8 atendidos:** rastreabilidade story → PR → testes → pipeline → demo; tags,
  releases e changelog; inventário Dependabot sem alertas abertos na consulta
  autenticada; SSL, domínio e proxy reverso; guia de segurança e privacidade; VM
  IaaS; aplicação conteinerizada; domínio com resolução funcional;
- **6 parciais:** estratégia de testes; manual de uso; zero bugs críticos;
  observabilidade; cobertura de 90% no recorte crítico; software acessível e
  utilizável antes do piloto;
- **3 pendentes:** indicadores Maintainability/Reliability acima de Good,
  plataforma protegida de gerenciamento de contêineres e teste de carga k6 com
  resultados observados.

O cálculo é **11 / 17 = 64,7%**, com incerteza estimada de **±5 pontos
percentuais**. Ele mede o marco acadêmico da Unidade 2; não representa volume de
código, aceite institucional ou prontidão para produção. Trabalho aberto ou
draft permanece parcial ou pendente até possuir evidência incorporada.

A matriz detalhada e revisável está em
[`docs/validation/unit-2-readiness.md`](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/unit-2-readiness.md).

## Pendências que não invalidam a Unidade 1

- [Issue #162](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/162): homologação observada dos quatro perfis;
- [Issues #266 e #267](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/266): identificador institucional no backend e no frontend;
- [Issue #269](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/269): acesso excepcional após o fechamento da portaria;
- [Issues #443/#496](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/443): relatórios já implementados, com homologação e refinamento dos PDFs pendentes;
- [Issue #275](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/275): estudantes autorizados a conduzir;
- [Issue #30](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/30): retenção, backup externo, recuperação e contingência;
- [Issue #382](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/382): ambiente econômico e seguro de homologação na OCI;
- [Issue #100](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/100): reconciliação posterior à contingência;
- [Issue #121](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/121): sincronização do Figma após homologação.

Pedestres e bicicletas permanecem como evolução futura na
[Issue #273](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/273).
Câmeras, leitura automática de placas e controle físico também permanecem fora
do MVP atual.

## Produção institucional

Antes de uso real ainda será necessário, no mínimo:

1. homologar os fluxos e permissões com representantes dos quatro perfis;
2. consolidar domínio/governança institucionais, promoção de segredos por arquivo e renovação TLS; a homologação temporária já possui HTTPS confiável;
3. provisionar backup externo, PITR e monitoramento conforme as decisões aprovadas;
4. operar logs, métricas, alertas e resposta a incidentes;
5. aplicar migrations de forma controlada, com backup e rollback revisados;
6. exercitar recuperação e contingência na segunda unidade com os responsáveis;
7. registrar aceite institucional e critérios de suporte.

O [runbook do piloto acompanhado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/validation/guided-operational-pilot.md)
define quatro etapas após a preparação: treinamento com dados fictícios,
observação paralela, piloto operacional controlado e encerramento. A etapa com
dados operacionais reais só pode começar após autorização institucional e
comprovação de infraestrutura, backup, contingência e suporte.

O arquivo `infrastructure/docker/docker-compose.production.yml` melhora a
reprodutibilidade ao consumir imagens versionadas do GHCR. Ele não substitui
essas decisões; a implantação atual é exclusivamente de homologação técnica.

## Linha do tempo resumida

| Período            | Evolução preservada                                                                                                                                                                                                                                   |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Agosto de 2026     | Levantamento, visão, requisitos, arc42, modelo de dados, persistência e primeiros fluxos verticais                                                                                                                                                    |
| Final de agosto    | Frota, motoristas, históricos, eventos, resumo operacional, testes PostgreSQL e cadeia inicial de containers                                                                                                                                          |
| Início de setembro | Frontend integrado, acessibilidade, contas, auditoria, dados fictícios e roteiro de homologação                                                                                                                                                       |
| 13–16 de setembro  | Sessão renovável, observabilidade, recuperação local e baseline passiva do OWASP ZAP                                                                                                                                                                  |
| 21 de setembro     | Release técnica `v0.2.0`, credenciais temporárias e troca obrigatória no primeiro acesso                                                                                                                                                              |
| 24 de setembro     | Compose versionado de produção e encerramento excepcional auditado integrados à `main`                                                                                                                                                                |
| 29 de setembro     | Release técnica `v0.3.0`, publicação GHCR somente por release e documentação da Unidade 1 consolidadas                                                                                                                                                |
| 30 de setembro     | Packages limpos de referrers OCI auxiliares; imagens SemVer preservadas e atestações mantidas no serviço do GitHub                                                                                                                                    |
| 1º de outubro      | Baseline reproduzível de backup protegido na OCI e protocolo de piloto operacional acompanhado incorporados à `main`; provisionamento e execução permanecem pendentes                                                                                 |
| 2 de outubro       | ADR 0004 incorporada pelo PR #392 com topologia proposta, alternativas e gate de preflight para a homologação OCI; nenhum recurso criado                                                                                                              |
| 3 de outubro       | Roteiro de preflight OCI incorporado pelo PR #395, separando consulta somente leitura, revisão do plano e aplicação autorizada; execução ainda pendente                                                                                               |
| 3 de outubro       | Correção descritiva supervisionada pelo Setor de Transporte integrada pelo PR #396, sem ampliar entrada, saída ou encerramento excepcional                                                                                                            |
| 5 de outubro       | Lint de artefatos gerados corrigido, tokens semânticos com testes de contraste incorporados e rotas autenticadas divididas para reduzir o carregamento inicial pelos PRs #398, #408 e #399                                                            |
| 5 de outubro       | Login adaptado a telas com pouca altura pelo PR #411, preservando dimensões dos controles e usando rolagem vertical natural, sem escala global; a aprovação institucional do desenho permanece pendente                                               |
| 12–13 de outubro   | Modernização de autenticação, navegação, operação, supervisão e administração incorporada pelos PRs #419, #420 e #426; agregados operacionais reais adicionados à API pelo PR #425; baseline frontend elevada a 495 testes em 48 arquivos             |
| 23 de outubro      | Release técnica `v0.4.0` publicada e implantada em homologação na OCI, com VM privada, Load Balancer HTTPS, WAF, Bastion e stack conteinerizada saudável; baseline frontend elevada a 553 testes em 53 arquivos                                       |
| 26 de outubro      | Hostname temporário e certificado público confiável validados; Dependabot, Code Scanning e Secret Scanning consultados sem alertas abertos; matriz da Unidade 2 atualizada para 64,7% ±5 pontos percentuais, sem contar trabalho draft como concluído |
| 27 de outubro      | PR #518 incorporado: segredos de runtime removidos das variáveis de ambiente do Compose de produção, arquivos protegidos validados em Linux e rotação/rollback ensaiados sem expor valores                                                            |
| 27 de outubro      | PR #491 incorporado: OCI Run Command validado com identidade gerenciada e menor privilégio; administração de Docker e segredos preservada no canal temporário do Bastion                                                                              |
| 28 de outubro      | PRs #520, #524 e #521 incorporados: hostname explícito corrigido, origem HTTPS preservada na fronteira privada e callback Google encaminhado fora do fallback da SPA; ciclo de sessão validado no domínio público com dados fictícios                 |
| 28 de outubro      | PR #527 incorporado: documentação diferencia a release implantada, o ajuste temporário de HTTPS e o código da próxima imagem; migração de segredos e remoção do ajuste exigem promoção revisada                                                       |

O detalhamento histórico permanece verificável no
[histórico da Wiki](https://github.com/ifpebj-ti/controle-acesso-veiculos.wiki.git),
nas [issues encerradas](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues?q=is%3Aissue%20state%3Aclosed)
e nos [pull requests incorporados](https://github.com/ifpebj-ti/controle-acesso-veiculos/pulls?q=is%3Apr%20is%3Amerged).

## Próximos passos recomendados

1. automatizar renovação, alerta e rollback do certificado público confiável;
2. concluir o treinamento e a homologação manual da Issue #162 com evidências sanitizadas;
3. provisionar backup externo, PITR, monitoramento e alertas e executar o exercício de recuperação;
4. executar o piloto em fases conforme a Issue #388, sem antecipar dados reais;
5. concluir Google OIDC e a governança das contas antes de ampliar o público;
6. validar carga, custo, capacidade e procedimento de atualização e rollback;
7. sincronizar o Figma apenas depois dos fluxos aprovados.

Esta página deve ser atualizada após mudanças relevantes na `main`. Percentuais
de progresso, quando utilizados em apresentações, são estimativas e devem trazer
critério, evidência e incerteza; não substituem os estados verificáveis acima.

## Atualização de 30/10/2026 — PRs #531, #533 e #535

A `main` em `db20ff7` incorpora a remoção do provider demonstrativo sem uso
(#531), o Compose opcional para Google com segredo por arquivo e validação da
configuração na CI (#533) e o runbook de contingência alinhado aos quatro perfis
(#535). Esses merges não atualizam automaticamente a VM nem a release `0.4.0`.

O cliente OAuth web da homologação foi cadastrado com retorno exato
`https://dat.ernandescosta.me/signin-google`, público externo em modo de teste e
segredo fora do Git. Isso confirma cadastro no provedor, não autenticação
integrada. Habilitação, pré-autorização local e ensaios de sucesso/negação seguem
na Issue #448; o frontend #474/#494 também aguarda essa validação.

Na revisão do candidato #530, 615 testes frontend, lint e build passaram em
execução local. O PR permanece draft por validações integradas e manuais ainda
pendentes; essa contagem pertence ao candidato, não à release implantada.
Os PRs #530 e #532 não foram incorporados nesta atualização.

O Administrador conserva autenticação Local e somente suas permissões reais.
Falha do Google não cria quinto perfil, conta compartilhada ou conversão
emergencial de operadores. A continuidade manual precisa seguir a governança
institucional; a reconciliação segura permanece na Issue #100. Piloto observado,
backup externo, renovação automática TLS e monitoramento operado seguem pendentes.

Fontes: [PR #531](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/531),
[PR #533](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/533),
[PR #535](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/535) e
[Issue #448](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/448).
Sincronização rastreada na Issue #536, baseada na `main` após os três merges.

## Regressão Google incorporada — 31/10/2026

O PR #538 foi incorporado na `main` em `5bc08ef`. Acrescenta sete testes do
middleware OIDC habilitado e corrige quatro textos com acentuação inválida.
A regressão selecionada de autenticação/contas encerrou com 77 testes aprovados;
essa contagem não representa a suíte backend completa.

Os cenários usam metadados fictícios estáticos e bloqueiam o backchannel.
Verificam início com PKCE e escopos mínimos, cookies e rejeição de state ou
correlação inválidos. Não comprovam login real, validação de ID token recebido
nem replay de código bem-sucedido. A VM permanece na release `0.4.0`; frontend
Google e alteração de perfil continuam sujeitos aos gates dos PRs #474/#530.
Rastreabilidade: [PR #538](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/538),
Issues #537/#539 e homologação Google #448.

## Contrato de contas e modelagem incorporados — 31/10/2026

A `main` em `ad54c41` incorpora os PRs #543 e #541. A listagem administrativa
mapeia o método de autenticação para `Local`/`Google`, em vez de expor o enum
numérico, coerente com criação e alteração de perfil. Todos os campos públicos e
a paginação são preservados. A regressão selecionada de integração passou em
78 casos; não se trata da contagem da suíte backend completa.

No ambiente local descartável, chamadas reais pelo proxy do candidato #530
confirmaram listagem textual, alteração autenticada 200, persistência e auditoria
com ator, estados e justificativa, além de 400/409/403 nos cenários negativos.
Isso não comprova cliques na interface, tablet físico, zoom real ou leitor de tela.
O PR #530 permanece draft e depende de atualizar a base com a correção incorporada.

A modelagem de ameaças está na versão 3.8. DNS/HTTPS já comprovados são separados
da renovação automática pendente; Google cadastrado e regressões locais não
comprovam login real. As pontuações STRIDE não foram reduzidas.

A hospedagem continua na release 0.4.0: esses merges não promovem imagens
automaticamente. Fonte: [PR #543](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/543),
[PR #541](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/541) e
[modelo versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/security/threat-model.md).
Sincronização pós-merge rastreada na Issue #544.

## Auditoria integral — 31/10/2026

A Issue #545 revisou as 21 páginas existentes contra a main `ad54c41` e os PRs
incorporados. Corrigiu deploy, temas, modelo físico, meta de cobertura, manual e
separação entre candidato e hospedagem, preservando as atas e o processo manual
como evidências históricas. Consulte o [inventário e pesquisa](Auditoria-da-Wiki-2026-10-31).

Na hospedagem `0.4.0`, quatro contas fictícias separadas foram preparadas para
avaliação do professor. O Administrador de teste autenticou e consultou contas,
auditoria e os dois relatórios. PDFs sem registros retornaram 200 e cabeçalho
`%PDF-` válido; isso não comprova assinatura digital, aparência dos PDFs ou Google real.
Senhas e arquivos de entrega permanecem fora da Wiki e do repositório.

O candidato #530 está em `4861d9a`, inclui a correção #543 e passou em 91 testes
focados, lint e build nesta revisão. Continua draft pelos critérios manuais
pendentes. O #474/#494 segue separado e em validação; nenhuma dessas mudanças
foi promovida automaticamente à VM.

## Incorporações de 01/11/2026 — #547/#551/#552

Main `82da18d` incorpora as matrizes atualizadas, o resumo de 18–31/10, o índice
documental e o modelo STRIDE 3.9. O JSON passou de 26 para 27 ameaças por associar
TM-24 ao navegador. Escores e geometria foram preservados; ensaio real de tablet
e demais critérios de homologação continuam pendentes.

O #474 em `251ce04` implementa as visualizações mutuamente exclusivas Google e
administrativa; #494 está empilhado em `bf98a6b`. São candidatos, não telas da
hospedagem 0.4.0. O #474 mantém um check frontend com falha em busca recorrente,
cuja causa ainda precisa de investigação. Não aprovar merge por outra suíte verde.

O índice do repositório está em [docs/README.md](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/README.md).
Unidade 2 continua 64,7% pela mesma matriz, sem pontos adicionais por revisão
documental. Sincronização #553, sem deploy ou novo aceite institucional.

## Fotografia de 01/11/2026 após o PR #556

A main 1d76091 incorpora o probe público de certificado/readiness com oito
regressões offline na CI. Não houve renovação automática, configuração de alerta
ou alteração do site. O #512 foi sincronizado e mantém três documentos da
proposta de renovação; o probe deixou de estar duplicado no diff.

A consulta autenticada encontrou dois alertas Dependabot abertos: alto em
follow-redirects (#8) e moderado em minimatch (#9). O #557 e a #558 tratam as
correções separadas; não há evidência de exploração na hospedagem. Isso atualiza,
sem apagar, a fotografia anterior de zero alertas.

O [progresso por área](Progresso-por-Area-2026-11-01) explicita recortes e pesos:
backend/banco 88,9% e frontend 85%, com incerteza e dependências compartilhadas.
Na Unidade 2, enquanto o alerta alto estiver aberto, o critério de ausência de
vulnerabilidades altas/críticas passa a pendente: 7 atendidos, 6 parciais e
4 pendentes = 58,8%, sem alterar os demais itens da matriz anterior. Rever a
consulta após os merges para aferir a recuperação do critério.

## Atualização após os merges #557 e #560 — 01/11/2026

Main `1eeb77f`: follow-redirects 1.16.2 e override restrito de minimatch 11.0.3
incorporados. Nova consulta autenticada ao Dependabot: **zero alertas abertos**.
A fotografia anterior permanece acima como histórico. O override temporário de
lint tem justificativa e condição de remoção em `docs/development/dependency-overrides.md`.
Na revisão do #560, 572 testes passaram e o escopo de lint permaneceu nos mesmos
223 arquivos, sem erros ou avisos. Não se trata de declaração de segurança total.

A Unidade 2 retorna a **8 atendidos, 6 parciais e 3 pendentes = 64,7%**;
somente o critério de ausência de alertas altos/críticos foi recuperado. Os
recortes funcionais permanecem backend/banco 88,9% e frontend 85%, com as
incertezas descritas no progresso por área. Sincronização #562.

Raíssa registrou zoom nativo de 200% e login negativo contra a API real no
candidato #474/#494. O uso do Narrador foi relatado pelo solicitante, sem
observação independente do áudio pelo agente. Tablet físico, sucesso
administrativo e Google real continuam pendentes, assim como a investigação
de CI #555. A hospedagem continua 0.4.0; não houve deploy neste ciclo.

## Tokens assinados OIDC — incorporação do PR #563

Na main `6a787c3`, sete cenários adicionais exercitam o callback real com token
fictício assinado por RSA efêmero. São cobertos o caso válido e as recusas por
assinatura, emissor, audiência, expiração ou nonce incorretos e e-mail não
verificado. A troca verifica a correspondência do verificador PKCE ao desafio.
Os 29 testes focados OIDC passaram na revisão local. O caso válido cria somente
a identidade externa temporária; não conclui autorização ou sessão operacional.

O ensaio Google real segue pendente na #448. Não houve alteração de produção,
frontend ou contas; as porcentagens permanecem sem incremento por esta evidência
adicional. Sincronização separada #564 após o merge #563.

## Foco da busca recorrente — incorporação do PR #570 em 02/11/2026

A main `8fbdfff` incorpora a correção de foco adiado: uma seleção antiga não
deve retirar o foco de uma nova busca nem de outro controle. A transferência
normal para a placa é preservada. A revisão independente conferiu os dois
arquivos e reexecutou os 64 testes focados, incluindo os 53 de NewAccessPage
sem alterar assertivas. Os checks do SHA revisado `907069a` estavam concluídos
sem falhas antes da incorporação.

O defeito foi reproduzido na #569; isso não estabelece causa única de todas as
falhas históricas da #555. Os candidatos #474/#494 ainda precisam receber a
main atualizada e registrar os checks nos novos SHAs. Google real e autorização
das contas de teste permanecem pendentes na #448. O servidor respondeu com
`googleEnabled=false` e readiness 200 na verificação de 02/11.

A sessão administrativa Oracle foi renovada e a VM foi confirmada RUNNING;
isso é acesso de manutenção, não promoção de código. Hospedagem preservada na
0.4.0, sem novo aceite institucional ou incremento de percentual. Sincronização
separada #575 após o merge #570.

## Preparação operacional em 02/11/2026 — após o PR #574

A main `0e7be77` incorpora o esclarecimento do ensaio OIDC: cliente cadastrado,
lista de teste Google, pré-autorização local, publicação de imagem e implantação
são etapas distintas. A exceção Google para escopos básicos não concede acesso
na aplicação.

Na VM, um conjunto candidato separado foi preparado com quatro arquivos de
segredo restritos e cópia da configuração atual para rollback. O modelo Compose
foi validado com versão fictícia apenas no processo; a versão persistida ficou
vazia para evitar ativação prematura. Nenhum contêiner foi recriado.

Um snapshot lógico restrito da homologação foi restaurado em banco temporário:
20 migrations e 13 tabelas da aplicação, incluindo pessoas, acessos e auditoria.
O banco temporário foi removido, e o banco operacional foi preservado. Isso não
implementa backup externo gerenciado da #311 nem comprova RTO institucional.
O servidor continua com frontend/backend 0.4.0 e Google desabilitado.

A proposta documental #577 registra essa evidência e corrige a sequência de
pré-autorização: novas contas operacionais recebem método Google somente com
o backend candidato habilitado. Ela ainda não integra a main nesta fotografia.
As contas locais legadas do professor não foram convertidas; a janela do novo
ensaio precisa considerar que novos logins locais operacionais são negados
com a política Google ativa. Administrador permanece local.

Os candidatos #474/#494 ainda precisam receber a base com #570. Não há novo
aceite institucional nem incremento das porcentagens por preparação adicional.
Rastreabilidade: #448 e sincronização separada #578 após o merge #574.

### Regressão adicional da composição de correções

A composição c4f8520 apresentou contagens antigas após aprovação quando a
paginação diminui ou a reconsulta falha. Dois asserts reproduziram ambos os
casos. O ensaio a159e4c move o refresh das contagens para antes da reconsulta,
depois da aprovação confirmada, preservando memoização. Passaram 31 testes de
HistoryPage, lint/build, Prettier e diff check nesse SHA. O full 714 e as 13
verificações Edge/API continuam atribuídos ao c4f8520 anterior. A branch de
ensaio foi publicada para referência; Raíssa ainda deve resolver/aplicar no
#613. Nenhum PR de ensaio, deploy ou aceite humano foi criado por esse ajuste.

O #599 foi regularizado para ready / Closes #636 após 19 checks verdes. A
#593 segue aberta para o ensaio real; nenhum merge ou novo deploy foi feito
pelo agente. O #607 também terminou os 19 checks, mas continua draft pela
integração/aceite restantes; #611 ainda tinha ARM64 em execução na última
consulta e continua draft pelo escopo incompleto. Não houve monitoramento contínuo.

### Revisão de Raíssa e critérios restantes — 08/11

#613/3a5b00f incorporou a resolução de contagens sem importar o backend ou a
branch de ensaio. Revisão independente: 82 testes focados/6 arquivos, lint/build
e diff check aprovados. A produção frontend confere com a referência a159e4c;
HTTPS final e critérios humanos continuam pendentes. Essa interface não foi
instalada na promoção #628, que manteve o frontend 7dd02a6.

A régua continua 11,5/14 (~82% ±8 pontos) e Unidade 2 em 11/17 (~65% ±5).
Faltam integrações/aceites de login, contas, PDF e correções, além da persistência/
API/tela de papel. Na matéria também faltam medição/cobertura/indicadores,
gestão de containers, observabilidade e carga com análise. Corrigir imagem e
comprovar backup local reduz risco sem concluir esses itens por inferência.

Os parágrafos anteriores com snapshots de outros ciclos preservam seu momento;
prevalecem o cabeçalho e este resultado verificado para a hospedagem atual.
