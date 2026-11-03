# Polars Join Types

What each `how=` keeps, using the same two small frames. Tables are real output from Polars 1.44.2.

## The two sample frames

**left**

| k | l |
|---|---|
| 1 | a |
| 2 | b |
| 3 | c |

**right**

| k | r |
|---|---|
| 2 | x |
| 3 | y |
| 4 | z |

```python
left.join(right, on="k", how=...)
```

> [!info] Reading the diagrams
> Numbers are the values of `k`. A <span style="color:#0b8fb0">**filled blue area**</span> holds the rows that come out of the join. A **dashed circle** means the right frame is only checked — none of its columns are added.

---

## Match rows and add the right frame's columns

### `how="inner"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<path fill="#8aa0a8" fill-opacity="0.25" d="M100 34.53A48 48 0 1 0 100 109.47A48 48 0 0 1 100 34.53Z"/>
<path fill="#8aa0a8" fill-opacity="0.25" d="M100 34.53A48 48 0 1 1 100 109.47A48 48 0 0 0 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 0 1 100 109.47A48 48 0 0 1 100 34.53Z"/>
<circle cx="70" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<circle cx="130" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="56" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">left</text>
<text x="144" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">right</text>
<text x="52" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">1</text>
<text x="100" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">2 3</text>
<text x="148" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">4</text>
</svg>

Only keys found in both frames.

| k | l | r |
|---|---|---|
| 2 | b | x |
| 3 | c | y |

### `how="left"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<path fill="#0b8fb0" d="M100 34.53A48 48 0 1 0 100 109.47A48 48 0 0 1 100 34.53Z"/>
<path fill="#8aa0a8" fill-opacity="0.25" d="M100 34.53A48 48 0 1 1 100 109.47A48 48 0 0 0 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 0 1 100 109.47A48 48 0 0 1 100 34.53Z"/>
<circle cx="70" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<circle cx="130" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="56" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">left</text>
<text x="144" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">right</text>
<text x="52" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">1</text>
<text x="100" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">2 3</text>
<text x="148" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">4</text>
</svg>

Every left row. No match gives nulls.

| k | l | r |
|---|---|---|
| 1 | a | <span style="color:#c27a1e">null</span> |
| 2 | b | x |
| 3 | c | y |

### `how="right"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<path fill="#8aa0a8" fill-opacity="0.25" d="M100 34.53A48 48 0 1 0 100 109.47A48 48 0 0 1 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 1 1 100 109.47A48 48 0 0 0 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 0 1 100 109.47A48 48 0 0 1 100 34.53Z"/>
<circle cx="70" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<circle cx="130" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="56" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">left</text>
<text x="144" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">right</text>
<text x="52" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">1</text>
<text x="100" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">2 3</text>
<text x="148" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">4</text>
</svg>

Every right row. Note that `k` moves after `l`.

| l | k | r |
|---|---|---|
| b | 2 | x |
| c | 3 | y |
| <span style="color:#c27a1e">null</span> | 4 | z |

### `how="full"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<path fill="#0b8fb0" d="M100 34.53A48 48 0 1 0 100 109.47A48 48 0 0 1 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 1 1 100 109.47A48 48 0 0 0 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 0 1 100 109.47A48 48 0 0 1 100 34.53Z"/>
<circle cx="70" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<circle cx="130" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="56" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">left</text>
<text x="144" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">right</text>
<text x="52" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">1</text>
<text x="100" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">2 3</text>
<text x="148" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">4</text>
</svg>

Every row of both. Keeps two key columns unless you pass `coalesce=True`.

| k | l | k_right | r |
|---|---|---|---|
| 1 | a | <span style="color:#c27a1e">null</span> | <span style="color:#c27a1e">null</span> |
| 2 | b | 2 | x |
| 3 | c | 3 | y |
| <span style="color:#c27a1e">null</span> | <span style="color:#c27a1e">null</span> | 4 | z |

---

## Filter the left frame, adding nothing

### `how="semi"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<path fill="#8aa0a8" fill-opacity="0.25" d="M100 34.53A48 48 0 1 0 100 109.47A48 48 0 0 1 100 34.53Z"/>
<path fill="#0b8fb0" d="M100 34.53A48 48 0 0 1 100 109.47A48 48 0 0 1 100 34.53Z"/>
<circle cx="70" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<circle cx="130" cy="72" r="48" fill="none" stroke="#7a8f97" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="56" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">left</text>
<text x="144" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">right</text>
<text x="52" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">1</text>
<text x="100" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">2 3</text>
<text x="148" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">4</text>
</svg>

Left rows that have a match. Used in `partition.py` to keep only UFs eligible for a list.

| k | l |
|---|---|
| 2 | b |
| 3 | c |

### `how="anti"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<path fill="#0b8fb0" d="M100 34.53A48 48 0 1 0 100 109.47A48 48 0 0 1 100 34.53Z"/>
<path fill="#8aa0a8" fill-opacity="0.25" d="M100 34.53A48 48 0 0 1 100 109.47A48 48 0 0 1 100 34.53Z"/>
<circle cx="70" cy="72" r="48" fill="none" stroke="currentColor" stroke-width="1.5"/>
<circle cx="130" cy="72" r="48" fill="none" stroke="#7a8f97" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="56" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">left</text>
<text x="144" y="14" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">right</text>
<text x="52" y="77" fill="#ffffff" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">1</text>
<text x="100" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">2 3</text>
<text x="148" y="77" fill="#7a8f97" font-family="monospace" font-size="14" font-weight="600" text-anchor="middle">4</text>
</svg>

Left rows with no match. Used in `agrupations.py` to remove from coupons what is already in favorites.

| k | l |
|---|---|
| 1 | a |

---

## Every combination

### `how="cross"`

<svg width="230" viewBox="0 0 200 134" xmlns="http://www.w3.org/2000/svg">
<text x="58" y="24" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">2</text>
<text x="108" y="24" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">3</text>
<text x="158" y="24" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">4</text>
<text x="18" y="53" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">1</text>
<text x="18" y="89" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">2</text>
<text x="18" y="125" fill="#7a8f97" font-family="monospace" font-size="11" font-weight="600" text-anchor="middle">3</text>
<circle cx="58" cy="49" r="13" fill="#0b8fb0"/><circle cx="108" cy="49" r="13" fill="#0b8fb0"/><circle cx="158" cy="49" r="13" fill="#0b8fb0"/>
<circle cx="58" cy="85" r="13" fill="#0b8fb0"/><circle cx="108" cy="85" r="13" fill="#0b8fb0"/><circle cx="158" cy="85" r="13" fill="#0b8fb0"/>
<circle cx="58" cy="121" r="13" fill="#0b8fb0"/><circle cx="108" cy="121" r="13" fill="#0b8fb0"/><circle cx="158" cy="121" r="13" fill="#0b8fb0"/>
</svg>

No key, so no `on=`. Each left row pairs with each right row: rows are the left keys, columns the right keys, 3 × 3 = 9 rows. The generic filler uses it to pair each UF with the article pool.

---

## What the circles don't show

> [!warning] Gotchas
> - A key repeated in the right frame **multiplies rows** in `inner`, `left`, `right` and `full`. `semi` and `anti` never add rows, however many matches there are.
> - By default a **null key matches nothing**, not even another null. So `semi` drops left rows with a null key, and `anti` keeps them.

> [!tip] Beyond `how=`
> - `join_asof` takes the nearest key.
> - `join_where` joins on conditions such as `a < b`.