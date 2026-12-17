---
theme: default
colorSchema: light
title: ESCAPE — An AdaCore ECS PAL
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
class: text-center
---

<div class="pt-10">
  <div class="inline-block px-4 py-1 mb-4 rounded-full bg-orange-100 text-orange-700 font-semibold text-sm tracking-wide">
    SWENG 480 · PRESENTATION 2
  </div>
  <h1 class="!text-6xl !font-extrabold tracking-tight text-slate-900">
    ESCAPE
  </h1>
  <p class="text-2xl text-slate-600 mt-2">
    An AdaCore <span class="text-orange-600 font-semibold">ECS</span> Platform Abstraction Layer
  </p>
  <p class="mt-8 text-lg text-slate-500 font-medium">
    Lara Grayson · Donovan Neel · Nicholas Frangedakis
  </p>
</div>

<!-- Replace with your AdaCore logo: <img src="./images/adacore-logo.png" class="h-10 mx-auto mt-8" /> -->

---
layout: two-cols
---

# Agenda & Team

<v-clicks>

- **01 · The Problem** — Why Ada needs an ECS
- **02 · Requirements** — 88 reqs & new use cases
- **03 · Architecture** — Clean core + sparse sets
- **04 · Behavior** — Updated UML diagrams
- **05 · Progress** — 35/35 tests & next steps

</v-clicks>

::right::

<div class="mt-10 space-y-4">
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-4">
    <div class="w-10 h-10 rounded-full bg-orange-200 flex items-center justify-center font-bold text-orange-800">LG</div>
    <div><strong>Lara Grayson</strong><div class="text-xs text-slate-500">Software Engineering</div></div>
  </div>
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-4">
    <div class="w-10 h-10 rounded-full bg-orange-200 flex items-center justify-center font-bold text-orange-800">DN</div>
    <div><strong>Donovan Neel</strong><div class="text-xs text-slate-500">Software Engineering</div></div>
  </div>
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-4">
    <div class="w-10 h-10 rounded-full bg-orange-200 flex items-center justify-center font-bold text-orange-800">NF</div>
    <div><strong>Nicholas Frangedakis</strong><div class="text-xs text-slate-500">Software Engineering</div></div>
  </div>
</div>

<!-- Optional: swap circles above for headshots in ./images/ -->

---
layout: two-cols
---

# Context: AdaCore & PAL

<div class="mt-6 space-y-6">
  <div class="p-4 rounded-xl border-l-4 border-slate-800 bg-slate-50">
    <h3 class="!mt-0 text-slate-900">AdaCore</h3>
    <p class="!my-1 text-slate-600">High-integrity toolchains for software that <strong>cannot crash</strong>.</p>
  </div>
  <div class="p-4 rounded-xl border-l-4 border-orange-500 bg-orange-50">
    <h3 class="!mt-0 text-slate-900">Ada / SPARK</h3>
    <p class="!my-1 text-slate-600">Mathematically prove zero bounds errors before you even run.</p>
  </div>
</div>

::right::

<div class="mt-12 text-center">
  <h3 class="text-slate-800 mb-6">One API, Two Worlds</h3>
  <div class="grid grid-cols-2 gap-4">
    <div class="p-5 rounded-xl bg-slate-100 border border-slate-300">
      <div class="text-2xl mb-2">🖥️</div>
      <div class="font-bold">Desktop</div>
      <div class="text-xs text-slate-500">Growable memory</div>
    </div>
    <div class="p-5 rounded-xl bg-orange-100 border border-orange-300">
      <div class="text-2xl mb-2">🔌</div>
      <div class="font-bold">Embedded</div>
      <div class="text-xs text-slate-600">Static · Zero-Heap</div>
    </div>
  </div>
</div>

---

