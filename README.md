[![SearchForPart: heavy-duty truck and equipment parts](https://raw.githubusercontent.com/searchforpart/searchforpart/main/cover.png)](https://searchforpart.com)

# SearchForPart

**[SearchForPart](https://searchforpart.com) sells new replacement parts for heavy-duty trucks, trailers, reefer units, farm tractors and construction equipment.** Buyers search by part number, cross-reference or VIN. Every store item shows its price, stock and shipping on its own page. Orders ship to the United States and Canada.

## Find a part

| You have | Start here |
|---|---|
| A part number | [Search the store](https://searchforpart.com/shop) or the [parts catalog](https://searchforpart.com/catalog) |
| A number with no brand on it | [Which maker is this part number?](https://searchforpart.com/guides/part-number-formats) |
| Only a photo or a VIN | [Ask us to find the part](https://searchforpart.com/source) |
| A question | [Chat with the parts agent](https://searchforpart.com/chat), or call or text (914) 650-3713, 24/7 |

## What we cover

- **Semi trucks and trailers:** air brakes, electrical, filters, fuel system, cooling, clutches, steering
- **Diesel engines:** rebuild kits, gaskets, pumps, injector parts, sensors
- **Farm tractors:** hydraulics, clutch and drivetrain, fuel and electrical parts
- **Construction equipment:** undercarriage, hydraulics, cab and body parts
- **Reefer units:** replacement parts by unit and part number

## Free tools

- [Parts tools and calculators](https://searchforpart.com/tools)
- [Heavy-duty parts guides](https://searchforpart.com/guides)
- [Research and data](https://searchforpart.com/research)
- [Parts search box for your own website](https://searchforpart.com/embed)

## For Developers & AI Agents

The SearchForPart MCP server gives AI assistants live part search, prices and stock. It is read only and needs no key.

**Address:** `https://searchforpart.com/mcp` (Streamable HTTP)

**Cursor:** add this to `mcp.json`.

```json
{ "mcpServers": { "searchforpart": { "url": "https://searchforpart.com/mcp" } } }
```

**Claude:** Settings, Connectors, Add custom connector, then paste the address.
**ChatGPT:** turn on developer mode, create a connector with the address, no authentication.

| Tool (all `readOnlyHint: true`) | Use it for |
|---|---|
| `search_parts` | a part number, cross-reference or words |
| `check_real_time_availability` | price, stock and delivery time for one number |
| `get_part_details` | the full listing, with the numbers it replaces |
| `find_parts_for_machine` | parts listed for a make and model |
| `list_services_and_pricing` | what we offer and where prices are stated |
| `get_verified_business_info` | our contact details and policies |

Try asking:

- "Check stock, price and cross-references for an AD-9 air dryer."
- "Which part replaces number 1673827C91, and what does it cost?"
- "Find a fuel pump listed for a John Deere 6410."

Have a VIN? The [Python example](https://github.com/searchforpart/searchforpart-mcp/blob/main/examples/python_mcp_client.py) decodes it with NHTSA's free service, then looks up parts for that make and model.

[Code examples, schemas and live tests](https://github.com/searchforpart/searchforpart-mcp) · [Documentation](https://searchforpart.com/agents) · [JSON API](https://searchforpart.com/api/openapi.json) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.searchforpart) · [Data on Hugging Face](https://huggingface.co/SearchForPart)

## For businesses

- [Trade and fleet accounts](https://searchforpart.com/business-account)
- [Drop-ship program for resellers](https://searchforpart.com/dropshipping)
- [Stocking kits for repair shops](https://searchforpart.com/shop-kits)

## Contact

[searchforpart.com/contact](https://searchforpart.com/contact) · (424) 291-4578 · admin@searchforpart.com
1620 Central Avenue, Suite M, Cheyenne, WY 82001

[Hugging Face](https://huggingface.co/SearchForPart) · [Ollama](https://ollama.com/searchforpart) · [X](https://x.com/search_for_part) · [Facebook](https://www.facebook.com/searchforpart) · [Instagram](https://www.instagram.com/searchforpart/)

A listing that names your machine is a starting point: match the number on your old part before you order.
