# VIGNO — Transactional Email System

**Status:** V1 architecture specified; provider integration deferred  
**Purpose:** Define a provider-independent email subsystem now so a delivery provider can be connected later without redesigning authentication or account workflows.

## 1. V1 decision

VIGNO will have an application-owned transactional email module. The module owns email intent, templates, delivery state, retry policy, and audit-safe observability. A provider adapter is responsible only for transmitting a rendered message and returning a provider message ID/result.

The initial implementation may use a development-only mail sink that writes rendered messages to local development output. Production must not pretend that an email was sent when no provider is configured.

Provider integration is deferred. Do not couple domain logic to Brevo, Resend, Cloudflare Email Service, SMTP, or a provider SDK.

## 2. V1 email use cases

Required message types:
- `verify_email`
- `password_reset`
- `security_notice` (optional for initial release; architecture supports it)

Future message types such as newsletters, marketing campaigns, product announcements, and purchase receipts are out of V1 scope. Marketing consent and unsubscribe handling must be designed separately before marketing email is introduced.

## 3. Module architecture

```mermaid
flowchart TD
    A[Auth / Account use case] --> B[Email application service]
    B --> C[Template renderer]
    B --> D[(Email outbox)]
    D --> E[Queue dispatcher]
    E --> F[Email delivery worker]
    F --> G[Email provider interface]
    G --> H[Provider adapter: future]
    G --> I[Development mail sink]
    F --> J[(Delivery attempts / status)]
    K[Provider webhook: future] --> J
```

Domain services request an email by calling the application service. They do not call a vendor SDK directly. The outbox persists the message intent before asynchronous delivery. A queue worker performs delivery and records the result.

## 4. Provider interface

Define a small interface equivalent to:

```ts
type TransactionalEmail = {
  to: string;
  from: string;
  subject: string;
  html: string;
  text: string;
  templateKey: string;
  correlationId: string;
};

type SendResult =
  | { status: "accepted"; providerMessageId?: string }
  | { status: "rejected"; retryable: boolean; safeErrorCode: string };

interface EmailProvider {
  send(message: TransactionalEmail): Promise<SendResult>;
}
```

The application layer depends only on `EmailProvider`. Provider adapters own API authentication, request formatting, response mapping, rate-limit handling, and provider-specific errors. Never expose provider credentials to the browser.

## 5. Outbox and delivery persistence

Use a durable PostgreSQL outbox table. Suggested fields:
- `id UUID`
- `message_type`
- `recipient_user_id` nullable
- `recipient_email`
- `template_key`
- `template_version`
- `locale`
- `payload_json` containing only non-secret template variables
- `status` (`queued`, `sending`, `accepted`, `retry_scheduled`, `failed`, `cancelled`)
- `attempt_count`
- `next_attempt_at`
- `provider_name` nullable
- `provider_message_id` nullable
- `safe_error_code` nullable
- `correlation_id`
- `created_at`, `updated_at`, `accepted_at`

Do not put raw verification tokens, password-reset tokens, passwords, session IDs, or full rendered secret-bearing URLs into logs or general-purpose outbox payloads. Generate the one-time token in the account/auth flow and pass it to the template renderer only at send time. Persist only a hash in the token table.

## 6. Verification token lifecycle

Use a dedicated verification token record:
- `id UUID`
- `user_id`
- `token_hash`
- `purpose` (`email_verification` or `password_reset`)
- `expires_at`
- `consumed_at`
- `created_at`
- `request_ip_hash` or safe abuse metadata only if needed

Requirements:
- Generate cryptographically secure random tokens.
- Store only a one-way hash of the token.
- Make tokens single-use.
- Enforce expiry.
- Compare hashes safely.
- Invalidate or supersede older active tokens when issuing a replacement according to the chosen policy.
- Rate-limit issuance and verification attempts.
- Never reveal whether an email address is registered in password-reset responses.
- Do not log the token or complete verification URL.

Suggested initial policy values should be environment-configurable and finalized with security review: verification token lifetime 24 hours; password reset token lifetime 30–60 minutes; resend cooldown 60 seconds; per-account and per-IP hourly limits. These are starting defaults, not immutable product promises.

## 7. Registration behavior while provider integration is deferred

The product must not claim that verification email has been sent unless a provider accepted it.

Environments:
- **Local development:** use a local mail sink or print a one-time development link only in non-production mode.
- **Staging:** allow a sandbox provider or mail sink; clearly show delivery state.
- **Production:** require a configured provider before enabling mandatory email verification and password-reset flows. If no provider is configured, either keep registration disabled or use an explicitly approved temporary policy that does not falsely mark accounts verified. Never silently bypass verification in production.

Guest catalog browsing and public reading remain available regardless of registration/email delivery status. Account features requiring a verified email remain gated until verification is complete.

## 8. Retry, idempotency, and delivery status

- Queue delivery asynchronously.
- Use an idempotency key derived from the outbox message ID.
- Retry transient provider failures with exponential backoff and jitter.
- Do not retry permanent invalid-recipient or policy errors indefinitely.
- Cap attempts and move exhausted messages to a failed state.
- Avoid duplicate verification messages for repeated clicks within the cooldown.
- A provider `accepted` response means accepted for processing, not guaranteed inbox delivery.
- If provider webhooks are later enabled, verify webhook signatures and process events idempotently.
- Track accepted, delivered, bounced, deferred, and complained states only when the provider supplies trustworthy events.

## 9. Templates and localization

Templates are application-owned, versioned, and localized. Required templates:
- Email verification.
- Password reset.
- Optional security notice.

Each template has plain-text and HTML variants, accessible layout, VIGNO branding, clear expiry information, and a safe destination URL. Never include sensitive profile or reading-history data in transactional emails.

## 10. Admin and operations visibility

V1 may show:
- Provider configured / not configured.
- Queue depth, if available.
- Queued, accepted, retrying, failed counts.
- Last successful delivery timestamp, only when measured.
- Safe failure reason and correlation ID.

Do not expose recipient secrets or full message contents in admin lists. Do not display a green/healthy status when the provider is not configured. Provider settings must be environment secrets, not editable plaintext fields in the admin UI.

## 11. Provider integration checklist for a later phase

1. Choose provider based on current free tier, regional availability, deliverability, support, and terms.
2. Verify the VIGNO sending domain.
3. Configure SPF, DKIM, and DMARC DNS records as instructed by the provider.
4. Store API credentials in Cloudflare Worker secrets.
5. Implement provider adapter and sandbox tests.
6. Connect the email queue consumer.
7. Configure signed webhooks if delivery/bounce events are supported.
8. Test Gmail, Outlook, and other recipient domains.
9. Verify suppression/bounce handling and sender reputation.
10. Enable production registration and password reset only after end-to-end verification.

## 12. Security and privacy

- Use HTTPS links with an allowlisted canonical VIGNO origin.
- Do not construct links from untrusted Host headers.
- Do not log tokens, credentials, or full secret-bearing URLs.
- Protect resend and reset endpoints with rate limits and generic responses.
- Keep provider API keys in server-side secrets.
- Keep message retention minimal and define deletion/retention policy.
- Do not send marketing email without a separate consent and unsubscribe design.
