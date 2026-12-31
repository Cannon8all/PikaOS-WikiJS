---
title: Documentation Guidelines
published: true
---

# Documentation Guidelines

Welcome to the PikaOS Wiki documentation standards! This guide explains how to write clear, consistent, and professional wiki pages that help users understand PikaOS.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Writing Standards {#writing-standards}

These standards keep every page consistent and easy to scan.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Heading Style {#heading-style}

All headings (H1, H2, H3) should be **clean without emojis**. Use descriptive, clear titles:

```markdown
# Gaming on PikaOS

## Quick Start

Install all essential gaming tools:

## Which Proton Version Should I Use?

**Proton** is the compatibility layer that lets Windows games run on Linux.
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Heading Hierarchy {#heading-hierarchy}

Headings follow a strict hierarchy so pages scan at a glance:

- **H1**: each major section of a page. Multiple H1s per page are intentional and used for visual separation.
- **H2**: topics within a section.
- **H3**: steps or options within a topic.
- **H4**: only when unavoidable.

Never skip a level: do not jump from H1 to H3 or H2 to H4. If a section needs an intermediate level, add the missing heading or restructure the content.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Spacing Rules {#spacing-rules}

- Leave exactly one blank line before and after headings, code blocks, tables, lists, and callout boxes.
- Do not place horizontal rules (`---`) directly above an H1 or H2: the heading itself provides the separation.
- When a heading is immediately followed by another heading, add a short intro line explaining what the parent section covers.
- Split dense paragraphs (roughly more than three lines) into shorter paragraphs or lists.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Emoji Usage {#emoji-usage}

Emojis are **only used inside callout boxes and informational sections**, never in headings:

| Emoji | Purpose | Location |
| :--- | :--- | :---: |
| `💡` | Tips, recommendations | Callout boxes only (`> 💡 **Tip:**`) |
| `⚠️` | Warnings, important notes | Callout boxes only (`> ⚠️ **Warning:**`) |
| `ℹ️` | Informational notes | Callout boxes only (`> ℹ️ **Info:**`) |
| `🔧` | Tool references | Body text or callout boxes |
| `📚` | Reference links | Body text or callout boxes |
| `🔄` | Review/update actions | Best practices lists, body text |
| `📝` | Documentation/writing tasks | Best practices lists, body text |

**Status indicators in tables are acceptable:**

- `✅`, `❌`, `☐`: checklists and table status columns
- `🔴`, `🟡`, `🟢`: priority/status indicators in tables

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Structural Guidelines {#structural-guidelines}

Structural rules keep pages navigable:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Horizontal Rules (`---`) {#horizontal-rules----}

Use horizontal rules to separate major sections and improve readability:

```markdown
## Section Title

Content here.

---

## Next Section
```

**Best practice:** Place a `---` after the introduction paragraph before the first H2 heading, and between major subsections.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Callout Boxes {#callout-boxes}

Highlight important information using blockquotes:

**Tips:**

```markdown
> 💡 **Tip:** This is helpful advice for users.
```

**Warnings:**

```markdown
> ⚠️ **Warning:** Important cautionary note here.
```

**Informational:**

```markdown
> ℹ️ **Info:** Additional context or reference information.
```

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Data Presentation {#data-presentation}

Dense information reads better in the formats below.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Tables for Dense Information {#tables-for-dense-information}

Convert lists of settings, comparisons, or metrics into tables:

| Setting | Default | Recommended | Impact |
| :--- | :---: | :---: | --- |
| `Parameter` | `0` | **`1`** | High optimization |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Code Examples with Expected Output {#code-examples-with-expected-output}

Show expected output for commands to help users verify results:

```bash
pikman upgrade
```

*Expected output:*

```
Reading package lists... Done
Building dependency tree... Done
2 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
```

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Cross-Linking {#cross-linking}

Link pages to each other so readers can move between topics.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Body Text Links {#body-text-links}

In body text and callout boxes, use standard markdown links without bolding:

```markdown
Check our [BIOS Checklist](/getting-started/bios-checklist) for details.
```

**Rules:**

- Use root-absolute Wiki.js page paths (`/folder/page`, no `.md` extension)
- Do not bold the title in body text
- Include a brief description when appropriate

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Anchors and Table of Contents {#anchors-and-table-of-contents}

Table of contents links point to heading anchors (`#heading-slug`). Every heading in this
repository carries an explicit `{#anchor}` id attribute, so Wiki.js can jump to the right
section. When you add or rename a heading, keep its anchor id in sync with the table of
contents entry.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Micro-Formatting Best Practices {#micro-formatting-best-practices}

Small formatting choices make a big readability difference:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Inline Code {#inline-code}

Use backticks for technical terms, variables, and commands:

```
The `pikman install` command installs packages.
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Bold Leading Phrases {#bold-leading-phrases}

In lists, bold the leading phrase to guide the reader's eye:

```markdown
- **Automatic detection**: Finds running games automatically
- **Per-game profiles**: Each game can have custom settings
```

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Checklist for New Guides {#checklist-for-new-guides}

Before publishing a new wiki page, ensure it includes:

✅ ✅ Clean main heading (no emoji) ✅ Clear introduction explaining the guide's purpose ✅ Step-by-step instructions where applicable ✅ Code examples with expected output (for command guides) ✅ Callout boxes for tips and warnings (`💡`, `⚠️`, `ℹ️`)

✅ ✅ Horizontal rules separating major sections ✅ Table formatting for settings/comparisons

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Maintaining Consistency {#maintaining-consistency}

When editing existing pages:

- Preserve the existing emoji style if already established
- Add missing callouts or tables where appropriate
- Ensure all links are current and functional
- Use clean headings (no emojis in H1, H2, or H3)

</div>

---

> 💡 **Tip:** When in doubt, follow the style of existing guides like [Secure Boot Setup](/guides/secure-boot) or [Gaming on PikaOS](/gaming/gaming-on-pikaos).

---

*For questions about documentation standards, contact the wiki maintainers.*