# Progresso por área — 01/11/2026

**Main:** `1d76091`, após o PR #556. **Hospedagem conhecida:** `0.4.0`.<br>
**Rastreabilidade:** #559. Estimativa de entrega, não avaliação pessoal da dupla.

## Critério

Cada grupo abaixo vale 1 quando integrado com evidência técnica, 0,5 quando
parcial e 0 quando não iniciado. Os grupos têm peso igual para transparência,
embora esforço e risco não sejam iguais. A estimativa cobre o MVP ampliado para
o próximo piloto, incluindo mudanças de identidade e apresentação de relatórios.
Não mede produção institucional nem substitui critérios acadêmicos.

## Backend e banco — núcleo de José

| Grupo | Pontos | Evidência/pendência |
| --- | ---: | --- |
| Entrada/saída geral e recorrentes | 1 | Contratos, seleção canônica e integridade implementados |
| Uso institucional de saída/retorno | 1 | Fluxo e quilometragem implementados |
| Catálogos de frota e motoristas | 1 | Manutenção controlada e autorização implementadas |
| Autorizações de evento | 1 | Período, cota, vínculo, contato e estacionamento |
| Autenticação local, sessão, RBAC e auditoria | 1 | Fundação e governança de contas implementadas |
| Consultas e exportação administrativa segura | 1 | Contratos e PDF funcionais; aceite visual é separado |
| Modelo, constraints, migrations e OpenAPI | 1 | Vinte migrations e contratos versionados |
| Google OIDC real integrado | 0,5 | Base/cadastro existentes; provedor desabilitado na hospedagem e ensaio real pendente |
| PDF na composição institucional solicitada | 0,5 | Exportação existe; A4 paisagem/composição da #496 ainda não concluídos |

**8/9 = 88,9%**, aproximadamente **89% ±5 pontos**. Restam cerca de **11% nesse
recorte**, não 11% de todo o trabalho de José. Infraestrutura, segurança operada
e QA são compartilhados e possuem obrigações adicionais abaixo.

## Frontend — núcleo de Raíssa

| Grupo | Pontos | Evidência/pendência |
| --- | ---: | --- |
| Entrada geral e busca recorrente | 1 | Integradas; regressão de CI na #555 exige investigação |
| Acessos abertos, histórico e correção | 1 | Fluxos integrados |
| Catálogos de frota/motoristas | 1 | Integração existente |
| Saída/retorno institucional | 1 | Integração existente |
| Eventos e associação | 1 | Campos e fluxo existentes |
| Resumo, agregados, navegação e temas | 1 | Base visual e integração existentes |
| Interface de relatórios | 1 | Integrada; homologação representativa permanece na #443 |
| Login Google e acesso administrativo final | 0,5 | #474/#494 candidatos; CI e ensaios reais pendentes |
| Alteração auditada de perfis na interface | 0,5 | #530 candidato; critérios manuais pendentes |
| Validação final nos dispositivos/tecnologias assistivas | 0,5 | Há evidências parciais, sem conclusão dos critérios obrigatórios |

**8,5/10 = 85%**, com incerteza aproximada de **±7 pontos**. Restam cerca de
**15% nesse recorte**. Não representa tempo restante nem depende apenas de Raíssa:
Google, contas de teste, candidato compatível e observação dos usuários exigem
coordenação com backend/infraestrutura e responsáveis.

## Infraestrutura, segurança e QA compartilhados

O verificador público TLS/readiness foi incorporado no #556. Ele é uma ferramenta
de consulta, não renovação, agendamento ou entrega automática de alertas. O #512
foi sincronizado com a main e conserva somente os três documentos da proposta
de renovação. A #509 continua aberta.

Continuam pendentes: renovação TLS e rollback, backup externo e recuperação
exercitada, observabilidade operada, gestão restrita de contêineres, execução de
k6 e resultados, cobertura de 90% no recorte crítico, qualidade no portal,
homologação dos quatro perfis e promoção de uma release compatível.

Em 01/11, a consulta autenticada ao Dependabot encontrou **dois alertas abertos**:
alto em `follow-redirects` (#8) e moderado em `minimatch` (#9). O #557 contém a
correção do primeiro; a #558 trata o segundo. Isso substitui a fotografia anterior
de zero alertas; não comprova exploração do sistema. Propostas ainda não
incorporadas não recebem crédito de correção na main.

## Unidade 2 e interpretação das porcentagens

A fotografia anterior era 8 atendidos, 6 parciais e 3 pendentes entre 17 itens:
64,7%. Com o alerta alto ainda aberto, o item **zero vulnerabilidades altas e
críticas no Dependabot** deixa de estar atendido. Os demais estados foram
preservados: **7 atendidos, 6 parciais e 4 pendentes**.

Resultado atual: `(7 + 6 × 0,5) / 17 = 58,8%`, com incerteza aproximada de
±5 pontos pela aferição externa restante. A queda é efeito de uma nova evidência
de segurança, não perda das funcionalidades entregues. Rever depois do merge
das correções e da consulta efetiva ao portal, sem fechar alertas manualmente.

Os percentuais de backend/frontend acima medem grupos funcionais; o acadêmico
inclui operação e qualidade. Não devem ser somados ou comparados como se tivessem
o mesmo denominador. A Unidade 1 continua documentada pela sua matriz de dez
itens; nota e aceite pertencem aos professores. Produção permanece não liberada.

## Próxima sequência

1. Revisar #557 e a correção #558, conferir instalação/testes/checks e, após os
   merges, reconsultar os alertas. Não confundir o segundo candidato com patch
   transparente: ele envolve substituição transitiva temporária da major de lint.
2. Raíssa investigar #555 antes de liberar #474; #494 permanece empilhado.
3. Preparar ensaio Google com contas consentidas em configuração candidata
   compatível. O endpoint hospedado ainda informa `googleEnabled=false`.
   Endereços e credenciais de usuários não fazem parte da publicação pública.
4. Concluir validações de #530 e observação dos fluxos/relatórios em #162/#443.
5. Promover release revisada, com configuração de segredos, backup e rollback.
6. Fechar os itens operacionais e acadêmicos restantes com evidência própria.
