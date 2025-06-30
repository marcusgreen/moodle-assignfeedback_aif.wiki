The plugin has two tables, assignfeedback_aif and assignfeedback_aif_feedback (aif and aif_feedback for short).
aif stores the reference to the assignment and the prompt that will be used to evaluate the student text..

aif_feedback stores the userid, submissionid and feedback returned from the LLM. A cron task called processfeedback find all submissions that use the onlinetext submission type that are marked as submitted but where there is no matching record in the aif_feedback table.

For each matching assignment the text and prompt is sent to the llm and the result is written to the aif_feedback table.

