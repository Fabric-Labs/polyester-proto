---
services:
  - swap.quickswap.v1.QuickSwapReferralService
kind: changed
breaking: true
wire_compatible: true
---

## What and why

Partner applications now carry the whole application form, so Polyester can
review each one.

- `EnrollReferralPartner`, the affiliate application, takes the applicant's
  `email` (required), `contact` (Telegram or Discord handles, optional) and
  `answers`: the form's other questions and answers, in the form's order, as
  `PartnerApplicationAnswer {label, value}` items. Changing a question needs
  no API change.
- New `SubmitPartnershipApplication` applies for a business partnership with
  `name`, `email`, `contact` and `answers`. It creates no referral partner and
  no referral code, and returns the new `PartnerApplication`.
- An account has one application, for one program. New error code
  `PARTNER_APPLICATION_EXISTS` (`ALREADY_EXISTS`) refuses a second one.

## How clients use it

Affiliate application, with a session token:

```http
POST https://<api-host>/swap.quickswap.v1.QuickSwapReferralService/EnrollReferralPartner
Content-Type: application/json

{
  "earningsSubaccountId": "6789012345678",
  "displayName": "Jane Doe",
  "email": "jane@example.com",
  "contact": "@jane_handle",
  "answers": [
    {"label": "Audience", "value": "X, YouTube"},
    {"label": "Size", "value": "1,000-10,000"}
  ]
}
```

Partnership application, with a session token:

```http
POST https://<api-host>/swap.quickswap.v1.QuickSwapReferralService/SubmitPartnershipApplication
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "contact": "@jane_handle",
  "answers": [
    {"label": "Company", "value": "Example Labs"},
    {"label": "Integrate", "value": "Embed QuickSwap in our wallet"}
  ]
}
```

The response is `{"application": {"kind": "APPLICATION_PARTNERSHIP", "name",
"email", "contact", "answers", "createdAt"}}`.

Limits: `email` is a valid address of at most 254 characters, `contact` at
most 128 characters, at most 20 answers, each `label` 1 to 100 characters and
`value` 1 to 2000 characters. Leading and trailing spaces are removed; a name,
email, label or value left blank is `INVALID_ARGUMENT`. Put several choices or
links in one answer, separated by commas or new lines.

Repeating either request with the same content returns the same partner or
application. Other content, or applying to the other program, fails with
`ALREADY_EXISTS`: `REFERRAL_PARTNER_EXISTS` for a different affiliate
application, `PARTNER_APPLICATION_EXISTS` otherwise. Both calls are rate
limited per account like enrolling.

## Migration

1. Send `email` with every `EnrollReferralPartner` request: a request without
   it now fails with `INVALID_ARGUMENT`.
2. Send the application form's other answers as `answers`, in the form's
   order, and the contact handles as `contact`.
3. Send partnership applications with `SubmitPartnershipApplication`, not
   `EnrollReferralPartner`.
4. Handle `PARTNER_APPLICATION_EXISTS` on both calls.
