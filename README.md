# RFQMind MCP Server & Buyer API Reference

Official remote Model Context Protocol (MCP) server and Buyer API reference for **[RFQMind](https://rfqmind.com/)** (operated by **MIAOZHIAI PTE. LTD.**) — an evidence-led B2B industrial sourcing marketplace for structured RFQs, verified supplier discovery, and industrial equipment & component catalogs.

## Remote MCP Endpoint

- **MCP Endpoint (Streamable HTTP)**: `https://mcp.rfqmind.com/mcp`
- **OAuth Protected Resource Metadata**: `https://mcp.rfqmind.com/.well-known/oauth-protected-resource`
- **Service Health Check**: `https://mcp.rfqmind.com/health`
- **Developer Documentation & Buyer API**: [https://rfqmind.com/developers](https://rfqmind.com/developers)

### Client Configuration Example

```json
{
  "mcpServers": {
    "rfqmind": {
      "url": "https://mcp.rfqmind.com/mcp"
    }
  }
}
```

## Capabilities & Safeguards

- **Catalog & Supplier Discovery**: Search industrial products and verified manufacturers across automotive filtration, braking systems, and construction machinery.
- **Hard-Gate Verification (L1–L3)**: Inspect store verification status grounded in auditable business identity, factory walkthrough/certificate evidence, and buyer-confirmed delivery history ([Trust Center](https://rfqmind.com/trust)).
- **Human-Approved RFQ Drafting**: Draft structured RFQs via the Buyer API or MCP workflow while keeping mandatory human buyer review before any supplier notification is dispatched ([Structured RFQ](https://rfqmind.com/rfq)).

## Curated Multi-Supplier Categories

- [All Industrial Categories](https://rfqmind.com/categories)
- [Engine Air Filters](https://rfqmind.com/categories/engine-air-filters)
- [Automotive Filters](https://rfqmind.com/categories/automotive-filters)
- [Auto Brake Systems](https://rfqmind.com/categories/auto-brake-systems)
- [Road Rollers](https://rfqmind.com/categories/road-rollers)
- [Truck Cranes](https://rfqmind.com/categories/truck-cranes)
- [Excavator Attachments](https://rfqmind.com/categories/excavator-attachments)
- [Mini Excavators](https://rfqmind.com/categories/mini-excavators)
- [Wheel Loaders](https://rfqmind.com/categories/wheel-loaders)

## Official Links

- Website: [https://rfqmind.com/](https://rfqmind.com/)
- Verified Suppliers: [https://rfqmind.com/suppliers](https://rfqmind.com/suppliers)
- Company & Contact: [https://rfqmind.com/company](https://rfqmind.com/company)
- Buyer API Sphinx Docs: [https://rfqmind-buyer-api-docs.readthedocs.io/en/latest/](https://rfqmind-buyer-api-docs.readthedocs.io/en/latest/)
