# Melhorias — triagem

Revisão geral do código, feita em 07/12/2026. As 12 melhorias estão em ordem, da mais fácil para a mais arriscada. Os padrões do projeto ficaram de fora: textos em inglês, registro manual no `NativeInjectorBootStrapper`, `EquinoxContext` sem rastreamento e erros de negócio no `ValidationResult`. Os problemas da página de erro também ficaram de fora, porque já estão no `/code-review` das alterações locais.

## Resumo

| # | Melhoria | Decisão |
|---|---|---|
| 13 | Instância LocalDB quebrada: API não acessa o banco | **Prioridade máxima na próxima leva de correções** |
| 1 | XSS armazenado no histórico de clientes | Aplicada |
| 2 | `HistoryData` estático causa condição de corrida | Aplicada |
| 3 | Limites de nome e e-mail maiores que as colunas | Aplicada |
| 4 | Cliente inexistente gera erro 500 (update e delete) | Adiada, para depois da migração |
| 5 | Swagger exposto em produção | Adiada, para depois da migração |
| 6 | CORS aberto para qualquer origem | Adiada, para depois da migração |
| 7 | Chave JWT versionada no git | Adiada, sem prazo |
| 8 | Rotas do `MapIdentityApi` abertas | Adiada, sem prazo |
| 9 | Leitura anônima de dados pessoais | Adiada, sem prazo |
| 10 | `.Result` no `JwtBuilder` | Recusada |
| 11 | E-mail único sem índice e sem normalização | Recusada |
| 12 | Event store gravado antes do commit e em paralelo | Recusada |

## Prioridade máxima: próxima leva de correções

### 13. Instância LocalDB quebrada: API não acessa o banco
- **Registrado em:** 16/12/2026, durante a verificação da migração para .NET 10 (`docs/migracao-net10.md`).
- **Onde:** ambiente local, fora do repositório. A API usa `(localdb)\mssqllocaldb` (`src/Equinox.Services.Api/appsettings.Development.json`).
- **Problema:** os endpoints de clientes da API respondem 500. O `GET /customer` falha com `SqlException`: *"Local Database Runtime error 50: Cannot create an automatic instance"*. No log de eventos do Windows (Application, origem `SQLLocalDB 17.0`), a causa aparece como `LocalDB parent instance version is invalid: MSSQL13E.LOCALDB`.
  - A instância `MSSQLLocalDB` foi criada com o LocalDB do SQL Server 2016 (13.0), que já foi desinstalado. Só estão instalados o 2019 (15.0) e o 2025 (17.0), e nenhum dos dois abre essa instância. O `sqllocaldb info MSSQLLocalDB` também falha.
  - O banco `Equinox` nunca foi criado nesta máquina: não existe nenhum `Equinox*.mdf` no perfil do usuário.
  - Não é efeito da migração: o erro é igual em .NET 9 e .NET 10, porque a falha acontece no LocalDB, antes de o código do Equinox entrar em ação.
- **O que fazer:**
  1. Verificar se algum outro projeto usa bancos registrados na instância `MSSQLLocalDB`. Ao recriá-la, esses bancos deixam de aparecer, mas os arquivos `.mdf` continuam no disco e podem ser anexados de novo.
  2. Recriar a instância com a versão mais nova instalada:
     ```powershell
     sqllocaldb stop MSSQLLocalDB
     sqllocaldb delete MSSQLLocalDB
     sqllocaldb create MSSQLLocalDB -s
     sqllocaldb info MSSQLLocalDB   # deve mostrar a versão 17.0 e o estado "Running"
     ```
  3. Criar o banco e o schema, porque a API não aplica migrations:
     ```powershell
     sqlcmd -S "(localdb)\MSSQLLocalDB" -i sql\GenerateDataBase.sql
     ```
  4. Subir a API (comando do CLAUDE.md) e conferir se `GET /customer` responde 200. Depois, testar o cadastro com token.
