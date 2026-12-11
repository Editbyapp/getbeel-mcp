# getbeel MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-editbyapp-getbeel-mcp-956dcd3d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-editbyapp-getbeel-mcp-956dcd3d)


getbeel's hosted MCP server lets AI agents create, validate and send Italian e-invoices (FatturaPA) through SDI. Every invoice waits for your approval before it is sent. Endpoint: https://www.getbeel.com/api/mcp (Streamable HTTP). Auth: OAuth 2.1 or API key.

Claude, ChatGPT, Cursor, VS Code or any MCP client can draft an invoice, validate it against the SDI rules, send it after an explicit confirmation, read received invoices, reconcile the bank and check upcoming tax deadlines. Test keys and test-mode connections use a free sandbox where nothing reaches SDI.

This repository holds the server's public description only: this README, the [`server.json`](server.json) published to the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=getbeel) as `com.getbeel/getbeel`, and the license. The server is hosted by getbeel; there is nothing to install or run.

| | |
| --- | --- |
| Endpoint | `https://www.getbeel.com/api/mcp` |
| Transport | Streamable HTTP (stateless, `POST`, JSON responses) |
| Auth | OAuth 2.1 with dynamic client registration and PKCE, or `Authorization: Bearer gb_test_…` / `gb_live_…` |
| Registry id | `com.getbeel/getbeel` |
| Server card | https://www.getbeel.com/.well-known/mcp/server.json |
| Docs | https://docs.getbeel.com/en/api/mcp ([Italiano](https://docs.getbeel.com/it/api/mcp)) |
| Website | https://www.getbeel.com/it/mcp |

## Connect

### Claude (claude.ai, Claude Desktop)

**Settings → Connectors → Add custom connector**, name `getbeel`, URL `https://www.getbeel.com/api/mcp`. Choose **Connect** and sign in to getbeel. Then pick the team, the mode (**Test** by default, or **Live**) and the permissions.

Claude Code:

```bash
claude mcp add --transport http getbeel https://www.getbeel.com/api/mcp
```

Then run `/mcp` and choose **Authenticate**.

### ChatGPT

**Settings → Apps & Connectors** (developer mode): create a connector with URL `https://www.getbeel.com/api/mcp` and authentication **OAuth**, then sign in.

### Cursor

`.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "getbeel": {
      "url": "https://www.getbeel.com/api/mcp"
    }
  }
}
```

Cursor shows **Needs login** next to the server: click it and sign in.

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "getbeel": {
      "type": "http",
      "url": "https://www.getbeel.com/api/mcp"
    }
  }
}
```

Start the server from the file or the MCP view and sign in when VS Code asks.

### With an API key instead of OAuth

Create a key in getbeel under **Settings → API keys & MCP** (start with a `gb_test_` key: nothing reaches SDI) and send it as a header:

```bash
claude mcp add --transport http getbeel https://www.getbeel.com/api/mcp \
  --header "Authorization: Bearer $GETBEEL_API_KEY"
