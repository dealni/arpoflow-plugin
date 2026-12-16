# ArpoFlow para assistentes de IA

[English](README.md) · Português (Brasil) · [Русский](README.ru.md) · [Oʻzbekcha](README.uz.md) · [العربية](README.ar.md) · [Español](README.es.md)

Crie e edite sites e aplicativos pelo chat. Conecte sua conta ArpoFlow,
[abra a primeira prévia](#abrir-a-primeira-prévia) e escolha qual versão
[publicar](#revisar-e-publicar-pelo-painel). Para continuar um trabalho,
veja [como retomar a edição](#resolver-falhas-e-retomar).

No menu da conta do [painel](https://arpoflow.com/painel), escolha inglês,
português do Brasil, russo, uzbeque (alfabeto latino), árabe ou espanhol.
O inglês é o padrão. Você pode escolher idiomas diferentes para a conversa
e o site. Por exemplo, peça “Responda em português e crie a página em inglês”.
Ao retomar um projeto, indique se também quer traduzir o conteúdo que já existe.

**Na web** · [ChatGPT](#chatgpt-na-web) · [Claude](#claude-na-web)

**Plugins e MCP** · [Claude Code](#claude-code) · [Codex](#codex) · [Outro cliente MCP](#outro-cliente-mcp)

Se começou pelo Mini App do Telegram, confirme o e-mail da conta antes de
conectar um assistente. Faça login no navegador com o código recebido por e-mail, se solicitado.
Confira a conta, o perfil e as permissões antes de autorizar o acesso. Volte ao
assistente sem enviar senhas, códigos ou tokens pelo chat.

Mantenha o endereço que acompanha o plugin. As versões dos catálogos da OpenAI
e do Claude usam serviços em `.com.br`, assim como o Claude Code deste repositório.
O Codex instalado pelo GitHub e as conexões manuais usam `api.arpoflow.com`.
Nos dois casos, você confirma o acesso em `arpoflow.com`. Se mudar o domínio
do servidor ou o perfil de acesso, autorize a nova conexão.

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
Se preferir configurar o servidor manualmente, use `https://api.arpoflow.com/mcp/openai`.

## Outro cliente MCP

Use um cliente com suporte a Streamable HTTP e OAuth com registro dinâmico.
Adicione `https://api.arpoflow.com/mcp` como servidor ArpoFlow.

## Abrir a primeira prévia

Para conferir a conexão sem fazer alterações, peça “Liste meus projetos no
ArpoFlow”. Para criar um projeto novo, a conexão precisa de permissão de
escrita e acesso a todos os projetos. Com essas permissões, envie o pedido abaixo.

> Crie a Agenda de oficinas com uma oficina de exemplo e mostre a prévia do rascunho.

| Cliente | Como abrir a prévia ou baixar o ZIP |
| --- | --- |
| ChatGPT e Codex | Abra o link no painel com uma conta que tenha acesso ao projeto |
| Claude, Claude Code e clientes de `/mcp` | Quem receber o link temporário pode abrir a prévia ou baixar o arquivo até o vencimento. Para encerrar uma prévia antes disso, peça ao assistente que revogue o link |

### Versões e permissões

Para integrar outro cliente, consulte a [referência técnica do MCP em inglês](README.md#versions-and-permissions).

Quando disponíveis, `get_account` e `get_platform_capabilities` mostram a conta
e os recursos configurados.

`create_project` cria o projeto sem versão. Em `apply_changes`, o estado
`succeeded` confirma a gravação de `data.versionId`. Confira a compilação em
`data.result.version.build` ou consulte `get_project_version`. Se a compilação
falhar, o rascunho fica salvo. Corrija o erro antes de pedir a prévia.

| Perfil | Permissões para prévia | Resposta |
| --- | --- | --- |
| OpenAI (ChatGPT e Codex) | `projects:read` | `data.previewUrl` e `data.versionId` |
| Completo (Claude, Claude Code e clientes de `/mcp`) | `projects:read` e `projects:write` | `data.session.url` e `data.session.expiresAt` |

No perfil completo, use `includeManifest: false` em `create_preview` para
receber só a sessão. Preserve a URL completa e informe a validade.
`revoke_preview` encerra apenas a sessão indicada.

Nos dois perfis, `export_project` exige `projects:read` e `projects:write` e
retorna `data.downloadUrl`. No perfil completo, informe também `data.expiresAt`.

Os dois perfis permitem editar arquivos com `apply_changes`, verificar versões,
publicar e reverter, conforme as permissões da conexão. O perfil completo
também permite consultar rotas com `list_project_pages`, comparar arquivos,
restaurar rascunhos e administrar dados pelo chat.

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
| Projeto ausente ou escrita bloqueada | Em [Assistentes conectados](https://arpoflow.com/oauth/connections), abra **Editar permissões** e confira os projetos e as ações liberados. Se a ação ficou fora da autorização inicial, conecte o assistente novamente |
| Criação ou gravação sem resposta | Com `projectId` e `operationId`, consulte `get_operation` no mesmo cliente. Se faltar a chave original ou o status for `response_omitted`, confira o projeto e a versão atual antes de iniciar outro lote |
| Operação em andamento ou sem recibo | Respeite `data.retryAfter` quando informado. Para repetir a chamada, preserve a `idempotencyKey` e todos os argumentos originais |
| Conflito de versão ou erro de compilação | Releia a versão atual, compare as alterações ou corrija o erro. Use nova chave para o lote revisado |
| Link expirado ou ausente | Confirme a versão salva e peça outra prévia ou exportação da mesma versão |

## Revisar e publicar pelo painel

1. Abra o [projeto](https://arpoflow.com/projects). Clique no nome do projeto para abrir o **Resumo** e conferir o endereço no ar. Em **Detalhes técnicos**, veja o ID do rascunho, a última versão publicada e o estado da compilação. Abra **Prévia**.
2. Use **Publicar** para o rascunho atual. Para outra versão, escolha **Histórico → Versões do rascunho → Publicar esta versão**. Confirme e abra o endereço público.
3. Para reverter, abra **Histórico → Publicações do site**, escolha a publicação e clique em **Reverter site para esta publicação**. O rascunho e os dados do aplicativo permanecem intactos.

Use **Histórico** para comparar arquivos entre versões e **Dados** para gerenciar
registros, visitantes, reservas e notificações por e-mail. A publicação usa o endereço
`<projeto>.arpoflow.app`. Pelo MCP, ela exige `deployments:write` e um pedido
explícito para o projeto e a versão revisada.

## Validação dos pacotes

Confira a versão e o servidor de cada distribuição neste repositório.

| Cliente | Catálogo | Versão | Servidor MCP |
| --- | --- | --- | --- |
| Codex | [Catálogo do Codex](.agents/plugins/marketplace.json) | [Manifesto](plugins/arpoflow-codex/.codex-plugin/plugin.json) | [Configuração](plugins/arpoflow-codex/.mcp.json) |
| Claude Code | [Catálogo do Claude](.claude-plugin/marketplace.json) | [Manifesto](plugins/arpoflow-claude/.claude-plugin/plugin.json) | [Configuração](plugins/arpoflow-claude/.mcp.json) |

Na raiz deste repositório, valide o pacote público do Claude com
`claude plugin validate --profile directory --strict plugins/arpoflow-claude`.
Na raiz do repositório privado `arpoflow`, execute
`node --test scripts/plugins/package.test.ts` para conferir os ZIPs gerados
pela plataforma. Teste o login e a listagem de projetos em cada cliente.

## Privacidade e suporte

O assistente envia ao ArpoFlow as operações e os dados necessários ao pedido
e recebe os resultados. Em [Assistentes conectados](https://arpoflow.com/oauth/connections),
consulte a atividade, edite as permissões ou revogue a conexão.
Consulte a [Política de Privacidade](https://arpoflow.com/en/privacy)
e os [Termos de Uso](https://arpoflow.com/en/terms), ambos em inglês.

Publicado por Diogo Vieira dos Santos. [contato@arpoflow.com](mailto:contato@arpoflow.com)
