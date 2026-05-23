# Spec: Drop redundant "Borrowed" pill in BookCard action row

## Problem
On the barrister Library page, a book the user has currently borrowed shows two visual "Borrowed" indicators:
1. The status badge in the card header (top-left, `bg-info/10 text-info` chip).
2. A second `Borrowed` pill in the action-row slot at the bottom-left of the card.

The bottom pill is redundant — it duplicates the header badge and crowds the action area. The only meaningful action on a borrowed card is `+ List` (add to a list).

## Goal
When a card is in the `alreadyBorrowed` state, hide the bottom `Borrowed` pill entirely and let `+ List` span the full action-row width.

## Scope
File: `clms-app/src/components/molecules/BookCard.jsx`

Two `alreadyBorrowed` branches in the action row both render the redundant pill — both must be updated:

- **Lines ~363–369** — the `onLoan && !returnRequested && alreadyBorrowed` branch (the user-borrowed case visible in the screenshot).
- **Lines ~399–405** — the `!onLoan && !pendingLoan && alreadyBorrowed` fallback branch.

Both currently render:
```jsx
<div className="flex w-full items-center">
  <span className="inline-flex items-center gap-1 rounded-md bg-info/10 px-2 py-0.5 text-xs font-medium text-info">
    <Icon name="solar:check-circle-linear" size={12} />
    Borrowed
  </span>
</div>
```

## Required behavior
For both branches above, when `alreadyBorrowed` is true:

1. Do **not** render the left action slot at all (no empty `<div>` placeholder — drop the wrapping `<div className="flex-1 basis-0 min-w-0">…</div>` for that branch only).
2. The `+ List` button on the right (rendered by the `onAddToList && (...)` block at line ~418) should expand to full card width.

The cleanest way to achieve full width without breaking the other branches:
- Keep the existing flex container as-is for non-`alreadyBorrowed` states.
- For the `alreadyBorrowed` branches, return `null` from the left slot **and** ensure the `+ List` slot fills the row. Because the right slot uses `flex-1 basis-0 min-w-0`, simply omitting the left slot will leave it as half-width. To make it full-width, the implementation should either:
  - Conditionally render the left `<div className="flex-1 basis-0 min-w-0">` wrapper only when its content is non-null, **and** drop `flex-1 basis-0` constraints on the `+ List` wrapper in the alreadyBorrowed case so it grows to fill, **or**
  - Wrap the entire bottom action area in a conditional: when `alreadyBorrowed && onAddToList`, render a single full-width `+ List` button; otherwise render the existing two-slot flex row unchanged.

The second approach (single conditional at the top of the action row for the `alreadyBorrowed` case) is preferred — it's the smallest diff and avoids fragile className gymnastics on the existing slots.

## Acceptance
- On `/app` Library page (barrister role), a card representing a book the current user has borrowed shows:
  - The `Borrowed` badge in the card header (unchanged).
  - The `📅 Due <date>` line (unchanged).
  - A single `+ List` button spanning the full width of the action row, with no `Borrowed` pill beside it.
- For all non-`alreadyBorrowed` states (Available, On Loan by someone else, Pending request, Recall requested, Return requested), the action-row layout is **unchanged**.
- No regressions in `BookCard.stories.jsx` rendering — alreadyBorrowed-related stories should reflect the new layout.
- No new console errors.

## Out of scope
- Changing the header `Borrowed` badge styling or position.
- Changing `+ List` button styling, copy, or behavior.
- Touching `LoanCard.jsx`, `BarristerLoansPage.jsx`, or any service-layer logic.
- Removing `alreadyBorrowed` prop or any of its other consumers.
