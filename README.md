# Who Asked for This?

A code review skill for catching product decisions hidden in implementation details.

> “Use the catalog filters on collection pages too.”

The catalog already supports filtering within a collection. The new page reuses its component, and the tests pass. One test checks that two controls are hidden.

```diff
+ <CatalogFilters collection={collection} hidden={['size', 'price']} />
```

> **Shoppers lose size and price filters when they open a collection.** `hidden` suppresses both controls. Pass the collection on its own so a shopper can still find a jacket in their size and price range.

A useful reviewer should also know when to say **“Fixed. Nothing else to change.”**

## Use it

This folder is the skill. Put it in your agent's skills directory as `who-asked-for-this/`, with [SKILL.md](SKILL.md) at the top level. You can also give an agent the file directly. It needs no scripts or external services.

Give the reviewer the original request and the code or diff. For a second review, include the earlier findings. In Codex, try one of these prompts.

> $who-asked-for-this Review my local changes. I asked to move the filters unchanged. What else did this patch decide?

> $who-asked-for-this They say offline saving is fixed. Check the original failure from the user's first tap through the next app launch.

> $who-asked-for-this Review the report and its CSV export for DRY. Would changing which invoices qualify require two edits? Should both paths follow the same rule?

The skill runs during review. It reports findings in your language and leaves the code alone unless you ask for edits.

[Read the review instructions](SKILL.md) · [Explore the review cases](references/cases.md)
