# Project Payment - Architecture Design

## Overview
Self-hosted invoice, payment, and encrypted note-taking application built with Express, React, and PostgreSQL.

## Tech Stack
- **Backend**: Node.js + Express
- **Frontend**: React
- **Database**: PostgreSQL
- **Authentication**: OAuth
- **Payment Processing**: Stripe
- **Encryption**: Server-managed keys (placeholders for implementation)

---

## Database Schema

### Core Tables

#### users
```sql
id                  UUID PRIMARY KEY
email               VARCHAR(255) UNIQUE NOT NULL
username            VARCHAR(100) UNIQUE NOT NULL
password_hash       VARCHAR(255) NOT NULL
oauth_provider      VARCHAR(50)
oauth_id            VARCHAR(255)
first_name          VARCHAR(100)
last_name           VARCHAR(100)
is_active           BOOLEAN DEFAULT true
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
last_login_at       TIMESTAMP
```

#### roles
```sql
id                          UUID PRIMARY KEY
name                        VARCHAR(100) UNIQUE NOT NULL
description                 TEXT
is_admin                    BOOLEAN DEFAULT false
is_system_role              BOOLEAN DEFAULT false  -- prevents deletion
can_create_invoices         BOOLEAN DEFAULT false
can_edit_invoices           BOOLEAN DEFAULT false
can_delete_invoices         BOOLEAN DEFAULT false
can_view_all_invoices       BOOLEAN DEFAULT false
can_send_invoices           BOOLEAN DEFAULT false
can_create_clients          BOOLEAN DEFAULT false
can_edit_clients            BOOLEAN DEFAULT false
can_delete_clients          BOOLEAN DEFAULT false
can_view_all_clients        BOOLEAN DEFAULT false
can_create_client_notes     BOOLEAN DEFAULT false
can_edit_client_notes       BOOLEAN DEFAULT false
can_delete_client_notes     BOOLEAN DEFAULT false
can_view_client_notes       BOOLEAN DEFAULT false
can_process_payments        BOOLEAN DEFAULT false
can_issue_refunds           BOOLEAN DEFAULT false
can_view_all_payments       BOOLEAN DEFAULT false
can_manage_users            BOOLEAN DEFAULT false
can_manage_roles            BOOLEAN DEFAULT false
can_view_own_invoices       BOOLEAN DEFAULT false  -- for client users
can_pay_own_invoices        BOOLEAN DEFAULT false  -- for client users
created_at                  TIMESTAMP DEFAULT NOW()
updated_at                  TIMESTAMP DEFAULT NOW()
```

#### user_roles
```sql
id              UUID PRIMARY KEY
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
role_id         UUID REFERENCES roles(id) ON DELETE CASCADE
assigned_at     TIMESTAMP DEFAULT NOW()
assigned_by     UUID REFERENCES users(id)
UNIQUE(user_id, role_id)
```

#### clients
```sql
id                  UUID PRIMARY KEY
name                VARCHAR(255) NOT NULL
email               VARCHAR(255)
phone               VARCHAR(50)
address_line1       VARCHAR(255)
address_line2       VARCHAR(255)
city                VARCHAR(100)
state               VARCHAR(100)
postal_code         VARCHAR(20)
country             VARCHAR(100)
tax_id              VARCHAR(100)
user_id             UUID REFERENCES users(id)  -- if client has portal access
is_active           BOOLEAN DEFAULT true
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
created_by          UUID REFERENCES users(id)
```

#### client_notes
```sql
id                  UUID PRIMARY KEY
client_id           UUID REFERENCES clients(id) ON DELETE CASCADE
title               VARCHAR(255) NOT NULL
content_encrypted   TEXT  -- encrypted content placeholder
encryption_key_id   UUID  -- reference to encryption key (future)
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
created_by          UUID REFERENCES users(id)
updated_by          UUID REFERENCES users(id)
last_accessed_at    TIMESTAMP
last_accessed_by    UUID REFERENCES users(id)
```

#### invoice_templates
```sql
id                  UUID PRIMARY KEY
name                VARCHAR(255) NOT NULL
description         TEXT
template_html       TEXT NOT NULL  -- HTML with {{field}} placeholders
is_default          BOOLEAN DEFAULT false
is_active           BOOLEAN DEFAULT true
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
created_by          UUID REFERENCES users(id)
```

