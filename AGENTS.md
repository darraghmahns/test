# test-app

<!-- lattice:standards -->
Standards: lattice-standards@0.7.0  (vendored in .lattice/)
Engagement posture: greenfield
Lattice stack: next-monorepo

Read the vendored standard before working here:

- .lattice/agent-safety.md - what an agent must never do to clear an error
- .lattice/agents-base.md - base engineering standard
- .lattice/security-baseline.md - non-negotiable security rules
- .lattice/ticket-workflow.md - branching, tickets, releases
- .lattice/working-agreement.md - posture, rituals, commit discipline, DoD
- .lattice/stack-baseline.md - Lattice stack rules (layout, RLS, env, migrations)
<!-- /lattice:standards -->

## Project context
<what this is, who the client is, current phase>

## Stack
Next.js monorepo on the Lattice stack (see .lattice/stack-baseline.md).

- `apps/web` - Next.js App Router, Tailwind, shadcn/ui
- `apps/api` - Next.js route handlers only
- Supabase for storage, RLS enforced via Clerk as a third-party JWT issuer
- Clerk for auth, Vercel for hosting

## Architecture pointers
<decisions already made; the why>

## Environment & ops
<env vars, deploy targets, migration rules>

Day-one setup and day-to-day operations: see `RUNBOOK.md`.
