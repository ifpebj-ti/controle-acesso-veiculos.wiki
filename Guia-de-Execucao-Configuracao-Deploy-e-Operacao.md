# Guia de Execução, Configuração, Deploy e Operação

**Estado:** desenvolvimento local e Docker implementados; produção não definida

**Referências:** Issues #13, #16, #20, #23 e #25

## Pré-requisitos

- Git;
- .NET SDK 10;
- ferramenta `dotnet-ef` 10;
- Docker Desktop com Docker Compose;
- Node.js 20 e npm para execução direta do frontend.

Instalação do EF CLI:

```bash
dotnet tool install --global dotnet-ef --version 10.*
```

## Estrutura principal

```text
src/backend/          solução .NET 10
src/frontend/         aplicação React
infrastructure/docker Dockerfiles, Compose e exemplo de ambiente
.github/workflows/    pipelines de backend e frontend
```

Todos os comandos abaixo partem da raiz do repositório, salvo indicação
contrária.

## Configuração segura

O repositório contém somente exemplos com valores fictícios. Não versione senha,
token, chave ou connection string real.

Para Docker Compose, copie o exemplo:

```powershell
Copy-Item infrastructure/docker/.env.example infrastructure/docker/.env
```

ou:

```bash
cp infrastructure/docker/.env.example infrastructure/docker/.env
```

Edite apenas o `.env` local e use uma senha exclusiva para desenvolvimento. O
arquivo é ignorado pelo Git.

Variáveis:

| Nome | Finalidade | Exemplo não sensível |
|---|---|---|
| `POSTGRES_DB` | Nome do banco | `controle_acesso` |
| `POSTGRES_USER` | Usuário local | `controle_acesso_app` |
| `POSTGRES_PASSWORD` | Senha local | deve ser alterada |
| `POSTGRES_PORT` | Porta publicada | `5432` |
| `API_PORT` | Porta da API | `8080` |
| `FRONTEND_PORT` | Porta do frontend | `3000` |

A API recebe `ConnectionStrings__DefaultConnection` pelo Compose. Na execução
direta, use Secret Manager, variável de ambiente ou um
`appsettings.Development.json` local com valor fictício/substituído.

## Backend local

### Restaurar, compilar e testar

```bash
dotnet restore src/backend/ControleAcessoVeiculos.slnx
dotnet build src/backend/ControleAcessoVeiculos.slnx --no-restore
dotnet test src/backend/ControleAcessoVeiculos.slnx --no-build --no-restore
```

O projeto de testes estará disponível na solução após o merge do PR #27.

### Aplicar migrations

Com PostgreSQL disponível e a connection string configurada:

```bash
dotnet ef database update \
  --project src/backend/ControleAcessoVeiculos.Infrastructure \
  --startup-project src/backend/ControleAcessoVeiculos.API
```

Listar migrations:

```bash
dotnet ef migrations list \
  --project src/backend/ControleAcessoVeiculos.Infrastructure \
  --startup-project src/backend/ControleAcessoVeiculos.API
```

Criar uma migration:

```bash
dotnet ef migrations add NomeDaMigration \
  --project src/backend/ControleAcessoVeiculos.Infrastructure \
  --startup-project src/backend/ControleAcessoVeiculos.API \
  --output-dir Data/Migrations
```

Migrations não são aplicadas automaticamente ao iniciar a API. Revise e faça
backup antes de atualizar bancos compartilhados. Consulte a proteção específica
da `AlignMvpDataModel` na página [Modelo de Dados](Modelo-de-Dados).

### Executar a API

```bash
dotnet run --project src/backend/ControleAcessoVeiculos.API --launch-profile http
```

Endpoints técnicos do perfil atual:

```bash
curl http://localhost:5118/health
curl http://localhost:5118/weatherforecast
```

`/health` ainda é um liveness check simples e não confirma acesso ao banco.

## Frontend local

```bash
cd src/frontend
npm install
npm run lint
npm run build
npm run dev
```

Use as versões do `package-lock.json`; a migração futura para `npm ci` deve ser
avaliada na Issue #25 para manter CI e Docker consistentes.

## Docker Compose

```bash
cd infrastructure/docker
docker compose config --quiet
docker compose build backend
docker compose up
```

Endereços padrão:

- frontend: `http://localhost:3000`;
- backend: `http://localhost:8080`;
- PostgreSQL: `localhost:5432`.

As portas podem ser alteradas no `.env`. Se uma porta estiver ocupada, troque o
valor correspondente ou encerre o processo conflitante.

Execução em segundo plano:

```bash
docker compose up -d
docker compose ps
docker compose logs -f backend
```

Parar sem apagar dados:

```bash
docker compose stop
```

O volume `postgres-data` permanece preservado. A remoção de volumes apaga o banco
local e só deve ser feita de forma deliberada após backup quando necessário.

## Diagnóstico

### API não inicia

- confirme `ConnectionStrings__DefaultConnection`;
- confirme que PostgreSQL está saudável;
- verifique `docker compose logs backend`;
- valide se a porta da API está livre.

### Migration falha

- confira a migration atual com `dotnet ef migrations list`;
- confirme banco, usuário e porta;
- leia a mensagem completa antes de alterar dados;
- não edite migration já aplicada;
- restaure o backup se a atualização parcial exigir recuperação.

### Frontend não inicia no Compose

- verifique se a porta `3000` está ocupada;
- configure outro `FRONTEND_PORT` no `.env`;
- execute `docker compose ps -a` e consulte os logs.

### Build Docker diverge do local

- confirme que o contexto é a raiz do repositório;
- use o Compose em `infrastructure/docker`;
- não copie `bin/` ou `obj/`; eles são excluídos pelo `.dockerignore`;
- valide os caminhos dos `ProjectReference` no Dockerfile.

## CI

- backend: restore, build e test com .NET 10;
- frontend: install, lint e build com Node.js 20;
- workflows são filtrados por caminho.

Antes do merge, confirme todos os checks obrigatórios e documente validações no
Pull Request.

## Deploy e produção

Não existe ambiente de produção versionado ou homologado. OCI, domínio, HTTPS,
proxy reverso, backup, monitoramento e recuperação permanecem planejados.

Antes de publicar, devem existir no mínimo:

- modelagem de ameaças;
- autenticação e autorização;
- secrets fora do repositório;
- HTTPS;
- migrations com backup e rollback;
- usuário de banco com menor privilégio;
- health checks reais;
- logs sem dados pessoais ou credenciais;
- backup testado;
- observabilidade e procedimento de incidentes.

## Checklist operacional local

- [ ] `.env` criado localmente e não rastreado;
- [ ] portas disponíveis;
- [ ] PostgreSQL saudável;
- [ ] migrations aplicadas deliberadamente;
- [ ] build e testes aprovados;
- [ ] endpoints técnicos respondendo;
- [ ] nenhum segredo presente no diff;
- [ ] containers parados ao final quando não forem mais necessários.

**Última revisão:** 26 de agosto de 2026 — Issue #8 e PR #27.
