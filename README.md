# Malik Tatar

Computer engineering student at Atatürk University, Türkiye. I build backend services, mobile apps and tools, with an interest in application security.

## Projects

| Project | What it does | Built with |
|---|---|---|
| [odoo-it-ticket-system](https://github.com/Malik123807/odoo-it-ticket-system) | IT helpdesk for Odoo 18: teams, SLA deadlines in business hours, routing rules and a web portal | Python, PostgreSQL, Docker |
| [compliance-scanner](https://github.com/Malik123807/compliance-scanner) | API that scans a web page for KVKK/GDPR signals and drafts policy texts, with SSRF protection | PHP, Laravel |
| [SwipeClean](https://github.com/Malik123807/SwipeClean) | iOS app that cleans screenshots, albums and videos by swiping | Swift, SwiftUI, StoreKit 2 |
| [orderbook-signal-lab](https://github.com/Malik123807/orderbook-signal-lab) | Records Bybit order book imbalance signals from a live stream and backtests them | Go, WebSocket |

Each project has automated tests that run on GitHub Actions.

## Where to start

- For access control and business logic, see the [Odoo models](https://github.com/Malik123807/odoo-it-ticket-system/tree/main/custom_addons/it_ticket_system/models) and their [tests](https://github.com/Malik123807/odoo-it-ticket-system/blob/main/custom_addons/it_ticket_system/tests/test_ticket.py).
- For web security, see the [SSRF checks](https://github.com/Malik123807/compliance-scanner/blob/main/app/Services/Security/UrlSafetyChecker.php) in compliance-scanner.
- For real-time data, see the [order book merging](https://github.com/Malik123807/orderbook-signal-lab/blob/main/ws/book.go) in orderbook-signal-lab.

---

**Türkçe:** Atatürk Üniversitesi Bilgisayar Mühendisliği öğrencisiyim. Backend servisleri, mobil uygulamalar ve araçlar geliştiriyorum. Uygulama güvenliğiyle ilgileniyorum.
