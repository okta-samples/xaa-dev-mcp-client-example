# Okta XAA MCP Client Example

This example shows how to use the [MCP SDK][] and [Cross-App Access (XAA)][] to authenticate a user once via OIDC, then connect to multiple MCP servers — each with its own resource-specific access token. The authentication is achieved through the [Authorization Code Flow with PKCE](https://auth0.com/docs/flows/authorization-code-flow-with-proof-key-for-code-exchange-pkce), where the user is redirected to the [XAA Playground](https://xaa.dev/idp) IDP login page. After the user authenticates, the SDK's `CrossAppAccessProvider` handles Token Exchange and JWT Bearer grants to obtain access tokens for each MCP server.

This code sample demonstrates:
* Authenticating with the [XAA Playground][] IDP using OIDC + PKCE
* Using Cross-App Access (XAA) to connect to multiple MCP servers with a single login
* Routing Claude AI tool calls to the correct MCP server
* Interactive chat with Claude using tools from multiple MCP servers

## Prerequisites

Before running this sample, you will need the following:

* [Node.js 18+](https://nodejs.org/)
* Client Credentials from a [XAA Playground](https://xaa.dev) application registration:
  * Client ID
  * Client Secret
* An [Anthropic API key](https://console.anthropic.com/) for Claude AI

## Get the Code

```bash
git clone https://github.com/okta-samples/okta-xaa-dev-mcp-client-example.git
cd okta-xaa-dev-mcp-client-example
```

Copy `.env.sample` to `.env` and update it with the values from your application's configuration:

```bash
cp .env.sample .env
```

```text
IDP_URL=https://idp.xaa.dev
CLIENT_ID=your_client_id
CLIENT_SECRET=your_client_secret
CALLBACK_PORT=3000
ANTHROPIC_API_KEY=sk-ant-api03-your-key-here
```

### Where are my app's credentials?

Register at the [XAA Playground](https://xaa.dev) to obtain your client credentials. The playground provides:
- **Client ID** and **Client Secret** for authenticating with the IDP
- Pre-configured resources you can connect your app to, listed in the **Add Resource** picker
- **Redirect URIs** the IDP will accept for the login callback

Two values in your app registration have to line up with this sample, and both fail at runtime if they
don't:

**Redirect URI.** The sample sends `http://localhost:${CALLBACK_PORT}/callback`. The XAA Playground
registers `http://localhost:3000/callback` when you create an app, which is why `.env.sample` ships
`CALLBACK_PORT=3000`. If the two disagree, login fails at the IDP with `invalid_redirect_uri`. The match
is exact — `127.0.0.1` instead of `localhost`, or a trailing slash, will not work.

**Resource Connections.** Each MCP server in your `.env` needs a matching Resource Connection, selected
from the **Add Resource** picker while you register the app. Connections cannot be added afterwards from
the Edit form, so pick everything you need up front. Connecting to a server with no matching connection
fails with `invalid_target - Client does not have a connection to audience: ...`.

The sample reads `MCP_SERVER_1_*`, `MCP_SERVER_2_*` and so on, stopping at the first number you leave
unset, so it runs against however many resources your app is connected to. `.env.sample` is configured
for the single MCP server the playground offers today; add more as they become available.

## Run the Example

Install dependencies:

```bash
npm install
```

Build and start the application:

```bash
npm run build
npm start
```

The CLI will:
1. Open your browser for IDP login at the XAA Playground
2. Exchange the authorization code for an ID Token
3. Connect to each configured MCP server using Cross-App Access (XAA)
4. Start an interactive chat session with Claude AI

You can ask Claude to use tools from any connected server. For example:
- "What tools do you have?" — lists tools from every connected server
- "Show my todos" — routes to the Todo0 MCP Server

With more than one server configured, Claude routes each tool call to whichever server owns that tool.

Type `quit` to exit.

## How XAA Works

The key integration point is the `CrossAppAccessProvider` from the MCP SDK:

```typescript
const authProvider = new CrossAppAccessProvider({
  assertion: async (ctx) => {
    const { jwtAuthGrant } = await discoverAndRequestJwtAuthGrant({
      idpUrl: IDP_URL,
      idToken,
      clientId: CLIENT_ID,
      clientSecret: CLIENT_SECRET,
      audience: serverConfig.authServerUrl,
      resource: serverConfig.audience,
      scope: serverConfig.scopes.join(' '),
      fetchFn: ctx.fetchFn,
    });
    return jwtAuthGrant;
  },
  clientId: CLIENT_ID,
  clientSecret: CLIENT_SECRET,
});

const transport = new StreamableHTTPClientTransport(
  new URL(`${serverConfig.url}/mcp`),
  { authProvider }
);
```

This provider automatically handles:
1. **Token Exchange** at the IDP — exchanges the ID Token for an ID-JAG (Identity JWT Authorization Grant)
2. **JWT Bearer Grant** at the MCP Authorization Server — exchanges the ID-JAG for a resource-specific access token

## Helpful Resources

* [XAA Playground](https://xaa.dev)
* [MCP SDK Documentation](https://modelcontextprotocol.io/)
* [Cross-App Access (XAA) Specification](https://datatracker.ietf.org/doc/draft-parecki-oauth-cross-app-access/)
* [Authorization Code Flow with PKCE](https://developer.okta.com/docs/guides/implement-grant-type/authcodepkce/main/)

## Help

Please visit our [Okta Developer Forums](https://devforum.okta.com/).

[MCP SDK]: https://github.com/modelcontextprotocol/typescript-sdk
[Cross-App Access (XAA)]: https://datatracker.ietf.org/doc/draft-parecki-oauth-cross-app-access/
[XAA Playground]: https://xaa.dev
[Authorization Code Flow with PKCE]: https://developer.okta.com/docs/guides/implement-grant-type/authcodepkce/main/
