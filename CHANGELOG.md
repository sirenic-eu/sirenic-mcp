# Changelog

## 0.2.2 (2026-12-26)

- Snapshot read again from the Sirenic server 1.3.0: 122 tools. 0.2.1 withdrew 55 tools at startup, because their input
  schema had changed on the server since its snapshot of 2026-12-22, and served 66.
  `get_finnish_company_public_procurement` is new.
- European company identifiers are accepted as people write them, with spaces, dots or dashes: the server reads them. The
  snapshot of 0.2.1 carried the strict patterns, one form per country.
- `create_surveillance_watch`: the list of targets may be longer (9,099 characters instead of 4,000).
- Two batch tools read fewer lines per call, so that the result fits what an assistant reads:
  `get_french_company_default_risk_batch` takes 50 SIREN numbers at most (100 before), and `get_french_company_identity_batch`
  90 lines (150 before), or 10 with `depuis` (20 before). Larger calls are refused before any quote, not charged.

## 0.2.1 (2026-12-22)

- Snapshot read again from the Sirenic server: 121 tools. 0.2.0 withdrew 16 tools at startup, because their input schema
  had changed on the server since its snapshot of 2026-11-21, and named two it could not serve: 103 tools were left.
  `list_french_industrial_building_permits` and `get_french_building_permit` are new.
- The prices of the README and of the tools are the ones served since 23 November 2026. Seven changed:
  `get_french_company_profile` $0.01, `get_french_company_financials` $0.03, `get_french_company_kyb_file` $0.90,
  `get_french_company_kyb_batch` $0.63 per entity, `get_french_company_pdf_report` $2.00,
  `get_french_company_identity_batch` $0.03 per entity, `get_french_company_file` from $0.01. The amount signed always was
  the quote the API returned, under the caps: only the displayed figures were out of date. A maximum equal to the base is
  shown as one figure.
- `plafond_depasse`: a quote above both caps now names both variables to raise, with `session_cap_usd` and `also_raise` in
  the answer. It named the cap per call only, so a client that raised it was refused a second time by the session cap.
  The caps keep their defaults ($0.05 per call, $0.50 per session).
- Patterns read as written. The hosted schemas carry no regex flag any more: an identifier that takes either case says
  so with a character class (Swiss, Romanian, Portuguese, Polish, Irish and Cypriot identifiers, French departments).
  The package reads a pattern as written; 0.2.0 retried it case-insensitively because the served pattern had lost the
  flag. A value the hosted server refuses is now refused here too, before any call.
- Instructions about paying. The server's instructions are served with this package's own paragraph on paying
  (`SIRENIC_API_KEY`, `SIRENIC_WALLET_KEY`, the caps) in place of the hosted one, which named the two payment
  arguments the package removes. No tool description names them any more. New exports: `localInstructions`,
  `PAYING_HERE`.
- Identity batch with `depuis`: at most 20 lines per call, as on the hosted server; the API refuses more (400
  `lot_invalide`, nothing charged).
- Dependencies: `viem` 2.58.10 (it pins `ws` 8.23.1, the version the hosted server uses; 2.57.1 pinned `ws` 8.21.0),
  `cross-spawn` 7.1.2 within the MCP SDK's range. `npm audit`: no vulnerability.

## 0.2.0 (2026-11-21)

A local server whose tools are defined in this repository and call the Sirenic REST API themselves. 0.1.0 forwarded
every call to the hosted MCP server.

- The snapshot `catalogue/instantane.json` (119 tools, read from the Sirenic server 1.2.1 on 2026-11-21) is the source
  of the tools served: names, descriptions, input schemas and each tool's call template (`_meta["eu.sirenic/appel"]`).
  A tool that cannot be called the way the hosted server calls it (template out of the closed form, unknown schema
  keyword, schema and template that disagree) is excluded and named at startup.