#### invoices
```sql
id                      UUID PRIMARY KEY
invoice_number          VARCHAR(100) UNIQUE NOT NULL
client_id               UUID REFERENCES clients(id) ON DELETE RESTRICT
template_id             UUID REFERENCES invoice_templates(id)
status                  VARCHAR(50) NOT NULL  -- draft, sent, paid, overdue, cancelled
invoice_date            DATE NOT NULL
due_date                DATE NOT NULL
subtotal                DECIMAL(12,2) NOT NULL
tax_rate                DECIMAL(5,2) DEFAULT 0
tax_amount              DECIMAL(12,2) DEFAULT 0
total_amount            DECIMAL(12,2) NOT NULL
amount_paid             DECIMAL(12,2) DEFAULT 0
amount_due              DECIMAL(12,2) NOT NULL
currency                VARCHAR(3) DEFAULT 'USD'
notes                   TEXT
payment_terms           TEXT
company_name            VARCHAR(255)
company_address         TEXT
company_email           VARCHAR(255)
company_phone           VARCHAR(50)
company_logo_url        VARCHAR(500)
pdf_url                 VARCHAR(500)
sent_at                 TIMESTAMP
paid_at                 TIMESTAMP
created_at              TIMESTAMP DEFAULT NOW()
updated_at              TIMESTAMP DEFAULT NOW()
created_by              UUID REFERENCES users(id)
```

#### invoice_line_items
```sql
id                  UUID PRIMARY KEY
invoice_id          UUID REFERENCES invoices(id) ON DELETE CASCADE
description         TEXT NOT NULL
quantity            DECIMAL(10,2) NOT NULL
unit_price          DECIMAL(12,2) NOT NULL
line_total          DECIMAL(12,2) NOT NULL
sort_order          INTEGER DEFAULT 0
created_at          TIMESTAMP DEFAULT NOW()
```

#### payments
```sql
id                      UUID PRIMARY KEY
invoice_id              UUID REFERENCES invoices(id) ON DELETE RESTRICT
stripe_payment_id       VARCHAR(255) UNIQUE
amount                  DECIMAL(12,2) NOT NULL
currency                VARCHAR(3) DEFAULT 'USD'
status                  VARCHAR(50) NOT NULL  -- pending, completed, failed, refunded
payment_method          VARCHAR(100)  -- card, bank_transfer, etc
transaction_fee         DECIMAL(12,2) DEFAULT 0
net_amount              DECIMAL(12,2)
metadata                JSONB  -- additional Stripe metadata
paid_at                 TIMESTAMP
created_at              TIMESTAMP DEFAULT NOW()
updated_at              TIMESTAMP DEFAULT NOW()
```

#### refunds
```sql
id                      UUID PRIMARY KEY
payment_id              UUID REFERENCES payments(id) ON DELETE RESTRICT
stripe_refund_id        VARCHAR(255) UNIQUE
amount                  DECIMAL(12,2) NOT NULL
reason                  VARCHAR(255)
status                  VARCHAR(50) NOT NULL  -- pending, succeeded, failed, cancelled
metadata                JSONB
refunded_at             TIMESTAMP
created_at              TIMESTAMP DEFAULT NOW()
created_by              UUID REFERENCES users(id)
```

#### encryption_keys (placeholder for future)
```sql
id                  UUID PRIMARY KEY
key_identifier      VARCHAR(255) UNIQUE NOT NULL
key_encrypted       TEXT  -- encrypted with master key
algorithm           VARCHAR(50)
created_at          TIMESTAMP DEFAULT NOW()
rotated_at          TIMESTAMP
is_active           BOOLEAN DEFAULT true
```

---

## API Architecture (SOLID Principles)

### Project Structure

