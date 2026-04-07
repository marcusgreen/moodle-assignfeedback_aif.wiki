# AI Feedback Plugin Documentation

## Overview

The AI Feedback plugin for Moodle Assignment automatically generates feedback for student submissions using AI. It works with both standard grading and advanced grading methods (rubrics).

---

## How It Works

### Without Rubrics (Simple Grading)

When the assignment uses standard/simple grading:

- Uses the **`process_feedback`** scheduled task
- Prompt building includes only:
  - Submission text
  - Teacher's custom prompt
  - Assignment name
- No rubric criteria are extracted or included
- Feedback is generated based purely on the teacher's custom prompt and submission content

### With Rubrics (Advanced Grading)

When the assignment uses the **Rubric** advanced grading method:

- Uses the **`process_feedback_rubric`** scheduled task
- Includes rubric criteria extracted from `gradingform_rubric_criteria` and `gradingform_rubric_levels` tables
- The rubric text is formatted as:  
  `- Criterion description: Level1 | Level2 | Level3 | etc.`
- The complete prompt includes:
  - Submission text
  - Rubric criteria and levels
  - Teacher's prompt
  - Assignment name

---

## Key Differences

| Aspect | Without Rubric | With Rubric |
|--------|---------------|-------------|
| **Task class** | `process_feedback` | `process_feedback_rubric` |
| **Prompt includes** | Submission + teacher instructions | Submission + rubric levels + teacher instructions |
| **Rubric text** | Empty string | Extracted from grading tables |

---

## Common Features (Both Modes)

### File Processing
The plugin can extract and process content from various file types:
- **PDFs**: Rendered page-by-page and converted to text via OCR
- **Images** (PNG, JPEG, WebP, GIF): Converted to text using AI image-to-text (ITT)
- **Documents** (DOCX, etc.): Converted using core file converters
- **Plain text files**: Read directly

### Auto-Generation
- Can trigger automatically on submission via the event observer when enabled
- Controlled by the "Auto-generate on submission" setting in the assignment feedback settings

### Batch Operations
Teachers can manually generate or delete AI feedback for multiple students:
- Go to the assignment grading page
- Select students using checkboxes
- Choose "Generate AI feedback" or "Delete AI feedback" from the batch operations dropdown

### Caching
- File content extraction is cached by content hash to avoid repeated AI calls
- Cache is stored in the `assignfeedback_aif_rescache` table

### Practice Mode
When auto-generated without marking workflow enabled:
- Uses a different disclaimer indicating the feedback was not reviewed by a teacher
- Students see AI feedback immediately upon submission

---

## Configuration

### Assignment-Level Settings

When editing an assignment with AI Feedback enabled:

1. **Prompt**: Custom instructions for the AI on how to evaluate submissions
2. **Auto-generate**: Enable to automatically generate feedback when students submit
3. **Expert Mode**: If enabled by admin, allows teachers to use template variables like `{{submission}}`, `{{rubric}}`, `{{assignmentname}}`, and `{{language}}`

### Admin Settings

Site administrators can configure:
- **Default Prompt Template**: The base template used for all feedback generation
- **Disclaimer Text**: Appended to all AI-generated feedback
- **Practice Mode Disclaimer**: Special disclaimer for auto-generated feedback without teacher review
- **AI Backend**: Choose between core AI subsystem or local_ai_manager
- **Purpose**: The AI purpose (e.g., 'feedback', 'itt' for image-to-text)
- **Expert Mode**: Enable to allow teachers to use advanced template variables

---

## Database Tables

The plugin uses the following tables:

- **`assignfeedback_aif`**: Stores assignment-level configuration (prompt, autogenerate setting)
- **`assignfeedback_aif_feedback`**: Stores the actual AI-generated feedback for each submission
- **`assignfeedback_aif_rescache`**: Caches extracted text from files to avoid repeated AI calls

---

## Technical Details

### Prompt Building Process

1. **Extract submission content**:
   - Online text from `assignsubmission_onlinetext`
   - File content via OCR/conversion

2. **Build prompt using template**:
   - Standard mode: Teacher's prompt is injected into admin template
   - Expert mode: Teacher's prompt IS the complete template

3. **Send to AI backend**:
   - Uses configured AI provider (core_ai_subsystem or local_ai_manager)

4. **Append disclaimer**:
   - Regular disclaimer or practice mode disclaimer based on settings

5. **Store feedback**:
   - Saved to `assignfeedback_aif_feedback` table
   - Linked to submission record

---

## Regenerating Feedback

Teachers can manually regenerate AI feedback for individual students:

1. Open the grading page for a student
2. Click the "Regenerate" button in the AI Feedback section
3. The system will:
   - Delete the existing feedback
   - Generate new feedback using current submission and settings
   - Save the new feedback

---

## Security and Privacy

- Feedback generation respects Moodle's context and permission system
- File content is processed securely through Moodle's file storage API
- AI requests are made with appropriate user context
- Practice mode clearly labels auto-generated feedback to avoid confusion with teacher-reviewed feedback
