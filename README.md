# scroll-fade restyles the list's contents on every scroll step near an edge

A one-file page for a report to [shadcn-ui/ui](https://github.com/shadcn-ui/ui): a list of 2,000 rows with the `scroll-fade` utility of `shadcn` 4.24.1, and a checkbox that registers `--scroll-fade-block` with `inherits: false`.

Open https://nick-inkeep.github.io/shadcn-scroll-fade-restyle-repro/ or `index.html` in Chrome.

1. Record a Performance trace in DevTools while you scroll the first 96px of the list.
2. Select a "Recalculate style" event: it affects 2,001 elements, the list and its 2,000 rows.
3. Tick the checkbox and record again: it affects 1 element.

The line above the list shows the value of `--scroll-fade-block` on the first row. It changes while you scroll with the checkbox off, because the property is inherited.
