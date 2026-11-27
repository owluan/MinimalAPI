# MinimalAPIJwt

Exemplo de API ASP.NET Core com autenticação JWT e operações de filmes. O projeto contém usuários demonstrativos em memória; não use essas contas em produção.

## Executar localmente

1. Instale o SDK .NET compatível com o projeto.
2. Configure uma chave JWT exclusiva fora do repositório, por exemplo com `dotnet user-secrets` ou a variável de ambiente `Jwt__Key`. Use pelo menos 32 bytes aleatórios.
3. Execute `dotnet run --project MinimalAPIJwt`.

A chave antes presente em `appsettings.json` foi removida. Se uma implantação usou essa chave, gere uma nova e invalide os tokens emitidos anteriormente. O histórico Git ainda contém o valor antigo.

## Segurança

Este é um projeto de demonstração. Os usuários e senhas estão fixos em memória e o Swagger está habilitado no código. Revise autenticação, armazenamento de credenciais e configuração de ambiente antes de qualquer implantação real.
