# BURGER HOUSE — RBAC current state and safe extension plan

This note records the authorization behavior verified in the current branch. It does not grant permissions or replace server-side checks.

## Enforced roles and permissions currently present

- `super_admin`: only role accepted by the Sovereign administration handler and protected Sovereign routes.
- `owner`: allowed into the restaurant owner administration handler and owner studio.
- `branch_manager`: access to the branch operations workflow; catalog management is conditional.
- `cashier` and `kitchen_staff`: operational roles handled by the order workflow and role-specific order status transitions.
- `catalog_manage`: the only custom permission currently accepted by the Sovereign staff-update handler. It is valid only for `branch_manager`; all other roles are forced to an empty custom-permissions array.

## Important security boundaries

- The server resolves the actor from the Supabase authenticated session and authoritative `user_profiles`; it must not trust role, actor, or branch IDs from request payloads.
- Sovereign actions require a `super_admin` session.
- Owner actions are restricted by the owner handler; an owner cannot promote or edit another owner/super-admin as operational staff.
- Branch-manager catalog actions are restricted to the existing catalog action allowlist.
- Order status transitions must continue to use the domain engine's role-specific transition matrix.
- Every new permission must be enforced in the API handler and relevant server route guard, not merely hidden or shown in the UI.

## Recommended next permissions (not active yet)

These are proposed permission identifiers only. Do not assign them until their server-side action allowlists, route guards, audit events, tests, and staff assignment UI are implemented together:

1. `orders_view` — view branch orders without changing status.
2. `orders_update_status` — perform only the status transitions allowed for the role.
3. `orders_cancel` — cancel an order with a mandatory reason and audit entry.
4. `branch_catalog_manage` — edit availability and prices only for the assigned branch.
5. `promotions_manage` — create, schedule, pause, and expire promotions.
6. `branch_reports_view` — read reports limited to the assigned branch.
7. `staff_schedule_manage` — manage branch shifts, without granting account or role administration.
8. `refunds_approve` — approve refunds with a second-person/owner approval threshold.

## Implementation gate

For each new permission: define the exact actions, enforce it server-side, validate branch ownership from the authenticated profile, write an audit log, add positive and negative tests, then expose it in the Sovereign assignment interface. Never treat a client-side permission toggle as authorization.