- **Fora do escopo:** mesmo com o banco no ar, o login da API continua dando erro 500 porque o Identity usa SQLite com uma connection string de SQL Server (ver CLAUDE.md). É outro problema e deve ser tratado à parte.
- **Risco:** baixo para o código, porque nada no repositório muda. É médio para o ambiente: apagar a instância afeta outros projetos que a usem. **Ganho:** alto, porque sem isso não dá para testar nenhum endpoint de clientes da API.

## Aceitas

### 1. XSS armazenado no histórico de clientes
- **Onde:** `src/Equinox.UI.Web/Views/Customer/Index.cshtml:118-128`
- **Problema:** o modal de histórico junta `name`, `email` e `who` num texto e insere com `.html()`. A validação do nome só olha o tamanho, então um nome como `<img src=x onerror=...>` é gravado e roda no navegador de quem abrir o histórico. Essa rota não exige login.
- **O que fazer:** montar as células com `$("<td>").text(...)`, ou escapar cada valor antes de inserir.
- **Risco:** baixo. **Ganho:** alto.

### 2. `HistoryData` estático causa condição de corrida
- **Onde:** `src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs:11,15`
- **Problema:** `HistoryData` é estático e mutável. Com duas requisições ao mesmo tempo, uma substitui a lista da outra: aparece o histórico de outro cliente ou estoura "Collection was modified".
- **O que fazer:** trocar por uma lista local, criada no método e passada ao `CustomerHistoryDeserializer`.
- **Risco:** baixo. **Ganho:** alto.

### 3. Limites de nome e e-mail maiores que as colunas
- **Onde:** `src/Equinox.Domain/Commands/Validations/CustomerValidation.cs:12,25-27` e `src/Equinox.Infra.Data/Mappings/CustomerMap.cs:15,20`
- **Problema:** o Domain aceita nome de até 150 caracteres e e-mail sem limite, mas as colunas são `varchar(100)`. No SQL Server, um e-mail com mais de 100 caracteres derruba o `SaveChanges` com erro 500. O SQLite não aplica esse limite, por isso não aparece em Development.
- **O que fazer:** usar `Length(2, 100)` no nome e `MaximumLength(100)` no e-mail, nas regras e no `CustomerViewModel`.
- **Risco:** baixo. **Ganho:** médio.

## Adiadas para depois da migração

### 4. Cliente inexistente gera erro 500 (update e delete)
- **Onde:** `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:43-57` e `src/Equinox.UI.Web/Controllers/CustomerController.cs:102`
- **Problema:** atualizar um cliente que já foi removido dá erro 500 (`DbUpdateConcurrencyException`), em vez de um erro de validação. No site, quando a remoção falha, a action chama `View(await GetById(id))`, que pode ser `View(null)`, e a view de exclusão quebra.
- **O que fazer:** no Update, chamar `GetById` primeiro e usar `AddError` se o cliente não existir. No `DeleteConfirmed`, devolver `NotFound()` ou redirecionar para a lista quando o model for nulo.
- **Risco:** baixo. **Ganho:** médio.

### 5. Swagger exposto em produção
- **Onde:** `src/Equinox.Services.Api/Program.cs:30`
- **Problema:** o Swagger fica aberto em todos os ambientes, inclusive Production, e mostra o mapa da API.
- **O que fazer:** chamar `UseSwaggerSetup()` só quando `app.Environment.IsDevelopment()`.
- **Risco:** baixo. **Ganho:** médio.

### 6. CORS aberto para qualquer origem
- **Onde:** `src/Equinox.Services.Api/Program.cs:18-23`
- **Problema:** o CORS aceita qualquer origem, qualquer método e qualquer header.
- **O que fazer:** criar uma política com nome e ler as origens permitidas da configuração.
- **Risco:** médio, porque quebra clientes que dependem do CORS aberto. **Ganho:** médio.

## Adiadas sem prazo

