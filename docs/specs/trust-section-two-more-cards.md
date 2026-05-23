# Trust Section — Add Two More Cards (Hallucination-Free)

## Context

`TrustSection.jsx` is a 3-column grid on `lg` screens but `trustCards` in `src/mocks/landingContent.js` currently has only **1 card** (`Legal Compliance`). The section looks under-populated and the layout breaks visual rhythm.

We need to add **2 more cards** that explain why chambers trust CLMS — and every claim must be grounded in features that already exist in the app. No invented statistics, no aspirational claims, no fake testimonials baked into metrics.

## Grounding Audit (what's actually real in the codebase)

From `src/mocks/landingContent.js` → `featureSets`:

- **JADE integration** — barrister.one-search.checks: "JADE integration"
- **AGLC format export** — barrister.citations.checks: "AGLC format export"
- **Authority lists with drag reorder** — barrister.citations.checks
- **Role-based permissions** — clerk.permissions.checks: "Role-based permissions"
- **Shared chambers workspace** — clerk.permissions.checks
- **Request/approval workflow + audit trail** — already captured by existing card 1

From `src/mocks/logoCloud`: JADE, Open Law, Victorian Reports, Pinpoint Press logos are present.

From `src/mocks/members.js`: real `role` values are `barrister` and `clerk` only — 2 distinct roles.

From `src/mocks/authorityLists.js`: 12 authority lists in mock data.

These are the only facts the new cards may claim.

## Existing Card (do not modify)

```js
{
  id: 'compliance',
  icon: 'solar:shield-check-linear',
  title: 'Legal Compliance',
  description: 'Full audit trail on every loan, return, and library update. Citation tracking meets professional standards. When compliance asks, you have the answer.',
  metricIcon: 'solar:transfer-horizontal-linear',
  metric: '23',
  metricLabel: 'Active Loans Tracked',
}
```

## New Cards to Add

Append the following two objects to the `trustCards` array in `src/mocks/landingContent.js`, in this order, after the existing `compliance` card.

### Card 2 — Australian Citation Standard

```js
{
  id: 'australian-standard',
  icon: 'solar:scale-balanced-linear',
  title: 'Built to Australian Standard',
  description:
    'Authority lists export in AGLC format and case law comes straight from JADE. Submissions match how Australian courts expect to read them — no reformatting before a hearing.',
  metricIcon: 'solar:document-text-linear',
  metric: 'AGLC',
  metricLabel: 'Citation Format Native',
}
```

**Grounded in:** `featureSets.barrister.citations.checks` ("AGLC format export"), `featureSets.barrister.one-search.checks` ("JADE integration"), `logoCloud` (JADE present).

### Card 3 — Role-Based Access

```js
{
  id: 'role-based',
  icon: 'solar:users-group-rounded-linear',
  title: 'Role-Based Access',
  description:
    'Barristers search, borrow, and build authority lists. Clerks manage inventory, members, and approvals. Each role sees only what it needs, enforced at every action.',
  metricIcon: 'solar:shield-user-linear',
  metric: '2',
  metricLabel: 'Roles, Cleanly Separated',
}
```

**Grounded in:** `featureSets.clerk.permissions.checks` ("Role-based permissions", "Shared chambers workspace"), `members.js` (only `barrister` and `clerk` roles exist).

## Constraints

- **Do not** invent statistics (no "99% uptime", no "saves 5 hours/week", no customer counts).
- **Do not** edit `TrustSection.jsx` — the component already renders any number of cards via `cards.map`.
- **Do not** touch any other section, story, or unrelated file.
- Icon names must be from the existing `solar:` Iconify set (same family already used in the file).
- Keep the existing `compliance` card unchanged and in position 1.

## Acceptance

- `trustCards` array in `src/mocks/landingContent.js` has exactly 3 entries: `compliance`, `australian-standard`, `role-based`, in that order.
- Each new card has all 7 keys: `id`, `icon`, `title`, `description`, `metricIcon`, `metric`, `metricLabel`.
- Storybook story `TrustSection.stories.jsx` still renders without changes (component API unchanged).
- Landing page renders 3 cards in a `lg:grid-cols-3` row.
- No other files modified.
