# Auditoria da Wiki — 31/10/2026

**Rastreabilidade:** [Issue #545](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/545).<br>
**Código conferido:** main `ad54c41835378ef5197747394b34194d52147806`.<br>
**Implantação conhecida:** release `0.4.0`, com ajuste temporário de proxy.<br>
**Limite:** auditoria documental, leitura de código e evidências; nenhum deploy,
migration na VM, concessão de acesso real ou aceite institucional foi executado.

## Método e resultado

As 21 páginas existentes foram inventariadas e lidas por tema, incluindo
metadados, afirmações de estado, blocos históricos, diagramas, referências e
pendências. Foram comparadas com o código, migrations, PRs incorporados, drafts,
matrizes acadêmicas e artefatos de teste. Foram corrigidas 19 páginas; duas
foram preservadas por registrarem entrevistas e o processo manual original.
Esta página é o novo inventário da revisão, não uma ata de aprovação.

| Página | Resultado da auditoria |
| --- | --- |
| [Home](Home) | Resumo reduzido e atualizado; retiradas contagens e afirmações obsoletas sobre temas; acesso ao estado canônico |
| [Status do Projeto](Status-do-Projeto) | Separadas main, release e hospedagem; testes, migrations, temas e pendências atualizados |
| [Visão do Projeto](Visao-do-Projeto) | Corrigidas stack, retenção e homologação; preservado o recorte veicular |
| [Processo Atual da Portaria](Processo-Atual-da-Portaria) | Preservado: descreve o processo manual levantado, não o software atual |
| [Ata da Reunião](Ata-da-Reunião-com-o-Setor-de-Transporte) | Preservada: data, participantes e declarações históricas não foram reescritos |
| [Requisitos e Backlog](Requisitos-e-Backlog) | Diferenciados requisitos incorporados, candidatos e validações externas; sem reabrir escopo concluído |
| [Regras de Negócio](Regras-de-Negócio) | Incluída leitura vigente de papéis e métodos de entrada; RN históricas preservam sua classificação |
| [MVP e Fluxo Digital](MVP-e-Fluxo-Digital) | Retiradas afirmações de arquitetura indefinida e implementação não iniciada |
| [Análise de Concorrência](Analise-de-Concorrencia) | Preservadas datas/limites da pesquisa comercial; corrigido estado de eventos e vinculada pesquisa complementar |
| [Arquitetura](Arquitetura-de-Software) | Atualizados diagramas, decisões, topologia OCI, temas e persistência; sem fingir produção ou Google real |
| [Modelo de Dados](Modelo-de-Dados) | Conferidas 13 entidades e 20 migrations; sessões e motorista adicionados à tabela física; proposta UUID continua histórica |
| [Decisão de Stack](Decisão-de-Stack-Tecnológica) | Corrigidos deploy/OCI e backlog técnico; ferramentas já existentes deixaram de aparecer como tarefas não iniciadas |
| [Matriz de Ferramentas](Matriz-de-Ferramentas-Técnicas) | Corrigidos estado de deploy, migrations e relação entre ferramenta, candidato e operação comprovada |
| [Estratégia de Testes](Estrategia-de-Testes) | Meta acadêmica atualizada de 70% para 90% no recorte crítico; contagens e ambiente diferenciados de cobertura |
| [Segurança e Privacidade](Seguranca-e-Privacidade) | Versões e infraestrutura alinhadas; Google, risco residual e evidências separados |
| [Modelagem de Ameaças](Modelagem-de-Ameaças) | Versão 3.8 preservada; revisão editorial sem alterar escores nem declarar mitigação nova |
| [Guia Seguro](Guia-de-Boas-Praticas-de-Desenvolvimento-Seguro) | Vinculados controles atuais de Google, segredo por arquivo e validação de permissões |
| [Execução e Operação](Guia-de-Execucao-Configuracao-Deploy-e-Operacao) | Main/hospedagem separadas; comandos canônicos do repositório distinguidos de passos previstos/históricos |
| [Manual de Uso](Manual-de-Uso) | Acrescentados relatórios, temas e limites dos candidatos; corrigida descrição da alteração de perfil; numeração regularizada |
| [Observabilidade](Observabilidade) | Instrumentação existente diferenciada de collector, alertas e operação pendentes |
| [Retenção e Continuidade](Retencao-Backup-e-Continuidade) | Corrigida ambiguidade: VM existe, recursos de backup protegido ainda não estão comprovados |

## Evidências datadas e limites

- Backend: execução [41217458021](https://github.com/ifpebj-ti/controle-acesso-veiculos/actions/runs/41217458021),
  SHA `a82c75e`, artefato `backend-test-results-377`: TRX comprovam
  **368 aprovados**, sem falhas (78 Domain, 90 Application, 200 integração).
  Não é uma nova execução local da suíte backend nesta auditoria.
- Frontend main `ad54c41`: execução local completa sequencial de
  `npm test -- --run --maxWorkers=1 --reporter=json`, **572 aprovados em 54 arquivos**, sem falhas.
  Esse número não inclui os testes exclusivos dos PRs abertos.
- Candidato #530, SHA `4861d9a`: **91 testes focados**, lint, build e diff check
  aprovados nesta sessão. Continua draft por validações manuais/integradas.
- Dependabot: consulta autenticada de 31/10 retornou **zero alertas abertos**.
  Não significa inexistência de vulnerabilidades nem aferição dos indicadores
  Maintainability/Reliability no portal.
- Code Scanning: consulta autenticada de 31/10 também retornou zero alertas
  abertos. Os indicadores agregados do portal continuam exigindo avaliação própria.
- Migrations: **20 arquivos executáveis** na main, excluídos os arquivos Designer
  e o snapshot. A auditoria não confirmou uma aplicação nova desses arquivos na VM.
- Quatro perfis fictícios de avaliação existem na hospedagem. Login administrativo,
  contas, auditoria e PDFs sem registros foram verificados por HTTP. Conteúdo
  representativo, aparência dos PDFs e aceite do professor continuam pendentes.

Os artefatos locais de teste e a entrega de credenciais permanecem fora da Wiki.
Dados pessoais, credenciais, subject Google, tokens e configuração da conta de
nuvem não fazem parte desta publicação.

## Pesquisa complementar e melhorias priorizadas

As fontes abaixo foram consultadas em 31/10/2026. A coluna de aplicação é uma
recomendação da equipe baseada nessas fontes, não certificação ou requisito
institucional automaticamente aprovado. Não foram criadas issues duplicadas.

| Prioridade | Evidência e aplicação ao projeto | Rastreabilidade |
| --- | --- | --- |
| Antes de liberar o Google | A [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html) recomenda PKCE e proteção contra replay. O [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) detalha práticas de segurança OAuth. Preservar o fluxo mediado pelo backend, escopos mínimos e autorização local; concluir ensaio real e testes negativos sem substituir evidência por mocks | #448/#461, #474/#494 |
| Antes do piloto sem supervisão | O [guia da CISA](https://www.cisa.gov/sites/default/files/publications/CISA_MS-ISAC_Ransomware%20Guide_S508C.pdf) recomenda backups protegidos e testes regulares de restauração. Provisionar cópia externa e comprovar recuperação; um dump com checksum não comprova RPO/RTO | #311/#312/#30 |
| Acessibilidade real | A [W3C](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) explica que o componente com foco não pode ficar totalmente oculto pelo conteúdo da aplicação. Conferir teclado, erros, cabeçalhos, diálogos e zoom no tablet real; axe sem violações não comprova todo o fluxo | #162/#473, #530 |
| Segurança dinâmica | O [ZAP baseline](https://www.zaproxy.org/docs/docker/baseline-scan/) usa exploração e regras passivas, sem ataques ativos. Preservar a baseline e planejar avaliação autenticada controlada; resultado verde não comprova autorização ou segurança completa | Estratégia de Testes; #448/#162 |
| Operação contínua | Certificado confiável hoje não comprova renovação; OTLP configurável não comprova observabilidade operada. Priorizar ensaio de renovação/rollback e alertas de disponibilidade, disco e falhas antes de acrescentar serviços de gestão | #509/#500/#501 |
| Evidência de qualidade | Medir cobertura por risco e executar k6 com cenário autorizado. Não mudar limiares, esconder código ou publicar resultados de carga que não ocorreram | #499/#502, #507/#515 |

A documentação do [Control iD iDSecure](https://www.controlid.com.br/docs/idsecure-en/)
também reforça que administração do banco requer pessoal especializado. Essa
referência sustenta a separação entre operação de portaria e administração
técnica; não justifica copiar requisitos de hardware de outro produto, incluir
biometria ou criar novos perfis sem necessidade local. O levantamento comercial
mais amplo permanece em [Análise de Concorrência](Analise-de-Concorrencia).

## Próxima revisão

Atualizar após os merges de #530/#474/#494 e após a promoção real das imagens.
Registrar SHA, release implantada, data e responsável por cada nova evidência.
Revisão documental, execução de teste e aceite institucional continuam eventos
distintos. A evolução desta página não altera automaticamente o percentual
acadêmico nem libera o sistema para produção.