```

```json
{
  "mcpServers": {
    "getbeel": {
      "url": "https://www.getbeel.com/api/mcp",
      "headers": { "Authorization": "Bearer ${env:GETBEEL_API_KEY}" }
    }
  }
}
```

An unauthenticated request gets `401` with `WWW-Authenticate: Bearer resource_metadata="https://www.getbeel.com/.well-known/oauth-protected-resource/api/mcp"`, so clients that follow the MCP authorization spec discover the sign-in on their own.

## Approval before sending

- `send_invoice` needs the user's explicit OK. With a live key or a live connection it is a real, legally binding transmission to SDI; with a test key it runs in the sandbox.
- Set your client to ask before every `send_invoice` call. Tools marked ⚠️ below send something or delete data.
- Each key or connection has its own scopes: without write scopes an agent can read and validate, but not create or send.
- Every call is logged in the key's request log, and a key or connected app can be revoked at any time in **Settings → API keys & MCP**.

## Example

> Crea una fattura di 500 euro per Rossi Srl e validala.

The agent calls `create_invoice_draft`, then `validate_invoice`, shows you the result and waits for your OK before `send_invoice`.

## Tools

The list comes from the tool definitions in the server code (167 tools on 2026-12-11; a normal key sees 164, three `tax_rules:admin` tools are for getbeel staff). Which ones a client sees depends on the key's or connection's scopes; the [docs](https://docs.getbeel.com/en/api/mcp#tools) list every argument. Every tool also takes `company_id` to act on a client company (accountants).

### Issued invoices (fatture emesse) (57)

| Tool | What it does | Scope |
| --- | --- | --- |
| `list_invoices` | List issued invoices | `invoices:read` |
| `get_invoice` | Get an issued invoice | `invoices:read` |
| `validate_invoice` | Validate a FatturaPA XML | `invoices:validate` |
| `create_invoice_draft` | Create an invoice draft | `invoices:write` |
| `update_invoice_draft` | Edit a draft invoice | `invoices:write` |
| `reopen_rejected_invoice` | Reopen a rejected invoice for correction | `invoices:write` |
| `send_invoice` ⚠️ | Send an invoice to SDI | `invoices:write` |
| `email_invoice_to_customer` ⚠️ | Email an invoice to the customer | `invoices:write` |
| `mark_invoice_paid` | Mark an invoice as paid | `invoices:write` |
| `list_overdue_invoices` | List overdue invoices | `invoices:read` |
| `create_payment_link` | Create a Stripe payment link | `invoices:write` |
| `send_payment_reminder` ⚠️ | Send a payment reminder | `invoices:write` |
| `create_recurring_invoice` | Make an invoice recurring | `invoices:write` |
| `list_quotes` | List quotes | `invoices:read` |
| `create_quote` | Create a quote | `invoices:write` |
| `send_quote` ⚠️ | Email a quote to the customer | `invoices:write` |
| `convert_quote_to_invoice` | Turn a quote into an invoice draft | `invoices:write` |
| `create_credit_note` | Create a credit note | `invoices:write` |
| `list_credit_notes` | List an invoice's credit notes | `invoices:read` |
| `list_items` | List saved items | `invoices:read` |
| `get_quote` | Get a quote | `invoices:read` |
| `update_quote` | Update a quote | `invoices:write` |
| `delete_quote` ⚠️ | Delete a quote | `invoices:write` |
| `accept_quote` | Mark a quote accepted | `invoices:write` |
| `decline_quote` | Mark a quote declined | `invoices:write` |
| `get_quote_pdf` | Get a quote as PDF | `invoices:read` |
| `list_delivery_notes` | List delivery notes (DDT) | `invoices:read` |
| `get_delivery_note` | Get a delivery note (DDT) | `invoices:read` |
| `save_delivery_note` | Create, update or issue a delivery note (DDT) | `invoices:write` |
| `delete_delivery_note` ⚠️ | Delete a delivery note (DDT) | `invoices:write` |
| `send_delivery_note` ⚠️ | Email a delivery note | `invoices:write` |
| `get_delivery_note_pdf` | Get a delivery note as PDF | `invoices:read` |
| `create_deferred_invoice` | Bill delivery notes in a deferred invoice | `invoices:write` |
| `create_item` | Save an item | `invoices:write` |
| `update_item` | Update a saved item | `invoices:write` |
| `delete_item` ⚠️ | Delete a saved item | `invoices:write` |
| `list_numbering_series` | List numbering series | `invoices:read` |
| `create_numbering_series` | Create a numbering series | `invoices:write` |
| `update_numbering_series` | Update a numbering series | `invoices:write` |
| `list_recurring_invoices` | List recurring invoices | `invoices:read` |
| `get_recurring_invoice` | Get a recurring invoice | `invoices:read` |
| `update_recurring_invoice` | Change a recurring invoice | `invoices:write` |
| `pause_recurring_invoice` | Pause a recurring invoice | `invoices:write` |
| `resume_recurring_invoice` | Resume a recurring invoice | `invoices:write` |
| `delete_recurring_invoice` ⚠️ | Delete a recurring invoice | `invoices:write` |
| `get_xml` | Get the XML of a document | `invoices:read` |
| `export_xml` | Export XML or CSV | `invoices:read` |
| `get_reminder_settings` | Get the payment reminder settings | `invoices:read` |
| `update_reminder_settings` | Change the payment reminder settings | `invoices:write` |
| `get_autofattura` | Get autofatture | `invoices:read` |
| `send_autofattura_to_sdi` | Send an autofattura to SDI | `invoices:write` |
| `renumber_autofatture` | Renumber autofatture | `invoices:write` |
| `dismiss_autofatture` | Not an autofattura | `invoices:write` |
| `list_invoice_payments` | Payments of an invoice | `invoices:read` |
| `list_invoice_deliveries` | Emails sent for an invoice | `invoices:read` |
| `import_autofattura` | Import a document for autofatture | `invoices:write` |
| `get_autofattura_import` | Status of an autofattura import | `invoices:read` |

### Received invoices (fatture ricevute) (20)

| Tool | What it does | Scope |
| --- | --- | --- |
| `list_received_invoices` | List received invoices | `received_invoices:read` |
| `list_collected_documents` | List collected documents | `received_invoices:read` |
| `approve_collected_document` | Approve or reject a collected document | `received_invoices:write` |
| `get_sdi_receiving_status` | Get SDI receiving status | `received_invoices:read` |
| `enable_sdi_receiving` | Turn on SDI receiving | `received_invoices:write` |
| `disable_sdi_receiving` | Turn off SDI receiving | `received_invoices:write` |
| `create_sandbox_inbound_invoice` | Receive a test supplier invoice (sandbox) | `received_invoices:write` |
| `list_ai_rules` | List AI rules | `received_invoices:read` |
| `create_ai_rule` | Add an AI rule | `received_invoices:write` |
| `update_ai_rule` | Change or pause an AI rule | `received_invoices:write` |
| `delete_ai_rule` ⚠️ | Delete an AI rule | `received_invoices:write` |
| `upload_received_invoice` | Upload a supplier invoice or receipt | `received_invoices:write` |
| `get_received_invoice_upload` | Status of an upload | `received_invoices:read` |
| `upload_missing_document` | Upload a missing document | `received_invoices:write` |
| `get_missing_document_upload` | Status of a missing document upload | `received_invoices:read` |
| `list_categories` | List invoice categories | `received_invoices:read` |
| `create_category` | Add a category | `received_invoices:write` |
| `update_category` | Rename or recolour a category | `received_invoices:write` |
| `delete_category` ⚠️ | Delete a category | `received_invoices:write` |
| `set_received_invoice_category` | Set the category of a received invoice | `received_invoices:write` |

### Bank and reconciliation (15)

| Tool | What it does | Scope |
| --- | --- | --- |
| `list_bank_statements` | List bank statements | `bank:read` |
| `get_bank_statement` | Get a bank statement | `bank:read` |
| `upload_bank_statement` | Upload a bank statement | `bank:write` |
| `get_reconciliation` | Get a reconciliation | `bank:read` |
| `list_unmatched` | List unmatched payments or invoices | `bank:read` |
| `approve_match` | Approve or reject a match | `bank:write` |
| `match_manually` | Link an invoice to a bank transaction | `bank:write` |
| `list_bank_connections` | List bank connections | `bank:read` |
| `sync_bank_connection` | Sync a bank connection | `bank:write` |
| `reconnect_bank_connection` | Reconnect a bank | `bank:write` |
| `delete_bank_connection` ⚠️ | Disconnect a bank | `bank:write` |
| `list_bank_transactions` | List bank transactions | `bank:read` |
| `start_reconciliation` | Reconcile a bank statement again | `bank:write` |
| `upload_transaction_document` | Upload the invoice of a bank transaction | `bank:write` |
| `get_transaction_document_upload` | Status of a transaction document upload | `bank:read` |

### Taxes (F24, VAT, deadlines) (49)

| Tool | What it does | Scope |
| --- | --- | --- |
| `get_tax_calendar` | Get the tax calendar | `taxes:read` |
| `prepare_filing` | Prepare a tax filing (F24, LIPE or VAT return data) | `taxes:write` |
| `get_filing_next_steps` | Get how to pay or file a filing | `taxes:read` |
| `record_filing_receipt` | Record the payment receipt of a filing | `taxes:write` |
| `get_vat_position` | Get the VAT position (estimate) | `taxes:read` |
| `get_oss_return` | Draft the quarterly OSS return | `taxes:read` |
| `get_vat_registers` | Get the VAT registers | `taxes:read` |
| `get_vat_settlement` | Get the VAT settlement (liquidazione) | `taxes:read` |
| `get_report` | Get a management report (P&L, cash flow, aging) | `taxes:read` |
| `list_withholdings` | List withholdings (ritenute owed) | `taxes:read` |
| `record_withholding` | Record a fee subject to withholding | `taxes:write` |
| `update_withholding` | Update a withholding (e.g. mark the fee paid) | `taxes:write` |
| `delete_withholding` ⚠️ | Delete a withholding | `taxes:write` |
| `sync_withholdings` | Read withholdings from received SDI invoices | `taxes:write` |
| `get_withholdings_cu` | Get the CU and 770 data of a year | `taxes:read` |
| `get_accountant_export` | Export for the accountant | `taxes:read` |
| `list_fixed_assets` | List fixed assets (cespiti) | `taxes:read` |
| `register_fixed_asset` | Register a fixed asset | `taxes:write` |
| `update_fixed_asset` | Change or dispose of a fixed asset | `taxes:write` |
| `delete_fixed_asset` ⚠️ | Delete a fixed asset | `taxes:write` |
| `get_fixed_assets_register` | Get the libro cespiti of a year | `taxes:read` |
| `get_tax_estimate` | Get the tax estimate of a year | `taxes:read` |
| `save_tax_estimate_inputs` | Save the inputs of the tax estimate | `taxes:write` |
| `list_pos_rt_links` | List POS–RT links | `taxes:read` |
| `add_pos_rt_link` | Add a POS–RT link | `taxes:write` |
| `end_pos_rt_link` | End a POS–RT link | `taxes:write` |
| `get_pos_rt_csv` | Get the POS–RT bulk CSV | `taxes:read` |
| `mark_pos_rt_links_filed` | Mark POS–RT links communicated | `taxes:write` |
| `get_tax_settings` | Get the tax settings | `taxes:read` |
| `update_tax_settings` | Change the tax settings | `taxes:write` |
| `get_tax_profile` | Get the tax profile | `taxes:read` |
| `update_tax_profile` | Change the tax profile | `taxes:write` |
| `detect_tax_profile` | Detect the tax profile now | `taxes:write` |
| `get_filing` | Get one filing | `taxes:read` |
| `set_filing_status` | Change the status of a filing | `taxes:write` |
| `skip_filing` | Mark a deadline as not to be done | `taxes:write` |
| `set_deadline_done_elsewhere` | Deadline paid outside Getbeel | `taxes:write` |
| `comment_filing` | Comment on a filing | `taxes:write` |
| `list_filing_events` | Get the history of a filing | `taxes:read` |
| `get_tax_rules` | Get the tax rules in force | `taxes:read` |
| `add_tax_rule_value` | Add a tax rule value | `tax_rules:admin` |
| `add_tax_calendar_override` | Add a proroga | `tax_rules:admin` |
| `decide_tax_rule` | Approve or reject a tax-rule proposal | `tax_rules:admin` |
| `ask_accountant_question` | Ask an accountant question (grounded in the company data) | `taxes:read` |
| `list_filings` | List tax filings | `taxes:read` |
| `get_filing_file` | Download a filing file | `taxes:read` |
| `list_fixed_asset_categories` | Fixed asset categories | `taxes:read` |
| `set_vat_adjustment` | Exclude or correct a VAT register row | `taxes:write` |
| `remove_vat_adjustment` ⚠️ | Remove a VAT register adjustment | `taxes:write` |

### Documents (Drive) (6)

| Tool | What it does | Scope |
| --- | --- | --- |
| `list_drive` | List a month or folder of the Drive | `drive:read` |
| `get_drive_file` | Download a Drive file | `drive:read` |
| `upload_drive_file` | Upload a document to the Drive | `drive:write` |
| `create_drive_folder` | Create a Drive folder | `drive:write` |
| `delete_drive_file` ⚠️ | Delete a Drive file | `drive:write` |
| `delete_drive_folder` ⚠️ | Delete a Drive folder | `drive:write` |

### Account, client companies, accountants and connections (20)

| Tool | What it does | Scope |
| --- | --- | --- |
| `list_companies` | List companies | `account:read` |
| `whoami` | Who am I | `account:read` |
| `list_connections` | List connections | `connections:read` |
| `connect_mailbox` | Connect a mailbox | `connections:write` |
| `scan_mailbox` | Scan a mailbox for invoices | `connections:write` |
| `get_usage` | Get usage | `account:read` |
| `get_forwarding_address` | Get the forwarding address | `connections:read` |
| `get_stripe_connect_link` | Connect Stripe | `connections:write` |
| `sync_stripe_invoices` | Sync Stripe invoices | `connections:write` |
| `get_billing_balance` | Get the balance | `account:read` |
| `get_billing_usage` | Get billing usage | `account:read` |
| `get_billing_prices` | Get the price list | `account:read` |
| `create_billing_topup` | Add credits (payment link) | `billing:write` |
| `create_billing_card_link` | Change the card (setup link) | `billing:write` |
| `list_advisors` | List the commercialisti with access | `advisors:read` |
| `invite_advisor` ⚠️ | Invite a commercialista (read-only access) | `advisors:write` |
| `invite_accountant` ⚠️ | Invite a commercialista to several companies | `advisors:write` |
| `remove_advisor` ⚠️ | Remove a commercialista or revoke the invitation | `advisors:write` |
| `create_company` | Add a client company | `companies:write` |
| `update_company` | Update company data | `companies:write` |

## Links

- Docs: https://docs.getbeel.com/en/api/mcp
- Public API: https://docs.getbeel.com/en/api
- Website: https://www.getbeel.com/it/mcp
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=getbeel

getbeel is a product of THE FORMULA AI S.R.L. (Milan, P.IVA 13815270965). This repository is MIT licensed; the getbeel service has its own [terms](https://www.getbeel.com/terms-of-service).
