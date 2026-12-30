### Mailvetted

Email verification, deliverability and email security tools, built at [mailvetted.com](https://mailvetted.com).

**Open data** (free, CC BY 4.0, updated daily)

- [disposable-email-mx](https://github.com/mailvetted/disposable-email-mx): mail servers of disposable email services; catches brand-new throwaway domains
- [smtp-bounce-codes](https://github.com/mailvetted/smtp-bounce-codes): real provider bounce messages mapped to codes, with what to do
- [email-service-dns-records](https://github.com/mailvetted/email-service-dns-records): SPF includes (with live lookup counts) and DKIM records of 60+ email services

**Official SDKs** (no dependencies, MIT)

- [mailvetted-python](https://github.com/mailvetted/mailvetted-python): Python 3.8+
- [mailvetted-node](https://github.com/mailvetted/mailvetted-node): Node.js 18+, TypeScript types included
- [mailvetted-php](https://github.com/mailvetted/mailvetted-php): PHP 8.1+, `composer require mailvetted/mailvetted-php`
- [mailvetted-go](https://github.com/mailvetted/mailvetted-go): `go get github.com/mailvetted/mailvetted-go`

**Integrations**

- [email-dns-check](https://github.com/mailvetted/email-dns-check): GitHub Action that checks SPF (10-lookup limit), DKIM, DMARC and blocklists every day and opens an issue when something breaks
- [n8n-nodes-mailvetted](https://www.npmjs.com/package/n8n-nodes-mailvetted): verified n8n community node
- [MCP server](https://mailvetted.com/mcp-server): email verification inside Claude, Cursor, VS Code and ChatGPT
- [API docs](https://mailvetted.com/docs/api)
