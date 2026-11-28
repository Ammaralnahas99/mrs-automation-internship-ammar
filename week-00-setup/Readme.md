# Week 00 – Setup

## Explanation
Task 00 sets up the tools for the internship: n8n running locally in Docker, Google connected to n8n, the required accounts, and this GitHub repository.

## Implementation
- Installed Docker Desktop and started n8n with the one-line docker run command (data kept in the n8n_data volume).
- Created the owner account and a test workflow (Manual Trigger, Google Sheets Get Row(s), Edit Fields).
- Restarted the container with docker restart n8n and confirmed the workflow was still there.
- Created a Google Cloud project, enabled the Gmail, Sheets, Drive and Docs APIs, set up the OAuth consent screen with a test user, and connected the credentials in n8n.
- Created this repository with the week folders.

## Documentation
- Problem: the folder command from the guide failed in Command Prompt and PowerShell. Fix: used a PowerShell version of the same command.
- Problem and decision: set up Google OAuth on a separate Gmail account to keep the internship apart from my main account.
- To start again: docker start n8n, then open http://localhost:5678.
- Screenshots are in the screenshots folder.