- Each call reads its arguments through the tool's input schema (unknown keys dropped, keys in the schema's order,
  defaults applied, as the hosted server reads them), builds its request with the analyser the hosted server uses
  (`src/appel-outil.ts`, same test vectors on both sides) and sends a `GET` under `/v1/` of the API: `X-Api-Key` on
  the key rail, the signed quote in `PAYMENT-SIGNATURE` on the x402 rail. Redirects are never followed.
- Answers rendered as the hosted server renders them: JSON with `statut_http` on an error, PDF in base64, Markdown as
  is; an error answer that is not JSON is cut beyond 2000 characters and says so, a success never is.
- The hosted `tools/list`, read at startup when it answers, only refreshes the list (descriptions; a tool withdrawn or
  changed on the server is not served; a tool added there is named). Without it, the snapshot serves and the calls
  still go to the API.
- After a signed payment, an outcome that may have paid (a settlement the API could not confirm, an answer that is not
  the API's, a broken connection, a call cancelled while the payment travels) counts against the session cap as
  `reglement_incertain`, and so does a new quote that says the signed authorization was already used on chain; a
  refused settlement, another new quote or an error of the API give the reservation back. A call cancelled before the
  signed request is sent pays nothing (`appel_annule`).
- The wallet signs only the `exact` scheme in USDC on Base; a quote without such an option is refused, nothing signed
  (0.1.0 signed any EVM option the x402 client accepted).
- JSON rendered as text is compact beyond 20,000 characters (a large batch stays under what clients accept).
- A value that fits a served pattern only in another case is sent and the API judges it: the served schema has lost
  the case-insensitive flag of some identifiers (Swiss, Romanian, Portuguese, Polish, Irish, Cypriot, French
  departments).
- Dependencies aligned with the hosted server: `@modelcontextprotocol/sdk` 1.32.2, `zod` 4.6.7, `@x402/core` and
  `@x402/evm` 2.29.0; transitive fixes within their ranges. `npm audit`: no vulnerability (9 with 0.1.0's lock file).
- Errors of the package, a closed list: `argument_invalide`, `gabarit_invalide`, `plafond_depasse`, `paiement_refuse`,
  `reglement_incertain`, `appel_annule`, `service_injoignable`. `cle_invalide`, `compte_inactif` and
  `trop_de_requetes` are gone: the API's own 401, 403 and 429 reach the client as served.
- API: `startSirenicServer(config, api, extra)` takes a `SirenicApi` (the REST client) instead of a `RemoteServer`;
  `RemoteServer` only reads the hosted tool list, anonymously. New exports: `SirenicApi`, `catalogueFromSnapshot`,
  `refreshCatalogue`, `readArguments`, `KNOWN_KEYWORDS`.
- A daily workflow (`.github/workflows/derive-instantane.yml`) compares the snapshot with the server's free
  `tools/list` and opens one issue on any difference, so that a new snapshot is proposed.
- README rewritten: the tool definitions live here, each tool calls the REST API and pays; the free key figures are the
  API's; NAF 62.01Z is "computer programming".

## 0.1.0 (2026-10-09)

- Local MCP server (stdio) reflecting the tools of the Sirenic server (`tools/list` read at startup, payment
  arguments removed, `_meta` with each tool's routes and prices).
- Two rails: API key (`SIRENIC_API_KEY`, Bearer on `/mcp/connecteur`) and x402 (`SIRENIC_WALLET_KEY`, local
  signature), the key first.
- Caps per call and per session for x402 (`SIRENIC_MAX_PAR_APPEL`, `SIRENIC_MAX_PAR_SESSION`, $0.05 and $0.50 by
  default), refused quotes named with their price and the variable to raise. The session cap is reserved before any
  signature: calls sent together never spend more than it.
- Settlement receipt returned in `_meta["x402/payment-response"]`, as the server attaches it: never made up here.
- README tools table generated from the snapshot; a price that depends on a parameter (a watch's duration, a file's
  blocks) is shown from its base up to its maximum.
- Shipped snapshot of the tool list when the server cannot be reached at startup; calls refused, nothing signed.
