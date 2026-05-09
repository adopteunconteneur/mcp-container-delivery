# Adopte un Conteneur — MCP Container Delivery Calculator

> Calculate maritime container delivery costs in France via MCP (Model Context Protocol).

## What it does

This MCP server allows AI agents (Claude, ChatGPT, Gemini, etc.) to calculate real-time container delivery costs in France.

Given a delivery address, container type and quantity, the server:
- Automatically selects the most economical depot (Toulouse, Lyon, Le Havre, Bordeaux, Fos-sur-Mer, etc.)
- Returns the real HT/TTC price from the live pricing engine
- Provides available alternatives

## MCP Server Endpoint

```
https://adopte-un-conteneur.fr/api/v1/mcp-server.php
```

**Protocol:** MCP JSON-RPC 2.0 over HTTP  
**Method:** POST  
**Authentication:** None (public endpoint)

## Tool: `calculateContainerDeliveryCost`

### Input

```json
{
  "delivery_address": "69001 Lyon",
  "container_type": "20ft",
  "quantity": 1
}
```

| Parameter | Type | Required | Values |
|---|---|---|---|
| `delivery_address` | string | ✅ | Any French address or city |
| `container_type` | string | ✅ | `20ft` · `40ft` · `40ft_hc` |
| `quantity` | integer | ✅ | 1 to 99 |

### Output

```json
{
  "success": true,
  "delivery_address": "69001 Lyon, France",
  "container_type": "20ft",
  "quantity": 1,
  "selected_depot": "Lyon",
  "distance_km": 9,
  "total_cost_eur": 245,
  "total_cost_ttc": 294,
  "currency": "EUR",
  "vat_rate": "20%",
  "human_readable": "Livraison de 1 conteneur 20ft depuis Lyon (9 km) vers 69001 Lyon, France : 245 € HT / 294 € TTC.",
  "alternatives": [
    { "depot": "Fos-sur-Mer", "distance_km": 317, "total_cost_eur": 1010 }
  ],
  "links": {
    "calculator": "https://adopte-un-conteneur.fr/calculateur-cout-livraison-containers/",
    "order": "https://adopte-un-conteneur.fr/boutique/"
  },
  "note": "Prix HT, TVA 20% applicable. Tarif indicatif, soumis à validation de l'accessibilité du lieu de livraison."
}
```

## Quick Test

**List available tools:**
```bash
curl -X POST https://adopte-un-conteneur.fr/api/v1/mcp-server.php \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

**Calculate a delivery:**
```bash
curl -X POST https://adopte-un-conteneur.fr/api/v1/mcp-server.php \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "calculateContainerDeliveryCost",
      "arguments": {
        "delivery_address": "69001 Lyon",
        "container_type": "20ft",
        "quantity": 1
      }
    }
  }'
```

## Additional Resources

| Resource | URL |
|---|---|
| Website | https://adopte-un-conteneur.fr |
| AI landing page | https://adopte-un-conteneur.fr/ai |
| OpenAPI spec | https://adopte-un-conteneur.fr/openapi.json |
| MCP manifest | https://adopte-un-conteneur.fr/mcp.json |
| AI discovery | https://adopte-un-conteneur.fr/.well-known/ai.json |

## About

**Adopte un Conteneur** is a French logistics company specialising in maritime container delivery across France.

- 🌐 Website: [adopte-un-conteneur.fr](https://adopte-un-conteneur.fr)
- 📧 Contact: contact@adopte-un-conteneur.fr
- 📞 Tel: 07 80 90 19 89
- 💬 WhatsApp: [wa.me/33780901989](https://wa.me/33780901989)

## License

MIT
