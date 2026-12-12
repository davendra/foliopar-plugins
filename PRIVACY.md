# Foliopar plugin privacy

Effective 12 December 2026. This notice covers the public Foliopar skills and the sample MCP endpoint at https://foliopar.com/mcp.

## Skills

The skills are instructions interpreted by your assistant. The assistant provider processes chats, files and outputs under its own privacy settings and retention policies. Foliopar supplies no hooks or background scripts to collect these materials. Use redacted examples. Do not include personal identifiers, credentials, bank details or confidential fund records.

## Sample tools

The optional endpoint receives protocol requests, including the requested tool name and client metadata. It returns fixed synthetic examples. Neither tool accepts fund inputs. The application processes requests in memory, does not write request bodies to a database and retains no conversation data after responding. Do not include sensitive information even in invalid requests.

Vercel hosts the endpoint and may process technical information such as network addresses, timestamps, paths and response status for delivery, security and diagnostics. Infrastructure logs follow the provider’s applicable retention settings. See [Vercel privacy](https://vercel.com/legal/privacy-policy). GitHub hosts the repository and releases under [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Controls and contact

Disconnect the MCP server to stop further tool requests. Remove the plugin to stop using the bundled skills. Manage chat history and deletion with your assistant provider. For questions, use [Foliopar support](https://github.com/davendra/foliopar-plugins/issues) to request a private follow-up. Do not post personal information in a public issue.
