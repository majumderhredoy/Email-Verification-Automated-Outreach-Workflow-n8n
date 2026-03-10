# 📧 Email Verification & Automated Outreach Workflow

[![n8n](https://img.shields.io/badge/n8n-certified-orange.svg)](https://n8n.io/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Success-green.svg)](https://www.google.com/sheets/about/)
[![Gmail](https://img.shields.io/badge/Gmail-Integrated-red.svg)](https://mail.google.com/)
[![Hunter](https://img.shields.io/badge/Hunter.io-Verified-blue.svg)](https://hunter.io/)

## 🚀 Overview
This **n8n workflow** provides a robust, end-to-end automation solution for lead generation and cold outreach. It systematically extracts contact data from Google Sheets, performs real-time email verification via the Hunter.io API, and executes targeted outreach through Gmail only for verified recipients.

> [!IMPORTANT]
> By ensuring emails are only sent to "deliverable" addresses, this workflow protects your sender reputation and significantly reduces bounce rates.

---

## ✨ Key Features
- **Automated Data Extraction:** Seamlessly pulls prospect lists from Google Sheets.
- **Real-time Verification:** Integrates with Hunter.io's advanced verification engine.
- **Conditional Logic:** Intelligent filtering ensures only high-quality leads receive outreach.
- **Scalable Outreach:** Automates personalized communication via Gmail.
- **Error Handling:** Built-in nodes to manage empty fields and non-deliverable addresses.

---

## 🛠️ Workflow Architecture

The workflow follows a linear logic path designed for maximum reliability:

```mermaid
graph TD
    A[Start: Manual Trigger] --> B[Get Data from Google Sheets]
    B --> C{Email Present?}
    C -- No --> D[Stop / No-Op]
    C -- Yes --> E[Hunter.io: Verify Email]
    E --> F{Is Deliverable?}
    F -- No --> G[Stop / No-Op]
    F -- Yes --> H[Gmail: Send Outreach]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style H fill:#9f9,stroke:#333,stroke-width:2px
    style D fill:#ccc,stroke:#333,stroke-dasharray: 5 5
    style G fill:#ccc,stroke:#333,stroke-dasharray: 5 5
```

---

## 📋 Prerequisites

Before importing this workflow, ensure you have the following credentials configured in n8n:

1.  **Google Sheets OAuth2:** Access to the spreadsheet containing your leads.
2.  **Hunter.io API Key:** Required for the Email Verifier node.
3.  **Gmail OAuth2:** Authorized account to send the outreach messages.

---

## 🚀 Setup Instructions

1.  **Import Workflow:** Copy the contents of `Email Verification & Automated Outreach Workflow.json` and paste it into a new n8n workflow canvas.
2.  **Configure Google Sheets:** Update the `Document ID` and `Sheet Name` in the Google Sheets node to match your source file.
3.  **Prepare your Sheet:** Ensure your spreadsheet has a column named `email`.
4.  **Set Outreach Message:** Customize the `Subject` and `Message` fields in the Gmail node.
5.  **Test:** Click **'Test Workflow'** to run a single execution and verify the logic.

---

## 🎯 Use Cases
- **B2B Cold Outreach:** Reach out to potential partners with confidence.
- **Recruitment:** Automate initial contact with verified candidates.
- **Event Invitations:** Ensure your guest list is clean and reachable.
- **Newsletter Onboarding:** Validate new signups before adding them to your main list.

---

## 📝 License & Attribution
Managed and optimized for logistics and business automation.
**Developed by:** Hredoy Majumder  
**Purpose:** Automation Management

© 2026 All rights reserved.