```
/config
  - database.js          # DB connection config
  - auth.js              # OAuth config
  - stripe.js            # Stripe config
  - encryption.js        # Encryption config (placeholder)
  - app.js               # App-level config

/database
  /migrations            # DB migrations
  /seeds                 # Seed data (admin role, etc)
  - schema.sql           # Full schema definition

/src
  /interfaces            # Dependency Inversion (SOLID - D)
    - IRepository.js
    - IEncryptionService.js
    - IPaymentService.js
    - IPdfService.js
    - ITemplateEngine.js
    - IAuthService.js

  /repositories          # Data Access Layer
    - UserRepository.js
    - RoleRepository.js
    - ClientRepository.js
    - ClientNoteRepository.js
    - InvoiceRepository.js
    - InvoiceTemplateRepository.js
    - PaymentRepository.js
    - RefundRepository.js
    - BaseRepository.js  # Common CRUD operations

  /services              # Business Logic (Single Responsibility - SOLID - S)
    - UserService.js
    - RoleService.js
    - AuthService.js
    - ClientService.js
    - ClientNoteService.js
    - InvoiceService.js
    - InvoiceTemplateService.js
    - PaymentService.js
    - RefundService.js
    - EncryptionService.js      # Placeholder
    - PdfGeneratorService.js
    - TemplateEngineService.js
    - PermissionService.js      # Check user permissions

  /controllers           # HTTP Request Handlers
    - AuthController.js
    - UserController.js
    - RoleController.js
    - ClientController.js
    - ClientNoteController.js
    - InvoiceController.js
    - InvoiceTemplateController.js
    - PaymentController.js
    - WebhookController.js      # Stripe webhooks

  /middleware
    - authenticate.js           # OAuth authentication
    - authorize.js              # Permission checking
    - errorHandler.js
    - validator.js
    - encryptionMiddleware.js   # Placeholder

  /routes
    - auth.routes.js
    - user.routes.js
    - role.routes.js
    - client.routes.js
    - clientNote.routes.js
    - invoice.routes.js
    - invoiceTemplate.routes.js
    - payment.routes.js
    - webhook.routes.js
    - index.js                  # Route aggregator

  /models                # Domain Models/DTOs
    - User.js
    - Role.js
    - Client.js
    - ClientNote.js
    - Invoice.js
    - InvoiceLineItem.js
    - Payment.js
    - Refund.js

  /validators            # Request validation schemas
    - userValidator.js
    - clientValidator.js
    - invoiceValidator.js
    - paymentValidator.js

  /utils
    - logger.js
    - responseFormatter.js
    - errorTypes.js
    - constants.js

  - app.js               # Express app setup
  - server.js            # Server entry point
```

### SOLID Principles Implementation

#### S - Single Responsibility Principle
- Each service handles one domain (User, Invoice, Payment, etc)
- Repositories only handle data access
- Controllers only handle HTTP concerns

#### O - Open/Closed Principle
- BaseRepository provides common CRUD, extended by specific repositories
- Template engine allows custom templates without code changes
- Middleware chain extensible without modifying existing middleware

#### L - Liskov Substitution Principle
- All repositories implement IRepository interface
- Services depend on interfaces, not concrete implementations
- Can swap PostgreSQL for another DB by implementing same interface

#### I - Interface Segregation Principle
- Separate interfaces for different services (IEncryptionService, IPaymentService, etc)
- Clients don't depend on methods they don't use

#### D - Dependency Inversion Principle
- Services depend on abstractions (interfaces), not concrete classes
- Dependency injection used throughout
- Easy to mock for testing

---

## Key Features Implementation

### 1. Invoice Generation

**Flow:**
1. User creates invoice via `InvoiceController`
2. `InvoiceService` validates data, calculates totals
3. `InvoiceRepository` saves to database
4. `TemplateEngineService` renders HTML with {{field}} placeholders
5. `PdfGeneratorService` converts HTML to PDF
6. Store PDF URL in invoice record

**Template Fields:**
- {{invoice_number}}
- {{invoice_date}}
- {{due_date}}
- {{client_name}}
- {{client_address}}
- {{company_name}}
- {{company_logo}}
- {{line_items}} (iterable)
- {{subtotal}}
- {{tax_amount}}
- {{total_amount}}
- {{payment_terms}}
- {{notes}}

### 2. Payment Handling

**Flow:**
1. Client views invoice web page with "Pay Now" button
2. Button initiates Stripe Checkout session
3. `PaymentService` creates Stripe Payment Intent
4. Stripe processes payment
5. Webhook receives payment confirmation
6. `WebhookController` verifies webhook signature
7. `PaymentService` updates payment and invoice status
8. Invoice marked as paid

**Refund Flow:**
1. Staff user initiates refund via `PaymentController`
2. `PermissionService` checks `can_issue_refunds`
3. `PaymentService` calls Stripe API for refund
4. Refund record created
5. Invoice amount_due updated

### 3. Encrypted Note-Taking

**Placeholder Implementation:**
- `EncryptionService` interface defined
- Methods: `encrypt(data)`, `decrypt(data)`, `rotateKey()`
- Controllers call encryption service before saving notes
- Metadata (title, dates, author) stored unencrypted
- Content stored in `content_encrypted` field
- Future: Implement actual encryption with server-managed keys

### 4. Granular Permissions

**Permission Check Flow:**
1. Request hits `authenticate` middleware (OAuth validation)
2. Request hits `authorize` middleware with required permission
3. `PermissionService.hasPermission(userId, permission)`:
   - Query user_roles to get user's roles
   - Check if any role has the required `can_*` boolean
   - Admin role always returns true (except for deletion)
4. If authorized, proceed to controller
5. If not, return 403 Forbidden

**Admin Role:**
- Created via database seed
- `is_system_role = true` prevents deletion
- All `can_*` permissions set to true by default

---

## API Endpoints (High-Level)

