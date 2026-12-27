# AjudaFacil

Site para conectar quem quer doar a instituições sem fins lucrativos. Foi o projeto final do curso de C# do Entra21, em 2022.

## O que o site faz

- Cadastro e login de usuários.
- Registro de doações de materiais escolares e de roupas, com descrição, peso e foto.
- Página "Minhas Doações", com as doações do usuário em ordem de data e paginação.
- Perfil do usuário, com os dados pessoais e o total de doações.
- Cadastro de instituições.

## Tecnologias

- C# e ASP.NET Core MVC (.NET 6)
- ASP.NET Core Identity, para cadastro e login
- Entity Framework Core, com migrations
- SQL Server
- HTML, CSS e Bootstrap

## Estrutura

A versão final está em `AjudaFacilV3`. As outras pastas guardam o caminho até ela:

| Pasta | Conteúdo |
| --- | --- |
| `AjudaFacilV3` | Versão final |
| `AjudaFacil` e `AjudaFacilV2` | Versões anteriores |
| `IdeiasFrontEnd` | Testes de layout |

## Como rodar

Você precisa do SDK do .NET 6 e de um SQL Server.

1. Em `AjudaFacilV3/appsettings.json`, ajuste a `DefaultConnection` para o seu SQL Server.
2. Entre na pasta do projeto:

   ```bash
   cd AjudaFacilV3
   ```

3. Instale a ferramenta do Entity Framework, se ainda não tiver:

   ```bash
   dotnet tool install --global dotnet-ef
   ```

4. Crie o banco de dados:

   ```bash
   dotnet ef database update
   ```

5. Inicie o site:

   ```bash
   dotnet run
   ```

O site abre em `https://localhost:7008`.
