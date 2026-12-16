# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Comandos

Execute na raiz do repositório, com a ferramenta Bash.

```bash
dotnet build Equinox.sln
dotnet test Equinox.sln
dotnet test Equinox.sln --filter "FullyQualifiedName~DomainTests"   # uma classe ou um teste

# Site: https://localhost:61666
DOTNET_WATCH_SUPPRESS_LAUNCH_BROWSER=1 dotnet watch --non-interactive --project src/Equinox.UI.Web run

# API: https://localhost:5001/swagger
ASPNETCORE_ENVIRONMENT=Development ASPNETCORE_URLS="https://localhost:5001;http://localhost:5000" dotnet run --no-launch-profile --project src/Equinox.Services.Api
```

- Inicie o site sempre em segundo plano, com `dotnet watch`, e monitore a saída até `Now listening on` ou um erro. Só use o site depois dessa mensagem. Faça o mesmo com a API, usando o comando acima.
- Não remova as variáveis nem o `--no-launch-profile` da API: o SDK 11 rejeita o `launchSettings.json` dela (`dotnetRunMessages` é texto, não booleano). Sem o perfil, ela sobe em Production, sem `AppSettings`, e quebra.
- Em Development, o site usa SQLite e não precisa de configuração. A API abre o Swagger sem banco, mas os endpoints de clientes exigem SQL Server LocalDB com o schema já criado (ela não aplica migrations). O login da API retorna 500: o Identity usa SQLite com connection string de SQL Server.
- Os avisos `NU1902` e `NU1903` já existiam e não impedem o build.

## Convenções

- Textos da interface sempre em português, incluindo títulos, rótulos, botões e mensagens de validação, de erro e de sucesso, mesmo os definidos no Domain ou no Application. Ainda há textos em inglês; não os use como modelo.
- Erros de negócio voltam no `ValidationResult` (`AddError`), sem lançar exceções.
- Registre manualmente cada serviço, repositório e handler em `NativeInjectorBootStrapper`, com um registro para cada command ou evento tratado. Se faltar algum, o build passa e o erro só aparece em execução.
- O `EquinoxContext` não rastreia consultas nem detecta alterações automaticamente. Para salvar uma entidade alterada, chame o `Update` do repositório.
- O Domain não pode usar tipos de outros projetos Equinox, nem do `Domain.Core` ou do `Bus`, embora o `.csproj` referencie os dois. O código compila, mas os testes de arquitetura falham.

## Antes de alterar

- Não adicione pacotes sem autorização do usuário.
- Não faça commits sem solicitação do usuário.
- Não versione os arquivos `EquinoxProject.db*`: são bancos locais e não estão no `.gitignore`.
- Com o site rodando em segundo plano, não rode `dotnet build` do site: o `dotnet watch` já compila, e um build concorrente trava arquivo (erro MSB3027).
- Ao renomear um evento, atualize os nomes em texto no `CustomerHistory` e mantenha os antigos, pois os eventos já gravados continuam com eles.
- Ao criar um projeto, inclua-o em `TestsSupport.GetAllProjectAssemblies()`; sem isso, parte dos testes de arquitetura o ignora.
- Os testes verificam só a arquitetura. Se mudar algum comportamento, teste-o também no site ou na API.

## Arquitetura

Consulte `docs/arquitetura.md` antes de mudar camadas, dependências entre projetos, fluxo de commands e eventos, autenticação ou banco de dados. A seção 7 lista dúvidas em aberto; confirme no código antes de se basear nela.
