# Lucidity

**The family's reference control-surface renderer.** Lucidity turns a `SurfaceDescriptor` — a product's
machine-readable, self-describing control surface — into a live, **accessible** web UI, with *no
product-specific code*. A family product ships no UI of its own: it exposes a control plane and publishes a
descriptor, and Lucidity (one client among many) renders it.

Part of **SurfaceWorks**, the family's UI/rendering layer:

- It implements the control-widget vocabulary published in **Palette**.
- It maps controls to persona vocabulary via the role vocabulary in **Codex**.
- It consumes the **CommonTongue** `SurfaceDescriptor` contract (it depends on the contract; it does not
  define it).

Because Lucidity is *the reference* renderer — not the only possible one — the contract, Palette, and Codex
are all renderer-neutral; Lucidity privileges none of them.

**North Stars (in order):** Accessibility · Ease-of-use · Speed · Choice.

**Status:** design stage. The `SurfaceDescriptor` contract Lucidity renders is being finalized in
CommonTongue; no renderer code exists yet.
