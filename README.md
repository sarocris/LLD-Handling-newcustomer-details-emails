Automating Customer Email Intake with Azure Logic Apps + SharePoint + Exchange Online

I designed and deployed an end-to-end automation system that removes the chaos of large-volume shared mailboxes and transforms customer communication into a fully structured workflow.

This is the LLD (Low-Level Design) overview of the solution.
Would love to hear thoughts on how this can evolve into an even stronger HLD (High-Level Design) with scalability and advanced intelligence built in.

🔧 What Problem This Solves

Many teams struggle with:

Overflowing shared mailboxes (1000+ emails/day)

Missing documents buried inside long threads

No single source of truth for customer communication

Manual folder creation & messy archiving

Loss of visibility on who is handling which case

⚙️ What I Built (LLD Summary)
1️⃣ Shared Mailbox → Azure Logic App (Trigger)

Every new email hitting the shared mailbox triggers an automated workflow:

Reads sender details

Extracts subject, body, attachments

Prepares the message for processing

2️⃣ Customer Identification & Creation

The workflow looks up a Customers list in SharePoint:

If customer exists → map email to that customer

If not → auto-create a customer entry with basic metadata

📌 This removes manual folder creation forever.

3️⃣ Case Management in SharePoint

Each email is linked to a Case:

Auto-creates a new case if none exist

Updates latest activity date for ongoing cases

Stores message ID for traceability

Enables agents to work from SharePoint views instead of hunting emails

📌 Support teams now get New, Open, Closed case views instantly.

4️⃣ Smart Document Storage

Attachments are auto-saved to:

CustomerDocuments / CustomerID / Year / Month


One place.
One structure.
No human errors.

📌 Versioning + security + easy retrieval.

5️⃣ Mailbox Cleanup

After processing:

Email is moved from Inbox → Processed

Exchange retention policies take over from here

Old emails automatically move to the Archive Mailbox, keeping folder structure intact

📌 Mailbox stays clean. Performance stays fast.

6️⃣ Optional Auto-Reply

Acknowledge receipt instantly:

“Your case has been created. Reference ID: CASE-XXXX”

Improves customer confidence and reduces follow-ups.

📊 Admin Workflow (After This System)

Support agents now work from:

SharePoint Customers list

SharePoint Cases list

CustomerDocuments library

Outlook becomes only a communication tool, not a storage/case management system.

🧩 Tech Stack

Azure Logic Apps (Consumption)

SharePoint Online Lists + Libraries

Exchange Online Shared Mailbox

Exchange Retention Policies (for archiving)

Service Account for automation

🏁 End Result

✔ Zero manual folder creation
✔ All documents auto-organized
✔ Clean shared mailbox
✔ Structured case tracking
✔ Better SLAs and transparency
✔ Ready for scaling into advanced workflows
