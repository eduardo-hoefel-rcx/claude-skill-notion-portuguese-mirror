---
name: notion-portuguese-mirror
description: >
  Maintain the Portuguese mirror of the bilingual Notion cybersecurity wiki.
  The wiki has two roots: "English" (Security pillars + Security products)
  and "Português" — a page-by-page translated mirror. Use this skill EVERY
  time any English concept, product, category, or hub page is created,
  edited, renamed, moved, or deleted: the same change must be applied to the
  Portuguese counterpart in the same session, translated to Brazilian
  Portuguese. Also trigger on explicit requests: "traduza a wiki", "espelhe
  em português", "sync the portuguese pages", "translate this page". Mirrors
  keep IDENTICAL structure, icons, heading emojis, colors, callouts, tables,
  and chip placement — only the text is translated; product names, vendor
  names, and acronyms stay in English; every page-mention chip must point to
  the Portuguese counterpart page, never into the English tree.
---

# Notion Portuguese Mirror

The wiki serves two audiences from two roots: **🇺🇸 English**
(3a30564fe05f80c08ddbc4a292f161e9) and **🇧🇷 Português**
(3a30564fe05f805ca216cfdce02490b5). The Portuguese tree is a faithful mirror:
same tree shape, same icons, same section order, same colors, same tables —
with all text in Brazilian Portuguese. A seller reading only Portuguese must
get exactly the experience of the English wiki, including navigation:
**every chip on a Portuguese page links the Portuguese counterpart**.

## The mapping file

`references/mapping.tsv` (columns: en_id, pt_id, en_title, pt_title) pairs
every English page with its Portuguese counterpart. It is the source of truth
for chip remapping. The persistent, up-to-date copy lives in the git repo
`C:\Users\RCX\projects\notion-portuguese-mirror\references\mapping.tsv` —
read it from there when available (the installed skill's bundled copy may be
stale). When you create a new mirrored page, append its row and commit the
repo. If a page is missing from the mapping, find its counterpart by fetching
the mirrored parent in the other tree and matching titles; add the row.

## Sync workflow (English page changed)

1. Identify what changed on the English page (new page, section edit, chip
   added, rename, move, delete).
2. Look up the Portuguese counterpart in the mapping.
   - New English page → create the counterpart under the mirrored parent
     (same icon, translated title), translate the full content, append to
     mapping, commit the repo.
   - Deleted/renamed/moved → do the same to the counterpart, update mapping.
3. Apply the equivalent edit, translated: for small edits use targeted
   `update_content` on the counterpart; for rewrites use `replace_content`
   with a full re-translation.
4. Remap every chip in the changed content to Portuguese counterpart URLs.
5. Verify (see checklist) and report both page URLs.

## Translation rules

- **Brazilian Portuguese**, plain language, same reader as the English wiki:
  a non-technical seller preparing for a meeting. Natural pt-BR phrasing
  beats literal translation — rewrite sentences, not words.
- **Never translate**: product names (FortiGate NGFW, Nessus, BloxOne...),
  vendor names, acronyms and their expansions' acronym form (SIEM, NGFW,
  ZTNA, DDI, CNAPP...), regulation names (LGPD, PCI-DSS, ISO 27001,
  BACEN/CMN 4.893, SOC 2), and technical terms the Brazilian market uses in
  English (firewall, phishing, ransomware, endpoint, appliance, cloud,
  backup, exploit, sandbox). When an acronym is expanded, give the English
  expansion plus a short pt-BR gloss on first use.
- **Translate everything else**, including page titles of concepts and
  categories ("Email Security" → "Segurança de E-mail"; acronym titles like
  SIEM, CASB, MFA stay). Product page titles never change.
- **Fixed heading glossary** (keep the emoji, keep the {color=} annotation):
  What Is It? → O Que É? · Concepts It Covers → Conceitos Cobertos ·
  Complexity Tier → Nível de Complexidade · What Does It Protect? → O Que
  Protege? · Real-World Scenario → Cenário Real · Incident Prevented →
  Incidente Evitado · Impact & Importance → Impacto & Importância · Buying
  Triggers → Gatilhos de Compra · Compliance Drivers → Motivadores de
  Compliance · Jargon Decoder → Decodificador de Jargões · Portfolio &
  Market → Portfólio & Mercado · Ecosystem → Ecossistema · Competitive
  Comparison → Comparativo Competitivo · Core coverage → Cobertura principal
  · Also appears in: → Também aparece em: · Works with: → Funciona com: ·
  Selling points to lead with: → Argumentos para abrir a conversa: ·
  Competitors to expect: → Concorrentes esperados: · Recommended lead: →
  Recomendação principal: · Direct fit: → Solução direta:
- **Ratings vocabulary**: Simple → Simples · Advanced → Avançado · Expert →
  Especialista · Every company → Toda empresa · Most companies → Maioria das
  empresas · Foundational → Fundamental · Nice-to-have → Desejável ·
  Flagship → Carro-chefe · Attach → Venda casada · Niche → Nicho.

## Formatting rules (identical to the English templates)

- Same icons (page icon, callout icons, heading emojis), same `{color=}`
  annotations on the same blocks, same bold patterns, same table shapes.
- One `{color=}` per block; standard pipe tables (no table wrapper) when
  writing; never a literal `|` inside a cell; escape `$$` as `\$\$`.
- Pages built with columns blocks (the Pilares de Segurança root map): edit
  ONLY by full `replace_content` rebuild, never partial inserts; fetch after
  to verify every column survived.
- Chips: `<mention-page url="..."/>` with the **Portuguese** counterpart URL
  from the mapping. If a chipped page has no counterpart yet, create the
  counterpart first (blank is acceptable) rather than linking the English
  tree.

## Verification checklist (after every mirrored change)

Fetch the Portuguese page and confirm: same number and order of sections as
the English page; tables render with the same rows; every chip resolves and
its target is inside the Português tree; no literal "{color=" text; no
English sentences left untranslated (product names and acronyms excepted).
Report both URLs and any deliberate deviations.
