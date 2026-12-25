# Vibe coding security checklist

A release review for people shipping web apps with Lovable, Bolt, v0, Replit and similar tools. Use it before your first launch, after a change to sign-in or payments, or when you move from a preview URL to production.

**[Build a checklist for your stack](https://sigil.mischiefstack.com/tools/vibe-coding-security-checklist/)** · [Release record](RELEASE-RECORD.md) · [Contributing](CONTRIBUTING.md)

You can complete this checklist offline. The optional interactive version saves progress in your browser. Its share links contain the stack choices only.

## How to use it

1. Pick one release. Write down the production hostname, deployment ID and owner in a private release record.
2. Review the eight essentials below, then use the rows that match your stack. Record **Reviewed**, **Open**, **Blocked** or **Not applicable** with a short reason.
3. Keep customer data, credentials and private report links out of public issues. If a review is blocked, give it an owner and a follow-up date.

A checked box means someone reviewed the item for this release. It does not certify the app or replace an independent review.

## Eight launch essentials

- [ ] **Deployment.** Match the production domain to the intended release. Record the build ID and the previous version you can roll back to.
- [ ] **Credentials.** Keep private keys in server-side configuration. If a private value was published, revoke it, replace it and redeploy. Removing the visible text alone is insufficient.
- [ ] **Published files.** Review the publish directory. Exclude local configuration, data exports, draft content and private uploads.
- [ ] **Customer data.** Document which records belong to an individual, which are shared with a team and which are public. Confirm the application enforces those decisions on the server.
- [ ] **Roles.** Identify who may issue refunds, invite members, export data and change billing. Keep permissions current when a member changes roles or leaves.
- [ ] **File access.** Separate public assets from private documents. Set file size limits, retention periods and deletion responsibilities.
- [ ] **Logs.** Use fictional data to review a sample error message. Keep passwords, authorization headers, session identifiers and payment details out of logs.
- [ ] **Release verification.** Record what changed, who reviewed it and which deployment they reviewed. Keep anything that could not be confirmed open.

## Choose your stack

| If you use | Review before release | Evidence to record privately |
| --- | --- | --- |
| Lovable | Confirm the published version includes the intended changes from the editor. | Publish time and release identifier |
| Bolt | Separate demo accounts and seed data from production setup. | Reviewed migration or change reference |
| v0 | Replace prototype account state and mock checkout flows with production behavior. | Review of the shipped screens |
| Replit | Distinguish workspace configuration from deployed settings. | Deployment name and configuration review date |
| Vercel | Separate production and preview resources. Confirm who can open previews. | Deployment ID and environment names |
| Supabase | Review row-level policies against your public, member and administrator access rules. | Policy review date and owner |
| Firebase | Review Firestore, Realtime Database and Storage rules separately for the intended project. | Rules version for each service in use |
| Stripe | Confirm the server grants access after verified payment and handles repeat notifications only once. | Sandbox review reference |
| AI features | Set spending limits and decide what data may be sent to the model. | Budget owner and approved data categories |

### Ready-made interactive versions

- [Lovable and Supabase](https://sigil.mischiefstack.com/tools/vibe-coding-security-checklist/#stack=lovable,supabase)
- [Vercel, Firebase and Stripe](https://sigil.mischiefstack.com/tools/vibe-coding-security-checklist/#stack=vercel,firebase,stripe)
- [Replit with AI features](https://sigil.mischiefstack.com/tools/vibe-coding-security-checklist/#stack=replit,ai)

## Example decision

A checkout fix is visible in a preview, but the production deployment still points to the previous build. Record **Open** for production. If the release owner cannot see the production deployment record, mark the review **Blocked**. Once the intended version is published and reviewed, record its ID and the review date.

## Who maintains this?

MischiefStack maintains this checklist and builds [Sigil](https://sigil.mischiefstack.com/). No Sigil account or subscription is needed. [How Sigil reports coverage](https://sigil.mischiefstack.com/about/#methodology) explains what a public page review can and cannot establish.

For private concerns, use the [contact form](https://sigil.mischiefstack.com/contact/) without including secrets or customer information.
