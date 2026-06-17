# KB Gateway Admin Console — UI/UX Design Specification

> **Deliverable:** `design.md` — the single, build-ready reference for high-fidelity mockups of the **External Knowledge Base Gateway** management console.
> **Product source of truth:** [`spec.md`](spec.md) · [`discovery.md`](discovery.md)
> **Audience:** front-end engineers (design-token import + mockups) and product designers.
> **Conventions:** `1rem = 16px`. All dimensions are concrete (`px` + `rem`). Every decision that differs by language is tagged **[ZH-EN universal]**, **[Chinese-first]**, or **[English-first]**. Chrome strings use `t('key')` placeholders (see §6.5); monospace data (`knowledge_id`, `score`, JSON) is never translated.

## Table of contents

1. [Design Overview](#1-design-overview)
2. [Global Style System](#2-global-style-system)
3. [Page-Level Element Structure](#3-page-level-element-structure)
4. [Component-Level Element Specifications](#4-component-level-element-specifications)
5. [Interaction & Motion Tone](#5-interaction--motion-tone)
6. [Language & Internationalisation Adaptation](#6-language--internationalisation-adaptation)
- [Appendix A — Design Tokens](#appendix-a--design-tokens)

---

## 1. Design Overview

### Product & positioning
**External Knowledge Base Gateway ("KB Gateway")** is a Go **retrieval plane**: one service that exposes a single uniform `retrieve()` contract over heterogeneous knowledge backends — Qdrant vector/hybrid, Neo4j knowledge graph, a multimodal Qdrant collection, and live `live:http` / `live:mcp` / `live:openapi` connectors — and returns **normalized, scored text passages**. It routes a query across the backends of one or more logical `knowledge_id`s, fans out in parallel, normalizes scores to `[0,1]`, fuses, optionally reranks, and returns one ranked envelope with per-source `sources_status[]` and a `partial` flag. It **does not generate answers**.

This document locks the visual foundation for the **web Admin / Management Console** — the operator-facing control plane for that gateway. It is **not** the API and **not** an end-user consumer app. It is a B2B developer-infrastructure dashboard whose screens are saturated with tables of KBs/jobs/results, JSON envelopes, `score` / `took_ms` numbers, and `knowledge_id` / `doc_id` / `chunk_id` strings. Console surfaces: Dashboard/Home (fleet health), Knowledge Bases list + detail (a KB maps to many backends), connector/backend configuration forms, Ingestion Jobs list/detail, the signature **Retrieval Playground**, plus login/auth, tenant switching, and settings (rate limits, cache TTL).

### Target user groups
- **Platform / backend engineers** — register KBs, wire up `qdrant` / `neo4j` / `multimodal` / `live:*` backends, set per-backend `weight`, endpoint, embedding model.
- **AI/ML engineers & internal app developers** — exercise the Playground, tune `fusion` / `rerank` / `multi_query`, read fused envelopes and per-source scores.
- **Operators / SREs** — watch ingestion jobs (`queued`/`running`/`succeeded`/`failed`), source health (`ok`/`timeout`/`error`), caching, token-level rate limits, and tenancy.

These are long, focused, multi-hour sessions on dense data. The design optimizes for legibility and eye-comfort over personality.

### Locked style keywords
**minimal · high-signal · monospace-first · developer-grade · neutral-calm · status-legible · precise · trustworthy · low-strain · bilingual-by-construction**

The system recedes so the data carries the signal. Saturation is reserved for *meaning* (primary actions, active nav, selected rows, focus rings, and the four status hues). Everything else is a low-chroma, slightly cool neutral ramp tuned for 8-hour sessions. Monospace is a first-class typeface, not decoration, because IDs / JSON / scores / filter DSL are the actual content. Bilingual ZH/EN is a layout constraint solved at the type-scale and container level, never an afterthought. **[ZH-EN universal]**

### Mood board — reference description
- **Reference products:** the lived-in confidence of **GitHub / GitLab / Postman** (dense-but-calm tables, status semantics an engineer reads at a glance) crossed with the premium restraint of **Linear / Vercel / Stripe** (single-accent minimalism, crisp 1px borders, elevation reserved for true overlays), with the operational density of **Grafana / Kibana / Ant Design Pro** for the Dashboard and Jobs grids.
- **Colour mood:** a calm near-white canvas `--color-bg-app (#FAFAFA)` under bright white surfaces `--color-bg-surface (#FFFFFF)`, framed by hairline zinc borders `--color-border (#E4E4E7)`. A single decisive **indigo** `--color-primary (#4F46E5)` is the only chromatic "voice" in the chrome; the four status hues (green/amber/red/blue) appear only inside badges and dots. A teal **mono accent** `--color-mono-accent (#0B7285)` distinguishes printed numbers from clickable links. The Playground envelope viewer flips to a deep slate **dark code surface** `--color-bg-code (#0F172A)` — the one place the UI goes dark, signalling "this is raw machine output."
- **Texture:** flat, matte, no gradients or skeuomorphism. Depth is communicated by 1px borders and a tightly restrained shadow ladder, not by heavy fills or zebra noise. The dominant visual rhythm is the **monospace grid** — aligned columns of tabular-figure scores and `took_ms`, fixed-width IDs, and indented JSON.
- **Imagery:** essentially none. This is a data console — "imagery" is the data itself: status dots, score-heat bars (`--color-score-heat-*`), backend-type chips (`qdrant` / `neo4j` / `multimodal` / `live:*`), and the JSON tree. Iconography is line-based, 1.5px stroke, 16px/20px on an 8px grid — geometric and neutral, never illustrative.
- **Bilingual feel:** a label like `知识库 Knowledge Bases` or a cell like `向量库 qdrant · score 0.83` must read as one coherent line — Latin from Inter, Han from PingFang SC, numbers in tabular mono — with no jarring baseline or weight shift. **[ZH-EN universal]**

---

## 2. Global Style System

### 2.1 Colour System

#### Primary — indigo (the one chrome voice)
Indigo reads as technical and trustworthy without the alarm-association of red or the over-familiarity of plain blue, and it survives next to the four status hues without muddying them.

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#4F46E5` | Primary buttons, active nav item, selected-row left rail, focused-tab underline, key links, the **"Run retrieve"** CTA in the Playground. White text on this fill = **7.0:1** (AAA). |
| `--color-primary-hover` | `#4338CA` | Hover state of primary buttons/links. |
| `--color-primary-active` | `#3730A3` | Pressed/active state. |
| `--color-primary-subtle` | `#EEF2FF` | Selected-row background, active-nav background, primary-tinted callouts. `--color-primary-active (#3730A3)` text on it is AA-safe. |
| `--color-primary-border` | `#C7CBF8` | Subtle primary-tinted dividers and tinted-surface outlines. |
| `--color-on-primary` | `#FFFFFF` | Text/icons on any primary or solid-status fill. |

#### Status / semantic accents
Each accent ships **solid** (icon/dot/fill) + **subtle tint** (badge background) + **text-on-tint** (AA-legible badge label), so an SRE triages `sources_status[]` at a glance and never relies on colour alone.

| Role | Solid | Tint | Text-on-tint | When used |
|------|-------|------|--------------|-----------|
| **Success** | `--color-success (#16A34A)` | `--color-success-subtle (#F0FDF4)` | `--color-success-text (#15803D)` — 5.3:1 on tint (AA) | job `succeeded`, source `status:"ok"`, KB healthy. |
| **Warning** | `--color-warning (#D97706)` | `--color-warning-subtle (#FFFBEB)` | `--color-warning-text (#B45309)` — 4.8:1 on tint (AA) | `partial:true`, `status:"timeout"`, degraded source, rate-limit near cap. Amber-600 (not yellow) so text reaches AA. |
| **Error** | `--color-error (#DC2626)` | `--color-error-subtle (#FEF2F2)` | `--color-error-text (#B91C1C)` — 5.9:1 on tint (AA) | job `failed`, source `status:"error"`, auth/validation failure, destructive actions. |
| **Info** | `--color-info (#2563EB)` | `--color-info-subtle (#EFF6FF)` | `--color-info-text (#1D4ED8)` — 5.6:1 on tint (AA) | `queued`/`running`, the `partial:true` notice, `live:*` connector hints, "rerank applied" tag. Blue-600 is held **distinct from indigo-600 primary** so "informational" never reads as "actionable". |
| **Idle/neutral** | `--color-idle (#64748B)` | `--color-idle-subtle (#F1F5F9)` | `--color-idle (#64748B)` on white | `queued` (pre-run), disabled, unknown/unset states. |

#### Neutrals — zinc-based, slightly cool, low-chroma (premium without going blue)
**Background tiers**
| Token | Value | Role |
|-------|-------|------|
| `--color-bg-app` | `#FAFAFA` | App canvas behind cards/tables. |
| `--color-bg-surface` | `#FFFFFF` | Cards, panels, table bodies, modals, inputs. |
| `--color-bg-subtle` | `#F4F4F5` | Table header row, zebra alt-rows, code-block / JSON-viewer (light) background, secondary-button rest, disabled inputs. |
| `--color-bg-muted` | `#E4E4E7` | Hover on subtle surfaces, well/inset fills. |
| `--color-bg-code` | `#0F172A` | **Dark** JSON/envelope/log viewer in the Playground — long monospace payloads on dark. Paired text `--color-code-fg (#E2E8F0)` = 12.9:1 (AAA). |

**Border tiers**
| Token | Value | Role |
|-------|-------|------|
| `--color-border-subtle` | `#F4F4F5` | Hairline inner row dividers in dense tables (barely-there). |
| `--color-border` | `#E4E4E7` | Default 1px card/table/input border. |
| `--color-border-strong` | `#D4D4D8` | Input hover, table outer frame, divider under sticky header, emphasized section separators. |

**Text tiers** (contrast stated on `--color-bg-surface (#FFFFFF)` unless noted)
| Token | Value | Contrast | Role |
|-------|-------|----------|------|
| `--color-text-primary` | `#18181B` | 16.1:1 (AAA) | Headings, table cell values, body. |
| `--color-text-secondary` | `#52525B` | 7.5:1 (AAA) | Labels, secondary metadata, table sub-text. |
| `--color-text-tertiary` | `#71717A` | 4.9:1 (AA) | Placeholder, muted captions, `took_ms` units, timestamps. |
| `--color-text-disabled` | `#A1A1AA` | 3.0:1 | Disabled controls only (non-essential/decorative). |
| `--color-on-primary` | `#FFFFFF` | — | Text on primary/solid-status fills. |
| `--color-text-link` | `#4F46E5` | = primary | Inline links; hover `--color-text-link-hover (#4338CA)`. |
| `--color-mono-accent` | `#0B7285` | 5.4:1 (AA) | Teal for monospace `score`/numeric emphasis in prose, so a clickable id (indigo) ≠ a printed number (teal). |
| `--color-mono-id` | `#3730A3` | indigo-800 | Tint for `knowledge_id`/`doc_id` mono chips in tables so IDs pop from prose. **[ZH-EN universal]** (IDs are never translated.) |
| `--color-code-fg` | `#E2E8F0` | 12.9:1 on `#0F172A` | Monospace text on the dark code surface. |

**Score-heat scale** (for result `score` 0→1 cells and fusion weights): `--color-score-heat-0 (#EEF2FF)` → `-1 (#C7D7FE)` → `-2 (#93B4FD)` → `-3 (#5B8DEF)` → `-4 (#4F46E5)`. Use as a left-edge bar or background tint at ≤16% alpha; the score **text** stays `--color-text-primary` for legibility. **[ZH-EN universal]**

**Focus** — `--color-focus-ring (#4F46E5)` rendered as a 2px ring + 2px white offset for keyboard nav (see shadow `--shadow-focus-ring`).

### 2.2 Typography

#### Font families
- **Chinese** `--font-family-zh`: `"PingFang SC", "Microsoft YaHei", "Noto Sans SC", "Source Han Sans SC", "Hiragino Sans GB", sans-serif`. PingFang SC on macOS, Microsoft YaHei on Windows, Noto Sans SC as the cross-platform/server-render fallback. **[Chinese-first]**
- **English** `--font-family-en`: `"Inter", "Inter var", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`. Inter for its tall x-height and tabular figures. **[English-first]**
- **Monospace** `--font-family-mono`: `"JetBrains Mono", "SF Mono", "Roboto Mono", "Cascadia Code", ui-monospace, Menlo, Consolas, "Noto Sans Mono CJK SC", monospace`. Used for **every** `knowledge_id` / `doc_id` / `chunk_id` / JSON payload / filter DSL / `score` / `took_ms`. Always `font-feature-settings: "tnum" 1, "zero" 1` (tabular + slashed zero) so `doc_4412#7` and `0.83` are unambiguous and score columns align. **[ZH-EN universal]**
- **Mixed-content default** `--font-family-base` (English-first → Chinese → system → sans-serif): `"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif`. Latin/numerals resolve from Inter; CJK falls through to PingFang SC, so `kb_hr_policies 人力资源政策` stays coherent on one line. This is the app's real default UI font. **[ZH-EN universal]**

**Why ZH is set larger:** Han characters carry more strokes per em and have no inter-word spaces, so ZH is set ~1px (0.0625rem) larger per step with looser line-height for stroke legibility; EN is set slightly tighter to exploit Inter's tall x-height and to absorb the ~40–60% greater horizontal length of English strings without forcing reflow.

#### Type scale — ZH vs EN separated (1rem = 16px)
| Tier | EN size | ZH size | EN line-height | ZH line-height | Weight | Usage | Tag |
|-------|---------|---------|----------------|----------------|--------|-------|-----|
| H1 | 1.75rem / 28px | 1.875rem / 30px | 1.30 (36.4px) | 1.45 (43.5px) | 600 | Page title — `检索 Playground` / `Retrieval Playground` | **[Chinese-first]** |
| H2 | 1.375rem / 22px | 1.5rem / 24px | 1.35 (29.7px) | 1.50 (36px) | 600 | Section header — `后端配置` / `Backend Configuration` | **[Chinese-first]** |
| H3 | 1.125rem / 18px | 1.1875rem / 19px | 1.40 (25.2px) | 1.55 (29.5px) | 600 | Card titles, form-group headers | **[Chinese-first]** |
| H4 | 1rem / 16px | 1.0625rem / 17px | 1.45 (23.2px) | 1.60 (27.2px) | 600 | Sub-card, table-group label | **[Chinese-first]** |
| H5 | 0.875rem / 14px | 0.9375rem / 15px | 1.45 (20.3px) | 1.60 (24px) | 600 | Minor heading / overline | **[ZH-EN universal]** (semantics shared, sizes differ) |
| H6 | 0.75rem / 12px | 0.8125rem / 13px | 1.50 (18px) | 1.60 (20.8px) | 600 · EN uppercase + 0.04em | Table column headers, eyebrow labels. **EN only** is uppercased + letter-spaced; ZH is never uppercased. | **[English-first]** (case treatment) |
| Body | 0.875rem / 14px | 0.9375rem / 15px | 1.55 (21.7px) | 1.70 (25.5px) | 400 | Default body, table cell text, form values | **[Chinese-first]** |
| Body L | 1rem / 16px | 1.0625rem / 17px | 1.60 (25.6px) | 1.75 (29.75px) | 400 | Lead paragraphs, modal body | **[Chinese-first]** |
| Small | 0.75rem / 12px | 0.8125rem / 13px | 1.50 (18px) | 1.65 (21.45px) | 400 | Captions, `took_ms`, helper text, badge labels | **[Chinese-first]** |
| Mono · inline | 0.8125rem / 13px | 0.8125rem / 13px | 1.55 (20.15px) | 1.55 | 400 | inline ids / `score` / JSON values; **drops to 0.75rem/12px in dense table cells** | **[ZH-EN universal]** |
| Mono · block | 0.8125rem / 13px | — | 1.60 (20.8px) | — | 400 | JSON envelope / filter-DSL / log viewer; **may step up to 0.875rem/14px** for the Playground envelope | **[ZH-EN universal]** |

> **Token mapping [ZH-EN universal]:** each text tier resolves to four tokens — `--font-size-en-<tier>` / `--font-size-zh-<tier>` and `--line-height-en-<tier>` / `--line-height-zh-<tier>` (e.g. `H1` → `--font-size-en-h1` `1.75rem`, `--font-size-zh-h1` `1.875rem`, `--line-height-en-h1` `1.30`, `--line-height-zh-h1` `1.45`). Mono tiers use a single locale-independent `--font-size-mono-*` with `--line-height-mono` / `--line-height-mono-block`.
>
> **Line-height bands [ZH-EN universal]:** the brief's `1.6–1.8` (ZH) / `1.4–1.6` (EN) targets govern **body and running text** (Body, Body L, Small, mixed — all in band). Display headings **H1–H3 intentionally run tighter** (ZH ≥ `1.45`, EN ≥ `1.30`) because large type needs less leading; this is a deliberate, documented deviation, not an error.

**Mono is sized identically in both locales** — ids/scores/JSON are Latin/ASCII tokens regardless of UI language; one rhythm keeps score columns aligned. Never scale mono by locale; only set tabular-nums. **[ZH-EN universal]**

**Mixed-line rule:** when a single line mixes ZH prose + inline EN/mono (e.g. `向量库 qdrant · score 0.83`), inherit the **ZH (looser) line-height** of the surrounding tier so CJK ascenders/descenders are never clipped; in dense table rows use a compromise **line-height 1.6** to keep rows short while CJK still breathes. **[Chinese-first]**

**Numeric cells:** all `score` / `took_ms` / count columns set `font-variant-numeric: tabular-nums` and right-align. **[ZH-EN universal]**

#### Font weights
| Token | Value | Notes |
|-------|-------|-------|
| `--font-weight-regular` | 400 | Body, table cells, JSON values. |
| `--font-weight-medium` | 500 | Table column headers, nav items, secondary emphasis. |
| `--font-weight-semibold` | 600 | H1–H6, primary button labels. **This is the heaviest weight used for CJK** — bold (700) hinting is unreliable across PingFang/YaHei at small sizes, so CJK headings cap at 600. **[Chinese-first]** |
| `--font-weight-bold` | 700 | **Latin-only** emphasis (e.g. a numeric KPI on the Dashboard in Inter). Do not apply to CJK runs. **[English-first]** |

### 2.3 Spacing & Grid

**Base unit: 8px (0.5rem).** Two half-steps (4px, 12px) exist for dense tables and badges; everything else is a multiple of 8px.

| Token | Value | Token | Value |
|-------|-------|-------|-------|
| `--spacing-0` | 0px | `--spacing-3` | 24px |
| `--spacing-0_5` | 4px | `--spacing-4` | 32px |
| `--spacing-1` | 8px | `--spacing-5` | 40px |
| `--spacing-1_5` | 12px | `--spacing-6` | 48px |
| `--spacing-2` | 16px | `--spacing-8` | 64px |
| `--spacing-2_5` | 20px | `--spacing-10` | 80px |

**Component padding & control sizing**
- Table cell padding: **8px** vertical (`--spacing-1`) × **12px** horizontal (`--spacing-1_5`); dense variant **6px** × **12px**.
- Row heights: default table row **44px**, dense table row **36px**, comfortable **52px**. A 1440px viewport shows ~18 KB rows / ~22 job rows without scrolling.
- Control heights: `--sizing-control-height-sm 28px` · `--sizing-control-height-md 36px` (default input/button) · `--sizing-control-height-lg 44px`.
- Card padding: **24px** (`--spacing-3`); compact card **16px** (`--spacing-2`).
- Sidebar nav item height **36px**; topbar height **56px**.

**Page & grid**
- Sidebar width **240px (15rem)**; collapsed **56px (3.5rem)**.
- Content max-width **1440px (90rem)**; page padding **32px** horizontal (`--layout-page-padding-x`) × **24px** vertical (`--layout-page-padding-y`).
- **12-column** fluid grid with **24px gutters** (`--spacing-3`); forms use a 6+6 or 8+4 split; the Playground uses an 8+4 split (query/controls left, results right) collapsing to single-column below 1024px.

**Reserve flexible space for EN length [English-first]:** English strings run **~40–60% longer** than their Chinese equivalents, so containers size to the EN string and let ZH sit shorter — never the reverse. Concrete rules:
- Buttons/badges/chips size by `min-width` + horizontal padding `--spacing-1_5 (12px)`, never a fixed width, so `运行` and `Run retrieve` share one component.
- Form-label columns reserve a **fixed 160px (10rem)** gutter so a long EN label (`Default embedding model`) wraps to two lines without shoving the field; ZH (`默认嵌入模型`) simply sits on one.
- Table column headers truncate with ellipsis + tooltip past their min-width rather than widening the table; numeric columns are fixed-width.
- Nav labels allow up to two lines at body size (`--font-size-en-body` `0.875rem` / `--font-size-zh-body` `0.9375rem`); the 240px sidebar is sized for the longest EN item, not the ZH one.

### 2.4 Border Radius & Shadows

**Radius** — soft enough to feel modern, tight enough to feel infra-grade.
| Token | Value | Applies to |
|-------|-------|-----------|
| `--radius-none` | 0px | Full-bleed table edges. |
| `--radius-sm` | 4px | Inner chips, tags. |
| `--radius-badge` | 4px | Status badges. |
| `--radius-button` | 6px | Buttons. |
| `--radius-input` | 6px | Inputs, selects. |
| `--radius-code` | 6px | Inline code / mono chips. |
| `--radius-card` | 8px | Cards, panels. |
| `--radius-code-block` | 8px | JSON/code viewer blocks. |
| `--radius-modal` | 12px | Modals, popovers. |
| `--radius-pill` | 9999px | Pills, toggles, avatars. |

**Shadows** — elevation is reserved for *true overlays*; resting cards lean on 1px borders, not shadow.
| Token | Value | Use |
|-------|-------|-----|
| `--shadow-none` | `none` | Default resting state of bordered cards/tables. |
| `--shadow-xs` | `0 1px 2px 0 rgba(24,24,27,0.04)` | Optional faint lift on a resting KPI card. |
| `--shadow-hover` | `0 1px 3px 0 rgba(24,24,27,0.08), 0 1px 2px -1px rgba(24,24,27,0.06)` | Row/card hover. |
| `--shadow-floating` | `0 8px 16px -4px rgba(24,24,27,0.10), 0 4px 8px -4px rgba(24,24,27,0.06), 0 0 0 1px rgba(24,24,27,0.04)` | Dropdowns, popovers, tooltips. |
| `--shadow-modal` | `0 24px 48px -12px rgba(24,24,27,0.18), 0 0 0 1px rgba(24,24,27,0.05)` | Dialog/drawer overlays. |
| `--shadow-focus-ring` | `0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5` | Keyboard focus (2px white offset + 2px indigo ring). |

**Motion** (subtle; honor `prefers-reduced-motion`): `--motion-duration-fast 120ms` (hover), `--motion-duration-base 180ms` (dropdowns/modals), `--motion-duration-slow 260ms` (route changes); `--motion-easing-standard cubic-bezier(0.2, 0, 0, 1)`, `--motion-easing-emphasized cubic-bezier(0.3, 0, 0, 1)`. **[ZH-EN universal]**

---

## 3. Page-Level Element Structure

This section specifies the layout skeleton for every primary console surface: **Home/Dashboard**, **Login**, **Knowledge-Base List**, **Knowledge-Base Detail**, **KB / Connector Create+Edit Form**, the signature **Retrieval Playground**, and **Ingestion Jobs (list + detail)**. Each page defines its layout approach, zone division with concrete `px`/`rem` sizes, key modules, an explicit dynamic-bilingual-text vs fixed-icon map, and an ASCII wireframe.

Throughout this section, font tokens follow the locked map: English body uses `--font-family-en ("Inter", …)`; Chinese body uses `--font-family-zh ("PingFang SC", …)`; all ids/scores/JSON/DSL use `--font-family-mono ("JetBrains Mono", …)` with `--font-feature-mono ("tnum" 1, "zero" 1)`.

### 3.0 Shared application shell (applies to every authenticated page)

All authenticated pages (everything except Login) sit inside one persistent shell. Defining it once avoids repetition; per-page sections below only describe the **content zone**.

**[ZH-EN universal]** Three-zone shell: a fixed left **sidebar**, a fixed **topbar**, and a scrollable **content** region. This frame is identical in both locales — only the strings inside it swap.

| Zone | Token | Value | Notes |
|------|-------|-------|-------|
| Sidebar width (expanded) | `--layout-sidebar-width` | `240px` / `15rem` | Holds primary nav. |
| Sidebar width (collapsed) | `--layout-sidebar-collapsed` | `56px` / `3.5rem` | Icon-only rail. |
| Topbar height | `--sizing-topbar-height` | `56px` / `3.5rem` | Sticky, `z-index: var(--zIndex-sticky-header)` = `100`. |
| Content max width | `--layout-content-max-width` | `1440px` / `90rem` | Centered when viewport is wider. |
| Page padding X | `--layout-page-padding-x` | `32px` / `2rem` | Left/right inset of content. |
| Page padding Y | `--layout-page-padding-y` | `24px` / `1.5rem` | Top/bottom inset of content. |
| Nav item height | `--sizing-nav-item-height` | `36px` / `2.25rem` | Per sidebar row. |
| Grid | `--layout-grid-columns` / `--layout-grid-gutter` | `12` cols / `24px` (`1.5rem`) gutter | Content grid. |

**Sidebar internals** (top → bottom). Each nav row is `36px` (`2.25rem`) tall with a `20px` (`1.25rem`) leading icon and a `12px` (`0.75rem`) gap to the label; the sidebar background is `--color-bg-surface (#FFFFFF)` with a `1px` `--color-border (#E4E4E7)` right edge:

- Brand lockup (top, height `56px` / `3.5rem` to align with the topbar baseline).
- Tenant switcher (a `--sizing-control-height-md (36px / 2.25rem)` control). **[ZH-EN universal]** Shows the current tenant id in `--font-family-mono` at `--font-size-mono-default (0.8125rem / 13px)` so `acme` / `acme_prod` render identically in both locales.
- Primary nav: Dashboard / Knowledge Bases / Ingestion Jobs / Playground / Settings. Active row uses `--color-primary-subtle (#EEF2FF)` fill with a `2px` (`--border-width-emphasis`) `--color-primary (#4F46E5)` left marker; label in `--color-primary (#4F46E5)`. Resting label is `--color-text-secondary (#52525B)`; hover fill `--color-bg-subtle (#F4F4F5)`.
- Spacer (flex), then Docs link + collapse toggle pinned to bottom.

**Topbar internals** (left → right): breadcrumb (dynamic text, `--color-text-secondary (#52525B)`), flexible spacer, global search (`280px` / `17.5rem` wide, `--sizing-control-height-md (36px)`, collapses to a `36px` icon button below `1024px` / `64rem`), language toggle `中 / EN`, notifications bell, user avatar menu. The topbar background is `--color-bg-surface (#FFFFFF)` with a `1px` `--color-border (#E4E4E7)` bottom edge.

**Dynamic-bilingual vs fixed-icon map (shell):**

- **Dynamic bilingual text:** nav labels, breadcrumb, tenant display name, search placeholder, language-toggle label, user-menu items.
- **Fixed icons (locale-invariant):** the `20px` (`1.25rem`) nav glyphs (dashboard grid, database, jobs/queue, play-triangle for Playground, gear), bell, collapse chevron, avatar. **[English-first]** Because EN strings run 40–60% longer than ZH, nav labels are allotted up to `184px` (`11.5rem`) of width (`240px` sidebar − `12px` lead pad − `20px` icon − `12px` gap − `12px` trail pad); a label that still overflows truncates with ellipsis plus a `title` tooltip rather than wrapping. Sizing to the longer EN label means a ZH↔EN toggle never reflows the rail.

Example nav labels: `仪表盘` / `Dashboard`, `知识库` / `Knowledge Bases`, `摄取任务` / `Ingestion Jobs`, `检索调试台` / `Playground`, `设置` / `Settings`.

```
+----------------------------------------------------------------------------------+
| SIDEBAR 240px | TOPBAR  height 56px                                              |
| (15rem)       +------------------------------------------------------------------+
|  [B] Brand    | Breadcrumb            [ search 280px ] [中/EN] [bell] [avatar]   |
|  --------------------------------------------------------------------------------|
|  [#] tenant v |                                                                  |
|               |   CONTENT ZONE                                                   |
|  [#] Dashboard|   max-width 1440px (90rem), centered                            |
|  [#] Knowl.   |   padding 32px x / 24px y                                        |
|  [#] Jobs     |   12-col grid, 24px gutter                                       |
|  [>] Playground                                                                  |
|  [#] Settings |                                                                  |
|               |                                                                  |
|  (spacer)     |                                                                  |
|  [?] Docs     |                                                                  |
|  [<] collapse |                                                                  |
+----------------------------------------------------------------------------------+
```

---

### 3.1 Home / Dashboard

**Purpose:** fleet health at a glance — KB count, ingestion job queue, source/backend status, token & cost usage.

**Layout approach:** **[ZH-EN universal]** top-to-bottom stacked sections inside the shell content zone: a responsive **stat-card row** on top, then a two-column split (8 / 4 of the 12-col grid) for activity vs. status, then a full-width usage strip.

**Zone division (content zone only):**

| Region | Height / span | Contents |
|--------|---------------|----------|
| Page header band | height `auto`, min `44px` / `2.75rem` | H1 page title + primary action button (`--sizing-control-height-md` = `36px` / `2.25rem`). |
| KPI stat-card row | 4 cards, each spans 3 cols; card height `116px` / `7.25rem`; `--sizing-card-padding` `24px` / `1.5rem`; gap = gutter `24px` / `1.5rem` | KB count, active jobs, degraded sources, today's token spend. |
| Main split | left card spans 8 cols, right spans 4 cols; gutter `24px` / `1.5rem` | Left: recent activity / job feed. Right: source-health list. |
| Usage strip | full 12-col width; card height `220px` / `13.75rem` | Token/cost sparkline over time. |

**Key modules & function:**

- **KPI cards** — each shows a label, a big mono number, and a trend delta. The KPI figure is rendered at `--font-size-en-h1` `1.75rem` (`28px`) with `--font-family-mono` and `font-feature-settings: var(--font-feature-mono)` for `tnum` alignment; the label below sits in body type. Status-tinted: the degraded-sources card uses `--color-error-subtle (#FEF2F2)` background with `--color-error-text (#B91C1C)` figure when count > 0, else `--color-idle-subtle (#F1F5F9)` background with `--color-text-primary (#18181B)` figure. Card surface `--color-bg-surface (#FFFFFF)`, radius `--radius-card (8px)`, shadow `--shadow-xs (0 1px 2px 0 rgba(24,24,27,0.04))`.
- **Recent activity feed** — rows of ingestion jobs / config changes; each row `--sizing-row-height-default` `44px` / `2.75rem`, with a status badge, mono `job_id`, and a relative timestamp.
- **Source-health list** — one row per backend across all KBs (`qdrant`/`neo4j`/`multimodal`/`live:*`), status dot + `took_ms` p95, mono backend type; row height `44px` / `2.75rem`.
- **Usage sparkline** — token spend (embedding + rerank) over 24h/7d, with a segmented toggle.

**Dynamic-bilingual vs fixed-icon map:**

- **Dynamic bilingual text:** H1 (`仪表盘` / `Dashboard`), card labels (`知识库总数` / `Knowledge bases`, `进行中任务` / `Active jobs`, `异常数据源` / `Degraded sources`, `今日 Token 消耗` / `Token spend today`), activity descriptions, segmented toggle labels (`24小时` / `24h`, `7天` / `7d`).
- **Fixed (locale-invariant):** status dots/badges, trend arrows (up/down), the mono figures themselves, `job_id`/`knowledge_id`/`backend` tokens, `took_ms` numbers, sparkline geometry.

**[Chinese-first]** The big KPI figure keeps the same `1.75rem` (`28px`) size in both locales, but the label beneath swaps font family and size: ZH labels use `--font-family-zh` at `--font-size-zh-h5` `0.9375rem` (`15px`) / line-height `--line-height-zh-h5` `1.60`, vs EN at `--font-family-en` `--font-size-en-h5` `0.875rem` (`14px`) / line-height `--line-height-en-h5` `1.45`, so the visual weight of the shorter ZH label is not undersized next to the figure.

```
+------------------------------------------------------------------+
| Dashboard / 仪表盘                            [ + New KB / 新建 ] |
+------------------------------------------------------------------+
| [ KBs        ] [ Active jobs ] [ Degraded   ] [ Token spend    ] |
| [   42       ] [    7        ] [   2  (!)    ] [  1.2M  +8%     ] |  each 3 cols
| 116px tall    | 116px tall    | error-subtle | idle-subtle      |
+----------------------------------------+-------------------------+
| Recent activity / 最近活动 (8 cols)    | Source health (4 cols)  |
|  o ok   job_7f2a  ingest  HR    41ms  |  o qdrant      ok  41ms |
|  ! part job_7f29  ingest  ...  500ms  |  ! neo4j   timeout 500ms|
|  o ok   cfg edit  kb_benefits  ...    |  o multimodal  ok  88ms |
|  44px rows                             |  o live:http   ok 120ms |
+----------------------------------------+-------------------------+
| Usage / 用量   [24h|7d]    full width, 220px tall                |
|   /\    /\/\                                                      |
|  /  \__/      token spend sparkline (tnum mono axis)             |
+------------------------------------------------------------------+
```

---

### 3.2 Login

**Purpose:** authenticate an operator/engineer and select the target workspace (tenant) for the session.

**Layout approach:** **[ZH-EN universal]** centered single card on `--color-bg-app (#FAFAFA)`; **no** shell (no sidebar/topbar). The card is horizontally and vertically centered in the viewport. The card leads with the brand mark + product name + tagline and a one-line context subtitle, then the field stack.

**Zone division:**

| Region | Value | Contents |
|--------|-------|----------|
| Card | width `400px` / `25rem`; padding `32px` / `2rem`; radius `--radius-modal` `12px`; surface `--color-bg-surface (#FFFFFF)`; shadow `--shadow-floating` | Whole form. |
| Brand block | height `64px` / `4rem`, centered | Logo mark + product name. |
| Field stack | each input `--sizing-control-height-lg` `44px` / `2.75rem`; `16px` (`1rem`) vertical gap | Email, password, and workspace selector. |
| Workspace selector | a `--sizing-control-height-lg` `44px` / `2.75rem` `<select>` | Dropdown of the tenants the account is authorized for; the session locks to the choice after login. |
| Submit | full-width button `44px` / `2.75rem` | Primary CTA. |
| Footer link row | height `36px` / `2.25rem` | Help link. |
| Language toggle | top-right of viewport, `--sizing-control-height-md (36px / 2.25rem)` control | `中 / EN`. |

**Key modules:** identity field (email or SSO entry), credential field, workspace selector (dropdown of the tenants the account is authorized for), primary submit, SSO/OIDC button, inline error banner (`--color-error-subtle (#FEF2F2)` bg, `1px` `--color-error (#DC2626)` border, `--color-error-text (#B91C1C)` text), and a small build/version stamp in `--font-family-mono` at `--font-size-mono-dense (0.75rem / 12px)` at the bottom, colored `--color-text-tertiary (#71717A)`.

**Dynamic-bilingual vs fixed-icon map:**

- **Dynamic bilingual text:** product name tagline, field labels (`邮箱` / `Email`, `密码` / `Password`, `工作空间` / `Workspace`), submit label (`登录` / `Sign in`), SSO button (`使用企业 SSO 登录` / `Sign in with SSO`), error messages, help link (`需要帮助?` / `Need help?`).
- **Fixed (locale-invariant):** logo mark, lock/eye-toggle icons inside fields, version stamp (`v1.4.0-rc2`).

**[English-first]** The SSO button label `Sign in with SSO` is the longest string here; size the button content area for `>= 240px` (`15rem`) so EN never wraps inside the `400px` (`25rem`) card; ZH `使用企业 SSO 登录` is comfortably shorter. Field labels render in their locale family: EN `--font-family-en` at `--font-size-en-body` `0.875rem` (`14px`); ZH `--font-family-zh` at `--font-size-zh-body` `0.9375rem` (`15px`).

```
                                              [中/EN]
        +------------------------------------------+
        |                  [ logo ]                |  64px brand
        |          KB Gateway Console              |
        |                                          |
        |  Email / 邮箱                            |
        |  [____________________________] 44px     |
        |                                          |
        |  Password / 密码              [eye]       |
        |  [____________________________] 44px     |
        |                                          |
        |  Workspace / 工作空间                    |
        |  [ acme_prod                 ▾] 44px     |
        |                                          |
        |  [        Sign in / 登录      ] 44px      |  primary
        |  ----------- or / 或 -----------         |
        |  [   Sign in with SSO / SSO   ] 44px      |
        |                                          |
        |  Need help? / 需要帮助?                  |
        +------------------------------------------+
          v1.4.0-rc2  (mono, text-tertiary)
        card width 400px (25rem), centered on #FAFAFA
```

**Tenant model note:** the workspace is operator-selected at login, but only among the tenants the account is authorized for; once signed in, the session is locked to that tenant and cross-tenant switching stays disabled. This does **not** change the backend tenancy invariant in `spec.md` (§ 2.1 "resolves tenant from auth context", § 9.1 mandatory non-overridable tenant filter) — the mandatory tenant partition filter still applies to every request.

---

### 3.3 Knowledge-Base List

**Purpose:** browse, search, and manage all KBs the tenant can see; entry point to detail and create.

**Layout approach:** **[ZH-EN universal]** top-to-bottom: header band → filter/toolbar row → dense data table → pagination footer. Full content-zone width up to `1440px` / `90rem`.

**Zone division:**

| Region | Value | Contents |
|--------|-------|----------|
| Header band | min-height `44px` / `2.75rem` | H1 + `[ + New KB ]` primary button (`--sizing-control-height-md` `36px` / `2.25rem`). |
| Toolbar row | height `52px` / `3.25rem`; `16px` / `1rem` vertical pad | Search input (`280px` / `17.5rem`), data-locus filter chips, backend-type filter, density toggle. |
| Table | rows `--sizing-row-height-default` `44px` / `2.75rem` (default) or `--sizing-row-height-dense` `36px` / `2.25rem` (dense toggle); header row `44px` / `2.75rem`; cell pad `--sizing-table-cell-pad-y (8px)` y / `--sizing-table-cell-pad-x (12px)` x | The KB grid. |
| Pagination footer | height `52px` / `3.25rem` | Row count + page controls. |

**Table columns (left → right):**

| Column | Width | Type |
|--------|-------|------|
| Display name | flex, min `200px` / `12.5rem` | dynamic text + mono `knowledge_id` sub-line |
| Backends | `220px` / `13.75rem` | row of mono type badges (`qdrant`,`neo4j`,`multimodal`,`live:http`) |
| Data locus | `120px` / `7.5rem` | badge: `ingested`/`live`/`hybrid` |
| Docs | `96px` / `6rem` | mono `tnum` count, right-aligned |
| Status | `120px` / `7.5rem` | health badge (ok / degraded) |
| Updated | `140px` / `8.75rem` | relative time |
| Actions | `56px` / `3.5rem` | overflow icon button |

**Key modules:** searchable/filterable table; per-row backend badge cluster (the signal that a KB spans multiple backends); row click → Detail; overflow menu (edit, ingest, delete). Table surface `--color-bg-surface (#FFFFFF)`; row separators `1px` `--color-border-subtle (#F4F4F5)`; header bottom border `1px` `--color-border (#E4E4E7)`; row hover `--color-bg-subtle (#F4F4F5)`.

**Dynamic-bilingual vs fixed-icon map:**

- **Dynamic bilingual text:** H1 (`知识库` / `Knowledge Bases`), button (`新建知识库` / `New KB`), column headers (`名称` / `Name`, `数据源` / `Backends`, `数据形态` / `Data locus`, `文档数` / `Docs`, `状态` / `Status`, `更新时间` / `Updated`), display names, filter chip labels, pagination text (`共 42 条` / `42 total`).
- **Fixed (locale-invariant):** mono `knowledge_id` (`kb_hr_policies`), backend-type badges (these are API enum values — never translated, always `--font-family-mono` at `--font-size-mono-dense` `0.75rem` / `12px`), doc counts, status dots, overflow icon, sort carets.

**[English-first]** Column header cells get min-width sized to the **EN** header (the longer of the pair) so toggling to ZH never reflows the table; e.g. the `Data locus` header reserves `120px` (`7.5rem`) even though `数据形态` needs only ~`72px` (`4.5rem`). Header text renders in the locale family: EN `--font-size-en-h6` `0.75rem` (`12px`) at `--letter-spacing-wide (0.04em)`; ZH `--font-size-zh-h6` `0.8125rem` (`13px`).

```
+------------------------------------------------------------------+
| Knowledge Bases / 知识库                       [ + New KB / 新建 ]|
+------------------------------------------------------------------+
| [ search 280px ] [hybrid][ingested][live] [type v] [# dense]     | 52px toolbar
+------------------------------------------------------------------+
| Name / 名称        | Backends      | Locus  | Docs |Status|Updated| 44px hdr
|--------------------+---------------+--------+------+------+-------|
| HR Policies        | qdrant neo4j  | hybrid | 4,412| o ok |2h ago |
|   kb_hr_policies   | multimodal    |        |      |      |   [..]|
|--------------------+---------------+--------+------+------+-------|
| Benefits           | qdrant        |ingested| 1,209| ! deg|1d ago |
|   kb_benefits      | live:http     |        |      |      |   [..]|
|--------------------+---------------+--------+------+------+-------|
| ...  44px rows (36px in dense mode)                              |
+------------------------------------------------------------------+
| 42 total / 共 42 条            [< 1 2 3 ... >]                    | 52px
+------------------------------------------------------------------+
```

---

### 3.4 Knowledge-Base Detail

**Purpose:** inspect one KB — its backend topology, weights, ingestion history, recent retrieval behavior — and jump to edit or playground.

**Layout approach:** **[ZH-EN universal]** top header band with title + actions, a **tab strip**, then a content area. Within the Overview tab, a two-column split: a wide left content column (8 cols) and a right **metadata rail** (4 cols).

**Zone division:**

| Region | Value | Contents |
|--------|-------|----------|
| Header band | min-height `64px` / `4rem` | Display name (H1) + mono `knowledge_id` + data-locus badge; right side `[ Edit ]` `[ Test in Playground ]` `[ Ingest ]` buttons (`--sizing-control-height-md` `36px` / `2.25rem`). |
| Tab strip | height `44px` / `2.75rem`; underline-active style, `2px` (`--border-width-emphasis`) accent in `--color-primary (#4F46E5)`, inactive label `--color-text-secondary (#52525B)` | Overview · Backends · Jobs · Settings. |
| Left content | 8 cols | Backend cards / job timeline. |
| Right rail | 4 cols, card `--sizing-card-padding-compact` `16px` / `1rem` | Metadata key/values, weights summary, embedding model. |

**Key modules:**

- **Backend cards** — one card per backend (`qdrant`/`neo4j`/`multimodal`/`live:*`). Each card height ~`140px` / `8.75rem`, radius `--radius-card (8px)`, `1px` `--color-border (#E4E4E7)`, shows: type badge, weight (mono, e.g. `1.0`), endpoint/collection (mono, truncating with ellipsis), capability chips (`hybrid`, `filters`, `image`), and a live status dot. This card visually encodes the spec's "one KB → many backends".
- **Metadata rail** — `tenant_id`, `default_embedding_model`, `data_locus`, `created_at`/`updated_at` as a mono key/value list at `--font-size-mono-default (0.8125rem / 13px)`.
- **Mini job timeline** — last 5 ingestion jobs with status badges, each row `44px` / `2.75rem`.

**Dynamic-bilingual vs fixed-icon map:**

- **Dynamic bilingual text:** tab labels (`概览` / `Overview`, `数据源` / `Backends`, `任务` / `Jobs`, `设置` / `Settings`), action buttons (`编辑` / `Edit`, `在调试台测试` / `Test in Playground`, `摄取` / `Ingest`), capability-chip humanized labels (`混合检索` / `Hybrid`), rail field labels (`嵌入模型` / `Embedding model`).
- **Fixed (locale-invariant):** `knowledge_id`, `tenant_id`, backend type badges, weight numbers, endpoint URLs, collection names, embedding model id (`voyage-3`), timestamps — all `--font-family-mono`.

**[Chinese-first]** Capability chips render the ZH humanized label in ZH (`混合检索`), but always keep the raw cap key (`hybrid`) visible in `--font-family-mono` at `--font-size-mono-dense (0.75rem / 12px)` as a secondary line, since it maps directly to the `Caps` struct in the API. **[English-first]** The three header action buttons are sized to the longest EN label (`Test in Playground` ≈ `148px` / `9.25rem`) so the button cluster width is stable when toggling to the shorter ZH (`在调试台测试`).

```
+------------------------------------------------------------------+
| HR Policies  kb_hr_policies  [hybrid]   [Edit][Playground][Ingest]| 64px
+------------------------------------------------------------------+
| Overview/概览 | Backends/数据源 | Jobs/任务 | Settings/设置        | 44px tabs
|===============|                                                  |
+---------------------------------------+--------------------------+
| Backends (8 cols)                     | Metadata (4 cols)        |
| +-------------------+ +-------------+  | tenant_id   acme         |
| | qdrant   w=1.0  o | | neo4j w=0.8 |  | embed model voyage-3     |
| | coll: kb_hr_pol.. | | graph:hr_.. |  | data_locus  hybrid       |
| | [hybrid][filters] | | [filters]   |  | created  2025-11-02      |
| +-------------------+ +-------------+  | updated  2026-06-16      |
| +-------------------+ +-------------+  +--------------------------+
| | multimodal w=0.6 o| | live:http   |  | Recent jobs              |
| | coll: kb_hr_media | | w=0.5     ! |  | o job_7f2a  ok           |
| | [image]           | | endpoint:.. |  | ! job_7f29  partial      |
| +-------------------+ +-------------+  +--------------------------+
+------------------------------------------------------------------+
```

---

### 3.5 KB / Connector Create + Edit Form

**Purpose:** register a logical KB and wire up one or more backends (per-backend type, endpoint, collection/graph, weight, embedding model).

**Layout approach:** **[ZH-EN universal]** a left-aligned form column with a **left label / right field** structure on wide screens, plus a sticky right-side **summary/preview rail**. Form column width `720px` / `45rem`; rail `320px` / `20rem`.

**Zone division:**

| Region | Value | Contents |
|--------|-------|----------|
| Header band | min-height `44px` / `2.75rem` | "Create Knowledge Base" / "Edit …" H1 + Cancel/Save. |
| Form column | width `720px` / `45rem` | Field sections, stacked. |
| Field row | label column `180px` / `11.25rem`, field column flex; row vertical rhythm `20px` / `1.25rem`; inputs `--sizing-control-height-md` `36px` / `2.25rem` | One setting each. |
| Backends repeater | each backend block in a bordered card, `--sizing-card-padding-compact` `16px` / `1rem`, radius `--radius-card` `8px`, `1px` `--color-border (#E4E4E7)` | Add/remove backend rows. |
| Summary rail | `320px` / `20rem`, sticky top `80px` / `5rem` | Live JSON preview of the KB registry record. |
| Action bar | sticky bottom, height `64px` / `4rem`, `--shadow-floating`, surface `--color-bg-surface (#FFFFFF)` | `[ Cancel ]` `[ Save KB ]`. |

**Key modules:**

- **KB identity fields** — `display_name` (text), `knowledge_id` (mono input, validated `^kb_[a-z0-9_]+$`), `data_locus` select (`ingested`/`live`/`hybrid`), `default_embedding_model` select.
- **Backends repeater** — each entry: `type` select (drives conditional fields), then type-specific fields: `qdrant` → collection + search_type + alpha; `neo4j` → graph name; `multimodal` → collection; `live:http`/`live:mcp`/`live:openapi` → endpoint URL + auth + timeout. Every entry has a `weight` numeric (`0.0`–`1.0`, step `0.1`).
- **Live JSON preview rail** — renders the exact `backends[]` registry record on `--color-bg-code (#0F172A)` with `--color-code-fg (#E2E8F0)`, `--font-family-mono` at `--font-size-mono-block` `0.8125rem` (`13px`), line-height `--line-height-mono-block` `1.60`, radius `--radius-code-block (8px)`, so engineers verify the serialized config as they type.

**Dynamic-bilingual vs fixed-icon map:**

- **Dynamic bilingual text:** all field labels (`显示名称` / `Display name`, `数据形态` / `Data locus`, `权重` / `Weight`, `嵌入模型` / `Embedding model`, `端点地址` / `Endpoint`), helper/validation text, section titles (`数据源` / `Backends`), buttons (`取消` / `Cancel`, `保存` / `Save KB`, `添加数据源` / `Add backend`).
- **Fixed (locale-invariant):** `knowledge_id` input value, backend type enum options in the select (`qdrant`/`neo4j`/`multimodal`/`live:http`…), collection/graph values, the entire JSON preview, weight numerals, `+` add-row icon.

**[English-first]** Field labels sit in a fixed `180px` (`11.25rem`) left column — sized for the longest EN label (`Default embedding model`); ZH labels (`默认嵌入模型`) are shorter and right-align within the same column so fields stay aligned across locales. EN labels use `--font-family-en` `--font-size-en-body` `0.875rem` (`14px`); ZH labels `--font-family-zh` `--font-size-zh-body` `0.9375rem` (`15px`). **[ZH-EN universal]** Validation errors appear inline below the field in `--color-error-text (#B91C1C)` at `--font-size-en-small` `0.75rem` (`12px`) for EN / `--font-size-zh-small` `0.8125rem` (`13px`) for ZH.

```
+------------------------------------------------------------------+
| Create Knowledge Base / 新建知识库            [ Cancel ] [ Save ] | 44px
+--------------------------------------------+---------------------+
| FORM 720px                                 | PREVIEW 320px sticky |
| Display name / 显示名称                     | { code #0F172A }     |
|  [_______________________________] 36px    |  "knowledge_id":     |
| knowledge_id (mono)                         |    "kb_hr_policies", |
|  [ kb_hr_policies______________ ] 36px      |  "backends": [       |
| Data locus / 数据形态  [ hybrid v ]         |   { "type":"qdrant", |
| Embedding model / 嵌入模型 [ voyage-3 v ]   |     "weight":1.0 },   |
|                                             |   { "type":"neo4j",  |
| Backends / 数据源                           |     "weight":0.8 }    |
| +----------------------------------------+  |  ]                   |
| | type [qdrant v]   weight [1.0]         |  | }                    |
| | collection [ kb_hr_policies ]          |  +---------------------+
| | search_type [hybrid v] alpha [0.5]     |  |
| +----------------------------------------+  |
| | type [neo4j v]    weight [0.8]         |  |
| | graph [ hr_policies ]                  |  |
| +----------------------------------------+  |
|  [ + Add backend / 添加数据源 ]            |  |
+--------------------------------------------+---------------------+
| (sticky bottom action bar 64px)        [ Cancel ]  [ Save KB ]   |
+------------------------------------------------------------------+
```

---

### 3.6 Retrieval Playground (signature page)

**Purpose:** the flagship surface — compose a `retrieve()` call (query + `knowledge_ids` + filters DSL + advanced toggles), run it, and read the fused ranked envelope with per-source scores, `sources_status`, and the `partial` flag. This is the page that proves the whole product thesis.

**Layout approach:** **[ZH-EN universal]** a **three-pane** workbench inside the content zone. This page overrides the standard `1440px` cap — the Playground uses full viewport width, capped at `1680px` / `105rem` to keep result rows readable. Left **request builder** pane, center **results** pane, right **sources_status / diagnostics** pane.

**Zone division:**

| Pane | Width | Contents |
|------|-------|----------|
| Left — Request builder | `360px` / `22.5rem`, fixed; vertical scroll | Query box, `knowledge_ids` multiselect, filters DSL editor, advanced toggles, Run button. |
| Center — Results | flex (min `560px` / `35rem`) | Fused ranked result list. |
| Right — Diagnostics | `320px` / `20rem`, fixed | `sources_status` panel, partial flag, timing, raw JSON tab. |
| Result-pane header | height `52px` / `3.25rem` | Result count, `took_ms` total, partial banner slot, JSON/visual toggle. |

The three panes are separated by `1px` `--color-border (#E4E4E7)` dividers; left/right panes are collapsible to `0` via chevron handles for engineers who want a full-width result read.

#### 3.6.1 Left pane — request builder (top → bottom)

| Module | Size | Detail |
|--------|------|--------|
| **Query input** | textarea min-height `88px` / `5.5rem`, auto-grow to `200px` / `12.5rem`; default base font `--font-family-base` at body size, switching to ZH/EN family per locale | The `query` string. Placeholder bilingual. |
| **knowledge_ids multiselect** | control min-height `36px` / `2.25rem`, grows with chips | Token chips, each chip `--font-family-mono` `knowledge_id` at `--font-size-mono-dense` `0.75rem` (`12px`), `--radius-pill (9999px)` shape, `--color-primary-subtle (#EEF2FF)` fill, `--color-mono-id (#3730A3)` text, removable. Typeahead dropdown lists `display_name` + mono id. Empty = "fan-out-all" hint. |
| **top_k stepper** | `36px` / `2.25rem` tall, width `120px` / `7.5rem` | Numeric, default `8`. |
| **Filters DSL editor** | code editor min-height `120px` / `7.5rem`, max `280px` / `17.5rem`; `--color-bg-code (#0F172A)`, `--color-code-fg (#E2E8F0)`, `--font-family-mono` `--font-size-mono-block` `0.8125rem` (`13px`), line-height `--line-height-mono-block` `1.60`; radius `--radius-code-block` `8px` | Mongo-style JSON DSL with syntax highlight + inline validation. A `[ Format ]` and `[ Insert template ]` affordance. |
| **Advanced toggles group** | each toggle row `36px` / `2.25rem` | `rerank` switch (+ model select `cohere-rerank-3`, `top_n`), `multi_query` switch (+ `n` stepper), `fusion.mode` select (`weighted_blend`), per-source overrides disclosure. |
| **Run button** | full-width, `--sizing-control-height-lg` `44px` / `2.75rem`, `--color-primary (#4F46E5)`, text `--color-on-primary (#FFFFFF)`, hover `--color-primary-hover (#4338CA)`, active `--color-primary-active (#3730A3)`, radius `--radius-button (6px)` | Primary. Shows spinner + elapsed `took_ms` while running. `Cmd/Ctrl+Enter` shortcut. |

#### 3.6.2 Center pane — fused results

Result-pane header (`52px` / `3.25rem`): left = result count + total `took_ms` (`--font-family-mono`, `tnum`); center = **partial-result banner** (only when `partial: true`): full-width strip, `--color-warning-subtle (#FFFBEB)` bg, `1px` `--color-warning (#D97706)` border, `--color-warning-text (#B45309)` text, warning icon, e.g. `部分结果：1 个数据源超时` / `Partial: 1 source timed out`; right = `[ Visual | JSON ]` toggle.

Each **result row** is a card, padding `--sizing-card-padding-compact` `16px` / `1rem`, vertical gap `12px` / `0.75rem`, radius `--radius-card` `8px`, surface `--color-bg-surface (#FFFFFF)`, `--shadow-xs (0 1px 2px 0 rgba(24,24,27,0.04))` resting / `--shadow-hover` on hover:

- **Rank index** (left gutter `28px` / `1.75rem`, `--font-family-mono`, `--color-text-tertiary (#71717A)`).
- **Score chip** — `--font-family-mono` `tnum`, e.g. `0.83`; background driven by the 5-stop `--color-score-heat-0…4` ramp (`#EEF2FF` → `#C7D7FE` → `#93B4FD` → `#5B8DEF` → `#4F46E5`); text is `--color-text-primary (#18181B)` on the lower three stops and flips to `--color-on-primary (#FFFFFF)` on the top two stops (`#5B8DEF`, `#4F46E5`) for contrast. Width `56px` / `3.5rem`, radius `--radius-badge (4px)`.
- **Source badges** — `backend` type badge (`qdrant`) in mono + `knowledge_id` chip; both `--font-family-mono` at `--font-size-mono-dense` `0.75rem` (`12px`).
- **Content snippet** — the passage text in the locale body family (EN `--font-family-en` `--font-size-en-body` `0.875rem` / line-height `--line-height-en-body` `1.55`; ZH `--font-family-zh` `--font-size-zh-body` `0.9375rem` / line-height `--line-height-zh-body` `1.70`), clamped to 4 lines with expand.
- **Provenance line** — mono `doc_id` + `chunk_id` (e.g. `doc_4412#7`) using `--color-mono-id (#3730A3)`, with a copy-icon button.
- **Metadata pills** — `domain`, `lang`, `updated_at` from the envelope `metadata`, `--font-size-mono-dense` `0.75rem` (`12px`), `--color-bg-subtle (#F4F4F5)` fill.

#### 3.6.3 Right pane — `sources_status` & diagnostics

- **sources_status panel** — one row per backend queried: status dot (`ok`=`--color-success (#16A34A)`, `timeout`=`--color-warning (#D97706)`, `error`=`--color-error (#DC2626)`), mono `knowledge_id` + `backend`, and `took_ms` right-aligned (`tnum`). Row height `44px` / `2.75rem`.
- **Partial flag indicator** — a boolean state line: `partial: true/false` in `--font-family-mono`, tinted `--color-warning-text (#B45309)` when `true`, `--color-success-text (#15803D)` when `false`.
- **Timing summary** — total wall time plus a per-stage breakdown (embed / fan-out / fuse / rerank) as a mono key/value list at `--font-size-mono-default (0.8125rem / 13px)`.
- **Raw JSON tab** — the full response envelope on the code surface (`--color-bg-code (#0F172A)`, `--color-code-fg (#E2E8F0)`, `--font-size-mono-block` `0.8125rem`), copyable.

**Key modules summary:** query box, `knowledge_ids` multiselect (fan-out-all when empty), filters DSL editor, top_k, rerank/multi-query/fusion advanced toggles, Run, fused result list with score-heat chips + source badges + provenance, `sources_status` panel, `partial` banner, raw-JSON view.

**Dynamic-bilingual vs fixed-icon map:**

- **Dynamic bilingual text:** pane titles (`请求` / `Request`, `结果` / `Results`, `数据源状态` / `Sources status`), query placeholder (`输入检索问题…` / `Enter a retrieval query…`), toggle labels (`重排序` / `Rerank`, `多查询扩展` / `Multi-query`, `融合模式` / `Fusion mode`), Run button (`运行检索` / `Run retrieve`), partial banner text, empty-state copy. Snippet content stays in whatever language the corpus is in — it is NOT UI-translated.
- **Fixed (locale-invariant) — this page is monospace-heavy by design:** `knowledge_id` chips, `backend` badges, `doc_id`/`chunk_id`, `score` numbers, `top_k`, `took_ms`, the entire filters DSL, the raw JSON, model ids (`cohere-rerank-3`, `voyage-3`), `partial: true/false`, status dots, copy icons, play-triangle on Run.

**[English-first]** Toggle labels: ZH (`重排序`, `多查询扩展`) are short; reserve the toggle-row label area at the **EN** width (`Multi-query expansion` ≈ `150px` / `9.375rem`) so the switches stay vertically aligned in both locales. **[ZH-EN universal]** All mono tokens use `--font-feature-mono ("tnum" 1, "zero" 1)` so score columns and `took_ms` align digit-for-digit regardless of locale.

```
+----------------------------------------------------------------------------------+
| Playground / 检索调试台                                                          |
+------------------+-----------------------------------------+---------------------+
| REQUEST 360px    | RESULTS  flex (>=560px)                 | SOURCES 320px       |
| 请求             | 8 results - 132ms      [Visual|JSON]    | 数据源状态          |
|                  |-----------------------------------------|                     |
| Query / 查询     | ! Partial: 1 source timed out / 部分结果| o qdrant      41ms  |
| [____________]   |-----------------------------------------| ! neo4j   to  500ms |
| [  88px min  ]   | #1 [0.83] qdrant  kb_hr_policies        | o multimodal  88ms  |
|                  |    "Employees accrue 1.5 vacation..."   | o live:http  120ms  |
| knowledge_ids    |    doc_4412#7              [copy]        |                     |
| [kb_hr_policies x]|   domain:hr  lang:en                   | partial: true       |
| [+ add...      ] |-----------------------------------------|                     |
|                  | #2 [0.71] neo4j   kb_hr_policies        | timing              |
| top_k [ 8 ]      |    "Graph path: Policy>Accrual>..."      |  embed     12ms     |
|                  |    doc_2210#3             [copy]         |  fanout   118ms     |
| Filters / 过滤   |-----------------------------------------|  fuse       2ms     |
| {code #0F172A}   | #3 [0.66] multimodal  kb_hr_media       |  rerank    --       |
|  { "$and":[      |    "[image caption] PTO chart..."       |---------------------|
|   {"domain":     |    doc_991#0              [copy]         | [ raw JSON v ]      |
|    "hr"} ] }     |    score-heat ramps #EEF2FF>#4F46E5     | { "results":[...],  |
|                  |                                         |   "partial":true }  |
| Rerank    [ o]   |                                         |                     |
| Multi-query [ o] |                                         |                     |
| Fusion [blend v] |                                         |                     |
|                  |                                         |                     |
| [  Run / 运行  ] |                                         |                     |
|   44px primary   |                                         |                     |
+------------------+-----------------------------------------+---------------------+
```

---

### 3.7 Ingestion Jobs — List + Detail

**Purpose:** operators watch ingest jobs (`queued`/`running`/`succeeded`/`failed`), with counts and content-hash upsert results; drill into one job's stage timeline and logs.

#### 3.7.1 Jobs List

**Layout approach:** **[ZH-EN universal]** identical skeleton to the KB List (§3.3): header → toolbar → dense table → pagination. Reuses table tokens (rows `--sizing-row-height-default 44px` / `--sizing-row-height-dense 36px`, header `44px` / `2.75rem`, cell pad `--sizing-table-cell-pad-y 8px` / `--sizing-table-cell-pad-x 12px`).

**Columns:** status badge (`120px` / `7.5rem`) · mono `job_id` (`160px` / `10rem`) · target `knowledge_id` (flex) · trigger (`push`/`scheduled`, `120px` / `7.5rem`) · counts (`fetched/upserted/skipped/failed`, `200px` / `12.5rem`, mono `tnum`) · duration (`took_ms`, `100px` / `6.25rem`) · started (relative, `140px` / `8.75rem`) · actions overflow (`56px` / `3.5rem`).

**Status badges** map to tokens (radius `--radius-badge (4px)`): `queued` → `--color-idle (#64748B)` text on `--color-idle-subtle (#F1F5F9)`; `running` → `--color-info-text (#1D4ED8)` text on `--color-info-subtle (#EFF6FF)` (with subtle pulse, dot `--color-info (#2563EB)`); `succeeded` → `--color-success-text (#15803D)` text on `--color-success-subtle (#F0FDF4)`; `failed` → `--color-error-text (#B91C1C)` text on `--color-error-subtle (#FEF2F2)`.

#### 3.7.2 Job Detail

**Layout approach:** **[ZH-EN universal]** header band (job id + status + target KB + retry/cancel actions) → two-column split: left **stage timeline** (8 cols), right **summary rail** (4 cols), then a full-width collapsible log drawer.

| Region | Value | Contents |
|--------|-------|----------|
| Header band | min-height `64px` / `4rem` | mono `job_id` (H1-adjacent), status badge, target `knowledge_id`, `[ Retry ]` `[ Cancel ]` buttons (`--sizing-control-height-md 36px` / `2.25rem`). |
| Stage timeline | 8 cols | vertical steps: `fetch → parse → chunk → embed → upsert`, each a row `52px` / `3.25rem` with status dot, per-stage `took_ms`, and item counts. |
| Summary rail | 4 cols, `--sizing-card-padding-compact` `16px` / `1rem` | counts (`fetched`/`upserted`/`skipped`/`failed`), `content_hash` dedup stats, trigger, timestamps — all mono at `--font-size-mono-default (0.8125rem / 13px)`. |
| Log drawer | full width below, collapsible, `--color-bg-code (#0F172A)`, `--color-code-fg (#E2E8F0)` | structured log lines, `--font-family-mono` `--font-size-mono-dense` `0.75rem` (`12px`). |

**Dynamic-bilingual vs fixed-icon map (both jobs views):**

- **Dynamic bilingual text:** H1/headers (`摄取任务` / `Ingestion Jobs`, `任务详情` / `Job detail`), column headers (`状态` / `Status`, `触发方式` / `Trigger`, `开始时间` / `Started`), stage names humanized (`解析` / `Parse`, `嵌入` / `Embed`, `写入` / `Upsert`), button labels (`重试` / `Retry`, `取消` / `Cancel`), count labels in rail (`已写入` / `Upserted`, `已跳过` / `Skipped`).
- **Fixed (locale-invariant):** `job_id`, `knowledge_id`, all count numerals (`tnum`), `took_ms`, `content_hash` values, trigger enum (`push`/`scheduled`), status dots, log lines, overflow/retry/cancel icons.

**[Chinese-first]** Stage names show the ZH humanized label as primary with the raw pipeline token (`fetch`/`parse`/`chunk`/`embed`/`upsert`) in `--font-family-mono` at `--font-size-mono-dense (0.75rem / 12px)` beneath, since those map to the spec's ingest stages and ops reference them by the English keyword in logs. **[English-first]** Column headers reserve the longer EN string width (e.g. `Trigger` column min `120px` / `7.5rem`) so a ZH↔EN toggle never reflows the jobs table.

```
JOBS LIST
+------------------------------------------------------------------+
| Ingestion Jobs / 摄取任务                      [ status v ]       |
+------------------------------------------------------------------+
|Status | job_id   | knowledge_id | Trigger | f/u/s/f      |Dur |  | 44px hdr
|-------+----------+--------------+---------+--------------+----+--|
|o succ | job_7f2a | kb_hr_policies| push   |120/118/2/0   | 41s|..|
|o run  | job_7f2b | kb_benefits   |schedule| 80/--/--/--  |  --|..|
|x fail | job_7f29 | kb_media      | push   | 40/12/0/28   |500m|..|
+------------------------------------------------------------------+

JOB DETAIL
+------------------------------------------------------------------+
| job_7f2a   o succeeded   kb_hr_policies      [ Retry ] [ Cancel ] | 64px
+---------------------------------------+--------------------------+
| Stages (8 cols)                       | Summary (4 cols)         |
| o fetch / 抓取        12 docs   320ms | fetched   120            |
| o parse / 解析        12 docs   880ms | upserted  118            |
| o chunk / 切分       412 chunks  90ms | skipped     2 (hash hit) |
| o embed / 嵌入       412 vecs  4.1s   | failed      0            |
| o upsert / 写入      118 docs   210ms | trigger   push           |
|                                       | content_hash dedup: 2    |
+---------------------------------------+--------------------------+
| [ v Logs / 日志 ]  {code #0F172A, mono 0.75rem}                  |
+------------------------------------------------------------------+
```

---

### 3.8 Settings

**Purpose:** tenant-scoped operational configuration — token-level rate limits, cache TTL, and default embedding model. Reached from the sidebar **Settings / 设置** item; lives inside the standard shell content zone. **[ZH-EN universal]**

**Layout approach:** **[ZH-EN universal]** a **left settings-nav + right form column** two-pane inside the content zone (the page itself does not override the `--layout-content-max-width` `1440px` cap). Left rail lists setting groups; the right column renders the active group's form rows, reusing the form grammar of §3.5.

**Zone division:**

| Zone | Size | Contents |
|------|------|----------|
| Page header band | height `56px` / `3.5rem` | H2 page title (`设置` / `Settings`), tenant context chip, **Save** primary button top-right (`--sizing-control-height-md` `36px`). |
| Left settings-nav | width `200px` / `12.5rem`, fixed | Vertical group list: `速率限制` / `Rate limits`, `缓存` / `Cache`, `默认模型` / `Defaults`. Active item uses the §4.4.1 nav treatment (`--color-primary-subtle` bg + `--border-width-emphasis` `2px` left bar). |
| Right form column | flex, max `720px` / `45rem` | Form rows on the §3.5 grid: a fixed `180px` / `11.25rem` label column + flex field column, row rhythm `--spacing-3` `24px`. |

**Key modules:**

| Module | Control | Detail |
|--------|---------|--------|
| **Token-level rate limit** | numeric stepper, width `160px` / `10rem` | `tokens / minute` budget per tenant (Redis-backed, §9.3). Mono value + unit label; helper text explains it caps embedding/rerank/LLM-extraction cost. |
| **Cache TTL** | numeric stepper + unit select | `cache_ttl_seconds` for the exact + conservative-semantic cache. Range hint `60–3600 s`. |
| **Default embedding model** | select dropdown, min-width `240px` / `15rem` | Backs `default_embedding_model` on new KBs (`voyage-3`, …); option labels are mono model ids, never translated. |
| **Save / Reset** | primary + ghost buttons, bottom-right of the form column, `16px` / `1rem` from the edge | `Save` (`保存`) is `disabled` until a field is dirty; shows `loading` spinner on submit. |

**Dynamic-text vs fixed-icon map:**

| Area | Type | Example |
|------|------|---------|
| Page title, group names, field labels, helper text | **Dynamic bilingual** (keyed) | `速率限制` / `Rate limits`, `缓存 TTL` / `Cache TTL`, `默认嵌入模型` / `Default embedding model` |
| Numeric values, model ids, units (`s`, `tokens/min`) | **Verbatim / mono** | `3600`, `voyage-3`, `tokens/min` (units pass through; the unit *word* in ZH gets the §6.6 quarter-em gap) |
| Group icons, Save/Reset glyphs, dirty-state dot | **Fixed icon** | ⚙ ⏱ ▣ |

**ASCII wireframe:**

```
+-----------------------------------------------------------------------+
| 设置 / Settings        [tenant: acme ▾]              [ 保存 / Save ]   |  header 56px
+----------------------+------------------------------------------------+
| 速率限制 Rate limits ◀|  Token budget   [ 60000        ] tokens/min    |  ← active group
| 缓存     Cache        |  Cache TTL       [ 3600         ] s            |
| 默认模型 Defaults     |  Embedding model [ voyage-3            ▾ ]     |
|                      |                                                |
|                      |                       [ Reset ]  [ Save ]      |  ← bottom-right
+----------------------+------------------------------------------------+
```

**[English-first]** the left settings-nav is sized (`200px`) for the longest EN group label, not the ZH one; ZH labels (`速率限制` ≈ 4 glyphs) sit with ample whitespace. **[English-first]** numeric-field unit slots reserve width for the longer EN unit (`tokens/min`).

---

### 3.9 Cross-page layout invariants (quick reference)

| Concern | Rule | Token(s) |
|---------|------|----------|
| Page inset | `32px` x / `24px` y on every content zone | `--layout-page-padding-x` `32px`, `--layout-page-padding-y` `24px` |
| Table density | default `44px` rows, dense toggle `36px` | `--sizing-row-height-default` `44px`, `--sizing-row-height-dense` `36px` |
| Primary action | top-right of header band, `36px` tall | `--sizing-control-height-md` `36px` |
| Mono alignment | all numeric/id columns use `tnum` | `--font-feature-mono ("tnum" 1, "zero" 1)` |
| Locale width reservation | size header/label slots to the **longer EN** string so ZH↔EN toggling never reflows | **[English-first]** for headers/labels |
| Body type swap | EN `--font-family-en` `0.875rem`/lh `1.55`, ZH `--font-family-zh` `0.9375rem`/lh `1.70` | `--font-size-en-body`, `--font-size-zh-body`, `--line-height-en-body`, `--line-height-zh-body` |
| Code/JSON surfaces | dark `#0F172A` bg, `#E2E8F0` fg, mono `0.8125rem`, lh `1.60` | `--color-bg-code`, `--color-code-fg`, `--font-size-mono-block`, `--line-height-mono-block` |
| Score heat ramp | 5 stops low→high; text flips to white on top 2 stops | `--color-score-heat-0…4` (`#EEF2FF`,`#C7D7FE`,`#93B4FD`,`#5B8DEF`,`#4F46E5`), `--color-on-primary` `#FFFFFF` |
| Focus state | `2px` ring on every interactive control | `--shadow-focus-ring (0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5)`, `--color-focus-ring (#4F46E5)` |

---

## 4. Component-Level Element Specifications

This section defines every reusable primitive in the KB Gateway admin console. All sizes are given in px and rem (1rem = 16px). Every value references the locked token set by css-var name and value. Where Chinese (ZH) and English (EN) behave differently, the decision is tagged **[ZH-EN universal]**, **[Chinese-first]**, or **[English-first]**.

Two global typography rules apply to every component below and are not repeated each time:

- **Latin/UI chrome runs in `--font-family-base`** (`"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif`); a ZH-locale page swaps body/label runs to `--font-family-zh` (`"PingFang SC", "Microsoft YaHei", "Noto Sans SC", "Source Han Sans SC", "Hiragino Sans GB", sans-serif`). **[ZH-EN universal]** — same component, locale swaps the family token.
- **Any `knowledge_id` / `doc_id` / `chunk_id` / score / `took_ms` / JSON / filter DSL renders in `--font-family-mono`** (`"JetBrains Mono", "SF Mono", "Roboto Mono", "Cascadia Code", ui-monospace, Menlo, Consolas, "Noto Sans Mono CJK SC", monospace`) with `font-feature-settings: var(--font-feature-mono)` (`"tnum" 1, "zero" 1`) so digits are tabular and zeros are slashed. **[ZH-EN universal]** — identifiers are ASCII regardless of locale.

A recurring constraint drives many max-widths below: **English strings run 40–60% longer than their Chinese equivalents**. Chinese labels are short and fixed-width (each glyph ≈ 1em); English labels are variable-width and can contain long unbreakable tokens. Components therefore size to the EN worst case and stay comfortable for ZH.

---

### 4.1 Buttons

#### 4.1.1 Types

| Type | Background | Text | Border | Use |
|------|-----------|------|--------|-----|
| **Primary** | `--color-primary (#4F46E5)` | `--color-on-primary (#FFFFFF)` | none | One per view: Save, Run query, Register KB. |
| **Secondary** | `--color-bg-surface (#FFFFFF)` | `--color-text-primary (#18181B)` | `1px solid --color-border-strong (#D4D4D8)` | Cancel, secondary actions. |
| **Ghost** | transparent | `--color-text-secondary (#52525B)` | none | Toolbar/row-inline actions, icon buttons. |
| **Danger** | `--color-bg-surface (#FFFFFF)` | `--color-error-text (#B91C1C)` | `1px solid --color-error (#DC2626)` | Delete document, drop backend. Solid `--color-error (#DC2626)` fill with `--color-on-primary (#FFFFFF)` text only inside a confirm modal. |

All button corners use `--radius-button (6px)`; all button borders are `--border-width-hairline (1px)`. **[ZH-EN universal]**

#### 4.1.2 Sizes

| Size | Height (token) | Font (EN) | Horizontal padding | Icon gap | Min-width | Max-width |
|------|----------------|-----------|--------------------|----------|-----------|-----------|
| **sm** | `--sizing-control-height-sm (28px / 1.75rem)` | `--font-size-en-small (0.75rem / 12px)` | `--spacing-1_5 (12px / 0.75rem)` | `6px / 0.375rem` | `64px / 4rem` | `200px / 12.5rem` |
| **md** (default) | `--sizing-control-height-md (36px / 2.25rem)` | `--font-size-en-body (0.875rem / 14px)` | `--spacing-2 (16px / 1rem)` | `--spacing-1 (8px / 0.5rem)` | `80px / 5rem` | `260px / 16.25rem` |
| **lg** | `--sizing-control-height-lg (44px / 2.75rem)` | `--font-size-en-body-lg (1rem / 16px)` | `--spacing-2_5 (20px / 1.25rem)` | `--spacing-1 (8px / 0.5rem)` | `96px / 6rem` | `320px / 20rem` |

- **ZH font sizing** bumps one step: sm ZH label uses `--font-size-zh-small (0.8125rem / 13px)`, md ZH label uses `--font-size-zh-body (0.9375rem / 15px)`, lg ZH label uses `--font-size-zh-body-lg (1.0625rem / 17px)`. **[Chinese-first]** — denser CJK glyphs need +1px to stay legible at small control heights.
- **Line-height:** label runs single-line so line-height is non-wrapping, but set ZH to `--line-height-zh-body (1.70)` and EN to `--line-height-en-body (1.55)` for consistent vertical metrics inside the control. **[Chinese-first]**
- **Weight:** label is `--font-weight-medium (500)` for secondary/ghost, `--font-weight-semibold (600)` for primary/danger. **[ZH-EN universal]**

#### 4.1.3 Text-length adaptability

- Label is single-line: `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`. **[English-first]** — ZH labels almost never reach the cap; EN ("Register knowledge base", "Run retrieval") can, so ellipsis is an EN-driven safeguard.
- Button width = `clamp(min-width, content + 2 × horizontal-padding, max-width)`. Below min-width it pads out (square-ish small buttons stay tappable); above max-width it ellipsizes and exposes the full text via the native `title` attribute. **[English-first]**
- Icon-only buttons are a fixed square equal to the size height (`28px / 1.75rem`, `36px / 2.25rem`, `44px / 2.75rem`) with `0` text and the icon centered (`16px / 1rem` glyph for md, `16px / 1rem` for sm, `20px / 1.25rem` for lg). **[ZH-EN universal]**

**ZH vs EN width worked example (md button, 16px / 1rem horizontal padding each side = 32px / 2rem total):**

```
ZH  "保存"            → 2 glyphs × 15px = 30px text + 32px pad = 62px → clamps up to 80px / 5rem min-width
EN  "Save changes"   → ~92px text       + 32px pad = 124px → natural width, under 260px / 16.25rem max
EN  "Register a new knowledge base"  → ~210px text + 32px pad = 242px → fits under 260px max, no ellipsis
EN  "Register a new knowledge base and connect backends" → exceeds 260px → ellipsis + title tooltip
```

**[ZH-EN universal]** rule, **English-first** failure mode: the same button must look balanced holding a 2-glyph ZH label ("保存") and a 30+ char EN label ("Register a new knowledge base"). Never hard-code button widths; only the min/max clamp is fixed.

#### 4.1.4 States

| State | Primary | Secondary / Ghost | Danger |
|-------|---------|-------------------|--------|
| **default** | `--color-primary (#4F46E5)` | surface `#FFFFFF` / transparent | `--color-bg-surface (#FFFFFF)` + `1px --color-error (#DC2626)` border |
| **hover** | bg `--color-primary-hover (#4338CA)` | bg `--color-bg-subtle (#F4F4F5)` | bg `--color-error-subtle (#FEF2F2)` |
| **active** | bg `--color-primary-active (#3730A3)` | bg `--color-bg-muted (#E4E4E7)` | bg `--color-error-subtle (#FEF2F2)`, border `--color-error-text (#B91C1C)` |
| **focus-visible** | `box-shadow: --shadow-focus-ring (0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5)` | same ring | same ring (`--shadow-focus-ring`, outer `#4F46E5`) |
| **disabled** | bg `--color-bg-muted (#E4E4E7)`, text `--color-text-disabled (#A1A1AA)`, `cursor: not-allowed`, `box-shadow: none` | same | same |
| **loading** | spinner replaces leading icon (`16px / 1rem`), label dims to `opacity: 0.7`, width frozen at the px captured on click, `pointer-events: none` | same | same |

- Transition: `transition: background-color var(--motion-duration-fast 120ms) var(--motion-easing-standard cubic-bezier(0.2,0,0,1)), box-shadow var(--motion-duration-fast 120ms) var(--motion-easing-standard cubic-bezier(0.2,0,0,1))`. **[ZH-EN universal]**
- **Loading width-freeze is critical:** when "Run" → "Running…" the EN label grows; freeze the px width captured at click so the layout does not jump. ZH ("运行" → "运行中…") grows less but the rule is shared. **[English-first]**

#### 4.1.5 Placement

Primary action is anchored **bottom-right** of its container, `--spacing-2 (16px / 1rem)` from the bottom and right edges of a card or modal footer; secondary/cancel sits immediately to its left with `--spacing-1 (8px / 0.5rem)` gap. **[ZH-EN universal]**

```
┌──────────────────────────── card ────────────────────────────┐
│  ...form...                                                   │
│                                                              │
│                            [ Cancel ]  [ Save changes ]──16px │
└──────────────────────────────────────────────────────16px────┘
```

---

### 4.2 Input fields

Covers text inputs, textareas, selects, and the query/filter-DSL editors of the Playground.

#### 4.2.1 Anatomy & style

```
Label *                                   ← label row
┌────────────────────────────────────────┐
│ placeholder text…                       │ ← control (height by size)
└────────────────────────────────────────┘
Helper text / error message               ← helper row
```

- **Control:** `background --color-bg-surface (#FFFFFF)`, `border 1px solid --color-border-strong (#D4D4D8)`, `--radius-input (6px)`, horizontal padding `--spacing-1_5 (12px / 0.75rem)`. **[ZH-EN universal]**
- **Label:** `--font-size-en-h5 (0.875rem / 14px)` EN / `--font-size-zh-h5 (0.9375rem / 15px)` ZH, `--font-weight-medium (500)`, color `--color-text-primary (#18181B)`, line-height `--line-height-en-h5 (1.45)` EN / `--line-height-zh-h5 (1.60)` ZH, margin-bottom `--spacing-1 (8px / 0.5rem)`. Required asterisk in `--color-error (#DC2626)`. **[Chinese-first]** — ZH label +1px and taller line-height.
- **Helper:** `--font-size-en-small (0.75rem / 12px)` / `--font-size-zh-small (0.8125rem / 13px)`, color `--color-text-tertiary (#71717A)`, margin-top `6px / 0.375rem`, `line-height --line-height-en-small (1.50)` / `--line-height-zh-small (1.65)`. **[Chinese-first]** — ZH helper text needs the taller 1.65 line-height for CJK density.
- **Mono inputs** (knowledge_id, filter DSL, JSON): control text uses `--font-family-mono` at `--font-size-mono-default (0.8125rem / 13px)`, `line-height --line-height-mono (1.55)`, `font-feature-settings: var(--font-feature-mono)`, color `--color-text-primary (#18181B)`; identifier values tinted `--color-mono-id (#3730A3)`. **[ZH-EN universal]**

#### 4.2.2 Sizes

| Size | Height | Font (EN / ZH) | Use |
|------|--------|----------------|-----|
| **sm** | `--sizing-control-height-sm (28px / 1.75rem)` | `--font-size-en-small (0.75rem / 12px)` / `--font-size-zh-small (0.8125rem / 13px)` | inline filters, table-embedded edits |
| **md** (default) | `--sizing-control-height-md (36px / 2.25rem)` | `--font-size-en-body (0.875rem / 14px)` / `--font-size-zh-body (0.9375rem / 15px)` | all forms |
| **lg** | `--sizing-control-height-lg (44px / 2.75rem)` | `--font-size-en-body-lg (1rem / 16px)` / `--font-size-zh-body-lg (1.0625rem / 17px)` | login, prominent search |

Textarea (query box, JSON DSL): min-height `88px / 5.5rem` (≈ 3 lines), `resize: vertical` only, `line-height --line-height-mono-block (1.60)`. **[ZH-EN universal]**

#### 4.2.3 Placeholder examples (ZH vs EN)

| Field | ZH placeholder | EN placeholder | Note |
|-------|----------------|----------------|------|
| KB name | `请输入知识库名称` (7 glyphs ≈ 105px) | `Enter a knowledge base name` (≈ 200px) | **[English-first]** — EN ~90% wider; the md input min-width must seat the EN string without truncation. |
| Query | `输入检索查询，例如：我能累积多少年假？` | `Enter a retrieval query, e.g. how much vacation do I accrue?` | textarea wraps; no truncation **[English-first]** |
| Filter DSL | `{ "domain": "hr" }` | `{ "$and": [ { "domain": "hr" }, { "lang": "en" } ] }` | mono; identical in both locales **[ZH-EN universal]** |
| Endpoint | `https://kb.example.com/retrieval` | `https://kb.example.com/retrieval` | mono URL; identical in both locales **[ZH-EN universal]** |

Placeholder color `--color-text-disabled (#A1A1AA)`. **Input min-width is sized to the EN placeholder**, never the ZH one. **[English-first]**

#### 4.2.4 States

| State | Border | Background | Notes |
|-------|--------|-----------|-------|
| **default** | `1px --color-border-strong (#D4D4D8)` | `--color-bg-surface (#FFFFFF)` | text `--color-text-primary (#18181B)` |
| **hover** | `1px --color-text-tertiary (#71717A)` | `--color-bg-surface (#FFFFFF)` | |
| **focus** | `1px --color-focus-ring (#4F46E5)` + `box-shadow --shadow-focus-ring (0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5)` | `--color-bg-surface (#FFFFFF)` | |
| **filled** | `1px --color-border-strong (#D4D4D8)` | `--color-bg-surface (#FFFFFF)` | text `--color-text-primary (#18181B)` |
| **disabled** | `1px --color-border (#E4E4E7)` | `--color-bg-subtle (#F4F4F5)` | text `--color-text-disabled (#A1A1AA)`, `cursor: not-allowed` |
| **error** | `1px --color-error (#DC2626)` + `box-shadow: 0 0 0 2px #FFFFFF, 0 0 0 4px #DC2626` | `--color-error-subtle (#FEF2F2)` | helper row swaps to error message |

**Error state** helper row: color `--color-error-text (#B91C1C)`, `--font-size-en-small (0.75rem / 12px)` / `--font-size-zh-small (0.8125rem / 13px)`, with a leading `14px / 0.875rem` alert icon and `--spacing-0_5 (4px / 0.25rem)` gap. **[Chinese-first]** — ZH error text +1px.

```
ZH error:  知识库名称不能为空                 (label-aligned, 1 line)
EN error:  Knowledge base name can't be empty (may wrap to 2 lines at narrow widths)
```

**[English-first]** — reserve `2 × 1.5 line-height` (`36px / 2.25rem`) for the helper/error row so EN wrapping does not shift the field below it; ZH stays single-line.

---

### 4.3 Cards

Used for dashboard metric tiles, KB summary cards, and connector/backend config cards.

#### 4.3.1 Structure & sizing

```
┌─────────────────────────────────── card ───────────────────────────────────┐
│  [icon 20px]  Title text…                              [status badge]  ⋮     │ ← header  (pad 24)
│  ─────────────────────────────────────────────────────────────────────────  │ ← optional 1px --color-border-subtle divider
│  knowledge_id: kb_hr_policies          backends: 4   ·   data_locus: hybrid  │ ← body (mono region)
│  Mixed 中文/English description text that wraps across two lines gracefully… │
│                                                                             │
│                                     [ View detail ]   [ Run in Playground ] │ ← action area (bottom-right)
└─────────────────────────────────────────────────────────────────────────────┘
```

- **Padding:** `--sizing-card-padding (24px / 1.5rem)`; compact variant `--sizing-card-padding-compact (16px / 1rem)` for dense dashboard tiles. **[ZH-EN universal]**
- **Background** `--color-bg-surface (#FFFFFF)`, **border** `1px solid --color-border (#E4E4E7)`, **radius** `--radius-card (8px)`, **shadow** `--shadow-xs (0 1px 2px 0 rgba(24,24,27,0.04))`; hover `--shadow-hover (0 1px 3px 0 rgba(24,24,27,0.08), 0 1px 2px -1px rgba(24,24,27,0.06))`, transition `box-shadow var(--motion-duration-fast 120ms) var(--motion-easing-standard cubic-bezier(0.2,0,0,1))`. **[ZH-EN universal]**
- **Min-width** `280px / 17.5rem`; in the 12-col grid (`--layout-grid-columns 12`) a KB card spans 4 columns with `--layout-grid-gutter (24px / 1.5rem)` gutters. Metric tiles min-width `200px / 12.5rem`. **[ZH-EN universal]**
- **Image/media area** (multimodal KB cards): fixed `16:9` ratio, top of card, `--radius-card (8px)` clipped on top corners only, `object-fit: cover`, background `--color-bg-muted (#E4E4E7)` while loading. **[ZH-EN universal]**

#### 4.3.2 Text area — mixed ZH-EN wrapping (mandatory)

- Title: `--font-size-en-h4 (1rem / 16px)` EN / `--font-size-zh-h4 (1.0625rem / 17px)` ZH, `--font-weight-semibold (600)`, line-height `--line-height-en-h4 (1.45)` / `--line-height-zh-h4 (1.60)`, max **2 lines** via `-webkit-line-clamp: 2` then ellipsis. **[Chinese-first]** — ZH +1px and taller line-height.
- Description: `--font-size-en-body (0.875rem / 14px)` / `--font-size-zh-body (0.9375rem / 15px)`, color `--color-text-secondary (#52525B)`, `line-height --line-height-mixed (1.60)`, `-webkit-line-clamp: 3` (max 3 lines). **[Chinese-first]** — ZH +1px.
- **Word-break rule (the load-bearing decision):** `word-break: normal; overflow-wrap: anywhere; line-break: auto;`. **[ZH-EN universal]** — CJK runs may break between any two glyphs (native CJK behavior), but Latin words break only at spaces *unless* a single token exceeds the line box, in which case `overflow-wrap: anywhere` breaks it. This prevents a long unbreakable EN token (e.g. `kb_hr_policies_2024_revised_final`) from overflowing the card while keeping normal EN words whole.
- **Identifiers prefer truncation over mid-token wrap:** wrap mono ids in a span with `overflow-wrap: anywhere` as a fallback, but prefer `white-space: nowrap; overflow: hidden; text-overflow: ellipsis` + native `title`. **[English-first]** — only ASCII identifiers risk overflow.

#### 4.3.3 Action area

Anchored **bottom-right**, `--sizing-card-padding (24px / 1.5rem)` from card edges (`--sizing-card-padding-compact (16px / 1rem)` in compact). Buttons are sm or md ghost/secondary; the primary card action is rightmost with `--spacing-1 (8px / 0.5rem)` gap to its left neighbor. The `⋮` overflow menu (ghost icon button, `28px / 1.75rem` square) sits top-right of the header, `--sizing-card-padding (24px / 1.5rem)` from top and right. **[ZH-EN universal]**

---

### 4.4 Navigation

#### 4.4.1 Left sidebar (collapsible)

```
EXPANDED (240px)                    COLLAPSED (56px)
┌────────────────────────┐         ┌──────┐
│ ▣ KB Gateway           │         │ ▣    │ ← brand, topbar-height 56px
├────────────────────────┤         ├──────┤
│ ⌂  Dashboard           │         │ ⌂    │
│ ▤  Knowledge Bases     │         │ ▤    │  ← active: left bar + subtle bg
│ ⟳  Ingestion Jobs      │         │ ⟳    │
│ ▶  Playground          │         │ ▶    │
│ ⚑  Settings            │         │ ⚑    │
├────────────────────────┤         ├──────┤
│ «  Collapse            │         │ »    │
└────────────────────────┘         └──────┘
```

- **Width:** `--layout-sidebar-width (240px / 15rem)` expanded, `--layout-sidebar-collapsed (56px / 3.5rem)` collapsed. Collapse transition `width var(--motion-duration-base 180ms) var(--motion-easing-standard cubic-bezier(0.2,0,0,1))`. **[ZH-EN universal]**
- **Nav item:** height `--sizing-nav-item-height (36px / 2.25rem)`, horizontal padding `--spacing-1_5 (12px / 0.75rem)`, icon `20px / 1.25rem` + gap `--spacing-1_5 (12px / 0.75rem)` to label, `--radius-button (6px)`. Item internal label width = `240 − 12 − 20 − 12 − 12 = 184px / 11.5rem`. **[ZH-EN universal]**
- **Label font:** `--font-size-en-h5 (0.875rem / 14px)` EN / `--font-size-zh-h5 (0.9375rem / 15px)` ZH, `--font-weight-medium (500)`. **[Chinese-first]** — ZH +1px.
- **Menu-item width flexibility (required):** label has `min-width: 0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis`. **Max usable label width 184px / 11.5rem**; longer EN labels ("Knowledge Bases", "Ingestion Jobs") fit, but a longer label (e.g. "Ingestion Jobs & History", 24 chars) would ellipsize → full text in native `title`. **[English-first]** — ZH labels ("知识库" = 3 glyphs ≈ 45px, "数据接入任务" ≈ 90px) never approach 184px; only EN risks awkward line-breaks, so labels are forced single-line with ellipsis rather than allowed to wrap to two lines.
- **States:** default text `--color-text-secondary (#52525B)`; hover bg `--color-bg-subtle (#F4F4F5)`; **active** bg `--color-primary-subtle (#EEF2FF)`, text `--color-primary (#4F46E5)`, `--font-weight-semibold (600)`, plus a `--border-width-emphasis` `2px / 0.125rem` left accent bar in `--color-primary (#4F46E5)`. Collapsed active shows the accent bar + tinted icon only. **[ZH-EN universal]**
- **Collapsed tooltips:** hovering a collapsed item shows the label as a tooltip (see §4.7) — mandatory so EN/ZH labels remain discoverable. **[ZH-EN universal]**

#### 4.4.2 Top nav (topbar)

- Height `--sizing-topbar-height (56px / 3.5rem)`, background `--color-bg-surface (#FFFFFF)`, bottom border `1px --color-border (#E4E4E7)`, `z-index --zIndex-sticky-header (100)`, `position: sticky; top: 0`. Horizontal padding `--layout-page-padding-x (32px / 2rem)`. **[ZH-EN universal]**
- Contents, left→right: collapse toggle, breadcrumbs (left); **tenant switcher** (dropdown, see §4.6.3), language toggle `中 / EN`, environment pill, user avatar (right). Right-cluster gap `--spacing-2 (16px / 1rem)`. **[ZH-EN universal]**
- **Language toggle** is a 2-segment control, each segment min-width `40px / 2.5rem`, height `--sizing-control-height-sm (28px / 1.75rem)`, `--radius-button (6px)`; active segment bg `--color-primary-subtle (#EEF2FF)`, text `--color-primary (#4F46E5)`, inactive segment text `--color-text-secondary (#52525B)`. **[ZH-EN universal]**

#### 4.4.3 Breadcrumbs

```
Knowledge Bases  ›  kb_hr_policies  ›  Backends  ›  qdrant
知识库            ›  kb_hr_policies  ›  后端        ›  qdrant
```

- Font `--font-size-en-body (0.875rem / 14px)` / `--font-size-zh-body (0.9375rem / 15px)`; segments `--color-text-secondary (#52525B)`, current (last) `--color-text-primary (#18181B)` `--font-weight-medium (500)`. Separator `›` in `--color-text-disabled (#A1A1AA)`, `--spacing-1 (8px / 0.5rem)` horizontal margin each side. **[Chinese-first]** — ZH +1px.
- **Mono segments** (a `knowledge_id` in the trail) render in `--font-family-mono` at `--font-size-mono-default (0.8125rem / 13px)`, `font-feature-settings: var(--font-feature-mono)`, color `--color-mono-id (#3730A3)`. **[ZH-EN universal]**
- **Overflow:** when the trail exceeds the available width, collapse middle segments to `…` with a dropdown; first and last always visible. Each text segment `max-width 200px / 12.5rem` with `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`. **[English-first]** — EN segment labels are the ones that grow; ZH stay short.

---

### 4.5 Tables / lists

The console's primary data surface: KB lists, ingestion jobs, Playground result rows, `sources_status`.

#### 4.5.1 Dimensions & density

| Property | Token / value |
|----------|---------------|
| **Header height** | `--sizing-row-height-default` `44px / 2.75rem` (fixed) |
| **Row height — dense** | `--sizing-row-height-dense (36px / 2.25rem)` |
| **Row height — default** | `--sizing-row-height-default (44px / 2.75rem)` |
| **Row height — comfortable** | `--sizing-row-height-comfortable (52px / 3.25rem)` |
| **Cell padding (default)** | `--sizing-table-cell-pad-y (8px / 0.5rem)` × `--sizing-table-cell-pad-x (12px / 0.75rem)` |
| **Cell padding (dense)** | `--sizing-table-cell-pad-y-dense (6px / 0.375rem)` × `--sizing-table-cell-pad-x (12px / 0.75rem)` |

- **Density modes:** dense / default / comfortable selectable via a toolbar control; default mode ships first. **[Chinese-first]** — ZH text at `--font-size-zh-body (0.9375rem / 15px)` + `--line-height-zh-body (1.70)` needs the default `44px` row; dense `36px` is comfortable for EN/mono but tight for ZH, so dense mode steps ZH down to `--font-size-zh-small (0.8125rem / 13px)`.
- **Header:** background `--color-bg-subtle (#F4F4F5)`, text `--color-text-secondary (#52525B)`, `--font-size-en-h6 (0.75rem / 12px)` EN / `--font-size-zh-h6 (0.8125rem / 13px)` ZH, `--font-weight-semibold (600)`, `letter-spacing --letter-spacing-wide (0.04em)`, `text-transform: uppercase` for EN only (CJK is never uppercased). **[English-first]** — uppercasing applies to Latin headers; ZH headers keep natural case and drop letter-spacing to `--letter-spacing-normal (0em)`.
- **Zebra striping:** odd rows `--color-bg-surface (#FFFFFF)`, even rows `--color-bg-app (#FAFAFA)`. Row hover `--color-primary-subtle (#EEF2FF)`. Selected row `--color-primary-subtle (#EEF2FF)` + `--border-width-emphasis (2px / 0.125rem)` left accent `--color-primary (#4F46E5)`. **[ZH-EN universal]**
- **Row separators:** `1px --color-border-subtle (#F4F4F5)` bottom border. **[ZH-EN universal]**

#### 4.5.2 Monospace columns & column widths

All identifier, score, and timing columns use `--font-family-mono` with `font-feature-settings: var(--font-feature-mono)`. Minimum column widths are sized to the **longest realistic EN token**, since CJK does not appear in these columns.

| Column | Font / color | Min-width | Align | Overflow |
|--------|--------------|-----------|-------|----------|
| `knowledge_id` | mono `--font-size-mono-default (0.8125rem / 13px)`, `--color-mono-id (#3730A3)` | `200px / 12.5rem` | left | ellipsis + `title`; copy-on-click icon |
| `doc_id` | mono `--font-size-mono-default (0.8125rem / 13px)`, `--color-text-primary (#18181B)` | `140px / 8.75rem` | left | ellipsis + `title` |
| `chunk_id` | mono `--font-size-mono-default (0.8125rem / 13px)`, `--color-text-secondary (#52525B)` | `160px / 10rem` | left | ellipsis (`doc_4412#7`) |
| `score` | mono `--font-size-mono-default (0.8125rem / 13px)` tnum, `--color-text-primary (#18181B)` | `72px / 4.5rem` | right | fixed 2-decimal `0.83`; never wraps |
| `took_ms` | mono `--font-size-mono-default (0.8125rem / 13px)` tnum, `--color-text-secondary (#52525B)` | `72px / 4.5rem` | right | `41 ms` with dim unit suffix |
| `status` | badge (§4.6) | `96px / 6rem` | left | badge truncates internally |
| `backend` | mono `--font-size-mono-default (0.8125rem / 13px)`, `--color-mono-accent (#0B7285)` | `120px / 7.5rem` | left | `qdrant` / `live:http` |
| `updated_at` | mono `--font-size-mono-default (0.8125rem / 13px)` tnum, `--color-text-secondary (#52525B)` | `160px / 10rem` | left | ISO/relative |
| Display name (text) | base font `--font-size-en-body (0.875rem)` / `--font-size-zh-body (0.9375rem)` | `200px / 12.5rem`, `max 360px / 22.5rem` | left | 1-line ellipsis |
| Actions | — | `min 88px / 5.5rem` per 2 icons | right | sticky right |

- **Score column heat chip:** a `12px / 0.75rem` square swatch from `--color-score-heat-0…4` (`#EEF2FF → #C7D7FE → #93B4FD → #5B8DEF → #4F46E5`) keyed to the `[0,1]` score, `--spacing-0_5 (4px / 0.25rem)` left of the number. Buckets: `[0,0.2)→#EEF2FF`, `[0.2,0.4)→#C7D7FE`, `[0.4,0.6)→#93B4FD`, `[0.6,0.8)→#5B8DEF`, `[0.8,1]→#4F46E5`. **[ZH-EN universal]**
- **Horizontal scroll vs ellipsis:** the table body scrolls horizontally when the sum of min-widths exceeds the viewport; the first column (display name or `knowledge_id`) and the Actions column are `position: sticky` (left and right respectively) with a `--shadow-hover (0 1px 3px 0 rgba(24,24,27,0.08), 0 1px 2px -1px rgba(24,24,27,0.06))` edge shadow on scroll. Text columns ellipsize; **mono id columns ellipsize but the full value is always available via `title` and a copy icon**. **[English-first]** — only EN/ASCII columns drive horizontal scroll; a ZH-only table (display names in Chinese) is narrower and rarely scrolls.

#### 4.5.3 Per-row action buttons

- Up to 2 inline ghost icon buttons (`28px / 1.75rem` square, `16px / 1rem` glyph) + an overflow `⋮`. Revealed on row hover (`opacity: 0 → 1`, transition `opacity var(--motion-duration-fast 120ms) var(--motion-easing-standard cubic-bezier(0.2,0,0,1))`); always visible on touch/focus. Anchored right, `--spacing-1_5 (12px / 0.75rem)` from the right cell edge. **[ZH-EN universal]**
- Destructive row action (Delete document) uses the danger ghost style; opens a confirm modal, never deletes inline. **[ZH-EN universal]**

```
│ kb_hr_policies   │ HR Policies        │ hybrid │ 4 │ ●succeeded │  ✎  ⧉  ⋮  │
│ ↑ mono #3730A3   │ ↑ base, ellipsis   │ mono   │   │ ↑ badge    │  ↑ hover  │
```

---

### 4.6 Tags / badges

Status badges encode `sources_status` (`ok` / `timeout` / `error`) and job states (`queued` / `running` / `succeeded` / `failed`), plus metadata tags (domain, lang).

#### 4.6.1 Status badge spec

| Status | Dot / accent | Text color | Background |
|--------|--------------|-----------|-----------|
| **ok / succeeded** | `--color-success (#16A34A)` | `--color-success-text (#15803D)` | `--color-success-subtle (#F0FDF4)` |
| **running** | `--color-info (#2563EB)` (animated pulse) | `--color-info-text (#1D4ED8)` | `--color-info-subtle (#EFF6FF)` |
| **queued / idle** | `--color-idle (#64748B)` | `--color-text-secondary (#52525B)` | `--color-idle-subtle (#F1F5F9)` |
| **timeout** | `--color-warning (#D97706)` | `--color-warning-text (#B45309)` | `--color-warning-subtle (#FFFBEB)` |
| **error / failed** | `--color-error (#DC2626)` | `--color-error-text (#B91C1C)` | `--color-error-subtle (#FEF2F2)` |

- **Form:** height `20px / 1.25rem`, padding `2px / 0.125rem` × `--spacing-1 (8px / 0.5rem)`, `--radius-badge (4px)`, `--font-size-en-small (0.75rem / 12px)` EN / `--font-size-zh-small (0.8125rem / 13px)` ZH, `--font-weight-medium (500)`. Optional leading `6px / 0.375rem` status dot with `6px / 0.375rem` gap. **[Chinese-first]** — ZH +1px.
- **`running` pulse:** dot `opacity: 1 → 0.4 → 1` over `1200ms ease-in-out infinite`. **[ZH-EN universal]**
- **Bilingual labels:**

```
ok        成功            timeout   超时
running   运行中          error     失败
queued    排队中          succeeded 成功
```

**[English-first]** for sizing — `succeeded` (9 chars ≈ 64px) is wider than `成功` (2 glyphs ≈ 30px); badge sizes to content with `max-width 120px / 7.5rem`, then `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`. **Status badges never wrap** — a wrapped status is unreadable.

#### 4.6.2 Metadata / pill tags

- Removable filter pills (domain, lang, weight): `--radius-pill (9999px)`, height `24px / 1.5rem`, padding `2px / 0.125rem` × `10px / 0.625rem`, bg `--color-bg-muted (#E4E4E7)`, text `--color-text-secondary (#52525B)`, `--font-size-en-small (0.75rem / 12px)` / `--font-size-zh-small (0.8125rem / 13px)`; trailing `×` (`12px / 0.75rem`) at `6px / 0.375rem` gap. **Max internal text width 160px / 10rem**, ellipsis beyond. **[English-first]** — EN tag values ("knowledge_base") run long; ZH values ("知识库") are compact.

#### 4.6.3 Tenant switcher (dropdown)

A `--sizing-control-height-md (36px / 2.25rem)` trigger showing the active tenant (mono `tenant_id` in `--color-mono-id (#3730A3)` + display name), `--radius-button (6px)`, `max-inline-size 200px / 12.5rem` with `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`; opens a `--zIndex-dropdown (1000)` menu, search-filterable, `--shadow-floating (0 8px 16px -4px rgba(24,24,27,0.10), 0 4px 8px -4px rgba(24,24,27,0.06), 0 0 0 1px rgba(24,24,27,0.04))`. **[English-first]** — tenant display names in EN can be long; ZH names are short, so the trigger truncates EN first.

---

### 4.7 Tooltips

- **Trigger:** hover (delay `200ms` open / `0ms` close) and keyboard focus. `z-index --zIndex-tooltip (1200)`. **[ZH-EN universal]**
- **Style:** bg `--color-bg-code (#0F172A)`, text `--color-code-fg (#E2E8F0)`, `--radius-sm (4px)`, padding `6px / 0.375rem` × `10px / 0.625rem`, `--font-size-en-small (0.75rem / 12px)` / `--font-size-zh-small (0.8125rem / 13px)`, `--shadow-floating (0 8px 16px -4px rgba(24,24,27,0.10), 0 4px 8px -4px rgba(24,24,27,0.06), 0 0 0 1px rgba(24,24,27,0.04))`. Mono content (full `knowledge_id`, raw score, full filter DSL) in `--font-family-mono` at `--font-size-mono-dense (0.75rem / 12px)` with `font-feature-settings: var(--font-feature-mono)`. **[Chinese-first]** — ZH +1px.
- **Max width & overflow:** `max-width 280px / 17.5rem`; text wraps via `overflow-wrap: anywhere` (so a long EN sentence or unbreakable id wraps inside instead of overflowing). `line-height --line-height-mixed (1.60)`. Single-line ZH tooltips ("点击复制") stay one line; multi-line EN ("Click to copy the full knowledge_id to clipboard") wraps to ≤ 4 lines. **[English-first]**
- **Arrow:** `6px / 0.375rem`, same `--color-bg-code (#0F172A)`, centered on the trigger edge; tooltip flips side to stay within viewport. **[ZH-EN universal]**

---

### 4.8 Modals & drawers

#### 4.8.1 Modal sizes

| Size | Width | Use |
|------|-------|-----|
| **sm** | `400px / 25rem` | confirms (delete doc, drop backend) |
| **md** (default) | `560px / 35rem` | create/register forms |
| **lg** | `800px / 50rem` | connector config, JSON envelope viewer |

- Max-height `calc(100vh − 96px)` (`100vh − 6rem`); body scrolls, header and footer stay fixed. `--radius-modal (12px)`, `--shadow-modal (0 24px 48px -12px rgba(24,24,27,0.18), 0 0 0 1px rgba(24,24,27,0.05))`, `z-index --zIndex-modal (1310)`. Centered, top offset `--spacing-6 (48px / 3rem)` min. **[ZH-EN universal]**
- **Overlay:** `rgba(24,24,27,0.45)` over the page (derived from the `#18181B` ink used across `--shadow-*` tokens), `z-index --zIndex-modal-overlay (1300)`, fade-in `opacity var(--motion-duration-base 180ms) var(--motion-easing-standard cubic-bezier(0.2,0,0,1))`. **[ZH-EN universal]**

#### 4.8.2 Structure

```
┌──────────────────────── modal (md 560px) ─────────────────────────┐
│  Register a knowledge base                                  [ ✕ ]  │ ← header, pad 24
│  ────────────────────────────────────────────────────────────────  │
│                                                                    │
│  ...form fields, scrollable body (pad 24, max-height capped)...    │
│                                                                    │
│  ────────────────────────────────────────────────────────────────  │
│                                  [ Cancel ]   [ Register KB ]──24px │ ← footer
└────────────────────────────────────────────────────────────────────┘
```

- **Header:** title `--font-size-en-h3 (1.125rem / 18px)` EN / `--font-size-zh-h3 (1.1875rem / 19px)` ZH, `--font-weight-semibold (600)`, `--color-text-primary (#18181B)`. Padding `--sizing-card-padding (24px / 1.5rem)` all sides. Close `✕` is a `28px / 1.75rem` ghost icon button, top-right, `--spacing-2 (16px / 1rem)` from top and right. **[Chinese-first]** — ZH +1px.
- **Title max-width & wrapping:** `max-width = modal width − 24px(left pad) − 28px(close) − 16px(gap) = 492px / 30.75rem` for md; title wraps to **max 2 lines** then ellipsis. `line-height --line-height-en-h3 (1.40)` / `--line-height-zh-h3 (1.55)`. **[English-first]** — EN titles ("Register a new knowledge base and connect its backends") wrap; ZH titles ("注册知识库") fit on one line.
- **Body:** padding `--sizing-card-padding (24px / 1.5rem)`; long EN sentences wrap with `word-break: normal; overflow-wrap: anywhere`, `line-height --line-height-mixed (1.60)`. **[ZH-EN universal]** (same word-break rule as cards, §4.3.2).
- **Footer:** padding `--spacing-2 (16px / 1rem)` × `--sizing-card-padding (24px / 1.5rem)`, top border `1px --color-border-subtle (#F4F4F5)`; primary button bottom-right `--sizing-card-padding (24px / 1.5rem)` from edge, Cancel to its left with `--spacing-1 (8px / 0.5rem)` gap. **[ZH-EN universal]**

#### 4.8.3 Close behavior

- **`✕` button**, **ESC key**, and **overlay click** all dismiss. **Exception:** forms with unsaved edits and destructive confirms suppress overlay-click and ESC, requiring an explicit button (prevents data loss). **[ZH-EN universal]**
- Focus is trapped within the modal; on open, focus moves to the first input (or to Cancel for confirms); on close, focus returns to the trigger. **[ZH-EN universal]**

#### 4.8.4 Drawers (right-side)

Used for KB detail quick-view and Playground result-envelope inspection without leaving the list.

- **Widths:** sm `400px / 25rem`, md `560px / 35rem`, lg `720px / 45rem`. Full height, anchored right, slides in `transform: translateX(0)` over `--motion-duration-slow (260ms) --motion-easing-emphasized (cubic-bezier(0.3,0,0,1))`. `--shadow-modal (0 24px 48px -12px rgba(24,24,27,0.18), 0 0 0 1px rgba(24,24,27,0.05))`, `z-index --zIndex-modal (1310)`. **[ZH-EN universal]**
- Header/footer identical to modal (§4.8.2); body scrolls vertically. A drawer commonly hosts a **JSON envelope viewer**: `--color-bg-code (#0F172A)` panel, `--color-code-fg (#E2E8F0)` text, `--font-family-mono` at `--font-size-mono-block (0.8125rem / 13px)`, `line-height --line-height-mono-block (1.60)`, `font-feature-settings: var(--font-feature-mono)`, `--radius-code-block (8px)`, with syntax-tinted keys (`--color-mono-accent (#0B7285)`) and id values (`--color-mono-id (#3730A3)`). **[ZH-EN universal]** — JSON is ASCII/locale-independent.
- Overlay `rgba(24,24,27,0.45)` (same as modal, §4.8.1), `z-index --zIndex-modal-overlay (1300)`; ESC + overlay-click close unless editing. **[ZH-EN universal]**

---

### 4.9 Cross-component invariants (quick reference)

- **Focus ring everywhere:** `--shadow-focus-ring (0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5)`, never removed for keyboard focus. **[ZH-EN universal]**
- **Mono everywhere for machine values:** any id/score/timing/JSON/DSL uses `--font-family-mono` + `font-feature-settings: var(--font-feature-mono)`; tint ids `--color-mono-id (#3730A3)`, accents/keys `--color-mono-accent (#0B7285)`. **[ZH-EN universal]**
- **ZH typographic bump:** all text components render ZH one fontSize step up vs EN (per the `fontSize.zh` vs `fontSize.en` token tracks) and at the taller `lineHeight.zh` track. **[Chinese-first]**
- **EN length is the layout stress case:** min/max widths, ellipsis, truncation, and 2-line wraps are all sized so the worst-case EN string fits or degrades gracefully; ZH always has headroom. **[English-first]**
- **Never hard-code component widths to a label;** size to content within a fixed min/max clamp so the same component holds a 2-glyph ZH label ("保存") and a 30+ char EN label ("Register a new knowledge base"). **[ZH-EN universal]**
- **Motion is shared:** interaction transitions use `--motion-duration-fast (120ms)` / `--motion-duration-base (180ms)` / `--motion-duration-slow (260ms)` with `--motion-easing-standard (cubic-bezier(0.2,0,0,1))` for state changes and `--motion-easing-emphasized (cubic-bezier(0.3,0,0,1))` for entrances (sidebar, drawer). **[ZH-EN universal]**

---

## 5. Interaction & Motion Tone

This section defines how the KB Gateway console *moves* and *responds*. The governing philosophy: an infrastructure control plane must feel **instant, purposeful, and undramatic**. Motion exists to (a) preserve spatial continuity during navigation, (b) confirm that an async action was received, and (c) communicate state change (job `running` → `succeeded`, source `ok` → `timeout`). Motion never exists to entertain. Operators stare at this console for hours; every animation must survive the "would this annoy me on the 200th view?" test. **No bounce, no overshoot, no spring physics, no decorative parallax.** Both easing curves are pure decelerations whose output never crosses below 0 or above 1, so nothing overshoots its endpoint.

All durations below map to the locked `--motion-*` tokens: `--motion-duration-fast (120ms)`, `--motion-duration-base (180ms)`, `--motion-duration-slow (260ms)`, `--motion-easing-standard (cubic-bezier(0.2, 0, 0, 1))`, `--motion-easing-emphasized (cubic-bezier(0.3, 0, 0, 1))`. All sizes are in px and rem (1rem = 16px).

---

### 5.1 Motion principles (the five rules)

1. **Fast floor, fast ceiling.** No transition the user must wait through exceeds `--motion-duration-slow (260ms)`. Most are `--motion-duration-base (180ms)` or `--motion-duration-fast (120ms)`. State feedback (hover, press) is always at `--motion-duration-fast (120ms)` so it feels mechanically attached to the cursor. **[ZH-EN universal]**
2. **Decelerate into rest.** Elements arrive at their final position slowing down, using `--motion-easing-standard (cubic-bezier(0.2, 0, 0, 1))`. This curve cannot overshoot — its output axis never exceeds [0, 1]. **[ZH-EN universal]**
3. **Opacity over geometry.** Prefer fading and short translations (≤ 8px / 0.5rem) over large slides, scales, or rotations. Large movement in a data-dense table grid reads as instability. **[ZH-EN universal]**
4. **Respect `prefers-reduced-motion`.** When set, all translate/scale transitions collapse to opacity-only crossfades at `--motion-duration-fast (120ms)`, and skeleton shimmer is replaced by a static `--color-bg-subtle (#F4F4F5)` fill. Toasts still appear/dismiss but without the slide. **[ZH-EN universal]**
5. **Numbers never animate their value.** Score numbers, `took_ms`, token counts, and job counts **snap** to their new value — they never count up or roll. Animated number tweening undermines the trust contract of an infra tool (a "rolling" `took_ms` looks like a fake gauge). Only the *container* may fade. **[ZH-EN universal]**

---

### 5.2 Transition-timing token table (per interaction class)

Every animatable interaction maps to exactly one row. Build to this table; do not invent intermediate durations.

| Interaction class | Property animated | Duration (token) | Easing (token) | Notes |
|---|---|---|---|---|
| Button / control hover | `background-color`, `border-color` | 120ms `--motion-duration-fast` | `--motion-easing-standard` | Color only, never size. |
| Button press (active) | `background-color` + 1px inset translate | 120ms `--motion-duration-fast` | `--motion-easing-standard` | See §5.3; no ripple. |
| Link / text hover | `color` | 120ms `--motion-duration-fast` | linear | `--color-text-link (#4F46E5)` → `--color-text-link-hover (#4338CA)`. |
| Focus ring appearance | `box-shadow` | 120ms `--motion-duration-fast` | `--motion-easing-standard` | `--shadow-focus-ring`. |
| Table row hover | `background-color` | 120ms `--motion-duration-fast` | linear | → `--color-bg-subtle (#F4F4F5)`. |
| Status badge state change | `background-color`, `color` | 180ms `--motion-duration-base` | `--motion-easing-standard` | e.g. `running`→`succeeded`. |
| Dropdown / popover open | `opacity` 0→1, `translateY` -4px→0 | 120ms `--motion-duration-fast` | `--motion-easing-standard` | Origin-anchored; -4px = -0.25rem. |
| Dropdown / popover close | `opacity` 1→0 | 120ms `--motion-duration-fast` | linear | No translate on close. |
| Tooltip show | `opacity` 0→1 | 120ms `--motion-duration-fast` (140ms delay) | linear | Delay before show only. |
| Toast enter | `opacity` 0→1, `translateX` +16px→0 | 180ms `--motion-duration-base` | `--motion-easing-emphasized` | Slides in from right edge; +16px = 1rem. |
| Toast exit | `opacity` 1→0, `translateX` 0→+16px | 120ms `--motion-duration-fast` | `--motion-easing-standard` | +16px = 1rem. |
| Modal overlay fade | `opacity` 0→1 on scrim | 180ms `--motion-duration-base` | `--motion-easing-standard` | Scrim `rgba(24,24,27,0.45)`. |
| Modal panel enter | `opacity` 0→1, `scale` 0.98→1 | 180ms `--motion-duration-base` | `--motion-easing-emphasized` | Max 2% scale, no bounce. |
| Modal panel exit | `opacity` 1→0, `scale` 1→0.98 | 120ms `--motion-duration-fast` | `--motion-easing-standard` | |
| Side drawer (filters/detail) | `translateX` 100%→0 | 260ms `--motion-duration-slow` | `--motion-easing-emphasized` | Largest moving surface; see §5.8. |
| Page / route transition | `opacity` 0→1, `translateY` 8px→0 | 180ms `--motion-duration-base` | `--motion-easing-standard` | 8px = 0.5rem; see §5.4. |
| Accordion / expand row | `height` (measured) + `opacity` | 180ms `--motion-duration-base` | `--motion-easing-standard` | JSON envelope expand; animate measured px height, not `auto`. |
| Skeleton shimmer | `background-position` sweep | 1200ms loop | linear | See §5.5. |
| Progress bar fill (determinate) | `width` | 260ms `--motion-duration-slow` | `--motion-easing-standard` | Job progress; eased catch-up. |
| Indeterminate progress | `transform: translateX` track sweep | 1400ms loop | `--motion-easing-standard` | Queued / unknown-count jobs. |
| Tab underline slide | `transform: translateX` + `width` | 180ms `--motion-duration-base` | `--motion-easing-standard` | Playground / detail tabs. |
| Copy-to-clipboard confirm | `opacity` swap of icon | 120ms `--motion-duration-fast` | linear | Copy mono IDs; see §5.3. |

All rows are **[ZH-EN universal]** — the timing/easing contract does not change by language. Language-sensitive *dimensions* (held widths, badge min-widths, line caps) are consolidated in §5.9.

---

### 5.3 Micro-interactions

#### Buttons — press feedback, NO ripple
We explicitly reject Material-style ripple. Ripple is decorative, draws the eye away from the data, and feels consumer-grade. Instead, buttons use a **three-state color shift plus a 1px optical press**:

- **Rest → Hover:** background shifts (e.g. primary `--color-primary (#4F46E5)` → `--color-primary-hover (#4338CA)`) over 120ms `--motion-duration-fast`, easing `--motion-easing-standard`. **[ZH-EN universal]**
- **Active (pressed):** background → `--color-primary-active (#3730A3)` and the label content translates `translateY(1px)` for 120ms, giving a tactile "key depress" without changing the layout box. Released = reverse. **[ZH-EN universal]**
- **Focus-visible:** `--shadow-focus-ring (0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5)` fades in over 120ms. Keyboard-only; mouse press does not trigger it. **[ZH-EN universal]**
- **Disabled:** no transition; static `--color-bg-muted (#E4E4E7)` fill, `--color-text-disabled (#A1A1AA)` label. **[ZH-EN universal]**

Control heights are fixed per token: `--sizing-control-height-sm (28px / 1.75rem)`, `--sizing-control-height-md (36px / 2.25rem)`, `--sizing-control-height-lg (44px / 2.75rem)`. The 1px press translate never alters these.

#### Copy-to-clipboard (critical for this product)
`knowledge_id`, `doc_id`, `chunk_id`, JSON payloads, and filter DSL all carry a copy affordance. On click: the copy glyph crossfades to a check glyph in `--color-success (#16A34A)` over 120ms, holds 1400ms, then crossfades back over 120ms. A toast is **not** used for copy — it would be too heavy for a per-ID action. **[ZH-EN universal]** A tiny inline confirmation label appears next to the icon: ZH `已复制` / EN `Copied`. **[English-first]** note: EN `Copied` (6 chars) is wider than ZH `已复制` (3 glyphs); reserve a fixed min-width of 56px (3.5rem) for the confirmation slot so the icon does not shift between languages.

#### Hover transitions
All hover state changes are color-only and at 120ms `--motion-duration-fast` (see table). Table rows tint to `--color-bg-subtle (#F4F4F5)`; never elevate or scale a table row on hover — elevation belongs to cards, not rows. Cards may raise shadow from `--shadow-xs (0 1px 2px 0 rgba(24,24,27,0.04))` to `--shadow-hover (0 1px 3px 0 rgba(24,24,27,0.08), 0 1px 2px -1px rgba(24,24,27,0.06))` over 120ms; no translate. **[ZH-EN universal]**

#### Optimistic states
The console uses optimistic UI for low-risk, high-confidence mutations to keep the control plane feeling instant:

- **Toggle rerank in Playground / toggle a backend weight switch:** flips immediately; if the backend rejects, it reverts with a 180ms `--motion-duration-base` background flash to `--color-error-subtle (#FEF2F2)` and an inline error in `--color-error-text (#B91C1C)`. **[ZH-EN universal]**
- **Rename a KB `display_name`, edit a tag:** shows the new value instantly with the row background held at `--color-info-subtle (#EFF6FF)` until the server confirms (then fades to `--color-bg-surface (#FFFFFF)` over 180ms) or reverts on failure. **[ZH-EN universal]**
- **Destructive / irreversible actions are NEVER optimistic.** Deleting a document (propagates to all backends per spec §4.1), deleting a KB, or deleting a connector requires a confirm modal and shows a real pending spinner; the affected row stays in a `--color-text-tertiary (#71717A)` dimmed + striped state until the server acknowledges. **[ZH-EN universal]**

#### Submitting the retrieve query (Playground)
On "Retrieve" submit: the button enters a loading state — the label is replaced by a 16px (1rem) spinner rotating at 700ms/turn (linear), the button keeps its full width and `--sizing-control-height-md (36px / 2.25rem)`, disabled. Because retrieve is synchronous (spec §4.1) and may fan out to slow/live backends, the results panel below shows per-source skeletons (§5.5) rather than a single global spinner, so partial arrival is visible. **[ZH-EN universal]**

---

### 5.4 Page / route transitions

Navigation between top-level surfaces (Dashboard, Knowledge Bases, Jobs, Playground, Settings) uses a **subtle fade-up**, not a horizontal slide. Horizontal slides imply a spatial "back/forward" model the console does not have (it is hub-and-spoke nav, not a linear flow).

- **Outgoing view:** `opacity` 1→0 over 120ms `--motion-duration-fast`, no movement. **[ZH-EN universal]**
- **Incoming view:** `opacity` 0→1 and `translateY(8px → 0)` (8px = 0.5rem) over 180ms `--motion-duration-base`, easing `--motion-easing-standard (cubic-bezier(0.2, 0, 0, 1))`. **[ZH-EN universal]**
- The persistent chrome (sidebar `--layout-sidebar-width (240px / 15rem)`, topbar `--sizing-topbar-height (56px / 3.5rem)`) does **not** animate or re-render across route changes — only the content region inside `--layout-content-max-width (1440px / 90rem)` transitions. **[ZH-EN universal]**

**LIST → DETAIL drill-down** (KB list row → KB detail; Job row → Job detail) uses the same fade-up, but the page heading (the KB name / job id) is a **shared element**: it holds position while the surrounding detail content fades up around it. This anchors the user's eye on the identifier they clicked.

> ZH/EN note **[Chinese-first]**: the shared-element heading must not animate its width. Because a KB `display_name` like EN `Q3 Engineering Onboarding Handbook` runs ~40–60% longer than ZH `三季度工程入职手册`, animating a width change during the shared transition would cause a visible reflow jolt in EN. Hold the heading at its detail-page width from frame 1; only fade the siblings.

**Tab switches within a page** (e.g. Playground: `Results` / `Raw JSON` / `Sources status`; KB detail: `Backends` / `Documents` / `Jobs`) do **not** trigger a route transition. The active-tab underline slides 180ms `--motion-duration-base` (see table), and the panel below crossfades `opacity` over 120ms `--motion-duration-fast` with no vertical movement (vertical movement on tab switch would fight the underline's horizontal motion). **[ZH-EN universal]**

---

### 5.5 Loading skeletons

Skeletons are used for **structured, predictable layouts** where the shape is known before data arrives. A spinner is used only where the shape is unknown or the wait is a single atomic action (button submit, modal confirm).

**Skeleton visual spec** **[ZH-EN universal]**:
- Base fill: `--color-bg-subtle (#F4F4F5)`. Shimmer highlight sweep: a linear-gradient band of `--color-bg-muted (#E4E4E7)` moving left→right, 1200ms loop, linear. Under `prefers-reduced-motion`, the sweep is removed and the static `--color-bg-subtle (#F4F4F5)` fill remains.
- Skeleton bars use `--radius-sm (4px)`; corner radius matches the real content they stand in for.
- Skeleton bars for **monospace ID columns** are rendered narrower and at a fixed width (since IDs are uniform length), e.g. a 120px (7.5rem) bar for a `doc_id` column; skeleton bars for free text use 60–90% randomized widths to read as natural prose.

**Where skeletons are used:**

| Surface | Skeleton shape | Count / behaviour |
|---|---|---|
| KB list table | Full-width rows at `--sizing-row-height-default (44px / 2.75rem)` | 8 skeleton rows; columns match real layout (name, `knowledge_id` mono, backend chips, status). |
| Jobs list table | Rows at `--sizing-row-height-dense (36px / 2.25rem)` | 10 skeleton rows; status-badge column is a 72px (4.5rem) pill skeleton (matches badge min-width, §5.6). |
| Dashboard stat cards | Card at `--sizing-card-padding (24px / 1.5rem)` | Big-number area = one 32px (2rem) tall bar; label = one small bar. Snaps to real number (no count-up, §5.1). |
| Playground result cards | Stacked result envelopes | **Per-source skeletons** — one skeleton card per requested backend, replaced independently as each source returns (see below). |
| KB / Job detail header | Heading + meta row | Title bar 280px (17.5rem) wide; 3 meta chips. |
| JSON / code panel | Lines in `--color-bg-code (#0F172A)` panel | 6–10 lines of varied-width `--color-code-fg (#E2E8F0)` skeleton bars at `--font-size-mono-block (0.8125rem / 13px)` line metrics (`--line-height-mono-block (1.60)`). |

**Playground per-source progressive loading (signature behaviour).** Because `retrieve()` fans out and may return `partial: true` with mixed `sources_status` (spec §4.1, §9.2), the results region renders **one skeleton block per source in the request**, each labeled with its backend type (`qdrant`, `neo4j`, `multimodal`, `live:http`). As each source resolves:
- **ok:** its skeleton crossfades (120ms `--motion-duration-fast`) into real result cards; a `--color-success (#16A34A)` status dot and the `took_ms` value appear (snapped, not animated, §5.1). **[ZH-EN universal]**
- **timeout / error:** its skeleton crossfades into an inline degraded strip using `--color-warning-subtle (#FFFBEB)` with `--color-warning-text (#B45309)` text (timeout) or `--color-error-subtle (#FEF2F2)` with `--color-error-text (#B91C1C)` text (error), showing the per-source status and `took_ms`. The block does not collapse to zero height — coverage gaps must remain visible. **[ZH-EN universal]**

This makes the `partial` flag tangible: the user watches sources land one by one.

---

### 5.6 Progress for async ingestion jobs

Ingestion is asynchronous (spec §4.1, §8): push returns `{ job_id }`; status is `queued` / `running` / `succeeded` / `failed` with counts. Progress UI must reflect that counts may be unknown early.

- **`queued`:** indeterminate bar — a 30%-width band sweeping the full track over a 1400ms loop, easing `--motion-easing-standard`. Track `--color-bg-muted (#E4E4E7)`, band `--color-info (#2563EB)`. Status badge: `--color-info-subtle (#EFF6FF)` bg / `--color-info-text (#1D4ED8)` text. **[ZH-EN universal]**
- **`running` with known totals:** determinate bar; `width` animates to `(done/total)` over 260ms `--motion-duration-slow` each time a poll updates the count, easing `--motion-easing-standard` so the bar glides to catch up rather than jumping. Fill `--color-primary (#4F46E5)`. The numeric `done / total` (e.g. `142 / 500 docs`) renders in `--font-family-mono` with `--font-feature-mono ("tnum" 1, "zero" 1)` and **snaps** per §5.1. **[ZH-EN universal]**
- **`running` with unknown totals** (crawl connectors before discovery completes): stays indeterminate; shows a live monospace processed-count `142 docs` that snaps. **[ZH-EN universal]**
- **`succeeded`:** bar fills to 100%, then over 180ms `--motion-duration-base` the bar color crossfades to `--color-success (#16A34A)` and the track fades out; badge → `--color-success-subtle (#F0FDF4)` bg / `--color-success-text (#15803D)` text. No celebratory animation. **[ZH-EN universal]**
- **`failed`:** bar freezes at its last width and crossfades to `--color-error (#DC2626)` over 180ms `--motion-duration-base`; badge → `--color-error-subtle (#FEF2F2)` bg / `--color-error-text (#B91C1C)` text. A "View error" disclosure expands the failure detail via the accordion transition (180ms `--motion-duration-base`). **[ZH-EN universal]**

**Polling cadence & live update motion:** job rows refresh on a poll interval; when a status badge changes between polls, it uses the 180ms `--motion-duration-base` badge state-change transition (table) so the eye catches the change without a jarring swap. Newly-arrived job rows fade-up (`opacity` + `translateY(8px → 0)`, 180ms `--motion-duration-base`) at the top of the list; existing rows below shift down with a 180ms `--motion-easing-standard` transform settle (no spring). **[ZH-EN universal]**

> ZH/EN note **[English-first]**: status labels differ in width — EN `succeeded` (9 chars) vs ZH `成功` (2 glyphs), EN `running` vs ZH `运行中`. Badge min-width is fixed at 72px (4.5rem) and labels are centered, so a status change never reflows the row regardless of language. Truncation is not allowed on status labels in either language — if EN exceeds the badge, the badge grows; the row height stays fixed at `--sizing-row-height-dense (36px / 2.25rem)`.

**Bilingual status labels** (rendered in the base/CJK family per the typography section, never monospace):
- ZH `排队中` / EN `Queued`
- ZH `运行中` / EN `Running`
- ZH `成功` / EN `Succeeded`
- ZH `已失败` / EN `Failed`

---

### 5.7 Toast / notification system

**Placement:** top-right corner. The toast stack clears the topbar (`--sizing-topbar-height (56px / 3.5rem)`) and sits below it, inset from the right edge by `--spacing-3 (24px / 1.5rem)`. Top offset = topbar 56px + `--spacing-2 (16px / 1rem)` gap = **72px (4.5rem)** from the viewport top; right offset = **24px (1.5rem)**. **[ZH-EN universal]** Top-right is chosen over bottom-right because bottom-right is where the Playground "Retrieve" action and result counts live; notifications must not occlude live data.

**Toast dimensions:** width **360px (22.5rem)** fixed; min-height **48px (3rem)**; padding `--sizing-card-padding-compact (16px / 1rem)`; radius `--radius-card (8px)`; shadow `--shadow-floating (0 8px 16px -4px rgba(24,24,27,0.10), 0 4px 8px -4px rgba(24,24,27,0.06), 0 0 0 1px rgba(24,24,27,0.04))`. **[ZH-EN universal]** Width is fixed (not content-hugging) so ZH and EN toasts share an identical footprint and the stack edge stays clean — EN text simply wraps to more lines (min-height grows), ZH stays shorter. **[Chinese-first]** rationale: fixed width prevents the ragged stack a content-hugging width would produce when ZH `知识库已创建` and EN `Knowledge base created successfully` sit in the same stack.

**Stack behaviour:** newest on top; vertical gap **12px (0.75rem / `--spacing-1_5`)** between toasts; max **4** visible; a 5th collapses the oldest into a `+N more` affordance. Each new toast slides in (180ms `--motion-duration-base`, enter row in §5.2); when one dismisses, the stack above it settles downward over 180ms `--motion-easing-standard`. **[ZH-EN universal]**

**Auto-dismiss timing by severity:**
- **Success** (`--color-success (#16A34A)` accent rail): auto-dismiss **4000ms**. **[ZH-EN universal]**
- **Info** (`--color-info (#2563EB)`): auto-dismiss **5000ms**. **[ZH-EN universal]**
- **Warning** (`--color-warning (#D97706)`): auto-dismiss **8000ms**. **[ZH-EN universal]**
- **Error** (`--color-error (#DC2626)`): **never auto-dismiss** — manual close only, because an operator must consciously acknowledge a failure. **[ZH-EN universal]**
- Hover over any toast **pauses** its auto-dismiss timer; mouse-leave resumes it. **[ZH-EN universal]**

A 3px (0.1875rem) left accent rail in the severity color identifies type; a thin progress line at the bottom edge depletes over the auto-dismiss duration (linear) so the user can see time remaining. Error toasts have no depletion line. **[ZH-EN universal]**

> ZH/EN note **[English-first]**: because EN strings run 40–60% longer, an EN toast that wraps to 3 lines must still absorb min-height growth gracefully; cap toast text at 4 lines, then truncate with an ellipsis and a "Details" / `详情` link. ZH rarely reaches this cap at 360px width.

**Bilingual examples:**
- Success — ZH `知识库 kb_hr_policies 创建成功` / EN `Knowledge base "kb_hr_policies" created`
- Warning — ZH `部分来源超时（neo4j），结果可能不完整` / EN `Some sources timed out (neo4j); results may be partial`
- Error — ZH `摄取任务失败：嵌入接口返回 429` / EN `Ingestion job failed: embedding API returned 429`

The `knowledge_id` / backend name inside any toast renders in `--font-family-mono` with `--font-feature-mono ("tnum" 1, "zero" 1)` at `--font-size-mono-dense (0.75rem / 12px)`, colored `--color-mono-id (#3730A3)`, regardless of surrounding language. **[ZH-EN universal]**

---

### 5.8 Responsive breakpoints & adaptation strategy

The console is a **desktop-first developer tool**. The primary target is wide desktop; mobile is a degraded read-mostly experience (an SRE glancing at job/source health from a phone), not a full authoring surface. Breakpoints (exact px and rem):

| Name | Range | Token anchor |
|---|---|---|
| **Mobile** | `< 768px` (`< 48rem`) | — |
| **Tablet** | `768px – 1023px` (`48rem – 63.9375rem`) | — |
| **Desktop** | `1024px – 1439px` (`64rem – 89.9375rem`) | content grows toward `--layout-content-max-width (1440px / 90rem)` |
| **Wide** | `≥ 1440px` (`≥ 90rem`) | content capped at `--layout-content-max-width (1440px / 90rem)`, centered with auto margins |

Breakpoint transitions are **not animated** — layout reflows are instant on resize (animating a column count or sidebar collapse during a window drag is janky and pointless). Only the user-initiated sidebar collapse toggle animates (see below). **[ZH-EN universal]**

**Per-breakpoint adaptation:**

**Wide (≥ 1440px)** **[ZH-EN universal]**
- Sidebar expanded at `--layout-sidebar-width (240px / 15rem)`; content centered at 1440px (90rem) with `--layout-page-padding-x (32px / 2rem)` and `--layout-page-padding-y (24px / 1.5rem)`.
- Playground runs a **three-pane split**: left request-builder pane, center results pane, and right `sources_status`/diagnostics pane (per §3.6), overriding the content cap to `1680px` / `105rem`; gutter `--layout-grid-gutter (24px / 1.5rem)`.
- Dashboard uses a 12-column grid (`--layout-grid-columns: 12`); stat cards 3-up or 4-up.
- Tables show all columns including secondary mono IDs.

**Desktop (1024px – 1439px)** **[ZH-EN universal]**
- Sidebar `--layout-sidebar-width (240px / 15rem)`, collapsible to `--layout-sidebar-collapsed (56px / 3.5rem)` by user toggle (animates `width` over 180ms `--motion-duration-base`, easing `--motion-easing-standard`; nav labels crossfade out over 120ms `--motion-duration-fast`, leaving the `--sizing-nav-item-height (36px / 2.25rem)` icons).
- Page padding `--layout-page-padding-x (32px / 2rem)`.
- Playground keeps the three-pane split but the right diagnostics pane collapses first; below ~1180px (73.75rem) the panes stack (request builder collapses into a sticky top bar — see playground reflow).
- Dashboard stat cards 3-up. Tables may hide the *least-critical* secondary column (e.g. `updated_at`) behind a column-visibility menu, never the identity columns.

**Tablet (768px – 1023px)** **[ZH-EN universal]**
- Sidebar **auto-collapses** to the icon rail `--layout-sidebar-collapsed (56px / 3.5rem)`; tapping expands it as an overlay drawer (slides in 260ms `--motion-duration-slow`, easing `--motion-easing-emphasized`) over a `rgba(24,24,27,0.45)` scrim, not pushing content.
- Page padding reduces to `--spacing-3 (24px / 1.5rem)`.
- **Tables → horizontal scroll with pinned identity column.** The first column (name + `knowledge_id` / `job_id`) is `position: sticky; left: 0` so the operator never loses the row identity while scrolling numeric/status columns. A right-edge gradient shadow signals more columns. We do **not** convert to cards at tablet — engineers expect tabular scanning. **[ZH-EN universal]**
- Playground reflows to **single column, vertical**: query+config block on top, results below. Config inputs go full-width.
- Dashboard stat cards 2-up.

**Mobile (< 768px)** **[ZH-EN universal]**
- Sidebar becomes a top hamburger; opening it slides a full-height drawer from the left (260ms `--motion-duration-slow`, easing `--motion-easing-emphasized`) over a `rgba(24,24,27,0.45)` scrim.
- Page padding `--spacing-2 (16px / 1rem)`; topbar stays `--sizing-topbar-height (56px / 3.5rem)`.
- **Dense tables → card list.** Each row collapses into a stacked card (`--sizing-card-padding-compact (16px / 1rem)`, radius `--radius-card (8px)`): primary line = display name; second line = `knowledge_id` in `--font-family-mono`, color `--color-mono-id (#3730A3)`; status badge top-right; remaining fields as label/value pairs. This is the one place table→card conversion happens, because horizontal scroll on a phone is hostile. **[ZH-EN universal]**
- **Playground is read-and-light-edit only on mobile.** The full filter DSL editor and advanced fusion/rerank/per-source config are hidden behind an "Advanced (open on desktop)" / `高级（请在桌面端打开）` notice; mobile supports query text + KB selection + a basic filter chip picker. Result cards render single-column, full width; the `Raw JSON` tab is available (horizontally scrollable code block in `--color-bg-code (#0F172A)`). **[ZH-EN universal]**
- Multi-column forms (connector config) become single-column; field labels sit above inputs (never beside). **[ZH-EN universal]**

**ASCII wireframe — table responsive behaviour across breakpoints:**

```
WIDE / DESKTOP (>=1024px)  — full table, all columns
+------------------------------------------------------------------+
| Name              | knowledge_id   | Backends      | Status | ... |
|-------------------|----------------|---------------|--------|-----|
| HR Policies       | kb_hr_policies | qdrant neo4j  |  ok    | ... |
+------------------------------------------------------------------+

TABLET (768-1023px)  — pinned identity col + horizontal scroll
+----------------------+ - - - scroll - - - >
| Name / knowledge_id  | Backends | Status | took_ms | ...
|----------------------|----------|--------|---------|
| HR Policies          | qdrant.. |  ok    |   41    |
| kb_hr_policies (mono)|          |        |         |
+----------------------+ (sticky) [right-edge fade shadow] -->

MOBILE (<768px)  — table becomes card list
+--------------------------------------+
| HR Policies                  [ ok ]  |
| kb_hr_policies            (mono/id)  |
| Backends:  qdrant  neo4j  multimodal |
| Updated:   2026-06-14                |
+--------------------------------------+
```

**ASCII wireframe — Playground reflow:**

```
WIDE / DESKTOP (three-pane split, gutters 24px / 1.5rem; content capped 1680px / 105rem)
+-----------------------+----------------------------+----------------------+
| REQUEST BUILDER       | RESULTS                    | SOURCES / DIAGNOSTICS|
|  query [___________]  |  result envelope card      |  [qdrant  ok   41ms] |
|  knowledge_ids [chips]|  result envelope card      |  [neo4j  t/out 500ms]|
|  filters DSL  {  }    |  result envelope card      |  ! partial: true     |
|  rerank [ off|ON ]    |  (degraded strip, warning) |  total 540ms · raw{} |
|  [ Run retrieve ]     |                            |                      |
+-----------------------+----------------------------+----------------------+

TABLET / MOBILE (single column, vertical stack)
+------------------------------------------+
| QUERY & CONFIG (collapsible)             |
|  query [______________________________]  |
|  knowledge_ids [chips]   filters {  }    |
|  [ Retrieve ]                            |
+------------------------------------------+
| RESULTS                                  |
|  [src: qdrant ok 41ms]                   |
|   result envelope card                   |
|  [src: neo4j timeout 500ms] (degraded)   |
+------------------------------------------+
```

---

### 5.9 ZH/EN motion & truncation summary

Most motion is identical across languages; the language-sensitive points are consolidated here for the build:

- **Width-holding during shared-element transitions** **[Chinese-first]**: EN headings/labels run 40–60% longer; never animate `width` on a text element during a transition, or EN will visibly reflow mid-animation. Lock to the final width from frame 1.
- **Fixed-width status badges & toasts** **[English-first]**: dimension from the longer EN string (status badge min-width 72px / 4.5rem; toast width 360px / 22.5rem fixed) so neither language causes reflow; ZH simply sits with more whitespace.
- **Copy-confirm slot** **[English-first]**: reserve 56px (3.5rem) so EN `Copied` vs ZH `已复制` does not shift the icon.
- **Line-count caps** **[English-first]**: EN toast text caps at 4 lines then truncates to a "Details" / `详情` link; ZH rarely reaches the cap.
- **No value-tweening in any language** **[ZH-EN universal]**: scores, `took_ms`, counts always snap.
- **Reduced-motion fallback** **[ZH-EN universal]**: identical in both languages — translates/scales become opacity crossfades at 120ms `--motion-duration-fast`; skeleton shimmer becomes a static `--color-bg-subtle (#F4F4F5)` fill.
- **Monospace inside motion** **[ZH-EN universal]**: any `knowledge_id` / `doc_id` / `chunk_id` rendered inside a toast, badge, or transitioning card stays `--font-family-mono` with `--font-feature-mono ("tnum" 1, "zero" 1)`, so numeric IDs never shift width mid-fade.

---

## 6. Language & Internationalisation Adaptation

The KB Gateway console ships **bilingual-by-construction**: every screen renders in Simplified Chinese (`zh-CN`) or English (`en`) from the same component tree, the same layout, and the same token set. This section specifies text direction, font fallbacks, overflow/wrapping, numeric formatting, localisation keying with hard length budgets, and CJK/Latin punctuation — so a developer can build pixel-accurate mockups in both languages with zero guesswork.

The governing constraint: **English strings run 40–60% longer than their Chinese equivalents** for chrome and labels, while Chinese body text is set one step larger and looser — compare `--font-size-zh-body (0.9375rem / 15px)` vs `--font-size-en-body (0.875rem / 14px)`, and `--line-height-zh-body (1.70)` vs `--line-height-en-body (1.55)`. Layouts must therefore **flex on the inline axis** and never hard-pin a label to a fixed pixel width.

---

### 6.1 Text direction

**[ZH-EN universal]** Both `zh-CN` and `en` are **left-to-right (LTR)**. The document sets `dir="ltr"` and `lang` on `<html>` (`lang="zh-CN"` or `lang="en"`), switched by the active locale. `lang` is mandatory — it drives the `:lang()` font-stack switch (§6.2), correct CJK line-breaking, and full-width vs half-width punctuation metrics in the browser.

**[ZH-EN universal] — RTL is OUT of v1 scope, but the layout is RTL-ready by construction.** No Arabic/Hebrew locale ships in v1. To avoid a future rewrite, **all directional CSS uses logical properties, not physical ones**:

| Use (logical) | Never (physical) |
|---|---|
| `margin-inline-start` / `-end` | `margin-left` / `margin-right` |
| `padding-inline-start` / `-end` | `padding-left` / `padding-right` |
| `inset-inline-start` / `-end` | `left` / `right` |
| `border-inline-start` | `border-left` |
| `text-align: start` / `end` | `text-align: left` / `right` |

Concrete cases this protects: the **`--layout-sidebar-width (240px / 15rem)` sidebar** would flip to the inline-end edge; the **status rail** on result envelopes (the score-heat indicator, tinted from `--color-score-heat-0…4` `[#EEF2FF, #C7D7FE, #93B4FD, #5B8DEF, #4F46E5]`) uses `border-inline-start: var(--border-width-emphasis, 2px) solid` so it flips with direction; table numeric columns set `text-align: end` stay correct. **Block-axis** properties (`margin-block`, the `--sizing-topbar-height (56px / 3.5rem)`) are direction-agnostic and unaffected. If RTL is ever enabled, the only additions are `dir="rtl"`, mirrored icons (chevrons, the playground "run →" affordance), and BiDi isolation (`unicode-bidi: isolate`) around interpolated monospace IDs so a `knowledge_id` never visually reorders inside an RTL sentence.

---

### 6.2 Font fallback strategy

**[ZH-EN universal] — every family declared in the locked tokens ends in a generic keyword** (`sans-serif` / `monospace`) so a missing webfont degrades to a real system face instead of a serif default. The four chains below are the source of truth.

**Latin / chrome — `--font-family-en`:**
```
"Inter", "Inter var", -apple-system, BlinkMacSystemFont,
"Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif
```
**[English-first]** Inter is the brand face; `-apple-system` / `BlinkMacSystemFont` cover macOS/iOS, `"Segoe UI"` Windows, `Roboto` Android/ChromeOS, `"Helvetica Neue"` / `Arial` legacy, ending in `sans-serif`. (The brief's reference `system-ui, -apple-system, "Segoe UI", sans-serif` fallback intent is satisfied here; we prefer the explicit named faces over the bare `system-ui` keyword for deterministic metrics across OSes.)

**Chinese — `--font-family-zh`:**
```
"PingFang SC", "Microsoft YaHei", "Noto Sans SC",
"Source Han Sans SC", "Hiragino Sans GB", sans-serif
```
**[Chinese-first]** `"PingFang SC"` (macOS/iOS) → `"Microsoft YaHei"` (Windows) → `"Noto Sans SC"` / `"Source Han Sans SC"` (Linux + webfont) → `"Hiragino Sans GB"` (older macOS) → `sans-serif`. This guarantees a Hanzi-capable face on every desktop OS the operator population uses.

**Mixed default — `--font-family-base`** (used where a string is unknown-locale, e.g. user-entered `display_name`):
```
"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI",
"PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif
```
**[ZH-EN universal]** Latin glyphs resolve to Inter; CJK glyphs fall through to PingFang SC / YaHei per-glyph (the browser walks the list per codepoint). This is the chain for any field that can hold both scripts in one run.

**Monospace — `--font-family-mono`** (IDs, JSON, scores, filter DSL, `took_ms`):
```
"JetBrains Mono", "SF Mono", "Roboto Mono", "Cascadia Code",
ui-monospace, Menlo, Consolas, "Noto Sans Mono CJK SC", monospace
```
**[ZH-EN universal]** Latin code resolves to JetBrains Mono with `font-feature-settings: var(--font-feature-mono)` (`"tnum" 1, "zero" 1`) so digits are tabular and zero is slashed — critical for aligning the `score` column and reading `took_ms`. The `"Noto Sans Mono CJK SC"` entry near the end catches any CJK character that appears inside a monospace context (e.g. a Chinese `display_name` echoed in a JSON envelope) so it renders monospaced-CJK rather than dropping to `.notdef` tofu.

**Loading rules [ZH-EN universal]:** `font-display: swap` on all `@font-face` so first paint never blocks. **Preload only the Latin Inter + JetBrains Mono subsets** (always needed); the `zh` SC subset is loaded conditionally via `unicode-range` and is **not preloaded** under `lang="en"` (the SC webfont is multi-MB). Stack switch is driven by `:lang()`:
```css
:lang(zh) { font-family: var(--font-family-zh); }
:lang(en) { font-family: var(--font-family-en); }
code, .mono, [data-mono] {
  font-family: var(--font-family-mono);
  font-feature-settings: var(--font-feature-mono); /* "tnum" 1, "zero" 1 */
}
```

---

### 6.3 Text overflow handling

Three mechanisms, applied by content type. **Single-line ellipsis** for identity/atomic values, **multi-line clamp** for prose previews, **explicit wrapping** for long tokens that must stay readable.

#### 6.3.1 Single-line ellipsis — `text-overflow: ellipsis`

**[ZH-EN universal]** Pattern (requires a constrained inline size):
```css
.truncate {
  min-inline-size: 0;          /* lets it shrink inside flex/grid */
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```
Applicable scenarios (each MUST carry a native `title`/tooltip with the full value so truncation is non-destructive):

| Scenario | Element | Truncation rule |
|---|---|---|
| `knowledge_id` / `doc_id` / `chunk_id` in a table cell | mono | Ellipsis end; full value in tooltip. **[ZH-EN universal]** |
| KB `display_name` in list rows / breadcrumb | base | Ellipsis end. **[ZH-EN universal]** |
| Connector `endpoint` URL in config tables | mono | Ellipsis end; never wrap inside a dense row. **[ZH-EN universal]** |
| Job source path / filename in jobs list | mono | Ellipsis end. **[ZH-EN universal]** |
| Sidebar nav label (during collapse→expand transition) | base | Ellipsis end within `--layout-sidebar-width (240px / 15rem)`. **[English-first]** — EN labels (e.g. "Knowledge Bases") overflow first; ZH ("知识库") rarely does. |
| Tenant name in the topbar tenant-switcher | base | Ellipsis end, `max-inline-size: 12.5rem (200px)`. **[ZH-EN universal]** |
| Tab labels in the playground / KB detail | base | Ellipsis only past `--tab-max-width (160px / 10rem)`. **[English-first]** — EN tab labels overflow first; ZH tabs are typically 2–4 Hanzi. |

**[Chinese-first] caveat:** Chinese has no inter-word spaces, so a clamped Hanzi string can truncate mid-meaning. For ZH, prefer **wider columns over earlier ellipsis** where the budget allows, because a 6-character Hanzi label carries more information than 6 Latin chars and reads worse when cut.

#### 6.3.2 Multi-line clamp — `-webkit-line-clamp`

**[ZH-EN universal]** Pattern:
```css
.clamp-2 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;               /* standards-track alias */
  overflow: hidden;
  overflow-wrap: anywhere;
}
```
Exact line counts per component (these are fixed contracts; **do not vary the line count by locale** — only the reserved height differs, see below):

| Component | Clamp lines | Notes |
|---|---|---|
| **KB card description** (KB list grid) | **2 lines** | **[ZH-EN universal]** |
| **Retrieval result `content` preview** (playground result envelope) | **3 lines** | **[ZH-EN universal]** — the signature surface; 3 lines balances scan-density vs context. |
| **Connector description** (backend config card) | **2 lines** | **[ZH-EN universal]** |
| **Job error message** (jobs detail, failed state) | **2 lines** collapsed, expandable to full | **[ZH-EN universal]** |
| **Tooltip / hint body** | **3 lines** | **[ZH-EN universal]** |
| **Toast body** | **2 lines** | **[ZH-EN universal]** — see §6.5.1 budget. |
| **Empty-state body copy** | **no clamp** (full) | **[ZH-EN universal]** |

**[Chinese-first] reserved-height math:** because ZH line-height (1.70) exceeds EN (1.55) and ZH body is set larger (15px vs 14px), a clamp block must reserve height for the **taller (ZH)** language so cards do not reflow on locale switch. For a **3-line result preview**: EN min-block-size = `3 × 14px × 1.55 = 65.1px ≈ 4.07rem`; ZH = `3 × 15px × 1.70 = 76.5px ≈ 4.78rem`. **Reserve `min-block-size: 4.75rem (76px)`** for the preview region in both locales. For a **2-line KB-card / connector description**: EN `2 × 14px × 1.55 = 43.4px`, ZH `2 × 15px × 1.70 = 51px` → **reserve `min-block-size: 3.25rem (52px)`**. For a **2-line toast body**: same `3.25rem (52px)` reservation. These reserved heights are exact multiples consistent with the `--spacing-base (8px)` grid (52px and 76px both sit cleanly against 8px row rhythm).

#### 6.3.3 Wrapping rules for long tokens

The danger content is **Latin** — long `knowledge_id`s, URLs, JSON keys, hashes — which has no break opportunities and will blow out a container. Chinese wraps freely between any two Hanzi, so CJK prose needs no special handling.

| Content type | Rule | Rationale |
|---|---|---|
| Natural-language prose (EN body, hints, descriptions) | `overflow-wrap: break-word` | **[English-first]** Break only when a word cannot fit; keep words intact otherwise. |
| Chinese prose | `word-break: normal` + `line-break: strict` | **[Chinese-first]** CJK breaks between characters natively; do NOT use `break-all` (it would allow ugly punctuation-leading lines). `line-break: strict` keeps closing punctuation (`。`，`）`) off line-starts. |
| **IDs in a wrapping block** (`knowledge_id`, `doc_id`, `chunk_id`, `content_hash`) — e.g. inside a JSON envelope viewer | `overflow-wrap: anywhere` | **[ZH-EN universal]** Allows a break at any point so `kb_hr_policies_2025_q2_v3` never overflows the code block; `anywhere` (vs `break-all`) still prefers existing break points first. |
| **URLs / endpoints in a wrapping block** | `overflow-wrap: anywhere` (with `word-break: break-word` as a fallback) | **[English-first]** Long `https://kb.example.com/retrieval/...` wraps inside the connector panel instead of forcing horizontal scroll. |
| **IDs / URLs in a single-line table cell** | NO wrap → `white-space: nowrap` + ellipsis (§6.3.1) | **[ZH-EN universal]** In dense rows, truncate; never wrap a cell to two lines. |
| **JSON / filter-DSL code blocks** (`<pre>`) | `white-space: pre` + horizontal scroll; `overflow-wrap: normal` | **[ZH-EN universal]** Preserve exact structure of the envelope / DSL; the user scrolls rather than reflows code. Wrapping JSON would corrupt readability of `$and` / `$in` nesting. |
| Mixed ZH+EN run (e.g. `知识库 kb_hr_policies 已就绪`) | `overflow-wrap: anywhere` on the container; wrap `unicode-bidi: isolate` around the mono ID | **[ZH-EN universal]** Prevents the Latin ID from spilling and keeps it visually atomic in a Hanzi sentence. |

**Never use bare `word-break: break-all`** on prose — it breaks Latin words mid-syllable indiscriminately. Reserve breaking to `overflow-wrap: anywhere`, which is opportunistic. `break-all` is acceptable only inside a fixed-width hash/ID badge where the value is non-linguistic.

---

### 6.4 Numbers, units & dimensions

**[ZH-EN universal] — all layout dimensions are authored in `rem` (occasionally `em` / `%`), never px** in stylesheets, so a browser zoom or OS font-scale (common on operator workstations) reflows cleanly in both languages. The locked tokens are dual-stated px+rem precisely for this: e.g. `--sizing-card-padding (24px / 1.5rem)`, `--sizing-card-padding-compact (16px / 1rem)`, `--sizing-topbar-height (56px / 3.5rem)`, `--sizing-control-height-md (36px / 2.25rem)`, `--layout-sidebar-width (240px / 15rem)`.

**Where px IS acceptable [ZH-EN universal]:** hairline borders and rings, which must not scale and would blur at sub-pixel rem widths — `--border-width-hairline (1px)`, `--border-width-emphasis (2px)`, `--border-width-focus (2px)`, and the focus shadow `--shadow-focus-ring (0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5)`. Also px for raster icon snapping (16px / 20px / 24px sprite sizes) and the `1px` table row separators (`--color-border (#E4E4E7)`). Everything that participates in text flow or spacing stays in rem.

**Digit rendering [ZH-EN universal]:** all numerics — `score` (0–1), `took_ms`, `top_k`, weights, job counts, token/cost figures, percentages — use **Latin (Western Arabic) digits 0–9 in monospace** with `font-feature-settings: var(--font-feature-mono)` (`"tnum" 1, "zero" 1`). Tabular figures keep columns of `0.83`, `0.71`, `0.046` right-aligned (`text-align: end`) and vertically aligned to the decimal. **[Chinese-first]** Chinese numerals (一二三 / 万亿) are **never** used for data values; they appear only inside translated prose where idiomatic (e.g. "前 8 条" is acceptable, but the `8` stays Latin). `score` is always shown to **2 decimal places** (`0.83`); `took_ms` as an integer with a unit suffix.

**Units & grouping [ZH-EN universal]:** thousands grouping uses the locale separator via `Intl.NumberFormat` — `en-US` → `1,240`, `zh-CN` → `1,240` (same comma; CJK myriad grouping `1,2400` → `12,400` is **NOT** used for ops counters, to keep parity with the API's raw integers). Unit suffixes are localised but the number is shared:

| Value | EN | ZH |
|---|---|---|
| latency | `41 ms` | `41 毫秒` (or `41ms` in dense tables) |
| count | `1,240 docs` | `1,240 个文档` |
| duration | `2.4 s` | `2.4 秒` |
| cost | `$0.0042` | `$0.0042` (currency symbol shared) |

**[Chinese-first] gap rule:** when a Latin number meets a Chinese unit word, insert the quarter-em gap (§6.6) — `41 毫秒`, not `41毫秒`. **[English-first]** EN keeps a single ASCII space between number and unit — `41 ms`, not `41ms` (except the documented dense-table compaction `41ms`).

---

### 6.5 Localisation prep (keys, not strings)

**[ZH-EN universal] — NO hard-coded display string exists in any component.** Every user-visible string resolves through `t('namespace.scope.key')` against `zh-CN.json` / `en.json` resource bundles. Monospace data values (`knowledge_id`, `score`, JSON) are NOT translated — they pass through verbatim; only chrome, labels, hints, and status text are keyed.

**Example key map** (namespaced by surface; values shown for both locales):

```jsonc
// key                                  // en.json              // zh-CN.json
"nav.dashboard"        : "Dashboard"                            // "仪表盘"
"nav.knowledgeBases"   : "Knowledge Bases"                      // "知识库"
"nav.jobs"             : "Ingestion Jobs"                       // "摄取任务"
"nav.playground"       : "Playground"                           // "检索调试台"
"kb.create.title"      : "Create Knowledge Base"                // "新建知识库"
"kb.create.nameLabel"  : "Display name"                         // "显示名称"
"kb.field.knowledgeId" : "Knowledge ID"                        // "知识库 ID"
"kb.field.dataLocus"   : "Data locus"                          // "数据形态"
"backend.weight.label" : "Weight"                              // "权重"
"job.status.queued"    : "Queued"                              // "排队中"
"job.status.running"   : "Running"                             // "运行中"
"job.status.succeeded" : "Succeeded"                           // "成功"
"job.status.failed"    : "Failed"                              // "失败"
"play.run"             : "Run retrieve"                        // "运行检索"
"play.partialFlag"     : "Partial results"                     // "部分结果"
"play.rerank.toggle"   : "Rerank"                              // "重排序"
"play.sources.timeout" : "Timeout"                             // "超时"
"common.save"          : "Save"                                // "保存"
"common.cancel"        : "Cancel"                              // "取消"
```

**Pluralisation/interpolation [ZH-EN universal]:** use ICU MessageFormat. **[Chinese-first]** Chinese has no grammatical plural, so `{count}` plurals collapse to one form; **[English-first]** English needs `one` / `other`:
```jsonc
// en: "{count, plural, one {# document} other {# documents}}"
// zh: "{count} 个文档"
```
Interpolated IDs are wrapped, not concatenated: `t('job.ingested', { docId })` → EN `"Ingested {docId}"` / ZH `"已摄取 {docId}"`, with `{docId}` rendered in the mono family and BiDi-isolated (`unicode-bidi: isolate`).

#### 6.5.1 Character-length budgets (per UI element)

**[ZH-EN universal] design rule:** budget EN at ~2× the ZH character count (EN runs longer) and **always reserve layout space for the EN maximum**. Inputs enforce a `maxlength`; chrome labels that exceed budget fall to ellipsis (§6.3.1) rather than wrapping a control.

| UI element | ZH max | EN max | Overflow behaviour |
|---|---|---|---|
| KB `display_name` (input) | **20 ZH chars** | **40 EN chars** | `maxlength` hard stop; ellipsis in lists |
| KB `knowledge_id` (input, ASCII slug) | n/a (Latin only) | **48 chars** `[a-z0-9_]` | hard stop; mono, ellipsis in tables |
| Button / primary action label | **6 ZH chars** | **16 EN chars** | no wrap; widen button, never clamp |
| Nav item label | **6 ZH chars** | **20 EN chars** | ellipsis at `240px / 15rem` sidebar |
| Tab label | **8 ZH chars** | **22 EN chars** | ellipsis past `10rem (160px)` |
| Status badge text | **4 ZH chars** | **12 EN chars** | never wrap; badge grows to fit |
| Form field label | **10 ZH chars** | **28 EN chars** | wrap to 2 lines max above field |
| Field helper/hint text | **40 ZH chars** | **90 EN chars** | wrap freely; clamp 3 lines |
| Toast / notification title | **16 ZH chars** | **48 EN chars** | clamp 1 line + ellipsis |
| Toast body | **50 ZH chars** | **110 EN chars** | clamp 2 lines |
| Tenant name (switcher) | **12 ZH chars** | **28 EN chars** | ellipsis at `12.5rem (200px)` |
| Connector `endpoint` (input) | n/a (URL) | **2048 chars** | single-line, ellipsis + tooltip |
| Empty-state heading | **14 ZH chars** | **40 EN chars** | wrap 2 lines, centered |

Example at budget — **button label**: ZH `"执行检索"` (4 chars) vs EN `"Run retrieve"` (12 chars). The primary button uses `min-inline-size` sized to the EN string plus `--sizing-card-padding-compact (16px / 1rem)` inline padding on each side, so the ZH variant centers comfortably in the same control without re-layout on locale switch. **Status badge**: ZH `"运行中"` (3) vs EN `"Running"` (7) — badge is `inline-flex` with `padding-inline: var(--spacing-1, 8px) (0.5rem)` and `border-radius: var(--radius-badge) (4px)`, auto-fitting both.

---

### 6.6 Punctuation & CJK/Latin spacing

**[Chinese-first] — Chinese copy uses full-width punctuation; [English-first] — English copy uses half-width.** This is a consistency contract enforced in the translation bundles, not at render time.

| Sense | ZH (full-width, U+FF0x / U+30xx) | EN (half-width / ASCII) |
|---|---|---|
| comma | `，` | `,` |
| period | `。` | `.` |
| colon | `：` | `:` |
| semicolon | `；` | `;` |
| quotes | `“…”` (U+201C/U+201D) `‘…’` | `"…"` / `'…'` |
| parentheses | `（…）` (full-width) | `(…)` |
| ellipsis | `……` | `…` (or `...`) |
| enumeration comma | `、` (顿号, ZH-only) | — |

**[ZH-EN universal] consistency rules:** within one locale, never mix widths — a Chinese sentence uses `（…）` not `(…)`; an English sentence uses `(…)` not full-width. Full-width characters already carry their own visual sidebearing, so **do NOT add a space after a full-width comma/period** in ZH (`已就绪，请检索。`), whereas EN keeps a single space after `,` / `.` (`Ready, run retrieve.`).

**[Chinese-first] CJK ↔ Latin/number spacing — the quarter-em (¼-em) gap convention:** when a run of Hanzi abuts a run of Latin letters or digits, insert a `~0.25em` gap (`≈ 3.75px at the 15px ZH body size`) so the scripts breathe. Apply via the CSS `text-autospace: normal` / `text-spacing-trim` where supported, and as a build-time normaliser in the ZH bundle otherwise. Examples:

- `已摄取 doc_4412` — gap before/after the mono `doc_4412` (not `已摄取doc_4412`).
- `第 8 个文档` — gap around the digit (not `第8个文档`).
- `延迟 41 毫秒` — gap around the number.
- `知识库 kb_hr_policies 已就绪` — gap on both sides of the mono ID.

**[English-first]** No CJK-autospace applies; standard single space between words, single space after sentence punctuation, no double-spacing.

**[ZH-EN universal] — punctuation never touches a focus ring or badge edge:** when a status word sits in a badge, the translated value excludes trailing punctuation (`成功` / `Succeeded`, never `成功。`). Sentence punctuation lives only in prose (hints, descriptions, toasts), never in labels, buttons, table headers, or badges, in either language.

---

### 6.7 Summary checklist (build-ready)

- **[ZH-EN universal]** `dir="ltr"`, `lang` set per locale; all directional CSS uses logical properties (RTL deferred but unblocked).
- **[ZH-EN universal]** Four font chains wired via `:lang()` + a `.mono` class, each ending in a generic keyword; `font-display: swap`; SC subset lazy-loaded; `--font-feature-mono ("tnum" 1, "zero" 1)` on all mono.
- **[ZH-EN universal]** Single-line ellipsis on IDs/URLs/names in dense rows (with tooltips); 3-line clamp on result previews, 2-line on cards/descriptions/toasts.
- **[Chinese-first]** Reserve `min-block-size: 4.75rem (76px)` (3-line) / `3.25rem (52px)` (2-line) block heights for the taller ZH language so cards do not reflow on locale switch.
- **[ZH-EN universal]** `overflow-wrap: anywhere` for IDs/URLs in wrapping blocks; `white-space: pre` + scroll for JSON/DSL; never bare `break-all` on prose.
- **[ZH-EN universal]** All dimensions in rem; px only for 1–2px borders/rings and icon snapping; Latin tabular digits everywhere for data.
- **[ZH-EN universal]** 100% keyed strings (`t('…')`), ICU plurals, per-element length budgets reserving the EN maximum.
- **[Chinese-first]** Full-width punctuation, no space after full-width marks, ¼-em CJK↔Latin autospace; **[English-first]** half-width punctuation, single spacing.

---

## Appendix A — Design Tokens

These are the **canonical** design tokens for the KB Gateway console. The CSS custom-property names below are the **single source of truth** referenced throughout §1–§6; the JSON mirror (A.2) is for Style-Dictionary / Tailwind import. `1rem = 16px`. Token names are language-neutral; the `-en` / `-zh` suffixes on type tokens select the locale variant. **[ZH-EN universal]**

### A.1 CSS custom properties

```css
:root {
  /* ---------- Colour ---------- */
  --color-primary: #4F46E5;
  --color-primary-hover: #4338CA;
  --color-primary-active: #3730A3;
  --color-primary-subtle: #EEF2FF;
  --color-primary-border: #C7CBF8;
  --color-on-primary: #FFFFFF;
  --color-success: #16A34A;
  --color-success-subtle: #F0FDF4;
  --color-success-text: #15803D;
  --color-warning: #D97706;
  --color-warning-subtle: #FFFBEB;
  --color-warning-text: #B45309;
  --color-error: #DC2626;
  --color-error-subtle: #FEF2F2;
  --color-error-text: #B91C1C;
  --color-info: #2563EB;
  --color-info-subtle: #EFF6FF;
  --color-info-text: #1D4ED8;
  --color-idle: #64748B;
  --color-idle-subtle: #F1F5F9;
  --color-bg-app: #FAFAFA;
  --color-bg-surface: #FFFFFF;
  --color-bg-subtle: #F4F4F5;
  --color-bg-muted: #E4E4E7;
  --color-bg-code: #0F172A;
  --color-code-fg: #E2E8F0;
  --color-border-subtle: #F4F4F5;
  --color-border: #E4E4E7;
  --color-border-strong: #D4D4D8;
  --color-text-primary: #18181B;
  --color-text-secondary: #52525B;
  --color-text-tertiary: #71717A;
  --color-text-disabled: #A1A1AA;
  --color-text-link: #4F46E5;
  --color-text-link-hover: #4338CA;
  --color-mono-accent: #0B7285;
  --color-mono-id: #3730A3;
  --color-score-heat-0: #EEF2FF;
  --color-score-heat-1: #C7D7FE;
  --color-score-heat-2: #93B4FD;
  --color-score-heat-3: #5B8DEF;
  --color-score-heat-4: #4F46E5;
  --color-focus-ring: #4F46E5;

  /* ---------- Typography · families & features ---------- */
  --font-family-zh: "PingFang SC", "Microsoft YaHei", "Noto Sans SC", "Source Han Sans SC", "Hiragino Sans GB", sans-serif;
  --font-family-en: "Inter", "Inter var", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  --font-family-base: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif;
  --font-family-mono: "JetBrains Mono", "SF Mono", "Roboto Mono", "Cascadia Code", ui-monospace, Menlo, Consolas, "Noto Sans Mono CJK SC", monospace;
  --font-feature-mono: "tnum" 1, "zero" 1;

  /* ---------- Typography · weight & tracking ---------- */
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --letter-spacing-tight: -0.01em;
  --letter-spacing-normal: 0em;
  --letter-spacing-wide: 0.04em;
  --letter-spacing-overline: 0.06em;

  /* ---------- Typography · font-size (EN) ---------- */
  --font-size-en-h1: 1.75rem;
  --font-size-en-h2: 1.375rem;
  --font-size-en-h3: 1.125rem;
  --font-size-en-h4: 1rem;
  --font-size-en-h5: 0.875rem;
  --font-size-en-h6: 0.75rem;
  --font-size-en-body: 0.875rem;
  --font-size-en-body-lg: 1rem;
  --font-size-en-small: 0.75rem;
  /* ---------- Typography · font-size (ZH, ~1px larger) ---------- */
  --font-size-zh-h1: 1.875rem;
  --font-size-zh-h2: 1.5rem;
  --font-size-zh-h3: 1.1875rem;
  --font-size-zh-h4: 1.0625rem;
  --font-size-zh-h5: 0.9375rem;
  --font-size-zh-h6: 0.8125rem;
  --font-size-zh-body: 0.9375rem;
  --font-size-zh-body-lg: 1.0625rem;
  --font-size-zh-small: 0.8125rem;
  /* ---------- Typography · font-size (mono, locale-independent) ---------- */
  --font-size-mono-default: 0.8125rem;
  --font-size-mono-dense: 0.75rem;
  --font-size-mono-block: 0.8125rem;
  --font-size-mono-block-lg: 0.875rem;

  /* ---------- Typography · line-height (EN 1.4–1.6 / display tighter) ---------- */
  --line-height-en-h1: 1.3;
  --line-height-en-h2: 1.35;
  --line-height-en-h3: 1.4;
  --line-height-en-h4: 1.45;
  --line-height-en-h5: 1.45;
  --line-height-en-h6: 1.5;
  --line-height-en-body: 1.55;
  --line-height-en-body-lg: 1.6;
  --line-height-en-small: 1.5;
  /* ---------- Typography · line-height (ZH 1.6–1.8 / display tighter) ---------- */
  --line-height-zh-h1: 1.45;
  --line-height-zh-h2: 1.5;
  --line-height-zh-h3: 1.55;
  --line-height-zh-h4: 1.6;
  --line-height-zh-h5: 1.6;
  --line-height-zh-h6: 1.6;
  --line-height-zh-body: 1.7;
  --line-height-zh-body-lg: 1.75;
  --line-height-zh-small: 1.65;
  --line-height-mono: 1.55;
  --line-height-mono-block: 1.6;
  --line-height-mixed: 1.6;

  /* ---------- Spacing (8px base) ---------- */
  --spacing-base: 8px;
  --spacing-0: 0px;
  --spacing-0_5: 4px;
  --spacing-1: 8px;
  --spacing-1_5: 12px;
  --spacing-2: 16px;
  --spacing-2_5: 20px;
  --spacing-3: 24px;
  --spacing-4: 32px;
  --spacing-5: 40px;
  --spacing-6: 48px;
  --spacing-8: 64px;
  --spacing-10: 80px;

  /* ---------- Sizing (controls / rows / cells / chrome) ---------- */
  --sizing-control-height-sm: 28px;
  --sizing-control-height-md: 36px;
  --sizing-control-height-lg: 44px;
  --sizing-row-height-dense: 36px;
  --sizing-row-height-default: 44px;
  --sizing-row-height-comfortable: 52px;
  --sizing-table-cell-pad-y: 8px;
  --sizing-table-cell-pad-x: 12px;
  --sizing-table-cell-pad-y-dense: 6px;
  --sizing-card-padding: 24px;
  --sizing-card-padding-compact: 16px;
  --sizing-nav-item-height: 36px;
  --sizing-topbar-height: 56px;

  /* ---------- Layout ---------- */
  --layout-sidebar-width: 240px;
  --layout-sidebar-collapsed: 56px;
  --layout-content-max-width: 1440px;
  --layout-page-padding-x: 32px;
  --layout-page-padding-y: 24px;
  --layout-grid-columns: 12;
  --layout-grid-gutter: 24px;
  --tab-max-width: 160px;

  /* ---------- Radius ---------- */
  --radius-none: 0px;
  --radius-sm: 4px;
  --radius-badge: 4px;
  --radius-button: 6px;
  --radius-input: 6px;
  --radius-code: 6px;
  --radius-card: 8px;
  --radius-code-block: 8px;
  --radius-modal: 12px;
  --radius-pill: 9999px;

  /* ---------- Border widths ---------- */
  --border-width-hairline: 1px;
  --border-width-emphasis: 2px;
  --border-width-focus: 2px;

  /* ---------- Shadows / elevation ---------- */
  --shadow-none: none;
  --shadow-xs: 0 1px 2px 0 rgba(24,24,27,0.04);
  --shadow-hover: 0 1px 3px 0 rgba(24,24,27,0.08), 0 1px 2px -1px rgba(24,24,27,0.06);
  --shadow-floating: 0 8px 16px -4px rgba(24,24,27,0.10), 0 4px 8px -4px rgba(24,24,27,0.06), 0 0 0 1px rgba(24,24,27,0.04);
  --shadow-modal: 0 24px 48px -12px rgba(24,24,27,0.18), 0 0 0 1px rgba(24,24,27,0.05);
  --shadow-focus-ring: 0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5;

  /* ---------- Motion ---------- */
  --motion-duration-fast: 120ms;
  --motion-duration-base: 180ms;
  --motion-duration-slow: 260ms;
  --motion-easing-standard: cubic-bezier(0.2, 0, 0, 1);
  --motion-easing-emphasized: cubic-bezier(0.3, 0, 0, 1);

  /* ---------- z-index ---------- */
  --zIndex-base: 0;
  --zIndex-sticky-header: 100;
  --zIndex-dropdown: 1000;
  --zIndex-popover: 1100;
  --zIndex-tooltip: 1200;
  --zIndex-modal-overlay: 1300;
  --zIndex-modal: 1310;
  --zIndex-toast: 1400;
}
```

### A.2 Tokens as JSON (build-tool import)

```json
{
  "color": {
    "primary": "#4F46E5",
    "primary-hover": "#4338CA",
    "primary-active": "#3730A3",
    "primary-subtle": "#EEF2FF",
    "primary-border": "#C7CBF8",
    "on-primary": "#FFFFFF",
    "success": "#16A34A",
    "success-subtle": "#F0FDF4",
    "success-text": "#15803D",
    "warning": "#D97706",
    "warning-subtle": "#FFFBEB",
    "warning-text": "#B45309",
    "error": "#DC2626",
    "error-subtle": "#FEF2F2",
    "error-text": "#B91C1C",
    "info": "#2563EB",
    "info-subtle": "#EFF6FF",
    "info-text": "#1D4ED8",
    "idle": "#64748B",
    "idle-subtle": "#F1F5F9",
    "bg-app": "#FAFAFA",
    "bg-surface": "#FFFFFF",
    "bg-subtle": "#F4F4F5",
    "bg-muted": "#E4E4E7",
    "bg-code": "#0F172A",
    "code-fg": "#E2E8F0",
    "border-subtle": "#F4F4F5",
    "border": "#E4E4E7",
    "border-strong": "#D4D4D8",
    "text-primary": "#18181B",
    "text-secondary": "#52525B",
    "text-tertiary": "#71717A",
    "text-disabled": "#A1A1AA",
    "text-link": "#4F46E5",
    "text-link-hover": "#4338CA",
    "mono-accent": "#0B7285",
    "mono-id": "#3730A3",
    "score-heat": [
      "#EEF2FF",
      "#C7D7FE",
      "#93B4FD",
      "#5B8DEF",
      "#4F46E5"
    ],
    "focus-ring": "#4F46E5"
  },
  "font": {
    "family-zh": "\"PingFang SC\", \"Microsoft YaHei\", \"Noto Sans SC\", \"Source Han Sans SC\", \"Hiragino Sans GB\", sans-serif",
    "family-en": "\"Inter\", \"Inter var\", -apple-system, BlinkMacSystemFont, \"Segoe UI\", Roboto, \"Helvetica Neue\", Arial, sans-serif",
    "family-base": "\"Inter\", -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"PingFang SC\", \"Microsoft YaHei\", \"Noto Sans SC\", sans-serif",
    "family-mono": "\"JetBrains Mono\", \"SF Mono\", \"Roboto Mono\", \"Cascadia Code\", ui-monospace, Menlo, Consolas, \"Noto Sans Mono CJK SC\", monospace",
    "feature-mono": "\"tnum\" 1, \"zero\" 1",
    "weight": {
      "regular": 400,
      "medium": 500,
      "semibold": 600,
      "bold": 700
    },
    "letterSpacing": {
      "tight": "-0.01em",
      "normal": "0em",
      "wide": "0.04em",
      "overline": "0.06em"
    }
  },
  "fontSize": {
    "en": {
      "h1": "1.75rem",
      "h2": "1.375rem",
      "h3": "1.125rem",
      "h4": "1rem",
      "h5": "0.875rem",
      "h6": "0.75rem",
      "body": "0.875rem",
      "body-lg": "1rem",
      "small": "0.75rem"
    },
    "zh": {
      "h1": "1.875rem",
      "h2": "1.5rem",
      "h3": "1.1875rem",
      "h4": "1.0625rem",
      "h5": "0.9375rem",
      "h6": "0.8125rem",
      "body": "0.9375rem",
      "body-lg": "1.0625rem",
      "small": "0.8125rem"
    },
    "mono": {
      "default": "0.8125rem",
      "dense": "0.75rem",
      "block": "0.8125rem",
      "block-lg": "0.875rem"
    }
  },
  "lineHeight": {
    "en": {
      "h1": 1.3,
      "h2": 1.35,
      "h3": 1.4,
      "h4": 1.45,
      "h5": 1.45,
      "h6": 1.5,
      "body": 1.55,
      "body-lg": 1.6,
      "small": 1.5
    },
    "zh": {
      "h1": 1.45,
      "h2": 1.5,
      "h3": 1.55,
      "h4": 1.6,
      "h5": 1.6,
      "h6": 1.6,
      "body": 1.7,
      "body-lg": 1.75,
      "small": 1.65
    },
    "mono": 1.55,
    "mono-block": 1.6,
    "mixed": 1.6
  },
  "spacing": {
    "base": "8px",
    "0": "0px",
    "0_5": "4px",
    "1": "8px",
    "1_5": "12px",
    "2": "16px",
    "2_5": "20px",
    "3": "24px",
    "4": "32px",
    "5": "40px",
    "6": "48px",
    "8": "64px",
    "10": "80px"
  },
  "sizing": {
    "control-height-sm": "28px",
    "control-height-md": "36px",
    "control-height-lg": "44px",
    "row-height-dense": "36px",
    "row-height-default": "44px",
    "row-height-comfortable": "52px",
    "table-cell-pad-y": "8px",
    "table-cell-pad-x": "12px",
    "table-cell-pad-y-dense": "6px",
    "card-padding": "24px",
    "card-padding-compact": "16px",
    "nav-item-height": "36px",
    "topbar-height": "56px"
  },
  "layout": {
    "sidebar-width": "240px",
    "sidebar-collapsed": "56px",
    "content-max-width": "1440px",
    "page-padding-x": "32px",
    "page-padding-y": "24px",
    "grid-columns": 12,
    "grid-gutter": "24px"
  },
  "radius": {
    "none": "0px",
    "sm": "4px",
    "badge": "4px",
    "button": "6px",
    "input": "6px",
    "code": "6px",
    "card": "8px",
    "code-block": "8px",
    "modal": "12px",
    "pill": "9999px"
  },
  "borderWidth": {
    "hairline": "1px",
    "emphasis": "2px",
    "focus": "2px"
  },
  "shadow": {
    "none": "none",
    "xs": "0 1px 2px 0 rgba(24,24,27,0.04)",
    "hover": "0 1px 3px 0 rgba(24,24,27,0.08), 0 1px 2px -1px rgba(24,24,27,0.06)",
    "floating": "0 8px 16px -4px rgba(24,24,27,0.10), 0 4px 8px -4px rgba(24,24,27,0.06), 0 0 0 1px rgba(24,24,27,0.04)",
    "modal": "0 24px 48px -12px rgba(24,24,27,0.18), 0 0 0 1px rgba(24,24,27,0.05)",
    "focus-ring": "0 0 0 2px #FFFFFF, 0 0 0 4px #4F46E5"
  },
  "motion": {
    "duration-fast": "120ms",
    "duration-base": "180ms",
    "duration-slow": "260ms",
    "easing-standard": "cubic-bezier(0.2, 0, 0, 1)",
    "easing-emphasized": "cubic-bezier(0.3, 0, 0, 1)"
  },
  "zIndex": {
    "base": 0,
    "sticky-header": 100,
    "dropdown": 1000,
    "popover": 1100,
    "tooltip": 1200,
    "modal-overlay": 1300,
    "modal": 1310,
    "toast": 1400
  }
}
```
