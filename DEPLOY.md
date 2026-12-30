# Deploying mcp.axle.axiommath.ai

Cloud Run service `axle-mcp`, project `axle-mcp-server`, region `us-central1`,
built from source. `mcp.axle.axiommath.ai` and the old `mcp.axiommath.ai` are domain
mappings onto it. Each serves its own sign-ins, so connectors added with the old URL keep
working until it is retired.

```bash
gcloud auth login
gcloud run deploy axle-mcp --source . --project axle-mcp-server --region us-central1 \
  --set-secrets AXLE_MCP_TOKEN_SECRET=axle-mcp-token-secret:latest \
  --set-env-vars '^@^AXLE_MCP_PUBLIC_URL=https://mcp.axle.axiommath.ai,https://mcp.axiommath.ai'
```

Then check:

```bash
curl -s https://mcp.axle.axiommath.ai/            # "token_secret": "configured"
curl -si -X POST https://mcp.axle.axiommath.ai/mcp | head -5   # 401 with WWW-Authenticate
curl -si -X POST https://mcp.axiommath.ai/mcp | grep -i www-auth   # names mcp.axiommath.ai
```

The `^@^` prefix makes `@` the separator, so the comma stays in the value.

The new hostname's mapping, once (its DNS record, a CNAME to `ghs.googlehosted.com.`, is in
`AxiomMath/aws-infrastructure` `dns/axiommath.ai.zone`):

```bash
gcloud beta run domain-mappings create --service axle-mcp --domain mcp.axle.axiommath.ai \
  --project axle-mcp-server --region us-central1
```

`AXLE_MCP_TOKEN_SECRET` (Secret Manager) encrypts the sign-in tokens; rotating
it signs every user out. Add `AXLE_MCP_ALLOW_ANONYMOUS=1` to `--set-env-vars`
to also serve requests with no credentials, as the server did before 0.4.0.

## Publishing to PyPI

The `uvx --from axiom-axle-mcp` setups in the README install from PyPI, so publish
after bumping `version` in `pyproject.toml`:

```bash
rm -rf dist && uv build
UV_PUBLISH_TOKEN=pypi-... uv publish
```

The token is a PyPI API token scoped to the `axiom-axle-mcp` project
(pypi.org → Account settings → API tokens). Check with
`uvx --from axiom-axle-mcp==<version> axle-mcp-server --help`.
