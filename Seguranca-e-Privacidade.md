# Segurança e Privacidade

**Estado:** diretrizes iniciais definidas; controles de aplicação ainda pendentes

**Referências:** Issues #11, #20, #23, #25 e #26

## Objetivo

Orientar o tratamento seguro e proporcional de dados relacionados a pessoas,
veículos, acessos, usos institucionais, usuários e auditoria. Este documento não
substitui normas do IFPE ou orientação jurídica e administrativa.

## Princípios

| Princípio | Aplicação no projeto |
|---|---|
| Finalidade | Tratar dados somente para controle veicular e responsabilidades associadas |
| Minimização | Não copiar automaticamente todos os campos dos formulários físicos |
| Menor privilégio | Cada perfil deve acessar somente as operações necessárias |
| Rastreabilidade | Relacionar operações relevantes ao usuário, data e registro |
| Integridade | Corrigir sem apagar silenciosamente o histórico |
| Segurança por padrão | Configurações restritivas e segredos fora do código |
| Privacidade desde a concepção | Avaliar necessidade antes de persistir ou exibir um campo |

## Dados do MVP

| Dado | Finalidade | Situação |
|---|---|---|
| Nome | Identificar condutor ou motorista | Necessário ao fluxo atual |
| Placa ou identificação do veículo | Identificar e consultar o veículo | Ao menos uma identificação necessária |
| Documento | Diferenciar pessoa quando houver finalidade | Opcional; necessidade institucional pendente |
| Tipo de vínculo | Contextualizar relação com a instituição | Opcional; valores pendentes de validação |
| Entrada e saída | Controlar permanência | Necessário |
| Objetivo | Registrar finalidade do acesso | Necessário |
| Itinerário e quilometragem | Controlar uso institucional | Necessário nesse fluxo |
| E-mail de usuário | Identificação da conta | Previsto; autenticação pendente |
| Senha | Autenticação | Somente hash pode ser persistido |

Documento pessoal não deve se tornar obrigatório sem finalidade confirmada,
base institucional, necessidade operacional e definição de acesso e retenção.

## Controles existentes

- `.env` e segredos locais ignorados pelo Git;
- `.env.example` e appsettings com valores fictícios;
- connection string injetada por configuração;
- separação do Domain em relação a EF Core e ASP.NET Core;
- propriedade `SenhaHash`, sem senha em texto simples no modelo;
- documento opcional e consistente em tipo/número, integrado pelo PR #27;
- auditoria modelada com dados anteriores e novos em `jsonb`;
- usuário responsável modelado nos registros de acesso e uso institucional;
- migrations revisadas e aplicadas deliberadamente;
- auditoria manual de vulnerabilidades NuGet realizada na Issue #23;
- branch protegida, revisão por PR e CI.

Esses controles são uma fundação. Eles não equivalem a um sistema pronto para
produção.

## Controles ainda não implementados

### Identidade e acesso

- autenticação com contas individuais;
- algoritmo e parâmetros de hash de senha;
- autorização baseada em políticas/perfis;
- recuperação e bloqueio de conta;
- proteção contra força bruta;
- encerramento e expiração de sessão.

### API

- validação padronizada de entrada;
- tratamento de erros sem vazamento de detalhes internos;
- rate limiting quando aplicável;
- CORS restrito por ambiente;
- HTTPS em ambiente publicado;
- limites para payloads e consultas;
- auditoria automática de operações.

### Infraestrutura

- usuário PostgreSQL com menor privilégio por ambiente;
- secrets manager ou mecanismo equivalente em produção;
- scanner de dependências e imagens;
- imagens endurecidas e execução sem privilégios desnecessários;
- backup, restauração testada e criptografia conforme infraestrutura;
- monitoramento, alertas e resposta a incidentes.

## Perfis preliminares

| Perfil | Responsabilidade esperada |
|---|---|
| Porteiro | Registrar e encerrar acessos conforme permissão |
| Vigilante | Consultar e dar continuidade aos registros de turno |
| Transporte | Consultar e conferir usos institucionais |
| Administrador | Gerenciar contas, perfis e parâmetros autorizados |

A matriz final deve ser validada com os responsáveis. Até isso ocorrer, nenhum
perfil deve receber permissões amplas por conveniência.

## Auditoria

Devem ser auditáveis:

- inclusão e correção de registros;
- encerramento de acesso e retorno institucional;
- alteração de cadastros sensíveis;
- ativação e inativação de usuários;
- login e logout;
- consultas ou exportações sensíveis, se aprovadas.

Logs técnicos e auditoria de negócio são mecanismos diferentes. Nenhum deles
deve registrar senha, connection string, token ou documento completo sem
necessidade e proteção formalmente definidas.

## Retenção e descarte

O prazo de retenção digital ainda não foi validado. Antes de produção, devem ser
definidos:

- finalidade de cada categoria de dado;
- responsável pelo tratamento;
- prazo e justificativa;
- regras de acesso durante a retenção;
- descarte, anonimização ou bloqueio;
- preservação necessária para auditoria.

## Backup e recuperação

Uma estratégia válida deve informar frequência, retenção, local, criptografia,
responsável, monitoramento e procedimento de restauração. Backup não testado não
deve ser considerado recuperável.

## Contingência

O MVP não deve depender de catraca, câmera ou reconhecimento automático. O IFPE
precisa validar um procedimento temporário para indisponibilidade de rede,
aplicação ou dispositivo e uma forma controlada de reconciliar registros depois.

## Resposta a incidentes

O procedimento futuro deve incluir:

1. identificação e registro do incidente;
2. contenção sem destruição de evidências;
3. avaliação de impacto e dados envolvidos;
4. comunicação aos responsáveis institucionais;
5. recuperação e validação;
6. análise de causa e ações preventivas.

## Checklist de desenvolvimento seguro

- [ ] Issue e risco identificados;
- [ ] entrada validada no servidor;
- [ ] autorização aplicada no caso de uso e endpoint;
- [ ] nenhum segredo ou dado pessoal real no diff;
- [ ] logs revisados;
- [ ] testes positivos e negativos;
- [ ] dependências avaliadas;
- [ ] migration e rollback revisados quando aplicável;
- [ ] documentação e modelo de ameaças atualizados.

## Riscos prioritários

| Risco | Tratamento esperado |
|---|---|
| Documento coletado sem necessidade | Manter opcional até validação |
| Credenciais compartilhadas | Contas individuais e auditoria |
| Senha armazenada incorretamente | Hash forte e política definida |
| Permissão excessiva | Políticas de menor privilégio |
| Correção sem histórico | Auditoria automática e justificativa |
| Segredo versionado | Prevenção, scanner e rotação imediata |
| Banco exposto | Restringir rede e credenciais por ambiente |
| Perda de dados | Backup e restauração testados |
| Indisponibilidade na portaria | Contingência validada |

## Próxima evolução

A Issue #26 deve produzir a modelagem de ameaças e o guia detalhado de
desenvolvimento seguro. A Issue #25 deve implementar hardening de CI e containers.
Autenticação e autorização exigem Issue própria antes de qualquer endpoint de
negócio ser exposto.

**Última revisão:** 26 de agosto de 2026 — Issue #8.
