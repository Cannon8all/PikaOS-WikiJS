---
title: Translate with Weblate
published: true
---

# Translate with Weblate {#translate-with-weblate}

---

PikaOS on Weblate to make the distribution accessible to speakers worldwide! Your translations directly impact user experience and grow our global community.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Why Contribute Translations? {#why-contribute-translations}

- **Global Accessibility**: Remove language barriers for users worldwide
- **Community Growth**: Welcome new users from different linguistic backgrounds
- **Inclusivity**: Make PikaOS truly welcoming for everyone, everywhere
- **Quality Improvement**: Native speakers catch nuances and cultural context

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Quick Start Guide {#quick-start-guide}

Get started translating in a few minutes:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 1: Visit Weblate Project {#step-1-visit-weblate-project}

Open our Weblate instance: [hosted.weblate.org/projects/pikaos](https://hosted.weblate.org/projects/pikaos/)

*Expected result:* You'll see a dashboard showing all available translation components.

![The PikaOS project components on Weblate](/weblate-components.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 2: Select Component Type {#step-2-select-component-type}

Choose what you want to translate:

| Component Type | Description | Examples |
| :--- | :--- | :--- |
| **GUI Applications** | User interface text in apps | PikaOS Welcome, Device Manager |
| **Documentation** | Wiki pages and guides | This documentation, user manuals |
| **System Messages** | Error messages and notifications | Package manager output, system alerts |

![Selecting a component type, e.g. GUI Applications](/weblate-subcomponents.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 3: Choose Sub-component {#step-3-choose-sub-component}

Select the specific application or documentation set. For example:

- **PikaOS Welcome**: Main welcome application
- **Device Manager**: Hardware configuration tool
- **Wiki Documentation**: All wiki pages in your language

*Expected result:* You'll see a translation dashboard with progress bars and string counts.

![Selecting a sub-component, e.g. Pika Device Manager](/weblate-subcomponents.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 4: Select Your Language {#step-4-select-your-language}

**For New Languages:**

1. Click "Add new translation" or "Start new translation"
2. Choose your language from the dropdown
3. Review project guidelines for that component

![Starting a new translation](/weblate-start-new0.png)

![Choosing the language](/weblate-start-new1.png)

**For Existing Languages:**

1. Browse the available languages list
2. Click on a language with progress below 100%
3. See untranslated strings ready for review

![Contributing to an existing language](/weblate-contribute-to-existing.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 5: Find Untranslated Strings {#step-5-find-untranslated-strings}

Navigate to the **Untranslated** tab to see strings needing translation:

- **Green highlight**: Ready for translation
- **Yellow highlight**: Needs review or has suggestions
- **Red highlight**: Conflicting translations or errors

![The Untranslated strings view](/weblate-untranslated.png)

*Tip*: Start with strings marked as "high priority" or frequently used.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 6: Translate & Save {#step-6-translate--save}

**Translation Process:**

1. Click on an untranslated string to open the editor
2. Review context and source English text: the **Other languages** tab shows how English (source) and other translators rendered the string

   ![Looking up how other languages translated the string](/weblate-lookup-other-lang.png)

3. Write your translation in the provided field
4. Check for proper formatting (see Guidelines below)

**Saving Options:**

- **Save**: Submit without moving to next string
- **Save and continue**: Submit and jump to next untranslated string
- **Skip**: Move past this string for later

![Writing the translation and saving it](/weblate-save.png)

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Translation Guidelines {#translation-guidelines}

Keep formatting intact so strings render correctly.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Preserving Formatting {#preserving-formatting}

Always maintain the original structure of strings:

| Type | Example | Do This | Not This |
| :--- | :--- | :--- | :--- |
| **Brackets** | `Must be 512MB!` | `Debe tener 512 MB!` | `Tiene que ser 512 MB!` |
| **Code Blocks** | `[pikaos-welcome]` | `[pikaos-entorno]` | `pikaos-entorno` |
| **Spaces** | ` PikaOS Welcome` | ` Bienvenido de PikaOS` | `Bienvenido de PikaOS` |
| **Symbols** | `⚠️ Warning!` | `⚠️ ¡Advertencia!` | `¡Cuidado! ⚠️` |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Common Pitfalls to Avoid {#common-pitfalls-to-avoid}

- **Removing formatting markers**: Keep all brackets, code blocks, and symbols  
- **Changing capitalization**: Match the original's capital style  
- **Omitting spaces**: Preserve leading/trailing whitespace  
- **Altering line breaks**: Keep multi-line strings intact  
- **Translating variables**: Leave `{variable}` placeholders unchanged  

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Translation Best Practices {#translation-best-practices}

Context prevents mistranslations; read these notes first.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Context Matters {#context-matters}

- **Read the full sentence**: Understand how the string is used
- **Check screenshots**: Some components show preview images
- **Review comments**: Translators may add helpful notes

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Quality Checks {#quality-checks}

Before submitting:
✅ Read your translation aloud in the target language  
✅ Verify numbers and measurements are correct  
✅ Ensure technical terms match existing translations  
✅ Check for proper punctuation (especially question marks!)  

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Translation Review Process {#translation-review-process}

1. **Submit Translation**: Save your work to Weblate
2. **Community Review**: Other translators review suggestions
3. **Project Manager Approval**: Maintainers approve final versions
4. **Merge to Repository**: Approved translations merge into code/docs
5. **Release in Update**: Users see new translations in next update

**Typical timeline:** 1-7 days from submission to approval

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Pro Tips for Translators {#pro-tips-for-translators}

> 💡 **Tip:** Start with short strings (under 20 words) to build confidence before tackling longer documentation.

> 💡 **Tip:** Use Weblate's "Copy from source" feature if you're unsure about a translation.

> 💡 **Tip:** Join language-specific teams or channels for peer support and terminology discussions.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Track Your Impact {#track-your-impact}

Monitor your contributions:

- **Personal Stats**: View your contribution count on Weblate profile
- **Language Progress**: See how much of the project is translated in your language
- **Community Recognition**: Top contributors featured in release notes

*Example:* If you've translated 500 strings for Spanish, your name appears as a top contributor!

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Collaboration Features {#collaboration-features}

Weblate's collaboration tools keep translators in sync.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Discussion Threads {#discussion-threads}

- Ask questions about ambiguous strings
- Discuss terminology choices with other translators
- Get clarification from project maintainers

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Translation Memory {#translation-memory}

- Reuse approved translations for similar strings
- Maintain consistency across different components
- Speed up your translation workflow

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Troubleshooting {#troubleshooting}

| Issue | Solution |
| :--- | :--- |
| **Can't find my language** | Request it from project maintainers or start a new translation |
| **String looks wrong in context** | Check the screenshot and comments for usage details |
| **Translation rejected** | Review feedback and adjust accordingly |
| **Conflicting translations** | Wait for resolution or discuss with other translators |

</div>