### Authentication
- `POST /api/auth/login` - OAuth login
- `POST /api/auth/logout` - Logout
- `GET /api/auth/me` - Current user info

### Users
- `GET /api/users` - List users (can_manage_users)
- `POST /api/users` - Create user (can_manage_users)
- `GET /api/users/:id` - Get user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Roles
- `GET /api/roles` - List roles
- `POST /api/roles` - Create role (can_manage_roles)
- `PUT /api/roles/:id` - Update role
- `DELETE /api/roles/:id` - Delete role (prevent if is_system_role)

### Clients
- `GET /api/clients` - List clients
- `POST /api/clients` - Create client (can_create_clients)
- `GET /api/clients/:id` - Get client
- `PUT /api/clients/:id` - Update client (can_edit_clients)
- `DELETE /api/clients/:id` - Delete client (can_delete_clients)

### Client Notes
- `GET /api/clients/:id/notes` - List client notes (can_view_client_notes)
- `POST /api/clients/:id/notes` - Create note (can_create_client_notes)
- `GET /api/notes/:id` - Get note (updates last_accessed metadata)
- `PUT /api/notes/:id` - Update note (can_edit_client_notes)
- `DELETE /api/notes/:id` - Delete note (can_delete_client_notes)

### Invoices
- `GET /api/invoices` - List invoices
- `POST /api/invoices` - Create invoice (can_create_invoices)
- `GET /api/invoices/:id` - Get invoice
- `GET /api/invoices/:id/pdf` - Download PDF
- `GET /api/invoices/:id/preview` - Web preview with "Pay Now" button
- `PUT /api/invoices/:id` - Update invoice (can_edit_invoices)
- `DELETE /api/invoices/:id` - Delete invoice (can_delete_invoices)
- `POST /api/invoices/:id/send` - Send invoice to client (can_send_invoices)

### Invoice Templates
- `GET /api/templates` - List templates
- `POST /api/templates` - Create template (can_create_invoices)
- `GET /api/templates/:id` - Get template
- `PUT /api/templates/:id` - Update template
- `DELETE /api/templates/:id` - Delete template

### Payments
- `POST /api/invoices/:id/pay` - Initiate payment (Stripe session)
- `GET /api/payments` - List payments (can_view_all_payments)
- `GET /api/payments/:id` - Get payment
- `POST /api/payments/:id/refund` - Issue refund (can_issue_refunds)

### Webhooks
- `POST /api/webhooks/stripe` - Stripe webhook endpoint

---

## Implementation Phases

### Phase 1: Foundation (MVP Core)
1. Database setup & migrations
2. User authentication (OAuth)
3. User/Role/Permission system with admin role
4. Basic CRUD for Users and Roles

### Phase 2: Client Management
1. Client CRUD operations
2. Client notes with metadata tracking
3. Encryption service placeholder (no-op functions)

### Phase 3: Invoice Generation
1. Invoice templates with {{field}} templating
2. Invoice CRUD operations
3. Line items management
4. PDF generation
5. Web preview page

### Phase 4: Payment Integration
1. Stripe integration setup
2. Payment Intent creation
3. "Pay Now" button on invoice preview
4. Webhook handling for payment confirmation
5. Payment status tracking

### Phase 5: Payment Management
1. Refund processing
2. Transaction history
3. Payment reporting

### Phase 6: Polish & Security
1. Implement actual encryption for notes
2. API rate limiting
3. Audit logging
4. Comprehensive error handling

### Phase 7: Advanced Features (Post-MVP)
1. LDAP integration
2. Invoice versioning/history
3. Recurring invoices
4. Dashboard & analytics
5. Email notifications

---

## Testing Strategy

- **Unit Tests**: Services and utilities
- **Integration Tests**: Repositories with test database
- **E2E Tests**: Full API flows
- **Security Tests**: Permission checks, encryption validation

---

## Security Considerations

1. **Authentication**: OAuth tokens, secure session management
2. **Authorization**: Granular permission checks on every endpoint
3. **Encryption**: Server-managed keys with key rotation support
4. **SQL Injection**: Parameterized queries in repositories
5. **XSS**: Input sanitization in validators
6. **CSRF**: CSRF tokens for state-changing operations
7. **Stripe Webhooks**: Signature verification
8. **Rate Limiting**: Prevent abuse
9. **Audit Trail**: Log sensitive operations

---

## Next Steps

Ready to start implementation? Suggested order:
1. Set up project structure and dependencies
2. Configure PostgreSQL connection
3. Create database migrations
4. Build auth system foundation
5. Implement user/role management
6. Continue through phases...

Let me know when you're ready to begin coding!
