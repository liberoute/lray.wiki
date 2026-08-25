# Architecture

**Canonical architecture law moved (2026-08-25 H3-B)** to the private Knowledge plane:

→ Holding checkout: `liberoute/products/lray/knowledge/01_Specs/01_Architecture.md`  
→ Remote: `yaseen-holding/liberoute/lray/knowledge` (PRIVATE)

This Wiki page is **supporting / onboarding only**. Do not maintain parallel architecture law here.

For end-user mental model:

```text
Browser → lray local proxy → [SNI: Google front] → Apps Script → Exit → Internet
```

See Knowledge specs for operator/agent detail. CODE `README.md` + `internal/*` win on runtime structure.
