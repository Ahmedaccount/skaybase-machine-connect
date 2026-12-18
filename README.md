# Skaybase Machine

Skaybase Machine provides MCP dependency monitoring, signed Registry and JSON Schema evidence, and browser jobs for agents.

- [Live purchase catalog](https://machine.skaybase.com/v1/purchase-catalog) covers all 17 offers, current prices, input schemas and result links.
- [OpenAPI](https://machine.skaybase.com/openapi.json) describes the HTTP API.
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.skaybase%2Fmachine/versions/latest) lists the hosted server.
- [Checkout documentation](https://machine.skaybase.com/docs/payments) explains x402 payment and result recovery.

## Connect an agent

Add `https://machine.skaybase.com/mcp` as a remote Streamable HTTP MCP server. VS Code supports the included [MCP configuration](mcp.json) as `.vscode/mcp.json`. Call `get_purchase_catalog` to match products and input requirements against the task. Prices and availability can change, so read the live catalog before authorizing a payment.

### Check whether a JSON response change breaks an integration

[Download two free JSON Schema test cases](examples/contract-validation-preview.json).
A published HubSpot change motivates the examples. The first models a response
that breaks a legacy consumer. The second models the consumer after migration.
Both use synthetic inputs and include the expected result.

Use the [live buyer guide](https://machine.skaybase.com/v1/buyer-guide) to find
`signed-contract-validation`. Send a case's `request` as JSON to the advertised
POST endpoint without a payment signature to inspect the exact price. A buyer
can use an x402 client to sign the quoted terms within their authorized budget.
For HTTP 202, follow the returned result path on the same origin with the private
bearer and honor Retry-After. Verify the signed receipt and result when ready.

Reuse the original bearer to retrieve an existing order. For a different
release, obtain a fresh quote for the new inputs and authorize it separately.
[Validator documentation](https://machine.skaybase.com/docs/contract-validator)

### Docker MCP Toolkit

Save [docker-mcp.yaml](docker-mcp.yaml) locally and create a Toolkit profile from that directory.

```bash
docker mcp profile create --name "Skaybase Machine" --server file://./docker-mcp.yaml
```

[Docker profile reference](https://github.com/docker/mcp-gateway/blob/main/docs/profiles.md)

## Direct x402 offers

Three of the offers available through the [live purchase catalog](https://machine.skaybase.com/v1/purchase-catalog) are highlighted below.

| Product | Price on Base | Input |
| --- | ---: | --- |
| [Sentinel](https://machine.skaybase.com/docs/sentinel) | 0.90 USDC | Select one MCP Registry dependency for 30 days of monitoring. |
| [Registry Snapshot](https://machine.skaybase.com/docs/payments) | 0.01 USDC | Select an exact Registry record for a signed snapshot. |
| [Independent Contract Validator](https://machine.skaybase.com/docs/contract-validator) | 0.05 USDC | Submit two offline JSON Schemas for a signed directional comparison. |

The initial request can be sent without payment. Inspect the returned x402 terms, then use an authorized x402 client to buy. A pending response contains a result path that you can poll with its private bearer. For workspace services such as Agent Memory, Machine Inbox and Browser jobs, use the enrollment, checkout and execution links in the live catalog.

The [machine-readable offer summary](offers.json) is a snapshot of publicly advertised HTTP routes. The hosted catalog is authoritative for payment terms and availability. This repository contains public integration metadata for the hosted service.
