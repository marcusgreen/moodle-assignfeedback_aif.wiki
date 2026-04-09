# AI Assisted Feedback — User Documentation

**Plugin:** `assignfeedback_aif`
**Requires:** Moodle 4.5+, PHP 8.2+, at least one configured AI provider

---

## Table of Contents

1. [What This Plugin Does](#1-what-this-plugin-does)
2. [Requirements](#2-requirements)
3. [Installation](#3-installation)
4. [Administrator Setup](#4-administrator-setup)
   - [Choosing an AI Backend](#41-choosing-an-ai-backend)
   - [Configuring the Core AI Subsystem](#42-configuring-the-core-ai-subsystem)
   - [Configuring local_ai_manager](#43-configuring-local_ai_manager)
   - [Plugin Settings Reference](#44-plugin-settings-reference)
5. [Teacher: Enabling AI Feedback on an Assignment](#5-teacher-enabling-ai-feedback-on-an-assignment)
6. [Teacher: Writing Effective Prompts](#6-teacher-writing-effective-prompts)
7. [Teacher: Generating Feedback](#7-teacher-generating-feedback)
   - [Automatic Generation on Submission](#71-automatic-generation-on-submission)
   - [Batch Generation](#72-batch-generation)
   - [Regenerating Feedback for One Student](#73-regenerating-feedback-for-one-student)
8. [Practice Mode vs Teacher-Reviewed Mode](#8-practice-mode-vs-teacher-reviewed-mode)
9. [Editing and Saving Feedback](#9-editing-and-saving-feedback)
10. [Rubric Integration](#10-rubric-integration)
11. [File and Image Submissions](#11-file-and-image-submissions)
12. [Expert Mode (Advanced)](#12-expert-mode-advanced)
13. [Prompt Template System (Admin)](#13-prompt-template-system-admin)
14. [Student View](#14-student-view)
15. [Privacy and GDPR](#15-privacy-and-gdpr)
16. [Troubleshooting](#16-troubleshooting)

---

## 1. What This Plugin Does

The **AI Assisted Feedback** plugin adds an AI-powered feedback type to Moodle's Assignment activity. When a student submits an assignment, the plugin can:

- Automatically generate detailed, constructive feedback using an AI/LLM system.
- Include rubric criteria in the AI prompt so feedback references your marking scheme.
- Process online text, uploaded documents, and images.
- Allow teachers to review and edit the AI feedback before students see it, or release it directly in a "practice mode" for immediate self-study feedback.
- Batch-generate or delete feedback for multiple students at once.

---

## 2. Requirements

| Requirement | Detail |
|-------------|--------|
| Moodle | 4.5 or later |
| PHP | 8.2 or later |
| AI provider | At least one enabled provider for the `generate_text` action (see section 4) |
| File submissions | A document converter plugin (e.g. Google Drive) to extract text from PDFs, DOCX, etc. |
| Image submissions | An AI provider that supports vision/image input |
| Cron | Should run at least every minute for timely feedback generation |

---

## 3. Installation

### Via Git

```bash
cd /path/to/moodle/mod/assign/feedback
git clone https://github.com/marcusgreen/moodle-assignfeedback_aif.git aif
```

### Via Zip Download

1. Download the latest release from the [Moodle Plugin Directory](https://moodle.org/plugins/assignfeedback_aif) or [GitHub Releases](https://github.com/marcusgreen/moodle-assignfeedback_aif/releases).
2. Extract into `mod/assign/feedback/aif/`.
3. Go to **Site Administration → Notifications** and click **Upgrade Moodle database now**.

### Via Moodle Plugin Installer

1. Go to **Site Administration → Plugins → Install plugins**.
2. Search for "AI Assisted Feedback".
3. Click **Install now** and follow the prompts.

---

## 4. Administrator Setup

### 4.1 Choosing an AI Backend

The plugin supports two backends. Choose one based on your Moodle version and needs:

| | Core AI Subsystem | local_ai_manager |
|---|---|---|
| **Available since** | Moodle 4.5 (built-in) | Any version (separate plugin) |
| **Extra install** | None | Must install `local_ai_manager` |
| **Usage quotas** | No | Yes |
| **Role-based access** | No | Yes |
| **Purpose routing** | No | Yes (different AI for different tasks) |
| **Best for** | Simple setups | Large institutions, multi-tenant |

### 4.2 Configuring the Core AI Subsystem

1. Go to **Site Administration → AI → AI providers**.
2. Enable and configure at least one provider (e.g. OpenAI, Ollama).
3. Enter the provider's API key and select the model.
4. Ensure the **generate_text** action is enabled for the provider.
5. In the plugin settings (see 4.4), set **AI backend** to **Core AI Subsystem**.

### 4.3 Configuring local_ai_manager

1. Install the [local_ai_manager](https://moodle.org/plugins/local_ai_manager) plugin.
2. Configure AI providers in its settings.
3. Create at least these **purposes** and assign a provider to each:
   - `feedback` — used for generating student feedback
   - `translate` — used to translate the disclaimer into the student's language
   - `itt` — used for image-to-text analysis of image submissions
4. Configure quotas and role-based access as needed.
5. In the plugin settings, set **AI backend** to **Local AI manager** and set **AI purpose** to `feedback` (or your custom purpose name).

### 4.4 Plugin Settings Reference

Navigate to: **Site Administration → Plugins → Activity modules → Assignment → Feedback plugins → AI Assisted Feedback**

| Setting | Description | Default |
|---------|-------------|---------|
| **Enabled by default** | Auto-enable this feedback type for every new assignment | Off |
| **Default prompt** | Pre-filled prompt text for new assignments | "Analyse the grammar in this text" |
| **AI backend** | Which AI system to use: Core AI Subsystem or Local AI manager | Core AI Subsystem |
| **Enable expert mode** | Shows an "Expert mode template" button in assignment settings, giving teachers full control over the prompt | Off |
| **Prompt template** | The structured template used to assemble the full AI prompt (see section 13) | Built-in default |
| **Disclaimer** | Text appended to AI feedback when marking workflow is enabled (teacher-reviewed) | "(This feedback was generated by an AI system and reviewed by your teacher.)" |
| **Practice mode disclaimer** | Text appended when autogenerate is ON and marking workflow is OFF (students see feedback without teacher review) | "(This feedback was generated by an AI system.)" |
| **Cache cleanup delay (days)** | How long extracted file content is cached before cleanup. Set to 0 to disable | 30 |

**Configuration checklist:**

- [ ] At least one AI provider configured and enabled for `generate_text`
- [ ] Correct backend selected in plugin settings
- [ ] Prompt template reviewed and adjusted for your institution
- [ ] Disclaimer texts customised to match your AI usage policy
- [ ] Document converter configured (if you need PDF/DOCX file analysis)
- [ ] Cron running frequently (every minute recommended)

---

## 5. Teacher: Enabling AI Feedback on an Assignment

1. Go to your course and click **Turn editing on**.
2. Create a new Assignment or edit an existing one.
3. Scroll to the **Feedback types** section.
4. Check **AI Assisted Feedback**.
5. The following settings appear:

| Setting | Description |
|---------|-------------|
| **Prompt** | Your instructions to the AI for this specific assignment |
| **Generate feedback automatically on submission** | If checked, AI feedback is queued as soon as a student submits |

6. Enter your prompt (see section 6) and save the assignment.

---

## 6. Teacher: Writing Effective Prompts

The **Prompt** is your per-assignment instruction to the AI. It is inserted into the site-wide prompt template at the `{{prompt}}` placeholder (or used as the full prompt in expert mode).

### Tips

- **Be specific** — Generic prompts produce generic feedback. Name the criteria you care about.
- **Complement your rubric** — If you have a rubric, the AI already sees it. Don't repeat it.
- **Set the tone** — Words like "encouraging", "constructive", or "rigorous" shape the AI's style.
- **Mention the audience level** — "This is a first-year undergraduate essay" helps calibrate depth.

### Examples

**Essay:**
```
Evaluate this essay for:
1. Thesis clarity and argument strength
2. Evidence quality and source use
3. Writing structure and paragraph organisation
4. Grammar and academic tone
Provide specific suggestions for improvement.
```

**Programming assignment:**
```
Review this code for correctness, readability, use of appropriate data structures,
and error handling. Suggest specific improvements with examples.
```

**Lab report:**
```
Assess this lab report for scientific rigour: hypothesis clarity, methodology,
data presentation and analysis, and validity of conclusions.
Focus on constructive feedback to improve scientific writing skills.
```

---

## 7. Teacher: Generating Feedback

### 7.1 Automatic Generation on Submission

1. When editing the assignment, check **Generate feedback automatically on submission**.
2. After a student submits, a background task is queued automatically.
3. Moodle's cron processes the task (typically within 1–5 minutes).
4. The AI feedback appears in the grading interface.

**When to use:**
- Formative assignments where quick feedback is valuable
- Large classes where manual feedback would be time-consuming
- Draft submissions where students benefit from immediate guidance

**When to avoid:**
- Summative exams where AI feedback could influence other students
- Assignments where human-only feedback is pedagogically important
- When AI costs are a concern and not all submissions need feedback

### 7.2 Batch Generation

Use this when autogenerate is not enabled, or to generate/delete feedback for specific students.

1. Navigate to the assignment and click **View all submissions**.
2. Tick the checkboxes next to the students you want to process.
3. From the **With selected...** dropdown, choose:
   - **Generate AI feedback** — queues feedback generation for selected students
   - **Delete AI feedback** — removes AI feedback for selected students
4. Confirm the action in the dialog.
5. Wait for cron to process the queued tasks.

> Tip: Use the checkbox in the table header to select all students at once.

### 7.3 Regenerating Feedback for One Student

If the AI feedback is unsatisfactory or you have updated the prompt:

1. Open the single-student grading form.
2. Click **Regenerate AI feedback**.
3. A confirmation message indicates the task has been queued.
4. Reload the page after cron has run to see the new feedback.

> **Warning:** Regenerating replaces the existing AI feedback. Any manual edits you made to the previous feedback will be lost.

---

## 8. Practice Mode vs Teacher-Reviewed Mode

Practice mode is not a separate toggle — it is the result of two standard Moodle settings combined.

| Setting | Practice Mode | Teacher-Reviewed Mode |
|---------|--------------|----------------------|
| **Generate feedback automatically** | On | On |
| **Marking workflow** (Grade section) | Off | On |
| **Student sees feedback** | Immediately after generation (~1–5 min) | Only after teacher releases the grade |
| **Teacher reviews first** | No | Yes |
| **Disclaimer shown** | Practice disclaimer | Regular disclaimer |
| **Best for** | Formative exercises, self-study | Summative work, quality-critical feedback |

### Setting Up Practice Mode

1. Edit the assignment → enable **AI Assisted Feedback** with a suitable prompt.
2. Check **Generate feedback automatically on submission**.
3. Under **Grade**, set **Marking workflow** to **No**.
4. Save.

Students will see the AI feedback on their submission page as soon as the background task completes.

### Setting Up Teacher-Reviewed Mode

1. Same as above, but set **Marking workflow** to **Yes**.
2. AI feedback is generated automatically and visible to the teacher in the grading interface.
3. Teacher reviews and edits the feedback, then sets the marking workflow state to **Released**.
4. The student sees the feedback only after release.

---

## 9. Editing and Saving Feedback

The AI-generated feedback is placed in a standard Moodle editor field in the grading form:

1. **Review** the AI feedback.
2. **Edit** freely — fix inaccuracies, add personal comments, adjust tone.
3. **Save** using the normal grading workflow.

The saved text (including your edits) is what the student will see. The disclaimer is appended automatically when feedback is generated; if you manually edit the field and save, the disclaimer will remain in whatever state you left it.

---

## 10. Rubric Integration

If your assignment uses a **Rubric** grading method, the plugin automatically extracts the criteria and includes them in the AI prompt.

**How to enable rubric grading:**
1. Edit the assignment → **Grade** section → set **Grading method** to **Rubric**.
2. Define your rubric criteria and level descriptions.
3. Enable AI Assisted Feedback as normal.

The AI receives the rubric in this format:

```
=== GRADING CRITERIA ===
- Content Quality: Inadequate | Basic | Good | Excellent
- Research Depth: No sources | Few sources | Adequate sources | Extensive sources
- Writing Style: Poor | Acceptable | Good | Outstanding
```

This allows the AI to reference specific criteria: "Your content quality is at the 'Good' level because..."

> The rubric is only included when the assignment's grading method is set to Rubric.

---

## 11. File and Image Submissions

The plugin can analyse submitted files in addition to or instead of online text.

### Supported File Types

| Type | How it is processed |
|------|---------------------|
| Online text | Included directly |
| `.txt` | Read directly |
| PDF, DOCX, ODT, etc. | Converted to text via a document converter plugin (e.g. Google Drive) |
| PNG, JPEG, WebP, GIF | Sent to the AI as image data (requires a vision-capable AI provider) |

### Notes

- If a file cannot be converted, it is skipped and a note is added to the feedback indicating which files were excluded.
- If only images are submitted (no extractable text), the placeholder `[Image submission - see attached image]` is used and the image is sent directly to the AI.
- Extracted file content is cached for the number of days configured in **Cache cleanup delay** to avoid repeated AI calls.

---

## 12. Expert Mode (Advanced)

Expert mode gives teachers direct control over the entire AI prompt, bypassing the site-wide prompt template.

### Enabling Expert Mode (Admin)

In plugin settings, check **Enable expert mode**. This adds an **Expert mode template** button to the assignment editing form.

### Using Expert Mode (Teacher)

1. Edit the assignment → AI Assisted Feedback section.
2. Click **Expert mode template**.
3. Read the confirmation dialog explaining the available placeholders, then confirm.
4. The Prompt field is populated with a full template including all available placeholders.
5. Customise this template entirely. The presence of `{{submission}}` in your prompt activates expert mode — the template you write becomes the complete AI prompt.

### Available Placeholders in Expert Mode

| Placeholder | Replaced with |
|-------------|---------------|
| `{{submission}}` | Student's submission text (required — activates expert mode) |
| `{{rubric_section}}` | Full grading criteria section with heading (empty if no rubric) |
| `{{rubric}}` | Raw rubric criteria text only |
| `{{assignmentname}}` | Assignment name |
| `{{description_section}}` | Assignment description with heading (empty if none) |
| `{{description}}` | Raw assignment description text |
| `{{instructions_section}}` | Activity instructions with heading (empty if none) |
| `{{activityinstructions}}` | Raw activity instructions text |
| `{{language}}` | User's language name (e.g. "English", "Deutsch") |

> If your prompt does **not** contain `{{submission}}`, it is treated as a standard prompt and inserted into the admin template at `{{prompt}}`.

---

## 13. Prompt Template System (Admin)

Administrators can control the overall structure of every AI request by editing the **Prompt template** in plugin settings.

### Default Template

```
=== ROLE ===
You are an experienced teacher providing constructive feedback on student submissions.

=== ASSIGNMENT ===
{{assignmentname}}

{{description_section}}

{{instructions_section}}

{{rubric_section}}

=== TEACHER INSTRUCTIONS ===
{{prompt}}

=== STUDENT SUBMISSION ===
{{submission}}

=== OUTPUT INSTRUCTIONS ===
Provide detailed, constructive feedback that helps the student improve.
Focus on both strengths and areas for improvement.
Be encouraging but honest.

Format your response in strict Markdown:
- Use ## for section headings.
- Use "1. " for numbered lists.
- Use "- " for bullet lists.
- Use **bold** and *italic* for emphasis.

=== LANGUAGE ===
Respond in {{language}}.
```

### Standard Placeholders

| Placeholder | Description |
|-------------|-------------|
| `{{submission}}` | Student submission text (online text + extracted files) |
| `{{rubric_section}}` | Grading criteria section with heading; empty if no rubric |
| `{{rubric}}` | Raw rubric text only |
| `{{prompt}}` | The teacher's per-assignment prompt |
| `{{assignmentname}}` | Assignment name |
| `{{description_section}}` | Assignment description with heading |
| `{{description}}` | Raw assignment description |
| `{{instructions_section}}` | Activity instructions with heading |
| `{{activityinstructions}}` | Raw activity instructions |
| `{{language}}` | User's language name |

### Best Practices

- Structure the template with clear section headers — AI models respond better to organised prompts.
- Always include `{{language}}` for multilingual sites.
- Specify the desired output format explicitly.
- Keep the template concise — every extra token costs processing time and money.
- Place the submission near the end — some models give more attention to the end of a prompt.

---

## 14. Student View

### Before Submission

When a student opens an assignment with AI Assisted Feedback enabled, they see a notice:

> *This assignment uses AI-assisted feedback. When you submit your work, your submission text and uploaded files will be sent to an AI system for analysis. The AI will generate feedback on your submission.*

### After Submission (Practice Mode)

If the assignment is configured in practice mode (autogenerate ON + no marking workflow):

1. The student submits their work.
2. A message confirms submission was received.
3. Within 1–5 minutes (after cron runs), the AI feedback appears on the submission page.
4. The feedback includes the **practice disclaimer** indicating it has not been reviewed by a teacher.

### After Submission (Teacher-Reviewed Mode)

Students do **not** see the AI feedback until the teacher reviews it and releases the grade. This follows the standard Moodle marking workflow.

### Feedback Display

The feedback appears in the submission status area, formatted in Markdown (rendered as HTML). The disclaimer is shown in italic below the main feedback text.

---

## 15. Privacy and GDPR

The plugin is fully GDPR-compliant and implements Moodle's Privacy API:

- **Data stored:** AI-generated feedback text, linked to the student's submission and assignment.
- **Data export:** AI feedback is included when a user requests a data export.
- **Data deletion:** AI feedback is deleted when a user's data is purged or when the assignment is deleted.
- **Data sent to AI:** Only the submission content and the prompt are sent to the AI provider. No other personal data is transmitted beyond what is in the submission itself.

Administrators should ensure their chosen AI provider's data processing terms are compatible with their institution's privacy policy.

---

## 16. Troubleshooting

### No feedback is generated

1. **Check cron is running:** Go to **Site Administration → Server → Scheduled tasks** and verify tasks are executing.
2. **Check the task logs:** **Site Administration → Server → Task logs** — look for errors from `assignfeedback_aif`.
3. **Check AI provider:** Verify the API key is valid and the provider service is reachable from the Moodle server.
4. **Check backend setting:** Ensure the selected backend matches your actual AI configuration.

### "Unable to retrieve feedback. AI system configuration might be wrong"

- The AI backend returned no usable response.
- Check the AI provider API key has not expired.
- For Core AI: verify at least one provider has `generate_text` enabled.
- For local_ai_manager: verify the `feedback` purpose has a valid provider assigned.

### Feedback generation is slow

- Ensure cron runs every minute (default in many setups is longer).
- Check if the AI provider itself is responding slowly — some providers have rate limits.
- For batch operations on large classes, tasks are queued and processed one at a time by cron.

### Disclaimer not translating

1. Verify **Translate disclaimer** is enabled in settings (only available with `local_ai_manager` backend).
2. Confirm the user's Moodle language is set to something other than English.
3. Check task logs for translation errors.
4. Try purging caches: **Site Administration → Development → Purge all caches**.

### AI feedback is not visible to students

- If marking workflow is enabled, the grade must be **Released** before students can see feedback.
- Confirm the background task completed successfully (check task logs).
- In practice mode, verify both conditions are met: autogenerate ON and marking workflow OFF.

### Files not being analysed

- PDF, DOCX, and similar formats require a **document converter** plugin (e.g. Google Drive Converter). Check **Site Administration → Plugins → Document converters**.
- Files that cannot be converted are skipped; a note appears in the feedback listing which files were excluded.
- Image analysis requires an AI provider that supports vision input.

### Feedback replaced unexpectedly

- If **Generate feedback automatically on submission** is on, resubmissions trigger a new feedback task.
- Using the **Regenerate** button replaces existing feedback. Any manual edits to the previous feedback will be lost.
