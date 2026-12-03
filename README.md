# AI-Powered Email Summarizer and Sorter

An intelligent email management automation built with **n8n, Claude AI, Gmail, Google Sheets, and Telegram**. This workflow automatically reads, categorizes, summarizes, and prioritizes incoming emails while keeping an organized email log and delivering weekly newsletter digests.

## Overview

Managing a busy inbox can be time-consuming, especially when dealing with invoices, customer support requests, newsletters, and personal messages.

The AI-Powered Email Summarizer and Sorter automates this process using Claude AI to understand incoming emails, generate concise summaries, assign categories, and determine their priority level.

It also sends Telegram notifications for important emails and compiles newsletter summaries into a weekly digest.

## Features

- **Automatic Email Detection** – Checks Gmail every minute for unread emails in the inbox.
- **AI-Powered Email Classification** – Uses Claude Haiku 5.5 to classify emails into predefined categories.
- **Email Summarization** – Generates concise summaries of incoming messages.
- **Priority Detection** – Identifies high-, medium-, and low-priority emails.
- **Google Sheets Integration** – Automatically records processed emails and their summaries.
- **Telegram Notifications** – Sends instant alerts for high-priority emails and support requests.
- **Category-Based Organization** – Separates invoices, newsletters, and support emails into dedicated spreadsheet tabs.
- **Weekly Newsletter Digest** – Compiles unread newsletter digests and sends a consolidated email through Gmail.
- **Automatic Status Tracking** – Updates newsletter records after they have been included in a digest.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Claude AI (Haiku 5.5) | Email classification and summarization |
| Gmail | Email monitoring and digest delivery |
| Google Sheets | Email logging and organization |
| Telegram Bot | Important email notifications |

## How It Works

### 1. Automatic Email Processing

The workflow checks Gmail every minute for unread messages in the Inbox.

Once a new unread email is detected, the automation:

1. Retrieves the sender, subject, and email content.
2. Sends the email information to Claude AI.
3. Classifies the email into one of five categories:
   - Invoice
   - Support
   - Newsletter
   - Personal
   - Other
4. Generates a short summary of the email.
5. Assigns a priority level:
   - **High** – Requires attention today, such as deadlines, payment problems, or urgent requests.
   - **Medium** – Requires attention but is not immediately urgent.
   - **Low** – Does not require immediate action.
6. Structures the AI response into JSON format.
7. Saves the email information in Google Sheets.

### 2. Email Logging in Google Sheets

All processed emails are recorded in a general email log.

The workflow also organizes selected categories into separate spreadsheet tabs.

| Sheet | Information Stored |
|---|---|
| Email Log | Processing date, sender, subject, category, summary, and priority |
| Invoice | Processing date, message ID, sender, subject, summary, and priority |
| Newsletter | Processing date, message ID, sender, subject, summary, and digest status |

This provides a centralized record of incoming emails and makes it easier to review and manage messages.

### 3. Telegram Notifications

The automation checks whether an email has been classified as high priority.

**High-Priority Email Alert**

When an email receives a high-priority rating, Telegram sends a notification containing:
- Sender
- Email subject
- Email category

**Support Email Alert**

When an email is classified as Support, Telegram sends a separate notification containing:
- Sender
- Email subject
- AI-generated summary

These notifications help ensure that important messages and support requests are not easily overlooked.

### 4. Category-Based Routing

The workflow uses an n8n Switch node to route emails based on their AI-generated category.

| Category | Automated Action |
|---|---|
| Invoice | Saves the email in the Invoice sheet |
| Newsletter | Saves the email in the Newsletter sheet |
| Support | Sends a Telegram notification |
| Personal | No dedicated action configured |
| Other | No dedicated action configured |

The Personal and Other categories are included in the AI classification instructions, but do not currently have dedicated connected routing actions.

### 5. Weekly Newsletter Digest

Instead of manually opening and reading every newsletter, the workflow automatically prepares a consolidated weekly digest.

The process works as follows:

1. The Schedule Trigger starts the weekly automation at 7:00 AM.
2. Google Sheets retrieves newsletter records with a `Digested` status of `No`.
3. A Code node combines the newsletter subjects, senders, and AI-generated summaries.
4. Gmail sends the compiled digest to the configured email recipient.
5. The workflow retrieves the corresponding message IDs.
6. Google Sheets updates the newsletter records by changing their status to `Yes`.

If there are no newsletter records to process, the Code node returns no items and the digest process stops.

## Workflow Architecture

### Email Processing Flow

