# Observabilidade

## Em operação na homologação — 14/12/2026

A observabilidade da homologação usa serviços gerenciados da OCI, sem collector
nem painel instalados na VM ([ADR 0012](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/architecture/decisions/0012-oci-native-pilot-observability.md)).

| Sinal | Onde | Retenção |
| --- | --- | --- |
| CPU e memória da VM | OCI Monitoring (`oci_computeagent`) | 90 dias |
| Traces da API (amostragem de 5%) | OCI APM Always Free, no Trace Explorer | 31 dias |
| Métricas HTTP e .NET da API | OCI Monitoring (`oracle_apm_monitoring`) | 90 dias |
| Logs sanitizados da API | OCI Logging, com a consulta salva `cav_hml_api_http` | 30 dias |
| Logs do WAF | OCI Logging | 30 dias |

- **Painel privado:** **DAT homologação - sinais operacionais**, em Observability &
  Management › Management Dashboards, acessível somente por IAM. São 16 gráficos
  com dados reais: entrada pelo Load Balancer e pelo WAF, latência, exceções e
  memória da API, CPU e memória da VM, disco do banco, atraso do WAL, heartbeat
  do publicador, idade do backup-base e spans do APM. Ele foi criado em 15/12/2026
  ([#1013](https://github.com/ifpebj-ti/controle-acesso-veiculos/pull/1013)).
- **Alertas:** CPU acima de 85% e memória acima de 90%, em média de 5 min, num
  tópico exclusivo com assinatura confirmada. A notificação de teste foi
  entregue em 14/12 ([evidência](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500#issuecomment-7717936860)).
- **Consumo em 24 h:**
  - spans muito abaixo de 1.000 por hora;
  - Logging em cerca de 1,3 MB, contra a franquia de 10 GB por mês;
  - métricas OTLP limitadas pela franquia (`PAYLOAD_THROTTLED`), com o
    intervalo de exportação passado para 5 min.

O procedimento de resposta e os limites estão no
[guia versionado](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/observability.md).

## Consulta de 01/12/2026

A [verificação na OCI](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/500)
confirmou amostras recentes de CPU e memória. O objeto de log consultado era do
WAF. Coleta de stdout, métricas HTTP e traces da aplicação ainda estão em acompanhamento.
O procedimento versionado está no [guia de observabilidade](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/observability.md).


> **Revisão de 31/10/2026 — Issue #545:** Instrumentação OTLP existe; collector, retenção, alertas e resposta operada seguem pendentes na #500 e no candidato #508. Readiness 200 não substitui monitoramento de CPU, memória, disco e incidentes.
> Estado consolidado e fontes: [Status do Projeto](Status-do-Projeto) e
> [Auditoria da Wiki](Auditoria-da-Wiki-2026-10-31).

## Estado

> **Base técnica integrada em 31/08/2026 pela Issue #102 e PR #103.** Registro
> histórico. A operação atual está descrita no início desta página.

OpenTelemetry foi adotado como padrão vendor-neutral. A exportação permanece
desabilitada por padrão para que desenvolvimento, testes e containers não
dependam de uma plataforma externa.

## Sinais disponíveis

- traces das requisições ASP.NET Core;
- métricas HTTP do ASP.NET Core;
- métricas do runtime .NET;
- nome estável do serviço e versão do assembly;
- exportação OTLP para um collector compatível.

`/health`, `/health/live` e `/health/ready` não geram traces. Os probes continuam
funcionando normalmente e as métricas HTTP permanecem disponíveis.

## Configuração

Quando existir um collector acessível:

```dotenv
OTEL_ENABLED=true
OTEL_SERVICE_NAME=controle-acesso-veiculos-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
```

O endpoint é obrigatório quando a exportação está ativa. URLs com credenciais,
query string ou fragmento são rejeitadas. Headers de autenticação devem ser
injetados pelo mecanismo de segredos do ambiente.

## Limites de privacidade

- logs não são exportados por esta integração;
- corpos, tokens, headers de autorização e SQL não são instrumentados;
- valores de query string permanecem redigidos;
- a API rejeita o startup se alguém tentar desativar essa redação;
- novos atributos ou instrumentação de banco exigem nova revisão de privacidade.

## O que falta para homologação e produção

- escolher e proteger o collector e o armazenamento;
- definir TLS, autenticação, rede e rotação de credenciais;
- confirmar retenção e acesso à telemetria;
- criar painéis e alertas;
- medir carga e calibrar sampling, cardinalidade e custo;
- definir responsáveis e integrar alertas à resposta a incidentes;
- testar a API com collector disponível e indisponível.

Os indicadores iniciais para homologação são readiness, proporção de HTTP 5xx,
duração por rota normalizada, CPU, memória, GC e ausência de telemetria. Limites
e SLOs só devem ser aprovados depois de medir o ambiente real.

O guia técnico versionado no repositório é a fonte revisável:
[Observabilidade da API](https://github.com/ifpebj-ti/controle-acesso-veiculos/blob/main/docs/operations/observability.md).
