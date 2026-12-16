---
"@cloudflare/codemode": patch
---

Add `refAliases` and `paramDocs` options to `generateTypesFromJsonSchema` to declare large shared `$defs` once as named types and omit `@param` lines that repeat input property docs.
