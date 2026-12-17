# Migração do Equinox para .NET 10

## Contexto

Todos os 10 projetos (9 em `src`, 1 em `tests`) estão em `net9.0`, com pacotes Microsoft na 9.0.3. O objetivo é passar tudo para `net10.0` seguindo o guia oficial ([90-to-100](https://learn.microsoft.com/aspnet/core/migration/90-to-100)), sem atualizar bibliotecas de terceiros e sem melhorias. O SDK 10.0.405 já está instalado.

**Licenças:** só mudam pacotes Microsoft, que continuam MIT. Bibliotecas de terceiros não mudam de versão: NetDevPack 8.0.2 (traz o NetDevPack.SimpleMediator, sem MediatR nem AutoMapper), FluentValidation, Swashbuckle, Azure.Identity, Newtonsoft.Json, xunit, NetArchTest e coverlet. Portanto, nenhuma licença muda. Se algum restore puxar um pacote novo, paro e pergunto.

## Passos de execução

1. **Commit das pendências** na branch atual (`docs/arquitetura`):
   - Entram as 6 alterações em `src`, a remoção do `AGENTS.md`, o `Error500.cshtml`, o `CLAUDE.md`, o `docs/melhorias.md` e o `.claude/rules/`.
   - Ficam fora o `comandos.txt`, o `.claude/settings.local.json` e os `EquinoxProject.db*`.
   - Mensagem: `Registra ajustes pendentes antes da migração para .NET 10`, com o Co-Authored-By.
2. **Criar a branch:** o Git não aceita nome que comece com ponto, então `.net10` é inválido. Vou usar `net10` (`git switch -c net10`).
3. **Salvar este plano** em `docs/migracao-net10.md`.
4. **TargetFramework:** trocar `net9.0` por `net10.0` nos 10 `.csproj`. Não há `global.json`, e não vou criar um.
5. **Pacotes Microsoft:** passar para a mesma versão, o último patch 10.0.x estável no NuGet no momento da execução:
   - `Microsoft.AspNetCore.*`: JwtBearer, Identity.EntityFrameworkCore, Identity.UI, Facebook, Google, Diagnostics.EntityFrameworkCore e Mvc.Razor.RuntimeCompilation.
   - `Microsoft.EntityFrameworkCore.*`: base, Sqlite, SqlServer, Design e Tools.
   - `System.Formats.Asn1`, `System.Security.Cryptography.Pkcs` e `System.Security.Cryptography.Xml`, por decisão sua.
   - `Microsoft.VisualStudio.Web.CodeGeneration.Design`: 9.0.0 → 10.0.x, por decisão sua.
   - Arquivos: `Equinox.Infra.CrossCutting.Identity.csproj`, `Equinox.Infra.Data.csproj`, `Equinox.Services.Api.csproj` e `Equinox.UI.Web.csproj`.
   - Não mudam: `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` (ferramenta do VS, fora da lista do guia), `Microsoft.NET.Test.Sdk` e os pacotes de terceiros.
6. **Dockerfiles** (`src/Equinox.Services.Api/Dockerfile` e `src/Equinox.UI.Web/Dockerfile`): trocar só as tags `aspnet:6.0` e `sdk:6.0` por `10.0`. Os caminhos errados do Dockerfile do site continuam como estão. Observação: as imagens 10.0 usam Ubuntu como base em vez de Debian.
7. **CI** (`.github/workflows/dotnet-core.yml`): `dotnet-version: 9.0.x` → `10.0.x`. As versões das actions não mudam.

## Breaking changes avaliadas (sem alteração de código prevista)

| Mudança | Situação no Equinox |
|---|---|
| Razor runtime compilation obsoleta (ASPDEPR003) | O pacote está referenciado no site, mas `AddRazorRuntimeCompilation` não é chamado. Nada a fazer. |
| `WebHostBuilder`/`IWebHost` obsoletos | Os dois projetos usam `WebApplicationBuilder`. O `IdentityHostingStartup` usa `IWebHostBuilder`, que não está obsoleto. |
| Cookie não redireciona mais em `[ApiController]` (passa a responder 401/403) | A API usa JwtBearer como esquema padrão, e `AddIdentityApiEndpoints` registra cookies. Pode mudar a resposta de chamadas não autenticadas para 401, que é o esperado. Verificar no Swagger. |
| Diagnóstico suprimido com `IExceptionHandler` | O site usa `UseExceptionHandler("/error/500")` sem `IExceptionHandler`. Não se aplica. |
| `IActionContextAccessor`, `KnownNetworks`, `WithOpenApi` | Não são usados. |
| EF Core 10: coleções parametrizadas, nomes de parâmetros, `Application Name`, `ExecuteUpdate`, complex types | Não há `ExecuteUpdate` nem complex types. As demais mudam só o SQL gerado. |
| Microsoft.Data.Sqlite: `DateTime`/`DateTimeOffset` sem offset agora são tratados como UTC | Afeta `LockoutEnd` (Identity) e as datas em TEXT. Verificar o login e a listagem e o histórico de clientes no site. Não vou aplicar o switch `Pre10TimeZoneHandling` sem você pedir. |
| Novos avisos de obsolescência ou de pacote no build | Vou registrar e reportar, sem corrigir. NU1902 e NU1903 já existiam. |

Se o build quebrar por alguma breaking change, faço a menor correção possível e aviso você. Melhorias ficam fora deste trabalho.

## Verificação

1. `dotnet build Equinox.sln` sem erros. Comparar os avisos com os de antes.
2. `dotnet test Equinox.sln`: os testes de arquitetura devem passar.
3. Site, em segundo plano, com `dotnet watch` (comando do CLAUDE.md), aguardando `Now listening on`. Em https://localhost:61666:
   - login com o usuário de teste (a senha você digita);
   - listar, cadastrar e editar um cliente;
   - abrir o histórico do cliente, para validar as datas no SQLite.
4. API com o comando do CLAUDE.md: abrir `/swagger` e chamar um endpoint protegido sem token para conferir o 401.
5. Conferir no `obj/project.assets.json` que nenhum pacote novo de terceiros entrou.
6. Não vou commitar a migração. Ao final, listo os arquivos alterados numa linha e pergunto se você quer o commit.

## Resultado da execução (16/12/2026)

**Commit prévio:** `b676c70`, na branch `docs/arquitetura`. A branch `net10` foi criada a partir dele.

**Versões aplicadas**
- Pacotes `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*`, `System.Formats.Asn1` e `System.Security.Cryptography.Pkcs`/`.Xml`: 10.0.16.
- `Microsoft.VisualStudio.Web.CodeGeneration.Design`: 10.0.3. É a última 10.0.x, porque esse pacote segue uma numeração própria.
- `Azure.Identity`: 1.13.2 → 1.17.1, no Infra.Data e no CrossCutting.Identity. Mudança fora do plano, aprovada pelo usuário. Sem ela, o restore falha com NU1605 (downgrade), porque o EF Core SqlServer 10.0.16 → Microsoft.Data.SqlClient 6.1.8 exige Azure.Identity ≥ 1.17.1. A licença continua MIT.

**Dependências transitivas novas ou atualizadas:** `Microsoft.Identity.Client.Broker` (Microsoft, MIT), `SQLitePCLRaw.*` 2.1.14 (Apache-2.0) e `Newtonsoft.Json` 13.0.4 (MIT). Nenhuma licença mudou.

**Build:** sem erros. Avisos que não existiam antes e não foram corrigidos:
- NU1510: `System.ComponentModel`, `System.Security.Claims` e `System.Formats.Asn1` já fazem parte do .NET 10, e o NuGet sugere remover essas referências explícitas.
- NU1901: `NuGet.Packaging`/`NuGet.Protocol` 6.12.1, vindos do CodeGeneration.Design.
- NU1903: `Microsoft.Bcl.Cryptography` 10.0.2, vindo de `Microsoft.IdentityModel.Tokens` 8.19.2.

**Testes:** 7 de 7 aprovados, em net10.0.

**Execução**
- Site em https://localhost:61666: `/`, a lista de clientes e a página de login responderam 200.
- API: o Swagger respondeu 200. `POST`/`DELETE /customer` sem token responderam 401.
- `GET /customer` respondeu 500 porque o LocalDB não está disponível. É uma limitação que já existia (ver CLAUDE.md).

**Pendente:** login com o usuário de teste, cadastro e edição de cliente, e histórico. Essa verificação depende da senha do usuário de teste e serve para validar as datas no SQLite.
