# PROVEDENO — features

- Expense, income and transfer requests through a step-by-step form with buttons.
- Accounts and categories taken from the restaurant's Poster.
- Approval, editing and rejection; an administrator cannot approve their own request.
- Posting to Poster after approval, with protection against posting the same request twice.
- Recovery when Poster's answer is lost: check in Poster and confirm the match instead of creating a second transaction.
- Staff registration with owner approval, roles, blocking.
- Restaurant onboarding: create, connect Poster through its authorization page, link the staff group.
- Operator tools: access periods, suspension, digests and error reports.
- User guides and a manual test checklist in Ukrainian.

<img src="../../assets/provedeno/staff-receipt.png" alt="Receipt in the staff group" width="360">
<img src="../../assets/provedeno/manager-assign.png" alt="Assigning an administrator" width="360">
<img src="../../assets/provedeno/connect-card.png" alt="Connecting Poster" width="360">
<img src="../../assets/provedeno/connect-join.png" alt="Joining a group" width="360">

## Main scenario

1. An employee presses "Expense" in the staff group.
2. The bot asks for amount, account, category, date and comment.
3. A receipt appears in the group with status "waiting".
4. The approver confirms; the bot creates the transaction in Poster and updates the receipt.
