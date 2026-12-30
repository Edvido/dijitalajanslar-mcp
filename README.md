# Dijital Ajanslar (DAX) MCP Server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [dijitalajanslar.com](https://www.dijitalajanslar.com) (DAX), Turkey's digital agency directory. It lets an AI assistant search verified agencies in Turkey, read profiles, compare agencies side by side, look up Turkish advertising award records and prepare a quote request.

Türkçe özet: dijitalajanslar.com'daki doğrulanmış ajansları yapay zeka asistanınızdan arayın, karşılaştırın, ödül kayıtlarına bakın ve teklif talebi hazırlatın. Ücretsizdir, hesap gerekmez. Kurulum rehberi: https://www.dijitalajanslar.com/mcp/

| | |
|---|---|
| Endpoint | `https://mcp.dijitalajanslar.com/mcp` |
| Transport | Streamable HTTP (stateless, `POST`) |
| Authentication | None |
| Price | Free |
| Guide | https://www.dijitalajanslar.com/mcp/ |

The server is hosted by Edvido, the company behind DAX. There is nothing to install or run locally: add the endpoint to your MCP client. This repository contains the source code of the server (TypeScript, Node.js) and the documentation of the DAX endpoint. The code is shared with the [Edvido MCP Server](https://github.com/Edvido/edvido-mcp): one server answers both host names and picks the directory from the host name of the request.

## Connect

**Claude (web, desktop, mobile)**: open [Connectors](https://claude.ai/customize/connectors) → Add → Add custom connector → paste `https://mcp.dijitalajanslar.com/mcp` → Continue → No sign-in → Add. Then turn it on from the plus button in a chat.

**Claude Code**

```bash
claude mcp add --transport http dijitalajanslar https://mcp.dijitalajanslar.com/mcp
```

**ChatGPT (web; Business, Enterprise and Edu workspaces)**: open [chatgpt.com/plugins](https://chatgpt.com/plugins) → plus → Add custom MCP server → Server URL `https://mcp.dijitalajanslar.com/mcp` → No authentication → Create as a plugin.

**Gemini CLI**

```bash
gemini mcp add --transport http dijitalajanslar https://mcp.dijitalajanslar.com/mcp
```

**Cursor and other clients that read `mcp.json`**

```json
{
  "mcpServers": {
    "dijitalajanslar": {
      "url": "https://mcp.dijitalajanslar.com/mcp"
    }
  }
}
```

**VS Code**: Command Palette → `MCP: Add Server` → HTTP → paste the endpoint.

## Tools

| Tool | What it does | Writes anything? |
|---|---|---|
| `search_agencies` | Finds verified agencies in Turkey by service category and city. Returns name, rating, services, city, awards and profile URL. | No |
| `get_agency` | Full profile of one agency: description, sectors, portfolio highlights, rating, awards. | No |
| `compare_agencies` | Compares 2 or 3 agencies: services, sectors, team size, experience, location, ratings and a neutral summary. Returns the comparison page URL. | No |
| `list_categories` | Lists every service category with its slug and listing page URL. | No |
| `search_awards` | Finds advertising award winners by award, year, result, agency or brand (Felis, Kristal Elma, Effie, Cannes Lions and more). | No |
| `get_agency_quotes` | Takes a need in plain language, picks the category, returns up to 5 matching agencies and a private link with the brief filled in. | Saves a draft only |
| `prepare_project_request` | Saves a project brief as a draft and returns a private link to submit it. | Saves a draft only |
| `prepare_agency_signup` | For agency owners: saves a registration draft and returns a private link to finish it. | Saves a draft only |
| `submit_news_release` | Sends a news item or press release to the DAX editorial desk as a draft. Editors review it and decide; publication is not guaranteed. | Sends the text to the editors |

### Main parameters

On this endpoint the `site` parameter is always `dijitalajanslar` and can be omitted.

| Tool | Required | Optional |
|---|---|---|
| `search_agencies` | `category` (slug such as `sem-seo-ajanslari`, or plain words such as `seo`, `sosyal medya`) | `city`, `budget` (monthly, TRY), `page`, `pageSize` (max 25) |
| `get_agency` | `slug` | |
| `compare_agencies` | `slugs` (2 or 3) | |
| `list_categories` | | |
| `search_awards` | | `region` (`turkey` for Turkish agencies), `award`, `year`, `result`, `agency`, `brand`, `country`, `query`, `include_shortlist`, `page`, `pageSize` |
| `get_agency_quotes` | `need` | `category`, `city`, `budget`, `company_name`, `full_name`, `email`, `phone` |
| `prepare_project_request` | `category`, `project_detail` | `budget`, `company_name`, `full_name`, `email`, `phone` |
| `prepare_agency_signup` | `company_name` | `website`, `short_description`, `description`, `full_name`, `email`, `phone` |
| `submit_news_release` | `title`, `content`, `organization`, `full_name`, `email` | `summary`, `phone`, `sender_note`, `image_url`, `source_url` |

The live schema is always available from the server with `tools/list`.

## Example prompts

- "İstanbul'da SEO ajansı bul, profil linklerini ver."
- "Bu üç ajansı yan yana karşılaştır."
- "2025'te Kristal Elma kazanan ajanslar hangileri?"
- "E-ticaret sitem için İzmir'de sosyal medya ajansı arıyorum, aylık bütçem 50.000 TL. Uygun ajansları ve teklif linkini ver."
- "Ajansımı DAX'a eklemek istiyorum, kaydı benimle birlikte hazırla."
- "Yeni müşterimizle ilgili basın bültenimizi DAX'a haber olarak gönder."

## Example request

```bash
curl -s -X POST https://mcp.dijitalajanslar.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_agencies","arguments":{"category":"seo","city":"istanbul","pageSize":1}}}'
```

Response (the text content of the tool result, shortened):

```json
{
  "agencies": [
    {
      "name": "Clicksus",
      "slug": "clicksus",
      "url": "https://www.dijitalajanslar.com/ajans/clicksus",
      "city": "İstanbul",
      "country": "Türkiye",
      "rating": 4.5,
      "reviewCount": 13,
      "services": ["SEO", "Sosyal Medya Ajansları", "Web Sitesi Tasarımı"],
      "employeeRange": "10-24",
      "verified": true
    }
  ],
  "page": 1
}
```

List the tools:

```bash
curl -s -X POST https://mcp.dijitalajanslar.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Drafts and personal data

- The five search and read tools only read public directory data.
- `get_agency_quotes`, `prepare_project_request` and `prepare_agency_signup` create no account and send nothing to any agency. They save a draft and return a private link that is valid for 7 days. The user opens the link, checks the details and verifies their phone number; only then is the request submitted.
- `submit_news_release` is the only tool that sends something directly: the news text goes to the DAX editors as a draft, with the sender's name and e-mail so they can be reached. The assistant shows the final text and asks for a clear OK first. Nothing is published without an editor's decision.
- The assistant never needs a password or an SMS code. Do not type them into a chat.

## How it works

```
MCP client  ──Streamable HTTP──▶  this server  ──HTTPS──▶  Edvido API
```

- Stateless: every `POST` creates a new server and transport, so no session is kept.
- The directory is chosen by the host name. A request for `mcp.dijitalajanslar.com` gets the DAX name, the DAX tool set (including `submit_news_release`) and DAX data only; any other host gets the Edvido tool set.
- Quote, signup and news tools go through the API; the server itself stores nothing.

| Path | Purpose |
|---|---|
| `POST /mcp` | Public tools, no authentication |
| `POST /account/<key>` or `POST /account` with `Authorization: Bearer <key>` | Tools for agencies and brands that connected their own account; the key is created in the panel |
| `GET /health` | Health check |

## Development

Requires Node.js 20 or newer.

```bash
npm ci
npm run build
cp .env.example .env    # pass the values as environment variables
npm start               # POST http://localhost:3000/mcp
npm test                # unit tests for the free-text category and location matching
```

To get the DAX tool set locally, send the DAX host name with the request:

```bash
curl -s -X POST http://localhost:3000/mcp \
  -H "X-Forwarded-Host: mcp.dijitalajanslar.com" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `EDVIDO_API_ROOT` | `https://api.edvido.com/public/v1` | Public search API root |
| `EDVIDO_API_BASE` | `https://api.edvido.com` | API root for drafts, news and account tools |
| `ONBOARD_SERVER_KEY` | empty | Shared secret with the API. Without it only the search tools work. |

A `Dockerfile` is included.

## Related

- [Edvido MCP Server](https://github.com/Edvido/edvido-mcp): the same tools for the Edvido marketplaces in Turkey, the UAE and worldwide.

## Contact

Questions and feedback: open an issue in this repository or use the contact page on [dijitalajanslar.com](https://www.dijitalajanslar.com).

© Edvido. The server and its data are operated by Edvido.
