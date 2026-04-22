📌 Overview

This project automates the creation of an "SL Planning" story at the start of every sprint in Jira.

On the first day of a sprint, the system:

Fetches sprint details from Jira using API
Identifies the previous sprint's "SL Planning" story using a label
Creates a new story for the current sprint
Applies a predefined description template
Triggers Jira notification to QA team via notification scheme
⚙️ Tech Stack
Backend: Node.js / Python (choose one)
Jira API integration
LLM (optional future enhancement): GPT OSS-1208
Scheduler: Internal logic (based on sprint start date)
🔁 Workflow
Step 1: Detect Sprint Start
Fetch active sprint details using Jira API
Compare current date with sprint start date
Trigger automation only on first day of sprint
Step 2: Fetch Previous SL Planning Story
Use JQL to find previous sprint story:
labels = sl-planning AND sprint in closedSprints() ORDER BY created DESC
Step 3: Create New Story
Project: Same as previous story
Issue Type: Story
Summary:
SL Planning - <Sprint Name>
Description (Static Template):
## SL Planning

- Prepare test scenarios
- Review sprint scope
- Identify risks and dependencies
- Coordinate with dev team

## Notes
Add any sprint-specific notes here.
Labels:
sl-planning
Step 4: Assign Sprint
Assign the newly created story to the current active sprint
Step 5: Trigger Notification
Jira notification scheme sends email to QA group automatically
Ensure QA group is configured in project notification scheme
📡 Jira API Requirements
Authentication
API Token (recommended)
Base URL: https://<your-domain>.atlassian.net
APIs Used
Get Active Sprint
Get Issues (JQL search)
Create Issue
Update Issue (assign sprint)
📧 Notification Mechanism
Uses Jira’s built-in notification system
QA Team must be configured in:
Project Settings → Notification Scheme
Events: Issue Created
🧠 Future Enhancements
Use GPT OSS-1208 to dynamically generate description
Add Slack/Teams integration
Add retry mechanism and logging
UI dashboard for monitoring
🚀 How to Run
Option 1: Node.js
npm install
node app.js
Option 2: Python
pip install -r requirements.txt
python app.py
⏰ Scheduling
Run as a backend service
Can be enhanced with cron:
0 9 * * *  (runs daily at 9 AM)
🔐 Environment Variables
JIRA_BASE_URL=
JIRA_EMAIL=
JIRA_API_TOKEN=
PROJECT_KEY=
📂 Project Structure (Suggested)
/sl-planning-automation
│── app.js / app.py
│── jiraService.js
│── scheduler.js
│── config.env
│── README.md
✅ Example Output

New Jira Story Created:

Summary: SL Planning - Sprint 25
Label: sl-planning
QA Team notified via email
⚠️ Notes
Ensure correct permissions for API token
Ensure QA group exists in notification scheme
Avoid duplicate creation (add safeguard if needed)
💡 Key Benefit
Eliminates manual creation of recurring sprint tasks
Ensures consistency across sprints
Improves QA team visibility automatically