### 7. Chave JWT versionada no git
- **Onde:** `src/Equinox.Services.Api/appsettings.Development.json:15` (o mesmo em `Staging` e `Testing`)
- **Problema:** a chave que assina o JWT está no git, e é a mesma nos três ambientes. Quem lê o repositório consegue gerar tokens com qualquer claim, inclusive `Customers: Write,Remove`.
- **O que fazer:** ler a chave de user-secrets ou de variável de ambiente, trocar a chave atual e fazer a API recusar subir sem chave.
- **Risco:** médio, porque cada ambiente precisa receber a chave nova. **Ganho:** alto.

### 8. Rotas do `MapIdentityApi` abertas
- **Onde:** `src/Equinox.Services.Api/Program.cs:28`
- **Problema:** `MapIdentityApi<IdentityUser>()` publica `/register`, `/login`, `/manage` e outras rotas, além de `account/new` e `account/enter`. O Swagger só as esconde (`SwaggerConfig.cs:50-77`); elas continuam funcionando, sem passar pelas regras do `AccountController`.
- **O que fazer:** remover o `MapIdentityApi`, ou mapeá-lo num grupo restrito e documentado.
- **Risco:** médio, porque algum cliente pode usar essas rotas. **Ganho:** médio.

### 9. Leitura anônima de dados pessoais
- **Onde:** API: `src/Equinox.Services.Api/Controllers/CustomerController.cs:20,27,55`; site: `src/Equinox.UI.Web/Controllers/CustomerController.cs:14,21,108`
- **Problema:** sem login, qualquer pessoa lê nome, e-mail e data de nascimento de todos os clientes, e também o histórico, que mostra o e-mail de quem fez cada alteração.
- **O que fazer:** exigir login, ou um claim `Customers: Read`, na lista, nos detalhes e no histórico.
- **Risco:** médio, porque muda o comportamento visível e é decisão de produto. **Ganho:** alto.

## Recusadas

### 10. `.Result` no `JwtBuilder`
- **Onde:** `src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:38,61,69`
- **Problema:** o builder usa `.Result` em `FindByEmailAsync`, `GetClaimsAsync` e `GetRolesAsync`. Isso bloqueia threads a cada login e, com carga, pode esgotar o thread pool.
- **O que fazer:** tornar o builder assíncrono (`WithEmailAsync`, etc.) e ajustar o `AccountController`.
- **Risco:** médio, porque muda a assinatura pública do builder. **Ganho:** médio.

### 11. E-mail único sem índice e sem normalização
- **Onde:** `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:26,44` e `src/Equinox.Infra.Data/Mappings/CustomerMap.cs:19`
- **Problema:** a unicidade do e-mail só é checada na aplicação. A comparação diferencia maiúsculas no SQLite, e não há índice único no banco. Por isso `A@x.com` e `a@x.com`, ou dois cadastros ao mesmo tempo, geram duplicatas.
- **O que fazer:** normalizar o e-mail (trim e minúsculas) e criar um índice único com migration. Antes, verificar se já existem duplicatas.
- **Risco:** alto, porque exige migration em dados existentes. **Ganho:** alto.

### 12. Event store gravado antes do commit e em paralelo
- **Onde:** `src/Equinox.Infra.Data/Context/EquinoxContext.cs:49-53,74-79` e `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:28`
- **Problema:** cada evento é gravado no event store, com um `SaveChanges` próprio e síncrono, antes de salvar o cliente. Se o salvamento do cliente falhar, o histórico fica com um evento que não aconteceu. Além disso, o `Task.WhenAll` publica os eventos em paralelo no mesmo `DbContext` do escopo: com mais de um evento no commit, o EF lança erro de uso concorrente.
- **O que fazer:** publicar os eventos em sequência, num `foreach` com `await`. Gravar o event store na mesma transação do cliente ou só depois do commit.
- **Risco:** alto, porque mexe no fluxo central de commands e eventos. **Ganho:** alto.
