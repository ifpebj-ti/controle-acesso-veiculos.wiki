# Retenção, Backup e Continuidade

## Estado

> **Proposta para homologação — atualizada em 29/09/2026.** A Issue
> [#30](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/30)
> continua aberta. Prazos, responsáveis, RPO, RTO, infraestrutura de produção e
> contingência ainda precisam ser validados pelo IFPE — Campus Belo Jardim.

Esta página resume a proposta integrada pelo PR
[#98](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/98) e o controle
de integridade incorporado pelo [PR #309](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/309). O documento
versionado no repositório é a fonte técnica:

- [plano completo](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/data-retention-and-continuity.md);
- [formulário de contingência](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/contingency-record-template.md);
- [procedimento local de backup e restauração](https://github.com/ifpebj-ti/controle-acesso-veiculos/tree/main/infrastructure/database).

## O que já foi comprovado

- dump lógico do PostgreSQL em formato custom;
- senha não incorporada ao dump nem à linha de comando;
- manifesto JSON com nome, tamanho, horário UTC e SHA-256 do dump;
- validação do manifesto antes de copiar o arquivo ao PostgreSQL;
- validação da estrutura do arquivo;
- restauração integral em banco temporário isolado;
- conferência de tabelas essenciais;
- rejeição automatizada de uma cópia adulterada;
- remoção do banco e do arquivo temporários;
- repetição automatizada com dados fictícios pelo workflow `CI - Database recovery`.

Esse ensaio reduz o risco de gerar uma cópia inválida, mas não é backup de
produção. O SHA-256 detecta corrupção enquanto o manifesto permanece íntegro,
mas não autentica a origem se ambos forem substituídos. Ainda faltam armazenamento
externo, criptografia, assinatura, agendamento, monitoramento, responsáveis e
exercício na infraestrutura real.

## Dados e finalidades considerados

| Grupo | Finalidade no MVP | Situação da retenção |
|---|---|---|
| Pessoas, vínculos e contas | identificar condutores, motoristas e usuários autorizados | pendente de aprovação |
| Veículos e frota | identificar o veículo e manter o catálogo institucional | pendente de aprovação |
| Acessos gerais | controlar e consultar entrada e saída | pendente de aprovação |
| Usos institucionais | controlar motorista, veículo, quilometragem e itinerário | pendente de aprovação |
| Eventos | antecipar e conferir acessos autorizados | pendente de aprovação |
| Auditoria | preservar autoria, horário e mudança relevante | pendente de aprovação |
| Logs técnicos | diagnóstico e segurança operacional | pendente de aprovação |
| Backups | recuperação diante de perda ou corrupção | pendente de aprovação |

Documento pessoal permanece opcional no fluxo geral. A instituição precisa
confirmar finalidade, necessidade, acesso e prazo antes de ampliar sua coleta.

## Hipóteses levadas para validação

Os valores abaixo organizam a conversa com o cliente; não são política aprovada
nem interpretação jurídica.

| Decisão | Proposta inicial |
|---|---|
| Acessos, usos, eventos e auditorias relacionados | 24 meses após encerramento |
| Cadastros de pessoas e veículos | enquanto ativos ou necessários a registros retidos |
| Logs técnicos | 30 dias |
| Backups de produção | janela móvel de 30 dias |
| RPO | até 24 horas |
| RTO | até 4 horas no período com suporte disponível |
| Backup | diário, automatizado, monitorado, criptografado e fora do host do banco |
| Restauração | exercício trimestral e após mudança relevante |

Se a instituição exigir RPO menor que 24 horas, um dump diário não basta. Nesse
caso será necessário avaliar arquivamento de WAL/PITR ou serviço gerenciado
equivalente.

## Contingência proposta

Depois da homologação, o sistema digital deve ser a fonte principal. Papel fica
restrito a uma indisponibilidade e não deve gerar dupla digitação permanente.

O fluxo proposto é:

```text
Indisponibilidade confirmada
    ↓
Porteiro ou Vigilante abre incidente e formulário numerado
    ↓
Registra apenas os dados mínimos durante a queda
    ↓
TI e Setor de Transporte são comunicados pelo canal aprovado
    ↓
Serviço volta e a saúde é confirmada
    ↓
Uma pessoa digita e outra confere
    ↓
Setor de Transporte fecha a reconciliação e define o descarte do papel
```

O formulário registra horário observado, placa, tipo, condutor, objetivo,
categoria ou evento e operador. Documento pessoal não é copiado por padrão e a
folha não deve ser fotografada ou enviada por aplicativo pessoal.

## Lacuna técnica explícita

Os endpoints atuais usam horário e ator atuais do servidor. Usá-los para recriar
um registro antigo faria o sistema confundir o momento observado com o momento da
digitação. Por isso, o lançamento retroativo não será improvisado.

A Issue [#100](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/100)
reserva um fluxo autenticado, idempotente e auditável de reconciliação. A
implementação só começa depois que Portaria, Vigilância e Setor de Transporte
validarem formulário, perfis, autoria e dupla conferência na Issue #30.

## Decisões que precisam da reunião

- responsável institucional pelo processo e substituto;
- custodiante dos backups e substituto;
- referência institucional de proteção de dados;
- finalidade e prazo de cada grupo de dados;
- RPO, RTO e frequência dos exercícios;
- destino do backup, criptografia, chaves e acessos;
- canal de acionamento e escalonamento;
- campos do formulário de contingência;
- responsáveis por digitar, conferir e fechar a reconciliação;
- descarte seguro do papel e das cópias expiradas.

## Critério para encerrar a Issue #30

A Issue #30 não deve ser fechada apenas porque existe documentação. O encerramento
exige decisões e responsáveis registrados, restauração exercitada, RPO/RTO
aprovados e contingência simulada com os usuários reais do processo.
