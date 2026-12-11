# Lawstronaut Legal Research 

Lawstronaut is a global legal database for legal research, bringing legislation, regulations, case law, and regulatory guidance from official sources into Grok Build.

Explore available jurisdictions and legal sources, browse documents by jurisdiction and document type, and retrieve document text with source references. Use those materials to research legal questions, review relevant law and support compliance work.

Check the available coverage for your jurisdiction and verify conclusions against the cited sources.

## Install and test

1. Under **MCP server access** in the [Lawstronaut developer portal](https://dev-portal.filerskeepersapi.co), use a dedicated OAuth test client with access to UK case law. Confirm that the required redirect URI is registered. For desktop the documented URI is `http://localhost:8787/callback`; for web and Grok Build Agents it is `https://www.cursor.com/agents/mcp/oauth/callback`. Register only the surfaces you intend to support.
2. Copy the extracted `lawstronaut-legal-research` folder into `~/.cursor/plugins/local/`, keeping the hidden `.cursor-plugin` folder intact. Reload Grok Build and look in **Customize → Plugins**. On Enterprise, an admin may need to allow local imports.
3. Supply the test client ID and secret in the plugin's Configure interface where available. Do not put actual values in either JSON file, Git, screenshots or support messages. If the local plugin does not pass configured values to the OAuth fields, record that as a plugin test failure; to isolate the OAuth handshake, test separately in a private Grok Build project using the documented `${env:NAME}` interpolation in the `auth` fields. A successful private config test by itself does not clear the plugin.
4. Connect and complete OAuth sign-in. In a new chat, ask: “Use the Lawstronaut tool to list the jurisdictions my subscription can access.” Check for an actual successful tool result, not just a visible list of tool names.
5. Ask: “Use Lawstronaut to retrieve Ayinde [2025] EWHC 1383 (Admin) and give me the decision date and original court link.” Check the tool result against the [National Archives record](https://caselaw.nationalarchives.gov.uk/ewhc/admin/2025/1383), dated 6 June 2025. If the generated citation lacks a date or neutral citation, use the court record; do not claim a full citation pass. Check a subsequent authenticated call after the test token expires if you intend to claim the session renews.
6. To prepare for review, keep the package at the root of a dedicated public repository, or add a proper marketplace index if putting it in a multi-plugin repository. Do not replace the existing Antigravity manifest. Include the existing Lawstronaut MIT notice, and add an approved logo by relative path if desired. Confirm how reviewers will get entitled access without publishing or emailing secrets. Submit the public Git link using the [Marketplace publish page](https://cursor.com/marketplace/publish), not this archive.

References: [Grok Build plugin reference](https://docs.grok.com/build/agents-window/reference/plugins) · [Grok Build OAuth setup](https://docs.grok.com/build/agents-window/mcp#static-oauth-for-remote-servers) · [Lawstronaut MCP source](https://github.com/Lawstronaut-FZCO/lawstronaut-mcp).

Draft status: package structure and placeholders checked. Live desktop installation, OAuth, and reviewer access are not yet verified.