# What Is an ECS?
### Picture 10,000 sparks in a video game.

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="p-6 rounded-xl bg-red-50 border border-red-200">
    <h3 class="!mt-0 text-red-700">Old Way (OOP)</h3>
    <ul class="text-slate-700">
      <li>Heavy inheritance trees</li>
      <li>Scattered pointers in RAM</li>
      <li>Slow cache misses</li>
    </ul>
  </div>
  <div class="p-6 rounded-xl bg-emerald-50 border border-emerald-200">
    <h3 class="!mt-0 text-emerald-700">ECS Way (Composition)</h3>
    <ul class="text-slate-700">
      <li><strong>Entity:</strong> Just an D (<code>#402</code>)</li>
      <li><strong>Component:</strong> Pure data (<code>Pos</code>, <code>Vel</code>)</li>
      <li><strong>System:</strong> One tight loop</li>
    </ul>
  </div>
</div>

<div class="mt-6 text-center text-sm text-slate-400 italic">
  <!-- Replace with: <img src="./images/oop-vs-ecs-particles.png" class="max-h-48 mx-auto rounded-lg" /> -->
  [ Image: OOP scattered pointers vs. ECS packed arrays ]
</div>

---
layout: center
class: text-center
---

# Why Build an *Ada* ECS?

<div class="grid grid-cols-3 gap-6 mt-10 text-left">
  <div class="p-5 rounded-xl bg-slate-50 border border-slate-200">
    <div class="text-orange-600 font-bold text-lg mb-2">No Heap</div>
    <div class="text-sm text-slate-600">EnTT &amp; Bevy allocate dynamically. <strong>ZFP forbids it.</strong></div>
  </div>
  <div class="p-5 rounded-xl bg-slate-50 border border-slate-200">
    <div class="text-orange-600 font-bold text-lg mb-2">No Exceptions</div>
    <div class="text-sm text-slate-600">Bare-metal runtimes need explicit status flags.</div>
  </div>
  <div class="p-5 rounded-xl bg-slate-50 border border-slate-200">
    <div class="text-orange-600 font-bold text-lg mb-2">Real-Time O(1)</div>
    <div class="text-sm text-slate-600">Predictable timing, no surprise reallocations.</div>
  </div>
</div>

<div class="mt-10 px-6 py-4 rounded-xl bg-slate-900 text-white text-lg font-medium inline-block">
  Speed of data-oriented design + Safety of <span class="text-orange-400">SPARK</span>
</div>

---

# Objectives & Impact

<div class="grid grid-cols-4 gap-4 mt-8 text-center">
  <div class="p-4 rounded-xl bg-orange-50 border border-orange-200">
    <div class="text-2xl font-extrabold text-orange-600">O(1)</div>
    <div class="text-sm font-semibold mt-1">Deterministic</div>
  </div>
  <div class="p-4 rounded-xl bg-orange-50 border border-orange-200">
    <div class="text-2xl font-extrabold text-orange-600">0 B</div>
    <div class="text-sm font-semibold mt-1">Heap Allocation</div>
  </div>
  <div class="p-4 rounded-xl bg-orange-50 border border-orange-200">
    <div class="text-2xl font-extrabold text-orange-600">SPARK</div>
    <div class="text-sm font-semibold mt-1">Formally Proven</div>
  </div>
  <div class="p-4 rounded-xl bg-orange-50 border border-orange-200">
    <div class="text-2xl font-extrabold text-orange-600">2×</div>
    <div class="text-sm font-semibold mt-1">Desktop &amp; ARM</div>
  </div>
</div>

<div class="grid grid-cols-3 gap-6 mt-10 text-sm">
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
    <strong class="text-slate-900">Individuals</strong>
    <div class="text-slate-600 mt-1">Ada hobbyists, indie devs, students</div>
  </div>
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
    <strong class="text-slate-900">Industry</strong>
    <div class="text-slate-600 mt-1">Robotics, game servers, real-time sims</div>
  </div>
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
    <strong class="text-slate-900">Society</strong>
    <div class="text-slate-600 mt-1">Safer flight &amp; infrastructure sims</div>
  </div>
</div>

---

# Requirements Trace Table (88 Total)

<div class="text-sm mt-6">

| User Req | Capability | System Reqs | Use Cases & Tests |
| :--- | :--- | :--- | :--- |
| **UF-A..C** | Entity Lifecycle | SF-A..C (11) | UC-1..3 · TC-001..007 |
| **UF-D..G** | Component Pools | SF-D..G (14) | UC-4..7 · TC-008..030 |
| **UF-H** | Bitmask Queries | SF-H-1..3 (3) | UC-8 · TC-013, 017..018 |
| **UF-I..K** | Command Buffer *(New)* | SF-I..K (10) | UC-9..11 · M3 |
| **UP-01..08** | $O(1)$, Cache & SPARK | SP-01..08 (18) | TC-006..035 · GNATprove |
| **UO/UE** | Generics, ZFP & CI | SO/SE (10) | Desktop & ZFP Builds |

</div>

<div class="mt-6 text-xs text-slate-500">
  <strong>+30 new requirements</strong> added to cover Milestones 2–5 (deferred commands &amp; queries).
</div>

---
layout: center
class: text-center
---

# Use Case Diagram

<div class="mt-6 p-10 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400">
  <!-- Replace with: <img src="./images/use-case.png" class="max-h-96 mx-auto" /> -->
  [ Paste Use Case Diagram PNG here — <code>./images/use-case.png</code> ]
</div>

<div class="mt-4 text-sm text-slate-600">
  <strong>4 new use cases added:</strong> Querying &amp; deferred command buffering (UC-8..11)
</div>

---

# Updates on Exploratory Studies

<div class="grid grid-cols-2 gap-6 mt-6">
  <ul class="space-y-3 text-base">
    <li><strong>Expression Functions:</strong> Implicit postconditions for GNATprove</li>
    <li><strong>Generational Handles:</strong> Safe slot reuse</li>
    <li><strong>Compile-Time DI:</strong> Tricky with SPARK, worth the tradeoff</li>
    <li><strong>EnTT &amp; Bevy:</strong> Studied cache layout, skipped the heap</li>
  </ul>

```ada
function Check_Invariant return Boolean is
  (Owners.Length (O) = Values.Length (V)
   and then
   (for all I in 1 .. Owners.Length (O) =>
      Sparse.Lookup (S, Owners.Item (O, I)) = I)
   and then
   (for all Idx in 1 .. W.Last_Slot =>
      Sparse.Lookup (S, Idx) <= Owners.Length (O)
      and then
      (if Sparse.Lookup (S, Idx) /= 0 then
         Owners.Item (O, Sparse.Lookup (S, Idx)) = Idx)));
```

</div>

---
layout: two-cols
---

# Architectural Design

<div class="mt-8 p-10 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-center text-sm">
  <!-- Replace with: <img src="./images/architecture.png" class="max-h-80 mx-auto" /> -->
  [ Paste Architecture Diagram PNG<br/><code>./images/architecture.png</code> ]
</div>

::right::

### Decisions

<div class="mt-6 space-y-3 text-sm">
  <div class="p-3 rounded-lg bg-emerald-50 border border-emerald-200">
    <strong>Ada Generics + Assemblies</strong><br/>One shared core, zero duplication
  </div>
  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200">
    <strong>✗ Separate Runtimes</strong><br/>Duplicates logic
  </div>
  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200">
    <strong>✗ Runtime Storage Selection</strong><br/>Breaks compile-time ZFP
  </div>
</div>

---

# Sparse Set in 10 Seconds

<div class="grid grid-cols-3 gap-4 mt-6 text-center">
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
    <div class="font-bold text-orange-600">Sparse (S)</div>
    <div class="text-xs text-slate-500 mt-1">Entity → Dense Slot</div>
  </div>
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
    <div class="font-bold text-orange-600">Owners (O)</div>
    <div class="text-xs text-slate-500 mt-1">Dense Slot → Entity</div>
  </div>
  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
    <div class="font-bold text-orange-600">Values (V)</div>
    <div class="text-xs text-slate-500 mt-1">Packed Data Array</div>
  </div>
</div>

<div class="mt-8 text-sm">

| Operation | Action | Complexity |
| :--- | :--- | :--- |
| **`Has(E)`** | Check `Alive(E)` &amp; `S(Idx) /= 0` | $O(1)$ |
| **`Get(E)`** | Read `V(S(Idx))` | $O(1)$ |
| **`Set(E, Val)`** | Append or overwrite in place | $O(1)$ |
| **`Unset(E)`** | **Swap-remove** tail into gap | $O(1)$ |

</div>

---

# Structural Design: Core Packages

<div class="grid grid-cols-3 gap-4 mt-6 text-center text-sm">
  <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
    <h3 class="!mt-0 text-orange-600">ECS.Worlds</h3>
    <div class="text-xs text-slate-600 mb-3">64-bit generational handles<br/>&amp; free-stack</div>
    <div class="p-6 border border-dashed border-slate-300 rounded text-xs text-slate-400">
      <code>./images/class-worlds.png</code>
    </div>
  </div>
  <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
    <h3 class="!mt-0 text-orange-600">ECS.Pools</h3>
    <div class="text-xs text-slate-600 mb-3">Sparse set per component<br/>Invariant: <code>S(O(i)) = i</code></div>
    <div class="p-6 border border-dashed border-slate-300 rounded text-xs text-slate-400">
      <code>./images/class-pools.png</code>
    </div>
  </div>
  <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
    <h3 class="!mt-0 text-orange-600">ECS.Queries</h3>
    <div class="text-xs text-slate-600 mb-3">Cursor + Signature mask<br/>Current scan: <code>O(Max)</code></div>
    <div class="p-6 border border-dashed border-slate-300 rounded text-xs text-slate-400">
      <code>./images/class-queries.png</code>
    </div>
  </div>
</div>

---
layout: two-cols
---

# UI Design: The Ada API

```ada
procedure Spawn_Enemy (X, Y, DX, DY : Float) is
  E : constant Entity := World.Create;
begin
  if E /= No_Entity then
    Positions.Set (E, (X, Y), Ok);
    if Ok then
      Velocities.Set (E, (DX, DY), Ok);
    end if;
  end if;
end Spawn_Enemy;
```

::right::

### Design Rationale

- **No Exceptions** → ZFP-safe
- **`No_Entity` &amp; `Ok` flags** → Caller handles failure
- **Preconditions** → Explicit contract (`Pre => Has(E)`)

---

# State Diagrams

<div class="grid grid-cols-2 gap-6 mt-6 text-center">
  <div>
    <h3 class="text-sm font-bold text-slate-700 mb-2">1. Entity Slot (<code>ECS.Worlds</code>)</h3>
    <div class="p-16 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <!-- Replace with: <img src="./images/state-entity.png" class="max-h-72 mx-auto" /> -->
      [ <code>./images/state-entity.png</code> ]
    </div>
  </div>
  <div>
    <h3 class="text-sm font-bold text-slate-700 mb-2">2. Pool Mapping (<code>ECS.Pools</code>)</h3>
    <div class="p-16 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <!-- Replace with: <img src="./images/state-pool.png" class="max-h-72 mx-auto" /> -->
      [ <code>./images/state-pool.png</code> ]
    </div>
  </div>
</div>

---

# Activity Diagrams: Pool Ops

<div class="grid grid-cols-2 gap-6 mt-6 text-center">
  <div>
    <h3 class="text-sm font-bold text-slate-700 mb-2">1. Attach / Update (<code>ECS.Pools.Set</code>)</h3>
    <div class="p-16 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <!-- Replace with: <img src="./images/activity-set.png" class="max-h-72 mx-auto" /> -->
      [ <code>./images/activity-set.png</code> ]
    </div>
  </div>
  <div>
    <h3 class="text-sm font-bold text-slate-700 mb-2">2. Swap-Remove (<code>ECS.Pools.Detach</code>)</h3>
    <div class="p-16 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <!-- Replace with: <img src="./images/activity-detach.png" class="max-h-72 mx-auto" /> -->
      [ <code>./images/activity-detach.png</code> ]
    </div>
  </div>
</div>

---
layout: center
class: text-center
---

# Activity Diagram: Query Traversal

<div class="mt-4 p-16 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-sm">
  <!-- Replace with: <img src="./images/activity-query.png" class="max-h-80 mx-auto" /> -->
  [ Paste Activity Diagram 3 PNG — <code>./images/activity-query.png</code> ]
</div>

<div class="mt-4 text-sm text-slate-500">
  Scans <code>1 .. Max_Used_Slot</code> today → smallest-pool traversal in <strong>Milestone 4</strong>
</div>

---

# Sequence Diagrams: Entity Lifecycle

<div class="grid grid-cols-3 gap-4 mt-8 text-center">
  <div>
    <div class="text-xs font-bold text-slate-700 mb-2">Create</div>
    <div class="p-12 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <code>./images/seq-create.png</code>
    </div>
  </div>
  <div>
    <div class="text-xs font-bold text-slate-700 mb-2">Alive</div>
    <div class="p-12 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <code>./images/seq-alive.png</code>
    </div>
  </div>
  <div>
    <div class="text-xs font-bold text-slate-700 mb-2">Destroy &amp; Cleanup</div>
    <div class="p-12 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <code>./images/seq-destroy.png</code>
    </div>
  </div>
</div>

---

# Sequence Diagrams: Pools & Queries

<div class="grid grid-cols-3 gap-4 mt-8 text-center">
  <div>
    <div class="text-xs font-bold text-slate-700 mb-2">Set</div>
    <div class="p-12 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <code>./images/seq-set.png</code>
    </div>
  </div>
  <div>
    <div class="text-xs font-bold text-slate-700 mb-2">Unset</div>
    <div class="p-12 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <code>./images/seq-unset.png</code>
    </div>
  </div>
  <div>
    <div class="text-xs font-bold text-slate-700 mb-2">Query &amp; Get</div>
    <div class="p-12 rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 text-slate-400 text-xs">
      <code>./images/seq-query.png</code>
    </div>
  </div>
</div>

---

# TDD Results: 35 / 35 Passing

<div class="text-sm mt-6">

| Suite | Stage | Cases | Scope | Status |
| :--- | :--- | :--- | :--- | :--- |
| **TS-01** | Unit | TC-001..007 | Spawn, recycling &amp; stale reject | **7/7** |
| **TS-02** | Unit | TC-008..016 | Pool `Set`/`Get` &amp; overwrite | **9/9** |
| **TS-03** | Integration | TC-017..019 | Query &amp; movement loop | **3/3** |
| **TS-04** | Integration | TC-020..030 | Swap-remove &amp; `Destroy` | **11/11** |
| **TS-05** | System | TC-031..032 | 40-entity churn invariants | **2/2** |
| **TS-06** | System | TC-033..035 | `World.Clear` reset | **3/3** |

</div>

---
layout: two-cols
---

# Progress

<div class="mt-8 space-y-6">
  <div>
    <div class="flex justify-between text-sm font-semibold mb-1">
      <span>Requirements Completed</span>
      <span class="text-orange-600">59.1% (52/88)</span>
    </div>
    <div class="w-full h-4 bg-slate-200 rounded-full overflow-hidden">
      <div class="h-full bg-orange-500" style="width: 59.1%"></div>
    </div>
  </div>
  <div>
    <div class="flex justify-between text-sm font-semibold mb-1">
      <span>System Implementation</span>
      <span class="text-slate-700">~25%</span>
    </div>
    <div class="w-full h-4 bg-slate-200 rounded-full overflow-hidden">
      <div class="h-full bg-slate-800" style="width: 25%"></div>
    </div>
  </div>
</div>

::right::

### Milestones 2–5

<div class="mt-6 space-y-2 text-sm">
  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200"><strong>M2:</strong> SPARK Silver Proofs</div>
  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200"><strong>M3:</strong> Deferred Command Buffer</div>
  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200"><strong>M4:</strong> Smallest-Pool Queries</div>
  <div class="p-3 rounded-lg bg-slate-50 border border-slate-200"><strong>M5:</strong> Archetypes &amp; ZFP Benchmarks</div>
</div>

---

# Challenges & Fixes

| Challenge | Fix |
| :--- | :--- |
| **Ada &amp; ZFP limits** | Solo drills · `Bounded_Sequences` &amp; `Ok` flags |
| **Alire / VS Code bugs** | CLI builds · GitHub Actions CI |
| **Timezones &amp; scope** | Locked weekly syncs · +30 M2–M5 reqs |
| **3-person team (+33% load)** | Split `ECS.Pools` 3 ways |

---

# Team Contributions

| Member | Hours | Key Contributions |
| :--- | :--- | :--- |
| **Donovan Neel** | 54.25 hrs | `Set`/`Unset`, demo app, UML, test suites |
| **Lara Grayson** | 51.75 hrs | `Get`/`Has`, 88 reqs, trace matrix, GNATprove |
| **Nick Frangedakis** | 41.83 hrs | `Detach`, demo controls, use cases, architecture |
| **Total** | **147.83 hrs** | **M1 Complete · 35/35 Pass** |

---
layout: center
class: text-center
---

<h1 class="!text-5xl font-extrabold text-slate-900">Live Demo &amp; Q&amp;A</h1>
<p class="text-slate-500 mt-4">Interactive controls · Desktop &amp; Embedded tests (35/35) · GNATprove</p>
<div class="mt-8 inline-block px-5 py-2 rounded-full bg-orange-100 text-orange-700 font-semibold">
  Questions?
</div>I
