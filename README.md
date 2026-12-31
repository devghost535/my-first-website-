# Global Number Hub — starter build

This is a starter web application for a legitimate business SMS inbox with private customer accounts and an administrator area.

## Included
- Responsive website and account sign-in / registration
- Server-side sessions and bcrypt password hashing
- Customer inbox API scoped to the signed-in customer
- Admin-only overview
- Helmet security headers and login rate limiting
- Environment-based administrator credentials

## Not yet live
This starter does not provision phone numbers, receive real SMS, or collect payments. You must connect an approved number/SMS provider and payment provider. Provider webhook signature verification and payment verification must be implemented before production. Virtual numbers may be rejected by Facebook or WhatsApp; this service is not for bypassing their verification rules.

## Setup
Requires Node.js 20+.
1. Copy `.env.example` to `.env`.
2. Set a random `SESSION_SECRET` (32+ characters), `ADMIN_EMAIL`, and `ADMIN_PASSWORD`.
3. Run `npm install` then `npm start`.
4. Open http://localhost:3000.

Never publish `.env`. For production, use HTTPS, a managed database, MFA, email verification, password reset, audit logs, privacy/terms/refund policies, and provider-specific webhook verification.
