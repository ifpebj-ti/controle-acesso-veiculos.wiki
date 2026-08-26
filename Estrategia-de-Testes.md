# Estratégia de Testes

**Estado:** CI básica implementada; testes unitários iniciais em revisão no PR #27

**Referências:** Issues #12, #23, #24 e #25

## Objetivos

- proteger invariantes de negócio;
- validar integração com PostgreSQL e o contrato HTTP;
- impedir regressões no build e nas migrations;
- verificar requisitos de segurança e privacidade;
- fornecer evidência reproduzível em cada Pull Request.

## Pirâmide planejada

```text
Poucos testes end-to-end dos fluxos críticos
Testes de integração de API e PostgreSQL
Muitos testes unitários de domínio e aplicação
```

Testes manuais e exploratórios complementam, mas não substituem, as camadas
automatizadas.

## Estado atual

| Camada | Ferramenta | Estado |
|---|---|---|
| Build backend | .NET SDK 10 | Executado pela CI |
| Testes unitários | xUnit | 12 testes em revisão no PR #27 |
| Cobertura | coverlet.collector | Pacote configurado no PR #27; meta pendente |
| Testes de integração | A definir | Não implementados |
| Testes HTTP | A definir | Smoke test manual dos endpoints técnicos |
| Testes frontend | A definir | Lint e build existem; testes funcionais não |
| Segurança | NuGet audit manual | Validado na Issue #23; automação pendente |
| Containers | Docker Compose | Build e smoke test manuais validados |

## Testes unitários do PR #27

Os testes cobrem:

- minimização e consistência do documento de pessoa;
- identificação obrigatória de veículo;
- vigência da relação pessoa-veículo;
- fechamento e estados do registro de acesso;
- horário e quilometragem no retorno de veículo institucional.

Comando:

```bash
dotnet test src/backend/ControleAcessoVeiculos.slnx --no-build --no-restore
```

## Testes de integração necessários

A Issue #24 deve evoluir a fundação para validar:

- criação do schema em PostgreSQL descartável;
- constraints, índices e chaves estrangeiras;
- persistência e consulta das entidades;
- upgrade e downgrade das migrations;
- comportamento da API diante de banco indisponível;
- isolamento entre testes e descarte seguro dos dados.

Dados de teste devem ser fictícios e não podem conter documentos, e-mails ou
credenciais reais.

## Testes de API planejados

| Fluxo | Cenários mínimos |
|---|---|
| Health | processo disponível; dependência indisponível quando o check for ampliado |
| Autenticação | credenciais válidas, inválidas, usuário inativo e limitação de tentativas |
| Autorização | acesso permitido e negado por perfil |
| Cadastro | válido, inválido, duplicado e inativo |
| Entrada | registro válido, referências inexistentes e campos obrigatórios |
| Saída | fechamento válido, duplicado e horário anterior à entrada |
| Uso institucional | saída, retorno, quilometragem inválida e pendência |
| Auditoria | criação e alteração com usuário e estados corretos |

## Validação de migrations

Toda migration deve ser testada em:

1. banco limpo;
2. banco atualizado a partir da migration anterior;
3. downgrade para a migration anterior;
4. novo upgrade;
5. comparação entre snapshot e modelo atual.

Comando para detectar divergência:

```bash
dotnet ef migrations has-pending-model-changes \
  --project src/backend/ControleAcessoVeiculos.Infrastructure \
  --startup-project src/backend/ControleAcessoVeiculos.API
```

## Pipeline atual

O workflow `CI - Backend` é acionado quando `src/backend/**` muda e executa:

1. checkout;
2. instalação do .NET 10;
3. restore;
4. build;
5. test.

O workflow `CI - Frontend` executa instalação, lint e build para mudanças em
`src/frontend/**`.

## Critérios mínimos de Pull Request

- Issue relacionada;
- build sem erros e sem novos avisos;
- testes relevantes aprovados;
- migration revisada quando houver mudança de modelo;
- nenhum segredo ou dado pessoal real;
- documentação impactada atualizada;
- CI obrigatória aprovada;
- riscos e limitações descritos no PR.

## Cobertura

Não há percentual mínimo oficial no estado atual. A Issue #24 deve definir uma
meta baseada em risco, priorizando domínio e casos de uso críticos. Cobertura não
deve ser usada isoladamente como medida de qualidade.

## Segurança e qualidade futura

A Issue #25 deve avaliar:

- `dotnet format --verify-no-changes` na CI;
- auditoria automatizada de dependências;
- análise estática;
- scanner de imagens;
- health check de PostgreSQL;
- imagens com versões ou digest controlados;
- execução de containers com menor privilégio.

## Evidência da Issue #23

- build local: 0 erros e 0 avisos;
- testes: 12 aprovados;
- modelo EF sem mudanças pendentes;
- migration validada em upgrade, downgrade e banco limpo;
- dependências NuGet sem vulnerabilidades conhecidas;
- imagem backend construída;
- `/health` e `/weatherforecast` validados em container;
- workflows de push e Pull Request aprovados.

**Última revisão:** 26 de agosto de 2026 — Issue #8 e PR #27.
