# ArpoFlow no ChatGPT, Claude, Gemini, Codex, Claude Code e Antigravity

Use o ArpoFlow diretamente em uma conversa no ChatGPT, no Claude ou no Google Gemini. Você também pode instalar os plugins para Codex, Claude Code e Google Antigravity. Com as permissões da sua conta, você pode criar e editar sites e aplicativos, conferir prévias e publicar a versão escolhida.

[Abrir a primeira prévia](#abrir-a-primeira-prévia) · [Resolver falhas e retomar](#resolver-falhas-e-retomar) · [Revisar e publicar pelo painel](#revisar-e-publicar-pelo-painel)

## ChatGPT na web

Abra o [ArpoFlow no ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14a51ae0e08191be076e4f4b4019c0), instale o plugin e autorize o acesso à sua conta ArpoFlow. Se já estiver instalado, selecione **Testar no chat** ou digite `@ArpoFlow` em uma conversa.

**Conexão manual (opcional)** — Se o seu espaço de trabalho permitir, abra **Plugins → + → Adicionar servidor MCP personalizado**. Informe o nome **ArpoFlow**, a URL `https://api.arpoflow.com.br/mcp/openai` e o método **OAuth**. Selecione **Criar como plugin**, autorize o acesso, revise as ferramentas e instale o plugin. [Guia da OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

## Claude na web

Abra o [ArpoFlow no Claude](https://claude.ai/customize/plugins/id/1365e5a2-44d4-4b8d-9b71-17cec81ed5ee%40anthropic-plugin-directory?via=directory), selecione **Adicionar** e autorize o acesso à sua conta ArpoFlow quando solicitado. Em uma conversa, ative **ArpoFlow** em **+ → Conectores** e envie seu pedido.

**Conexão manual (opcional)** — Em **Personalizar → Conectores**, procure **ArpoFlow**. Se ele estiver na lista, selecione **Conectar**. Caso contrário, adicione um conector web personalizado com o nome **ArpoFlow** e a URL `https://api.arpoflow.com.br/mcp`. Autorize o acesso no ArpoFlow. Em contas de equipe, o administrador pode precisar adicionar o conector primeiro. [Guia da Anthropic](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Google Gemini

Em uma conta com acesso a apps personalizados, abra os [apps conectados do Gemini](https://gemini.google.com/customize/connectors) no computador e adicione o endereço MCP abaixo em **Custom apps**. Autorize a conexão pelo navegador e selecione o ArpoFlow usando `@` no chat. [Requisitos do Google](https://support.google.com/gemini/answer/17209137).

```text
https://arpoflow-api.diogovieiradealni.workers.dev/mcp/gemini/v1
```

No modo **Chat**, envie seu pedido com `@ArpoFlow`. Se o Gemini responder sem executar a ação, mencione `@ArpoFlow` novamente, indique o projeto e peça a execução da ferramenta. Para uma prévia, indique a versão salva e peça que o Gemini exiba **Abrir prévia** com o endereço exato devolvido pelo ArpoFlow. Confirme a ação se o Gemini solicitar. [Guia de conexão do ArpoFlow](https://app.arpoflow.com.br/integracoes#gemini).

## Claude Code

Com o Claude Code 2.1.292 ou posterior, execute no terminal:

```sh
claude plugin install arpoflow --marketplace dealni/arpoflow-plugin
```

Em versões anteriores com suporte a marketplaces, adicione a origem e instale o plugin:

```sh
claude plugin marketplace add dealni/arpoflow-plugin
claude plugin install arpoflow@arpoflow-plugins
```

Abra uma nova sessão do Claude Code, digite `/mcp`, selecione ArpoFlow e faça login na página de autorização. Revise as permissões solicitadas e use a conta em que deseja criar ou editar projetos.

Para atualizar, execute `claude plugin marketplace update arpoflow-plugins` e `claude plugin update arpoflow@arpoflow-plugins`. Abra uma nova sessão para carregar a atualização.

## Codex

Adicione o catálogo do ArpoFlow e instale o plugin:

```sh
codex plugin marketplace add dealni/arpoflow-plugin
codex plugin add arpoflow@arpoflow-plugins
```

Conclua a autorização quando o Codex solicitar. Se precisar iniciar o login pelo terminal, execute `codex mcp login arpoflow` e autorize o acesso no navegador. Em uma nova conversa, selecione ArpoFlow e envie seu pedido.

## Google Antigravity

Baixe o ZIP no [guia de instalação do Antigravity](plugins/arpoflow-antigravity/README.md#instalação) e siga os passos para autorizar o acesso no aplicativo ou no CLI.

## Outro cliente MCP

Use um cliente que aceite Streamable HTTP e OAuth com registro dinâmico. Adicione `https://api.arpoflow.com.br/mcp` como servidor ArpoFlow e autorize sua conta no navegador.

## Abrir a primeira prévia

Se o navegador pedir login no ArpoFlow, entre com o código recebido por e-mail. Revise a conta, o perfil e as permissões na tela de autorização, confirme e volte ao assistente.

Ative o ArpoFlow e faça um pedido.

> Crie a Agenda de oficinas com uma oficina de exemplo e mostre a prévia do rascunho.

O assistente verifica a conta e os recursos com `get_account` e `get_platform_capabilities`. Em seguida, usa `create_project`, `apply_changes` e `create_preview`. Aprove as ações quando o cliente solicitar. A criação retorna o projeto e, quando disponível, os arquivos iniciais. A edição salva a primeira versão em um lote. Para abrir a prévia, use o `data.versionId` devolvido por `apply_changes` com `data.status` igual a `succeeded`.

- **ChatGPT e Codex**. Abra o link de `data.previewUrl` no navegador. Entre no painel com uma conta ArpoFlow que tenha acesso ao projeto para ver a versão indicada em `data.versionId`. Para baixar um ZIP solicitado, abra o link de `data.downloadUrl` com a mesma conta.
- **Claude, Claude Code, Google e clientes de `/mcp`**. Quando a ferramenta oferecer `includeManifest`, passe `false` para receber uma resposta compacta. No perfil Google, mostre o link de `data.message` quando presente. Nos demais clientes deste grupo, use `data.session.url`. Preserve o endereço completo e informe a validade de `data.session.expiresAt`. Quem receber o link poderá abrir a prévia até o vencimento. Para encerrar o acesso antes desse prazo, use `revoke_preview`.

ChatGPT e Codex usam o perfil de autoria OpenAI. Gemini e Antigravity usam o perfil de autoria Google. Os dois perfis permitem consultar a conta, criar e editar arquivos, abrir prévias, verificar versões, publicar, reverter publicações e exportar o ZIP. Para comparar versões visualmente, abra **Histórico** no painel. Para gerenciar registros, visitantes, reservas e automações, abra **Dados e operação**. Claude, Claude Code e clientes conectados a `/mcp` também podem comparar arquivos entre versões, restaurar um rascunho e administrar esses módulos pelo chat. No perfil completo, `list_project_pages` consulta as rotas identificadas na versão atual. Para criar ou alterar uma página, edite os arquivos com `apply_changes`. Confira as ferramentas carregadas pelo cliente e os escopos da conexão. No perfil OpenAI, consultar a prévia exige `projects:read`. Nos demais perfis, gerar o link temporário exige `projects:read` e `projects:write`. A publicação pelo MCP exige o escopo `deployments:write` e um pedido para publicar o projeto e a versão escolhidos.

## Resolver falhas e retomar

Ative o ArpoFlow em outra conversa. Informe o nome ou ID do projeto. Com o ID, o assistente consulta diretamente o contexto. Com o nome, busca na conta e pede sua escolha se houver ambiguidade. A edição parte da versão atual consultada.

> No ArpoFlow, retome o projeto Agenda de oficinas. Leia a versão atual e os arquivos que precisar. Troque o título da página para Agenda de oficinas comunitárias e mantenha a oficina de exemplo. Salve sobre a versão consultada, gere a prévia da nova versão e mostre os IDs do projeto e da versão, o link da prévia e, se houver, a validade. Mantenha o projeto como rascunho.

| Sintoma | Como retomar |
| --- | --- |
| Cliente pede login novamente ou mostra outra conta | Abra a conexão no cliente e faça login pelo navegador com a conta que contém o projeto. Confira o contexto com o ID ou busque o projeto pelo nome antes de editar. |
| Leitura funciona e a escrita está bloqueada | Confirme se o cliente carregou a ferramenta da ação, se a conexão inclui o escopo exigido e se a ação foi aprovada. Atualize a descoberta quando o cliente oferecer essa opção. |
| Criação ou gravação ficou sem resposta | No mesmo cliente, consulte `get_operation` se tiver `projectId` e `operationId`. Se faltar a chave original ou o servidor indicar `response_omitted`, confira o projeto e a versão atual antes de iniciar outro lote. |
| Operação continua em andamento ou segue sem recibo | Ao repetir a chamada original, preserve `idempotencyKey` e todos os argumentos. Aguarde o horário indicado em `data.retryAfter` quando houver. |
| A versão-base mudou ou a compilação falhou | Releia a versão atual e confira as alterações, ou corrija o erro de compilação informado. Use uma nova chave para o lote revisado. |
| O link expirou ou ficou ausente | Confira qual versão foi salva. Peça a execução de `create_preview` para essa versão e aguarde a URL do servidor. No painel, confira se o identificador do rascunho exibido corresponde à versão desejada antes de abrir **Prévia**. |

## Revisar e publicar pelo painel

1. Abra o projeto no painel. No **Resumo**, confira a situação do projeto e o endereço no ar. Em **Detalhes técnicos**, confira o identificador do rascunho, a última versão publicada e o estado da compilação. Abra **Prévia** para conferir o rascunho.
2. Abra **Publicar** para revisar o rascunho atual. Para publicar uma versão anterior, abra **Histórico** e clique em **Publicar esta versão** na lista **Versões do rascunho**. Confirme a publicação e abra o endereço público registrado no painel.
3. Para voltar a uma versão que já esteve no ar, abra **Histórico → Publicações do site**, escolha a publicação e use **Reverter site para esta publicação**. A reversão troca a versão no endereço público e preserva o rascunho atual e os dados do aplicativo.

Os módulos configurados ficam em **Dados e operação**. Para configurar um domínio, abra **Configurações** na barra lateral e selecione **Endereço do site**. [Projetos no painel](https://app.arpoflow.com.br/projects)

## Validação dos pacotes

Na raiz deste repositório público, o comando abaixo verifica o pacote do Antigravity antes da instalação.

```sh
agy plugin validate --strict ./plugins/arpoflow-antigravity
```

Se você baixou o [ZIP do Antigravity](plugins/arpoflow-antigravity/README.md#instalação), execute `agy plugin validate --strict ./arpoflow` no diretório que contém a pasta extraída.

Para colaboradores da plataforma, o gerador do guia fica em `scripts/plugins/antigravity.ts` no repositório privado `arpoflow`. Com as dependências instaladas nesse repositório, execute `node --test scripts/plugins/package.test.ts` para conferir o conteúdo dos ZIPs gerados.

## Privacidade e suporte

Em todos os clientes, as ferramentas enviam ao ArpoFlow as operações e os dados de projeto necessários à solicitação e devolvem os resultados ao cliente. Você pode revisar ou revogar o acesso pelo painel do ArpoFlow. [Conexões autorizadas](https://app.arpoflow.com.br/oauth/connections) · [Política de Privacidade](https://app.arpoflow.com.br/privacidade) · [Termos de Uso](https://app.arpoflow.com.br/termos).

O publicador é Diogo Vieira dos Santos. Para suporte, escreva para [contato@arpoflow.com.br](mailto:contato@arpoflow.com.br).
