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
- [mailvetted-laravel](https://github.com/mailvetted/mailvetted-laravel): `'email' => ['required', 'mailvetted']` validation rule for Laravel 12 and 13

**Offline libraries** (no API key, no network, MIT)

- [email-typo](https://github.com/mailvetted/email-typo): "Did you mean jane@gmail.com?" for mistyped email domains, JavaScript and Python
- [bounce-reason](https://github.com/mailvetted/bounce-reason): turns any SMTP bounce message into a code, hard/soft and what to do, JavaScript and Python

**Integrations**

- [mailvetted-wordpress](https://github.com/mailvetted/mailvetted-wordpress): WordPress plugin for registration, WooCommerce, Contact Form 7, WPForms, Gravity Forms and Elementor
- [signup-email-guard](https://github.com/mailvetted/signup-email-guard): template for Cloudflare Workers, Supabase Auth hooks and Express

- [email-dns-check](https://github.com/mailvetted/email-dns-check): GitHub Action that checks SPF (10-lookup limit), DKIM, DMARC and blocklists every day and opens an issue when something breaks
- [n8n-nodes-mailvetted](https://www.npmjs.com/package/n8n-nodes-mailvetted): verified n8n community node
- [MCP server](https://mailvetted.com/mcp-server): email verification inside Claude, Cursor, VS Code and ChatGPT
- [API docs](https://mailvetted.com/docs/api)
