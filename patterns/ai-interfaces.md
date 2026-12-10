# AI interfaces

### P001 — Linear — Automations that update documents, with dry runs (seen 2026-12-05)
Does: Linear Agent automations keep plans, specs and summaries current as work changes (new trigger on document change); dry runs preview behaviour before real changes; run-history summaries. Why it works: C001 (moves verification before the effect).
Gap: announcement names no approval step before the agent edits a doc someone else owns, no version history, no authorship marking for agent-written text, nothing on Arabic/RTL; dry run protects the automation author, not the later reader.
Surpass: ERP — a topic-discussion decision or a card moved to Done proposes an in-text "update draft" on the linked Files document, each passage linked to its source message, accepted by the owner in one tap and logged in version history; preview in real Arabic RTL data. → O001
Source: https://linear.app/changelog/2026-12-03-linear-documents


### P006 — QuickBooks in Claude — approval by default, graded by reversibility (seen 2026-12-10)
Does: plugin with read/write to the general ledger (categorize, reconcile, bills, invoices); "By default, nothing is saved until you approve it", user controls when Claude asks; emails always previewed because they cannot be unsent; deletions and reopening closed books need approval; undo defined per change type (bank-feed item back to review, unmatch, undo a finished reconciliation, void keeps a zero record); a traceable ID links each change to its conversation; QuickBooks change log. US only, all Claude plans, launched 2026-12-08. Why it works: C006 (safe default), C001 (verification before the effect).
Gap: the trace lives in QuickBooks' change log, away from where people work; pages do not show how bulk approvals are presented (rubber-stamping risk, C001) or whether loosening is per action type; retrieved data stays in Claude conversations; US/English only, nothing on Arabic.
Surpass: ERP — visible reversibility ladder for the coming automation app (card moves apply with undo toast; deletes go to the existing Trash; messages to people always drafts, not switchable), each agent change posted as a line in the topic's own discussion with requester and link, bulk approvals grouped with the outlier shown alone, all on ERP's server. → O006
Source: https://quickbooks.intuit.com/r/product-update/quickbooks-free-in-claude/ · https://claude.com/resources/articles/intuit-quickbooks-in-claude