```text
Gmail Trigger
     |
     v
Classify and Summarize Email
     |
     +------------------------+
     |                        |
     v                        v
Log Email to Sheet      Route by Category
     |                        |
     v                        +--> Invoice
High Priority Check          |      |
     |                        |      v
     +--> High Priority       |   Invoice Sheet
     |    Telegram Alert      |
     |                        +--> Newsletter
     +--> Mark as Read        |      |
                              |      v
                              |   Newsletter Sheet
                              |
                              +--> Support
                                     |
                                     v
                               Telegram Alert
```

### Weekly Newsletter Digest Flow

```text
Weekly Schedule Trigger
          |
          v
Get Undigested Newsletters
          |
          v
Build Digest Message
          |
          v
Send Digest Email
          |
          v
Select Message IDs
          |
          v
Mark Newsletters as Digested
```

## Setup and Configuration

Before running this workflow, prepare the following:

### Requirements

- An n8n instance (cloud or self-hosted).
- A Gmail account.
- A configured Claude AI model connection.
- A Google Sheets account.
- A Telegram bot and Telegram account.
- A Google Spreadsheet with the required worksheets and column headers.

### Installation

1. Download the workflow JSON file from this repository.
2. Open your n8n instance.
3. Navigate to **Workflows**.
4. Select **Import from File**.
5. Upload the JSON workflow.
6. Configure the required credentials.
7. Verify the Google Sheets document and worksheet selections.
8. Verify the Telegram notification destination.
9. Check the Gmail digest recipient.
10. Test the workflow before activating it.

### Required Credentials

| Service | Configuration |
|---|---|
| Gmail | Gmail OAuth2 credentials |
| Claude AI | Anthropic/Gateway model credentials |
| Google Sheets | Google Sheets OAuth2 credentials |
| Telegram | Telegram Bot API credentials |

**Important:** The exported workflow references configured credentials. You may need to reconnect or select your own credentials after importing it into another n8n instance.

## Google Sheets Structure

Create a Google Spreadsheet with the following worksheet tabs:

**1. Email Log**

| Processed At | From | Subject | Category | Summary | Priority |
|---|---|---|---|---|---|

**2. Invoice**

| Processed At | Message ID | From | Subject | Summary | Priority |
|---|---|---|---|---|---|

**3. Newsletter**

| Processed At | Message ID | From | Subject | Summary | Digested |
|---|---|---|---|---|---|

Make sure the column headers match the field names configured in the Google Sheets nodes. In the current workflow, some configured headers contain trailing spaces, including `Summary ` and `From `. Check these when creating or modifying the spreadsheet.

## Testing the Workflow

Before using the automation in your daily email management, test the following scenarios:

| Test Scenario | Expected Result |
|---|---|
| Receive an invoice email | Classified as Invoice and saved in the Invoice sheet |
| Receive a newsletter | Classified as Newsletter and saved with Digested = No |
| Receive a support request | Classified as Support and sends a Telegram notification |
| Receive a high-priority email | Sends a high-priority Telegram alert |
| Receive a personal email | Classified as Personal |
| Receive an unrecognized email | Classified as Other |
| Run the weekly digest | Collects undigested newsletters and sends a consolidated email |
| Complete the weekly digest | Updates processed newsletter records to Digested = Yes |

## Potential Improvements

The current workflow provides a solid foundation for intelligent email management. The following enhancements could make it more reliable and useful:

- **Complete Category Routing:** Add dedicated logging or handling for Personal and Other emails.
- **Improved Error Handling:** Add error notifications when AI classification, Google Sheets, Gmail, or Telegram operations fail.
- **Reliable Read Status:** Consider marking emails as read only after all required processing and notification steps have succeeded.
- **Duplicate Prevention:** Use Gmail message IDs to prevent duplicate records.
- **Newsletter Digest Scheduling:** Allow users to customize the weekly digest day and delivery time.
- **Email Reply Assistance:** Add an AI-powered feature that drafts suggested email responses.
- **Priority-Based Actions:** Add additional notifications or follow-up tasks for urgent invoices and customer requests.

## Project Status

**Implemented Features:**
- Gmail unread email monitoring
- AI-powered classification and summarization
- Priority identification
- Google Sheets email logging
- Telegram notifications
- Category-based routing for Invoice, Newsletter, and Support
- Weekly newsletter digest
- Newsletter digest status tracking

## Use Cases

This automation is useful for:

- Freelancers managing client communications.
- Virtual assistants handling multiple email inquiries.
- Small business owners managing invoices and customer support.
- Professionals who receive large volumes of newsletters.
- Teams that need better email organization and prioritization.

## Conclusion

The AI-Powered Email Summarizer and Sorter demonstrates how AI and workflow automation can simplify everyday business operations.

By combining Claude AI with n8n, Gmail, Google Sheets, and Telegram, this project reduces manual email management, improves message organization, and helps users focus on the emails that matter most.

**Built with n8n + Claude AI + Gmail + Google Sheets + Telegram.**
