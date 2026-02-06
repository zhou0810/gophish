# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Gophish is an open-source phishing simulation and security awareness toolkit written in Go. It runs two HTTP servers: an **Admin Server** (default port 3333, TLS) for the management UI/API, and a **Phishing Server** (default port 80) for handling campaign events (email opens, clicks, form submissions).

## Build & Development Commands

```bash
# Build the binary
go build -v .

# Run all tests
go test ./...

# Run tests for a specific package
go test ./models/...
go test ./controllers/...

# Check formatting
gofmt -d .

# Get dependencies
go get -v -t -d ./...

# Build frontend assets (requires Node.js)
npm install
gulp

# Run the server
./gophish --config config.json
```

**CLI flags:** `--config <path>` (config file), `--disable-mailer` (disable email sending), `--mode <all|admin|phish>` (run mode).

## Testing Notes

- Tests use the `gopkg.in/check.v1` framework (gocheck), not standard `testing.T` assertions. Test suites are struct-based with `SetUpSuite`/`TearDownTest` methods.
- Model tests use an in-memory SQLite database with migrations from `db/db_sqlite3/migrations/`.
- Controller tests use `net/http/httptest` for HTTP testing.
- CI runs against Go 1.21, 1.22, and 1.23.

## Architecture

### Two-Server Design

- **AdminServer** (`controllers/route.go`): Gorilla mux router serving the web UI (Go templates in `templates/`) and mounting the API sub-router. Middleware chain: proxy headers → logging → gzip → CSRF → session context → security headers.
- **PhishingServer** (`controllers/phish.go`): Handles tracking pixel opens, link clicks, form submissions, and transparency responses. Routes use `{rid}` path parameter to identify campaign targets.
- **API** (`controllers/api/`): RESTful JSON API under `/api/`. Auth via API key (Bearer token or `api_key` query param). Each resource type has its own handler file (campaign.go, group.go, template.go, page.go, smtp.go, etc.).

### Key Packages

| Package | Purpose |
|---------|---------|
| `models/` | GORM-based data models, business logic, all database operations |
| `controllers/` | HTTP handlers for admin UI and phishing server |
| `controllers/api/` | REST API endpoint handlers |
| `middleware/` | Auth (session + API key), RBAC permissions, CSRF, security headers, rate limiting |
| `worker/` | Background email campaign processor |
| `mailer/` | SMTP email sending with connection pooling and retry logic |
| `imap/` | IMAP mailbox monitor for detecting user-reported phishing emails |
| `webhook/` | HTTP webhook delivery for campaign events |
| `auth/` | bcrypt password hashing, validation, and key generation |
| `config/` | JSON config file loading (`config.json`) |
| `dialer/` | Outbound connection restriction (host whitelisting) |
| `context/` | Request context helpers for accessing user/session in templates |

### Database

- **ORM**: GORM v1 (`github.com/jinzhu/gorm`)
- **Supported backends**: SQLite3 (default, file `gophish.db`) and MySQL
- **Migrations**: SQL-based via Goose, in `db/db_sqlite3/migrations/` and `db/db_mysql/migrations/`
- **Core models**: User, Campaign, Result, MailLog, Template, Page, Group, Target, SMTP, Event, Webhook, IMAP
- All resources are user-scoped (`user_id` foreign key) except global admin operations

### Frontend

- Go HTML templates in `templates/` rendered server-side
- JavaScript/CSS in `static/js/` and `static/css/`
- Build pipeline: Gulp + Webpack + Babel for JS transpilation and minification
- UI libraries: jQuery, Bootstrap, DataTables, HighCharts, CKEditor, Select2

### RBAC

Two roles: **Admin** (full access) and **User** (own resources only). Permissions: `view_objects`, `modify_objects`, `modify_system`. Enforced via `middleware.RequirePermission()`.

### Campaign Flow

1. User creates campaign with template, landing page, sending profile, and target group
2. `worker.Worker` picks up queued `MailLog` entries and sends emails via `mailer`
3. Phishing server tracks: email opens (tracking pixel), link clicks, form submissions
4. Results updated in real-time; events logged to timeline
5. Webhooks fire on status changes if configured

### Response Patterns

```go
// API success
JSONResponse(w, models.Response{Success: true, Data: data}, http.StatusOK)
// API error
JSONError(w, http.StatusBadRequest, "Error message")
```

### Configuration

`config.json` contains: `admin_server` (listen_url, TLS settings, trusted_origins), `phish_server` (listen_url, TLS settings), `db_name`, `db_path`, `contact_address`, `logging`.

Environment variables: `GOPHISH_INITIAL_ADMIN_PASSWORD`, `GOPHISH_INITIAL_ADMIN_API_TOKEN` (for automated deployments).
