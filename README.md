# ProofPass V2 — full-stack starter

This is a deployable application starter, not a live hosted service. It adds Supabase authentication, role-based candidate/employer accounts, profile editing, challenge submissions, employer directory and a production-minded database schema with row-level security.

## Included
- Next.js App Router application
- Supabase email/password sign-up and sign-in
- Candidate and employer signup roles
- Candidate profile editor
- Three role-based practical challenges
- Private candidate submissions
- Employer view limited to discoverable profiles and reviewed/shared work samples
- SQL schema, trigger and RLS policies
- Environment-variable template

## What is not connected yet
- No Supabase project has been created for you.
- No production URL/domain or hosting has been configured.
- No payment processor is integrated. Payment provider choice and merchant onboarding must be confirmed before implementation.
- Reviewer/admin workflow is intentionally not exposed to ordinary browser clients; it needs a trusted server-side review route and controlled reviewer provisioning.
- No automated identity, credential or work verification is performed.
- No production legal/privacy documents, moderation tooling, abuse controls, backups or security audit are included.

## Setup

### 1. Create Supabase project
Create a project at https://supabase.com. In Project Settings → API, copy the Project URL and anon/public key.

### 2. Configure environment
Copy `.env.example` to `.env.local` and fill in:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_APP_URL`

Never put the service-role key in a `NEXT_PUBLIC_` variable or commit secrets to Git.

### 3. Create database
Open Supabase → SQL Editor. Run `supabase/schema.sql`.

### 4. Configure email authentication
In Supabase → Authentication → URL Configuration:
- Set Site URL to your eventual app URL.
- Add local callback URLs during development.
Configure SMTP before inviting real users so confirmation and recovery emails reliably deliver.

### 5. Run locally
Install Node.js 20+ then:
```bash
npm install
npm run dev
```
Open http://localhost:3000.

### 6. Deploy
Push the project to a private GitHub repository and deploy it on Vercel or another Next.js host. Add the same environment variables in the host dashboard. Configure Supabase Site URL and redirect allow-list for the production domain.

## Security notes before public launch
- Review and test every RLS policy with separate candidate and employer accounts.
- Add explicit candidate consent and profile visibility controls.
- Add a trusted reviewer role provisioned only by an administrator; never allow self-selection of reviewer/admin.
- Add audit logging for reviewer decisions and employer access.
- Add rate limits, abuse reporting, retention/deletion workflows and secure private file storage.
- Do not use automated scores as sole grounds for hiring decisions.
- The current signup role is constrained to candidate/employer in the signup action and SQL trigger. Admin/reviewer roles require controlled server-side provisioning.
- Employer directory currently depends on `is_discoverable = true`; candidates should be given a UI control for this before broad launch.

## Payment integration
Payment collection is deliberately not faked. Choose the merchant-of-record/payment provider after checking eligibility for your business country and target markets. Then implement server-created checkout sessions, signed webhook verification, subscription lifecycle handling, invoices/tax compliance and entitlement checks. Never trust a client-side “paid” flag.
