# Schedule the weekly interview

Set up a recurring task that starts the interview each week. The user still answers live: a scheduled run prepares, asks the first question and waits.

## 1. Agree the time

Ask the user which day and time suits them, for example Monday at 9 AM. Confirm their time zone if you don't know it.

## 2. Create the task

Use exactly this prompt for the task, so a scheduled run knows it is one and doesn't offer to schedule itself again:

```text
Run my scheduled weekly Posting Machine interview.
```

- **If you can create scheduled tasks yourself,** create one that runs weekly at the agreed time with that prompt. Don't attach a folder or working directory: that ties the task to one computer, which must then be awake with the assistant open. Then tell the user what you created.
- **If you can't,** walk the user through creating it in their assistant's scheduled-tasks feature with the same prompt, cadence and no folder.
- **If their assistant has no scheduled tasks,** suggest a weekly calendar reminder that says "Run my weekly Posting Machine interview." If you have calendar access, offer to create the event, and create it only if the user says yes.

## 3. Set tool approvals

Each scheduled run starts fresh, so a run stops at the first tool that needs approval. Ask the user to set these read-only Posting Machine tools to always allow (or allow for scheduled runs) in their assistant's connector settings:

- `list_interview_questions`
- `list_posts`
- `get_analytics_summary`
- `list_sources`

Tell them to keep `submit_interview` and `submit_post_idea` on approval. Saving only happens while they are there, so approval costs nothing.

## 4. Set expectations

Tell the user:

- At the scheduled time, their assistant prepares and asks the first question. They open that conversation to answer.
- Nothing is saved until they say yes.
- If they can't reply in that conversation, they start a new chat and say "Run my weekly Posting Machine interview."
