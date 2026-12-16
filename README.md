# ArpoFlow for AI assistants

<a name="arpoflow-para-assistentes-de-ia"></a>English · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Oʻzbekcha](README.uz.md) · [العربية](README.ar.md) · [Español](README.es.md)

Create and edit websites and web apps in chat. Connect your ArpoFlow account,
[open your first preview](#open-your-first-preview) and choose a version to
[publish](#review-and-publish-in-the-dashboard). To continue an existing
project, see [resuming work and troubleshooting](#resume-work-and-troubleshoot).

In the [dashboard](https://arpoflow.com/painel), open the account menu to
choose English, Brazilian Portuguese, Russian, Uzbek (Latin), Arabic or Spanish.
English is the default. You can choose a different language for each conversation
and website. Try “Reply in English and write the page in Spanish.” When editing
an existing site, say whether to translate its current content too.

**Web** · [ChatGPT](#chatgpt-on-the-web) · [Claude](#claude-on-the-web)

**Plugins and MCP** · [Claude Code](#claude-code) · [Codex](#codex) · [Other MCP clients](#other-mcp-clients)

If you started in the Telegram Mini App, verify your account email before
connecting an assistant. If prompted, sign in through your browser with the
code sent to your email. Check the account, profile and permissions before
authorizing access. Keep passwords, codes and tokens out of the chat.

Keep the address that comes with the plugin. The OpenAI and Claude directories
and the Claude Code plugin in this repository use services on `.com.br`.
Codex installed from GitHub and manual connections use `api.arpoflow.com`.
In both cases, you confirm access at `arpoflow.com`. If you change the
server domain or access profile, authorize the new connection.

<a name="chatgpt-na-web"></a>

## ChatGPT on the web

Install [ArpoFlow in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14a51ae0e08191be076e4f4b4019c0).
Select **Try in chat** or type `@ArpoFlow` in a conversation.

For a manual connection, if your workspace allows it, open **Plugins → + →
Add custom MCP server**. Enter **ArpoFlow**, `https://api.arpoflow.com/mcp/openai`
and **OAuth**. Choose **Create as plugin**, authorize, review the tools and
install. See the [OpenAI guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

<a name="claude-na-web"></a>

## Claude on the web

Open [ArpoFlow in Claude](https://claude.ai/customize/plugins/id/1365e5a2-44d4-4b8d-9b71-17cec81ed5ee%40anthropic-plugin-directory?via=directory),
select **Add** and enable **ArpoFlow** under **+ → Connectors** in the chat.

For a manual connection, look for **ArpoFlow** under **Customize → Connectors**.
Select **Connect** or add a custom web connector at
`https://api.arpoflow.com/mcp`. If Claude asks how to identify the OAuth
client, choose automatic registration. Your team administrator may need to
add the connector first. See the [Anthropic guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Claude Code

On version 2.1.292 or later, run the following in your terminal.

```sh
claude plugin install arpoflow --marketplace dealni/arpoflow-plugin
```

On earlier versions with marketplace support, use these two commands.

```sh
claude plugin marketplace add dealni/arpoflow-plugin
claude plugin install arpoflow@arpoflow-plugins
```

In a new session, type `/mcp`, choose ArpoFlow and sign in.
To update, run `claude plugin marketplace update arpoflow-plugins` and
`claude plugin update arpoflow@arpoflow-plugins`. Then start a new session.

## Codex

```sh
codex plugin marketplace add dealni/arpoflow-plugin
codex plugin add arpoflow@arpoflow-plugins
```

Authorize the connection when Codex asks. To start sign-in from the terminal,
run `codex mcp login arpoflow`. Choose ArpoFlow in a new conversation.
For manual setup, use `https://api.arpoflow.com/mcp/openai`.

<a name="outro-cliente-mcp"></a>

## Other MCP clients

Use a client that supports Streamable HTTP and OAuth with dynamic client
registration. Add `https://api.arpoflow.com/mcp` as the ArpoFlow server.

<a name="abrir-a-primeira-prévia"></a>

## Open your first preview

To check the connection without making changes, ask “List my ArpoFlow projects.”
To create a project, the connection needs write permission and access to all
projects. Once you have those permissions, try this request.

> Create a project named “Workshop Schedule” with one sample workshop and
> preview the draft.

| Client | How to preview or download the ZIP |
| --- | --- |
| ChatGPT and Codex | Open the dashboard link with an account that has access to the project |
| Claude, Claude Code and other `/mcp` clients | Anyone with the temporary link can open the preview or download the file until the link expires. To end preview access sooner, ask your assistant to revoke the link |

<a name="versões-e-permissões"></a>

### Versions and permissions

When available, `get_account` and `get_platform_capabilities` show the account
and its configured features.

`create_project` creates a project without a version. In `apply_changes`, a
status of `succeeded` confirms that `data.versionId` was saved. Check the build in
`data.result.version.build` or call `get_project_version`. If the build fails,
the draft remains saved. Fix the error before requesting a preview.

| Profile | Preview permissions | Response |
| --- | --- | --- |
| OpenAI (ChatGPT and Codex) | `projects:read` | `data.previewUrl` and `data.versionId` |
| Full (Claude, Claude Code and other `/mcp` clients) | `projects:read` and `projects:write` | `data.session.url` and `data.session.expiresAt` |

On the full profile, call `create_preview` with `includeManifest: false` for the
session alone. Keep the full URL and share its expiration time. `revoke_preview`
ends only the specified session.

Both profiles require `projects:read` and `projects:write` for `export_project`,
which returns `data.downloadUrl`. On the full profile, also share `data.expiresAt`.

Both profiles can edit files with `apply_changes`, check versions, publish and
roll back sites, subject to your permissions. The full profile also lets you
inspect routes with `list_project_pages`, compare files, restore drafts and
manage data in chat.

<a name="resolver-falhas-e-retomar"></a>

## Resume work and troubleshoot

Enable ArpoFlow in another conversation and give the project ID or exact name.
If more than one project has that name, select the right one before editing.

> In ArpoFlow, open “Workshop Schedule”. If there isn't exactly one matching
> project, ask for the ID. In the current version, change only the page title to
> “Community Workshop Schedule”. Save the change against the version you read,
> preview the new version and show the link, its expiration if applicable, and
> the project and version IDs. Keep the draft unpublished.

| Issue | What to do |
| --- | --- |
| Expired login or wrong account | Reconnect through your browser and check the account and project |
| Missing project or blocked writes | In [Connected assistants](https://arpoflow.com/oauth/connections), open **Edit permissions** and check the allowed projects and actions. If the action was outside the initial authorization, reconnect the assistant |
| No response after creating or saving | With `projectId` and `operationId`, call `get_operation` in the same client. If the original key is missing or the status is `response_omitted`, check the project and current version before starting a new batch |
| Operation still running or missing a receipt | Wait for `data.retryAfter` when provided. On a retry, keep the original `idempotencyKey` and all arguments |
| Version conflict or build error | Read the latest version, compare changes or fix the error. Use a new key for the revised batch |
| Missing or expired link | Confirm the saved version and request another preview or export for the same version |

<a name="revisar-e-publicar-pelo-painel"></a>

## Review and publish in the dashboard

1. Open your [projects](https://arpoflow.com/projects). Select a project name to open **Overview** and check its live address. In **Technical details**, check the draft ID, last published version and build status. Open **Preview**.
2. Choose **Publish** for the current draft. For another version, go to **History → Draft versions → Publish this version**. Confirm your choice and open the public address.
3. To roll back, open **History → Site deployments**, choose a deployment and select **Roll back to this deployment**. This preserves the draft and app data.

Use **History** to compare files across versions and **Data** to manage
records, visitors, bookings and email notifications. Sites use
`<project>.arpoflow.app`. Publishing through MCP requires `deployments:write`
and an explicit request for the project and reviewed version.

<a name="validação-dos-pacotes"></a>

## Validate the packages

Check the version and server for each distribution in this repository.

| Client | Marketplace | Version | MCP server |
| --- | --- | --- | --- |
| Codex | [Codex marketplace](.agents/plugins/marketplace.json) | [Manifest](plugins/arpoflow-codex/.codex-plugin/plugin.json) | [Configuration](plugins/arpoflow-codex/.mcp.json) |
| Claude Code | [Claude marketplace](.claude-plugin/marketplace.json) | [Manifest](plugins/arpoflow-claude/.claude-plugin/plugin.json) | [Configuration](plugins/arpoflow-claude/.mcp.json) |

From the root of this repository, validate the public Claude package with
`claude plugin validate --profile directory --strict plugins/arpoflow-claude`.
From the root of the private `arpoflow` repository, run
`node --test scripts/plugins/package.test.ts` to check the generated ZIPs.
Test sign-in and project listing in each client.

<a name="privacidade-e-suporte"></a>

## Privacy and support

The assistant sends ArpoFlow the operations and data needed for your request
and receives the results. In [Connected assistants](https://arpoflow.com/oauth/connections),
review activity, edit permissions or revoke access. See the
[Privacy Policy](https://arpoflow.com/en/privacy) and [Terms of Use](https://arpoflow.com/en/terms).

Published by Diogo Vieira dos Santos. [contato@arpoflow.com](mailto:contato@arpoflow.com)
