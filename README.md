# Brand Capsule Specification v1.0

> Open standard for cryptographic merchant trust documents in agentic commerce.
> Compatible with IETF Web Bot Auth (RFC 9421).
> Maintained by RegisteredBrands.AI

---

## What is a Brand Capsule?

A Brand Capsule is a cryptographically signed identity document for a business entity. It answers the question every AI agent must ask before executing a payment:

**"Is this merchant who they claim to be, and should I pay them?"**

Brand Capsules are designed to be:
- **Self-hostable** — any merchant can publish one at `/.well-known/brand-capsule.json`
- **Verifiable** — signed using Ed25519 (RFC 9421)
- **Open** — this spec is MIT licensed
- **Interoperable** — compatible with Visa TAP, Mastercard Agent Pay, and IETF Web Bot Auth

---

## The Problem

AI agents are executing financial transactions autonomously. Payment networks like Visa TAP and Mastercard Agent Pay verify the agent identity — who is paying. No standard exists for verifying the merchant — who is being paid.

RegisteredBrands.AI is the trust infrastructure that fills this gap.

---

## Schema

```json
{
  "version": 1,
  "schemaUrl": "https://registeredbrands.ai/brand-capsule-schema.json",
  "capsuleId": "cap_xxxx",
  "domain": "example.com",
  "legalName": "Example Corporation",
  "entityType": "CORPORATION",
  "jurisdiction": "US-AZ",
  "verificationLevel": "STANDARD",
  "publicKey": "{ JWK format Ed25519 public key }",
  "attestations": [],
  "issuedAt": "2026-04-15T00:00:00Z",
  "issuer": {
    "name": "RegisteredBrands.AI",
    "domain": "registeredbrands.ai",
    "keyId": "rb-root-2026-01"
  }
}

