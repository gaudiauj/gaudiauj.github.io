# Diagram conventions

Use inline fenced `mermaid` blocks when a journey, trust boundary, state transition or dependency
is clearer visually. A trivial edit does not need a diagram. Keep the written explanation authoritative
and consistent with the picture.

- Context: user/system journey and visible outcome.
- Clarification: current versus proposed boundaries, with open points labeled M/D.
- Plan: step dependencies; IDs match step headings and the wave table.
- Data relationships: use the project’s actual domain entities and cardinalities; cite the data model.

Use short stable node IDs and quoted labels. Mark proposals and unknowns explicitly; avoid relying on
color alone. Keep secrets and private identifiers out of diagrams. Avoid separate HTML artifacts unless requested.

```mermaid
flowchart LR
  S1["1: Establish contracts"] --> S2["2: Implement behavior"]
  S2 --> S3["3: Verify acceptance criteria"]
```

Check that nodes, edges and adjacent text agree. Render with an existing available renderer when
possible; otherwise report static validation only. Do not install a rendering dependency just for a trivial diagram.
