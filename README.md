# Email-to-Deal Automation

Customer emails used to land in one inbox, and someone had to read each one, work out who the customer really was, decide if it was an order or just an ad, copy the details into the sales sheet, and write back for whatever was missing. I built this so the inbox feeds the sales tracker by itself, and a person only checks the unclear cases.

This repo only explains the project. The Make scenarios are private, and I can share them on request.

## How it works

Make checks the inbox every 15 minutes. For each new email, AI steps in Make:

- find the real customer, even when someone else forwarded the email
- sort it into one of five types: customer request, advertisement, partnership, FCO or commercial terms, or other
- pull out the request details and check them against each product's minimum order quantity
- match it to an existing deal or open a new one. If the match isn't clear, it goes to a review list instead of guessing.
- suggest the deal's next stage
- fill in missing details from the customer's later replies
- write a Gmail draft asking for anything still missing. Drafts are never sent automatically; a person reads and sends them.

Attachments are saved to Google Drive.

A second scenario works through the review list. After someone checks an item, AI compares it with what's already in the deal, flags conflicts, and drafts a reply.

## Why AI here

Emails don't follow a form. The same request can come as one line or a long forwarded thread, so fixed rules kept missing things. AI reads the email, and everything after it (the sheet, the stages, the drafts) runs on plain rules.

Tools: Make (AI Toolkit), Gmail, Google Sheets, Google Drive.
