---
title: Feedback & Suggestions
published: true
---

# Feedback & Suggestions {#feedback--suggestions}

---

Share your feedback, follow the project roadmap, and see what features have shipped! Your input helps shape PikaOS's development priorities.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Where to Submit Feedback {#where-to-submit-feedback}

All feedback and feature requests are handled through our structured project board:

**Main Platform:** [PikaOS Projects](https://projects.pika-os.com/)

**Sign-in Required:** Use your Discord account to submit feedback

*Expected result:* You'll be redirected to authenticate with Discord, then see the project dashboard.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Project Boards {#project-boards}

Our projects are organized by component:

| Board Name      | Focus Area               | Examples                                 |
|:--------------- |:------------------------ |:---------------------------------------- |
| **Otter-shell** | Custom shell environment | Commands, features, improvements         |
| **Pika**        | Core PikaOS system       | Package manager, Welcome app, settings   |
| **Pika Sites**  | Web properties           | Documentation, website, download mirrors |

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Issue Types {#issue-types}

When creating a new feedback item, select the appropriate type:

- **Bug**: Something isn't working as expected

  - *Example:* "Package manager shows error on upgrade"

- **Feature**: New functionality or enhancement

  - *Example:* "Add dark mode to Welcome application"

- **Improvement**: Make existing features better

  - *Example:* "Speed up boot time by optimizing startup services"

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Status Workflow {#status-workflow}

Track the lifecycle of any feedback item:

| Status          | Meaning                     | What to Expect                     |
|:--------------- |:--------------------------- |:---------------------------------- |
| **Pending**     | Needs initial review        | Awaiting triage from maintainers   |
| **Reviewing**   | Being evaluated             | Maintainers discussing feasibility |
| **Planned**     | Approved for implementation | On roadmap, not yet started        |
| **In Progress** | Actively being worked on    | Development underway               |
| **Completed**   | Feature/fix implemented     | Ready for next release             |
| **Closed**      | Resolved or declined        | No further action needed           |

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## How to Submit Effective Feedback {#how-to-submit-effective-feedback}

Good feedback is specific; these pointers make reports actionable.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### For Bug Reports {#for-bug-reports}

Include these details:

1. **Clear title**: Summarize the issue in one sentence
2. **Steps to reproduce**: Numbered list showing how to trigger the bug
3. **Expected behavior**: What should happen normally
4. **Actual behavior**: What actually happens instead
5. **Environment details**: PikaOS version, hardware specs if relevant

*Example:*

```markdown
**Title:** Package manager crashes during upgrade

**Steps:**
1. Open terminal
2. Run `pikman upgrade`
3. Wait for dependency resolution

**Expected:** Packages update successfully
**Actual:** Terminal shows segmentation fault error

**Environment:** PikaOS 2024.1, NVIDIA GPU system
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### For Feature Requests {#for-feature-requests}

Include these details:

1. **Problem statement**: What issue or need does this address?
2. **Proposed solution**: How should it work?
3. **Use case example**: When would you use this feature?
4. **Alternatives considered**: Other approaches you've thought about

*Example:*

```markdown
**Title:** Add automatic backup to external drive

**Problem:** Currently need manual commands for backups

**Solution:** Welcome app includes one-click backup option

**Use case:** Weekly automated backups without terminal knowledge

**Alternative:** Could use existing tools like Timeshift with GUI wrapper
```

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Follow Project Progress {#follow-project-progress}

Follow along to see where the project is heading.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Roadmap View {#roadmap-view}

See upcoming features and their planned release: [PikaOS Roadmap](https://projects.pika-os.com/roadmap)

*Expected result:* Timeline view showing features organized by quarter or milestone.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Changelog {#changelog}

Track what's new in each release: [Changelog](https://projects.pika-os.com/changelog)

*Tip:* Check the changelog before submitting feedback to avoid duplicate requests!

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Search & Filter {#search--filter}

Make the most of the project board:

**Search Bar:** Type keywords to find related issues  
**Filters:** Narrow by status, type, or assignee  
**Sort Options:** Order by date created, votes, or priority  

*Pro tip:* Use filters to see only "Planned" items for your area of interest.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Community Engagement {#community-engagement}

Community votes help prioritize what gets built next.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Voting on Features {#voting-on-features}

- Upvote features you'd like to see implemented
- Higher vote counts increase priority
- Check existing votes before submitting similar requests

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Discussion Threads {#discussion-threads}

- Comment on issues to share experiences
- Provide additional details or workarounds
- Stay updated on implementation progress

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Response Time Expectations {#response-time-expectations}

| Item Type                   | Typical Response Time |
|:--------------------------- |:--------------------- |
| **Bug Reports**             | 24-72 hours           |
| **Feature Requests**        | 3-7 days              |
| **Improvement Suggestions** | 1-2 weeks             |
| **High Priority Issues**    | Within 24 hours       |

> 💡 **Tip:** Provide complete information in your initial submission to avoid back-and-forth questions.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## What Happens After Submission? {#what-happens-after-submission}

After you submit, here is what happens to your report.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Review Process {#review-process}

1. **Triage**: Maintainers review and categorize the feedback
2. **Labeling**: Add tags for priority, component, and status
3. **Discussion**: Community may weigh in with additional insights
4. **Decision**: Approved items move to "Planned" or "In Progress"

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### If Your Request is Declined {#if-your-request-is-declined}

- Maintainers will provide reasoning
- Alternative solutions may be suggested
- You can discuss the decision respectfully

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Track Your Feedback {#track-your-feedback}

- **Your Dashboard**: View all submissions you've created
- **Notifications:** Get updates when status changes
- **Milestone Tracking**: See which features reached completion

*Tip:* Bookmark your personal dashboard for quick access to your contributions!

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Quick Links {#quick-links}

| Resource          | Purpose               | Link                                                    |
|:----------------- |:--------------------- |:------------------------------------------------------- |
| **New Issue**     | Submit feedback       | [Create New](https://projects.pika-os.com/issues/new)   |
| **Roadmap**       | See upcoming features | [View Roadmap](https://projects.pika-os.com/roadmap)    |
| **Changelog**     | Track releases        | [Release Notes](https://projects.pika-os.com/changelog) |
| **Documentation** | Wiki guides           | [Wiki Home](/README)                               |

</div>