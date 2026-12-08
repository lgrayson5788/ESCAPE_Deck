---
theme: default
colorSchema: light
title: ECS PAL — Slidev Basics
---

# ECS PAL Presentation
Basic Slidev functioning in a single `slide.md` file

Press **Space** or **Right Arrow** to advance.

<!--
Speaker notes go inside HTML comments at the bottom of any slide.
Open http://localhost:3030/presenter to view them.
-->

---

# 1. Click-by-Click Reveals (`v-clicks`)

Wrap any Markdown list in `<v-clicks>` to reveal items one click at a time:

<v-clicks>

- **Sparse Array:** Maps `Entity_Id` to dense index in $O(1)$
- **Dense Array:** Stores active entities contiguously (`1 .. Count`)
- **Swap-Remove:** Moves the last element into a deleted slot

</v-clicks>

---
layout: two-cols
---

# 2. Two-Column Layout

Use `layout: two-cols` in slide frontmatter and `::right::` to split columns.

- Clean Markdown syntax
- No custom CSS required
- Built-in grid alignment

::right::

### Target Summary

| Target | Flag | Status |
| :--- | :--- | :--- |
| Desktop | `-XTARGET=desktop` | PASS |
| Embedded | `-XTARGET=embedded` | PASS |

---

# 3. Step-Highlighted Code Blocks

Add `{line-ranges}` separated by `|` to step through code on each click:

```ada {1-2|4-5|7-9|all}
generic
   Max_Entities : Positive;
package ECS.Pools with SPARK_Mode => On is
   function Has (P : Pool; E : Entity_Id) return Boolean
     with Pre => Is_Valid (E, Max_Entities);

   procedure Detach (P : in out Pool; E : Entity_Id)
     with Pre  => Check_Invariant (P),
          Post => Check_Invariant (P) and then not Has (P, E);
end ECS.Pools;
```

---
layout: center
class: text-center
---

# 4. Built-In Mermaid Diagrams

```mermaid
flowchart LR
  Worlds[ECS.Worlds] --> Pools[ECS.Pools]
  Pools --> Desktop[Desktop PAL]
  Pools --> Embedded[Embedded PAL]
```

Press **`o`** anytime for slide overview, or **`d`** to draw on slides.
