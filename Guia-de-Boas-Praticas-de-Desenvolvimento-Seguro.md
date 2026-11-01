# Guia de Boas Práticas de Desenvolvimento Seguro

> **Revisão de 31/10/2026 — Issue #545:** Google usa fluxo mediado pelo backend e autorização local. Não armazenar token Google no frontend; segredos de runtime por arquivo estão na main e exigem promoção compatível. Validar permissão negada e auditoria é obrigatório, mesmo quando a interface esconde a ação.
> Estado consolidado e fontes: [Status do Projeto](Status-do-Projeto) e
> [Auditoria da Wiki](Auditoria-da-Wiki-2026-10-31).

**Status:** versão 1.2 revisada em 31/10/2026; controles adicionais nas fontes versionadas e PRs #518/#533/#538/#543/#541

**Issue:** [#26](https://github.com/ifpebj-ti/controle-acesso-veiculos/issues/26)

Este guia se aplica ao projeto completo: frontend, backend, banco, testes,
containers, CI/CD, documentação e operação. A fonte versionada está em
`docs/security/secure-development-guide.md`.

## Fluxo de mudança

1. Vincular a mudança a uma Issue.
2. Criar branch com escopo claro.
3. Identificar dados, atores e fronteiras afetadas.
4. Implementar o menor escopo seguro.
5. Adicionar testes positivos e negativos.
6. Revisar diff, dependências, logs, migrations e documentação.
7. Exigir CI e revisão antes do merge.
8. Atualizar a modelagem de ameaças quando o desenho mudar.

## Segredos

- nunca versionar `.env`, senha, token, chave ou connection string real;
- usar exemplos obviamente fictícios;
- fornecer segredos por configuração segura do ambiente;
- não incluir segredo em camada, `ARG` ou `ENV` de build Docker;
- não imprimir configuração completa;
- rotacionar imediatamente qualquer segredo exposto;
- separar credenciais de aplicação, migration e administração em produção.

## Privacidade

- coletar somente dados com finalidade registrada;
- manter documento opcional até validação institucional;
- não usar dados pessoais reais em testes, seeds, imagens ou Issues;
- não registrar documento completo em log;
- restringir consulta e exportação;
- validar retenção e descarte com os responsáveis institucionais.

## Backend e API

- tratar entrada HTTP como não confiável;
- validar tipo, tamanho, formato, faixa e relação entre campos;
- manter invariantes centrais no Domain;
- não confiar somente no frontend;
- negar acesso por padrão;
- autorizar no servidor e no recurso solicitado;
- limitar payload, paginação e tempo de execução;
- não retornar stack trace, SQL, caminho ou configuração em produção;
- usar correlation ID e contrato padronizado de erros;
- não implementar criptografia própria.

## Autenticação e autorização

- utilizar contas individuais;
- persistir somente hash de senha adequado;
- impedir autenticação de usuário inativo;
- aplicar políticas de menor privilégio;
- proteger operações administrativas e auditoria;
- testar permissão concedida e negada;
- nunca registrar senha, token ou header de autorização.

A implementação pertence à Issue #29.

## Banco e migrations

- usar LINQ e queries parametrizadas;
- manter constraints e mapeamentos na Infrastructure;
- aplicar menor privilégio ao usuário PostgreSQL;
- não expor o banco publicamente em produção;
- não usar `EnsureCreated` com migrations;
- não aplicar migration automaticamente no startup;
- não editar migration já aplicada em ambiente compartilhado;
- testar banco limpo, upgrade, downgrade e novo upgrade;
- exigir backup antes de mudança de risco.

## Backup e recuperação

- tratar todo dump como dado confidencial;
- manter dump e manifesto fora do Git e de canais pessoais;
- verificar nome, tamanho e SHA-256 antes da restauração;
- não tratar checksum como assinatura ou prova de origem;
- restaurar somente em banco isolado por padrão;
- manter criptografia, armazenamento protegido, acesso, retenção e responsáveis
  como decisões explícitas da Issue #30.

## Logs e auditoria

Estado atual: a Issue #49 implementou correlation ID, respostas seguras em
`ProblemDetails`, limite global de 1 MiB e logs HTTP com método, template de
rota, status e duração, sem query string, corpo, credencial ou valores da URL.
As Issues #51, #53, #55 e #57 adicionaram auditoria transacional aos fluxos geral e
institucional e aos cadastros da frota e de motoristas, com falha fechada, atribuição ao operador e minimização de dados.
Auditoria dos demais casos de uso, privilégios separados e observabilidade
externa permanecem pendentes.

- diferenciar log técnico de auditoria de negócio;
- usar horário UTC e correlation ID;
- não registrar segredo, token, connection string ou documento completo;
- registrar usuário e mudança necessários à rastreabilidade;
- definir o comportamento quando a auditoria falhar;
- restringir acesso e retenção de logs.

## Frontend

- não considerar botão oculto como autorização;
- não embutir segredo no bundle;
- evitar renderização de HTML não confiável;
- não persistir token ou dado pessoal sem decisão explícita;
- não expor detalhe interno em mensagens;
- manter dependências bloqueadas e auditadas;
- configurar headers de segurança na implantação.

## Containers e CI/CD

- usar builds em múltiplos estágios;
- copiar somente os artefatos necessários;
- executar como usuário não privilegiado;
- manter `.dockerignore`;
- controlar e atualizar versões de imagens;
- separar liveness de readiness;
- analisar vulnerabilidades;
- usar instalação determinística;
- limitar permissões de workflows;
- não disponibilizar segredo a código não confiável.

O hardening pertence à Issue #25.

## Testes mínimos

- entradas inválidas e limites;
- autenticação válida, inválida, bloqueada e inativa;
- autorização permitida e negada;
- ausência de dado sensível em resposta e log;
- constraints no PostgreSQL real;
- migrations e recuperação;
- indisponibilidade de dependências;
- build e execução de containers;
- auditoria de operações relevantes.

EF InMemory não substitui integração com PostgreSQL.

## Checklist de Pull Request

- [ ] Issue e riscos relacionados;
- [ ] nenhum segredo ou dado pessoal real;
- [ ] validação no servidor;
- [ ] autorização no recurso/operação;
- [ ] erros seguros;
- [ ] logs e auditoria revisados;
- [ ] dependências justificadas e auditadas;
- [ ] migrations e rollback testados;
- [ ] testes negativos incluídos;
- [ ] CI aprovada;
- [ ] README, Wiki e ameaças atualizados.

## Vulnerabilidade ou incidente

1. Evitar divulgação pública explorável antes da contenção.
2. Preservar evidências e versões afetadas.
3. Revogar ou rotacionar segredos possivelmente expostos.
4. Conter o componente.
5. Corrigir e validar regressões.
6. Comunicar os responsáveis institucionais.
7. Registrar causa, impacto, recuperação e prevenção.

## Referências

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)
- [Docker build secrets](https://docs.docker.com/build/building/secrets/)
