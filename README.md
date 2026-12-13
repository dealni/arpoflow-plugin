# ArpoFlow para assistentes de IA

Crie e edite sites e aplicativos pelo chat. Conecte sua conta ArpoFlow,
[abra a primeira prévia](#abrir-a-primeira-prévia) e escolha qual versão
[publicar](#revisar-e-publicar-pelo-painel). Para continuar um trabalho,
veja [como retomar a edição](#resolver-falhas-e-retomar).

**Na web** · [ChatGPT](#chatgpt-na-web) · [Claude](#claude-na-web) · [Gemini](#google-gemini)

**Plugins e MCP** · [Claude Code](#claude-code) · [Codex](#codex) · [Antigravity](#google-antigravity) · [Outro cliente MCP](#outro-cliente-mcp)

Ao conectar, faça login no navegador com o código recebido por e-mail, se solicitado.
Confira a conta, o perfil e as permissões antes de autorizar o acesso. Volte ao
assistente sem enviar senhas, códigos ou tokens pelo chat.

## ChatGPT na web

Instale o [ArpoFlow no ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14a51ae0e08191be076e4f4b4019c0).
Selecione **Testar no chat** ou digite `@ArpoFlow` em uma conversa.

Para conectar manualmente, se o espaço de trabalho permitir, abra
**Plugins → + → Adicionar servidor MCP personalizado**. Informe **ArpoFlow**,
`https://api.arpoflow.com.br/mcp/openai` e **OAuth**. Escolha **Criar como plugin**,
autorize, revise as ferramentas e instale. [Guia da OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

## Claude na web

Abra o [ArpoFlow no Claude](https://claude.ai/customize/plugins/id/1365e5a2-44d4-4b8d-9b71-17cec81ed5ee%40anthropic-plugin-directory?via=directory),
escolha **Adicionar** e ative **ArpoFlow** em **+ → Conectores** na conversa.

Para conectar manualmente, procure **ArpoFlow** em **Personalizar → Conectores**.
Escolha **Conectar** ou adicione um conector web personalizado com o endereço
`https://api.arpoflow.com.br/mcp`. Se o Claude perguntar como identificar o
cliente OAuth, escolha **Registrar automaticamente**. Em equipes, o administrador
pode precisar adicionar o conector primeiro. [Guia da Anthropic](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Google Gemini

Se a conta permitir [apps personalizados](https://support.google.com/gemini/answer/17209137),
abra os [apps conectados](https://gemini.google.com/customize/connectors)
no computador e adicione este endereço em **Custom apps**.

```text
https://arpoflow-api.diogovieiradealni.workers.dev/mcp/gemini/v1
```

No modo **Chat**, selecione `@ArpoFlow`. Se o Gemini só descrever a ação,
mencione o projeto, peça a execução da ferramenta e confirme quando solicitado.
Para abrir uma versão específica, use **Prévia → Copiar pedido para o Gemini**
no painel e cole a mensagem no chat. Ela inclui os IDs do projeto e da versão.
[Guia de conexão](https://app.arpoflow.com.br/integracoes#gemini).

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

## Google Antigravity

Baixe o ZIP e siga o [guia de instalação](plugins/arpoflow-antigravity/README.md#instalação)
para autorizar o acesso no aplicativo ou na CLI.

## Outro cliente MCP

Use um cliente com suporte a Streamable HTTP e OAuth com registro dinâmico.
Adicione `https://api.arpoflow.com.br/mcp` como servidor ArpoFlow.

## Abrir a primeira prévia

Ative o ArpoFlow, envie o pedido e aprove as ações solicitadas.

> Crie a Agenda de oficinas com uma oficina de exemplo e mostre a prévia do rascunho.

| Cliente | Como abrir a prévia |
| --- | --- |
| ChatGPT e Codex | Abra o link no painel com uma conta que tenha acesso ao projeto. O download de ZIP também exige login |
| Gemini, Antigravity, Claude, Claude Code e clientes de `/mcp` | Abra o link temporário antes do vencimento. Qualquer pessoa com o link pode ver a prévia até ele expirar ou ser revogado com `revoke_preview` |

### Versões e permissões

O assistente consulta `get_account` e `get_platform_capabilities`, cria o
projeto com `create_project` e salva os arquivos em um lote de `apply_changes`.
Só use `data.versionId` em `create_preview` após `data.status` retornar `succeeded`.

| Perfil | Permissões para prévia | Resposta |
| --- | --- | --- |
| OpenAI (ChatGPT e Codex) | `projects:read` | `data.previewUrl` e `data.versionId`. Para exportação, use `data.downloadUrl` |
| Google (Gemini e Antigravity) | `projects:read` e `projects:write` | Mostre o link de **Abrir prévia** em `data.message` quando disponível. Caso contrário, use `data.session.url` |
| Completo (Claude, Claude Code e clientes de `/mcp`) | `projects:read` e `projects:write` | `data.session.url` |

Para links temporários, use `includeManifest: false` quando disponível,
preserve a URL completa e informe a validade de `data.session.expiresAt`.

Os três perfis permitem editar arquivos, verificar versões, publicar, reverter
e exportar ZIP, conforme as ferramentas e permissões da conexão. O perfil
completo também permite comparar arquivos, restaurar rascunhos e administrar
dados pelo chat. Nele, `list_project_pages` consulta rotas e `apply_changes`
edita os arquivos das páginas.

## Resolver falhas e retomar

Em outra conversa, ative o ArpoFlow e informe o ID ou o nome exato do projeto.
Se houver homônimos, escolha o correto antes da edição.

> Retome a Agenda de oficinas. Leia a versão atual e troque o título para
> Agenda de oficinas comunitárias. Mantenha o exemplo. Salve como rascunho e
> mostre os IDs do projeto e da nova versão, o link da prévia e sua validade, se houver.

| Sintoma | Como retomar |
| --- | --- |
| Login expirado ou conta incorreta | Reconecte pelo navegador e confira a conta e o projeto |
| Leitura funciona, mas a escrita falha | Confira a ferramenta, o escopo e a aprovação da ação. Atualize a lista de ferramentas se o cliente permitir |
| Criação ou gravação sem resposta | Com `projectId` e `operationId`, consulte `get_operation` no mesmo cliente. Se faltar a chave original ou o status for `response_omitted`, confira o projeto e a versão atual antes de iniciar outro lote |
| Operação em andamento ou sem recibo | Respeite `data.retryAfter` quando informado. Para repetir a chamada, preserve a `idempotencyKey` e todos os argumentos originais |
| Conflito de versão ou erro de compilação | Releia a versão atual, compare as alterações ou corrija o erro. Use nova chave para o lote revisado |
| Link expirado ou ausente | Confirme a versão salva e peça `create_preview` para ela. Aguarde o endereço retornado pelo servidor |

## Revisar e publicar pelo painel

1. Abra o [projeto](https://app.arpoflow.com.br/projects). Em **Resumo**, confira o endereço no ar. Em **Detalhes técnicos**, veja o ID do rascunho, a última versão publicada e o estado da compilação. Abra **Prévia**.
2. Use **Publicar** para o rascunho atual. Para outra versão, escolha **Histórico → Versões do rascunho → Publicar esta versão**. Confirme e abra o endereço público.
3. Para reverter, abra **Histórico → Publicações do site**, escolha a publicação e clique em **Reverter site para esta publicação**. O rascunho e os dados do aplicativo permanecem intactos.

Use **Histórico** para comparar versões, **Dados e operação** para gerenciar
registros, visitantes, reservas e automações e **Configurações → Endereço do site**
para configurar um domínio. A publicação pelo MCP exige `deployments:write`
e um pedido explícito para o projeto e a versão revisada.

## Validação dos pacotes

Na raiz deste repositório, valide o plugin do Antigravity antes de instalar.

```sh
agy plugin validate --strict ./plugins/arpoflow-antigravity
```

Para o ZIP extraído, rode `agy plugin validate --strict ./arpoflow` no
diretório que contém a pasta `arpoflow`.

No repositório privado `arpoflow`, os arquivos `scripts/plugins/antigravity.ts`
e `scripts/plugins/claude.ts` geram os guias dos pacotes. Com as dependências
instaladas, rode `node --test scripts/plugins/package.test.ts` na raiz da
plataforma para conferir os ZIPs gerados.

## Privacidade e suporte

O assistente envia ao ArpoFlow as operações e os dados necessários ao pedido
e recebe os resultados. Revise ou revogue o acesso em
[Conexões autorizadas](https://app.arpoflow.com.br/oauth/connections).
Consulte a [Política de Privacidade](https://app.arpoflow.com.br/privacidade)
e os [Termos de Uso](https://app.arpoflow.com.br/termos).

Publicado por Diogo Vieira dos Santos. [contato@arpoflow.com.br](mailto:contato@arpoflow.com.br)
