# SolidCraft

[SolidCraft](https://github.com/tangency-labs/solidcraft) is an open-source parametric 3D CAD application.
This chart runs two containers in one pod:

- `main`: the upstream web app image (`ghcr.io/tangency-labs/solidcraft-web`), nginx on port `8080`.
  Designs made in the browser stay in the browser's private storage, which needs HTTPS (use the ingress).
- `mcp`: `solidcraft-cli mcp --headless --http 127.0.0.1:8765`, an MCP server (Streamable HTTP) for AI agents.
  An init container downloads the matching `solidcraft-cli` release into `/data/bin` once per version and checks
  it against the release's `SHA256SUMS.txt`.

solidcraft-cli only listens on loopback and refuses non-loopback `Host`/`Origin` headers, so the web app's nginx
proxies `/mcp` to it with those rewritten. Every request still needs `Authorization: Bearer <token>`; the token
(16+ characters) comes from the Secret named in `mcp.tokenSecret`, key `SOLIDCRAFT_MCP_TOKEN`.

Persistent paths (MCP container):

- `/data`: the server's HOME (recovery files) and the cached CLI binaries (about 400 MB per version)
- `/designs`: where agents may save designs and exports (STL, 3MF, STEP)

Example:

```yaml
mcp:
  version: 0.63.0       # keep in step with image.tag
  tokenSecret: solidcraft-mcp
```

Connect Claude Code:

```sh
claude mcp add --transport http solidcraft https://solidcraft.example.org/mcp --header "Authorization: Bearer <token>"
```
