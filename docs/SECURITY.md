# Security notes

This is a static website starter, not a security audit or certification.
1. Cloudflare HTTPS and HSTS.
2. No seed phrase/private key collection; trade links open StellarTerm.
3. No user-input forms or transaction signing in this site.
4. CSP, frame-ancestors none, nosniff and referrer policy.
5. No admin API or privileged server-side endpoint.
6. No third-party wallet SDK or remote API dependency.
7. Protect Cloudflare/Git access with MFA and review every deployment.

Verify issuer control, token issuance, supply, trustline settings, liquidity, legal disclosures and any bridge/trading integration independently.
