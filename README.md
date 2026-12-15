# ArpoFlow para assistentes de IA

Crie e edite sites e aplicativos pelo chat. Conecte sua conta ArpoFlow,
[abra a primeira prévia](#abrir-a-primeira-prévia) e escolha qual versão
[publicar](#revisar-e-publicar-pelo-painel). Para continuar um trabalho,
veja [como retomar a edição](#resolver-falhas-e-retomar).

**Na web** · [ChatGPT](#chatgpt-na-web) · [Claude](#claude-na-web)

**Plugins e MCP** · [Claude Code](#claude-code) · [Codex](#codex) · [Outro cliente MCP](#outro-cliente-mcp)

Ao conectar, faça login no navegador com o código recebido por e-mail, se solicitado.
Confira a conta, o perfil e as permissões antes de autorizar o acesso. Volte ao
assistente sem enviar senhas, códigos ou tokens pelo chat.

Os plugins dos catálogos do ChatGPT e do Claude, inclusive o Claude Code,
mantêm os endereços de conexão aprovados nos diretórios,
`api.arpoflow.com.br` e `app.arpoflow.com.br`. O login e a
confirmação das permissões acontecem em `arpoflow.com`. Para uma conexão
manual nova, use o endereço em `api.arpoflow.com` indicado abaixo para seu
cliente. Se trocar o endereço do servidor, autorize a conexão com a mesma conta.

Links de prévia e ZIP do painel em conversas antigas encaminham para o novo
painel. Entre na conta que tem acesso ao projeto. Se um link temporário
expirou, peça uma nova prévia ou exportação da mesma versão.

## ChatGPT na web

Instale o [ArpoFlow no ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14a51ae0e08191be076e4f4b4019c0).
Selecione **Testar no chat** ou digite `@ArpoFlow` em uma conversa.

Para conectar manualmente, se o espaço de trabalho permitir, abra
**Plugins → + → Adicionar servidor MCP personalizado**. Informe **ArpoFlow**,
`https://api.arpoflow.com/mcp/openai` e **OAuth**. Escolha **Criar como plugin**,
autorize, revise as ferramentas e instale. [Guia da OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

## Claude na web

Abra o [ArpoFlow no Claude](https://claude.ai/customize/plugins/id/1365e5a2-44d4-4b8d-9b71-17cec81ed5ee%40anthropic-plugin-directory?via=directory),
escolha **Adicionar** e ative **ArpoFlow** em **+ → Conectores** na conversa.

Para conectar manualmente, procure **ArpoFlow** em **Personalizar → Conectores**.
Escolha **Conectar** ou adicione um conector web personalizado com o endereço
`https://api.arpoflow.com/mcp`. Se o Claude perguntar como identificar o
cliente OAuth, escolha **Registrar automaticamente**. Em equipes, o administrador
pode precisar adicionar o conector primeiro. [Guia da Anthropic](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Claude Code

Na versão 2.1.292 ou posterior, execute no terminal.

```sh
claude plugin install arpoflow --marketplace dealni/arpoflow-plugin
```

Em versões anteriores com suporte a marketplaces, use estes dois comandos.

```sh
claude plugin marketplace add dealni/arpoflow-plugin
claude plugin install arpoflow@arpoflow-plugins
```

Em uma nova sessão, digite `/mcp`, escolha ArpoFlow e faça login.
Para atualizar, execute `claude plugin marketplace update arpoflow-plugins`
e `claude plugin update arpoflow@arpoflow-plugins`. Abra outra sessão.

## Codex

```sh
codex plugin marketplace add dealni/arpoflow-plugin
codex plugin add arpoflow@arpoflow-plugins
```

Autorize a conexão quando o Codex solicitar. Para iniciar o login pelo terminal,
use `codex mcp login arpoflow`. Selecione ArpoFlow em uma nova conversa.

## Outro cliente MCP

Use um cliente com suporte a Streamable HTTP e OAuth com registro dinâmico.
Adicione `https://api.arpoflow.com/mcp` como servidor ArpoFlow.

## Abrir a primeira prévia

Ative o ArpoFlow, envie o pedido e aprove as ações solicitadas.

> Crie a Agenda de oficinas com uma oficina de exemplo e mostre a prévia do rascunho.

| Cliente | Como abrir a prévia |
| --- | --- |
| ChatGPT e Codex | Abra o link no painel com uma conta que tenha acesso ao projeto. O download de ZIP também exige login |
| Claude, Claude Code e clientes de `/mcp` | Abra o link temporário antes do vencimento. Qualquer pessoa com o link pode ver a prévia até ele expirar ou ser revogado com `revoke_preview` |

### Versões e permissões

Quando disponíveis, `get_account` e `get_platform_capabilities` mostram a conta
e os recursos configurados. Para criar um projeto, a conexão precisa permitir
escrita e abranger todos os projetos.

`create_project` cria o projeto sem versão. Em `apply_changes`, o estado
`succeeded` confirma a gravação de `data.versionId`. Se a compilação falhar,
o rascunho fica salvo. Corrija o erro antes de pedir a prévia.

| Perfil | Permissões para prévia | Resposta |
| --- | --- | --- |
| OpenAI (ChatGPT e Codex) | `projects:read` | `data.previewUrl` e `data.versionId`. Para exportação, use `data.downloadUrl` |
| Completo (Claude, Claude Code e clientes de `/mcp`) | `projects:read` e `projects:write` | `data.session.url` |

Para links temporários, use `includeManifest: false` quando disponível,
preserve a URL completa e informe a validade de `data.session.expiresAt`.

Os dois perfis permitem editar arquivos, verificar versões, publicar, reverter
e exportar ZIP, conforme as ferramentas e permissões da conexão. O perfil
completo também permite comparar arquivos, restaurar rascunhos e administrar
dados pelo chat. Nele, `list_project_pages` consulta rotas e `apply_changes`
edita os arquivos das páginas.

## Resolver falhas e retomar

Em outra conversa, ative o ArpoFlow e informe o ID ou o nome exato do projeto.
Se houver homônimos, escolha o correto antes da edição.

> No ArpoFlow, abra “Agenda de oficinas”. Se não houver uma única correspondência
> exata, peça o ID. Na versão atual, mude só o título da página para “Agenda de
> oficinas comunitárias”. Salve sobre a versão consultada, gere a prévia da nova
> versão e mostre o link, a validade se houver e os IDs do projeto e da versão.
> Não publique.

| Sintoma | Como retomar |
| --- | --- |
| Login expirado ou conta incorreta | Reconecte pelo navegador e confira a conta e o projeto |
| Leitura funciona, mas a escrita falha | Confira a ferramenta, o escopo e a aprovação da ação. Atualize a lista de ferramentas se o cliente permitir |
| Criação ou gravação sem resposta | Com `projectId` e `operationId`, consulte `get_operation` no mesmo cliente. Se faltar a chave original ou o status for `response_omitted`, confira o projeto e a versão atual antes de iniciar outro lote |
| Operação em andamento ou sem recibo | Respeite `data.retryAfter` quando informado. Para repetir a chamada, preserve a `idempotencyKey` e todos os argumentos originais |
| Conflito de versão ou erro de compilação | Releia a versão atual, compare as alterações ou corrija o erro. Use nova chave para o lote revisado |
| Link expirado ou ausente | Confirme a versão salva e peça `create_preview` para ela. Aguarde o endereço retornado pelo servidor |

## Revisar e publicar pelo painel

1. Abra o [projeto](https://arpoflow.com/projects). Clique no nome do projeto para abrir o **Resumo** e conferir o endereço no ar. Em **Detalhes técnicos**, veja o ID do rascunho, a última versão publicada e o estado da compilação. Abra **Prévia**.
2. Use **Publicar** para o rascunho atual. Para outra versão, escolha **Histórico → Versões do rascunho → Publicar esta versão**. Confirme e abra o endereço público.
3. Para reverter, abra **Histórico → Publicações do site**, escolha a publicação e clique em **Reverter site para esta publicação**. O rascunho e os dados do aplicativo permanecem intactos.

Use **Histórico** para comparar arquivos entre versões e **Dados** para gerenciar
registros, visitantes, reservas e notificações por e-mail. A publicação usa o endereço
`<projeto>.arpoflow.app`. Pelo MCP, ela exige `deployments:write` e um pedido
explícito para o projeto e a versão revisada.

## Validação dos pacotes

Na raiz do repositório privado `arpoflow`, com as dependências instaladas,
rode `node --test scripts/plugins/package.test.ts` para conferir os ZIPs gerados.

## Privacidade e suporte

O assistente envia ao ArpoFlow as operações e os dados necessários ao pedido
e recebe os resultados. Revise ou revogue o acesso em
[Conexões autorizadas](https://arpoflow.com/oauth/connections).
Consulte a [Política de Privacidade](https://arpoflow.com/privacidade)
e os [Termos de Uso](https://arpoflow.com/termos).

Publicado por Diogo Vieira dos Santos. [contato@arpoflow.com](mailto:contato@arpoflow.com)
