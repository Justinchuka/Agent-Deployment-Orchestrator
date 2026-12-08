# QA Checklists

Read this in the Verify step. An agent's "done" is not proof — check the evidence and run the relevant checks. For Major tasks, QA is done by an agent or pass that did not produce the work.

## Websites and web apps
- [ ] Opens and renders without console errors
- [ ] All navigation links and buttons work; no broken links
- [ ] Forms validate and submit (to a test target, never a live one without approval)
- [ ] Responsive at phone, tablet and desktop widths
- [ ] Visual consistency: spacing, type, colour, states
- [ ] Accessibility basics: contrast, alt text, keyboard focus

## Code
- [ ] Tests run and the actual output was read (not assumed)
- [ ] Builds/starts cleanly
- [ ] No secrets committed
- [ ] Changes match the brief; nothing unrelated modified

## Research
- [ ] Every key claim has a source that was actually opened
- [ ] Facts cross-checked where stakes are high
- [ ] Current information is current (dates checked)
- [ ] Duplicates removed
- [ ] Uncertainty and conflicts flagged, not smoothed over

## Documents
- [ ] All requested sections present
- [ ] Formatting consistent; opens correctly in its format
- [ ] Calculations re-run
- [ ] References and links resolve

## Data and reports
- [ ] Row counts and totals reconcile with the source
- [ ] Calculations reproduced in code, not estimated
- [ ] Charts match the underlying numbers

## File and storage operations
- [ ] Intended changes confirmed (before/after listing)
- [ ] Files still open and accessible
- [ ] Nothing important removed unintentionally; deletions were approved

## Email, messages and calendar
- [ ] Drafts reviewed for recipient, tone and attachments
- [ ] Nothing sent without approval
- [ ] Sent items confirmed in the actual sent folder, not assumed

## Applications and submissions
- [ ] Actual status confirmed in the destination system
- [ ] **Submitted** clearly separated from **drafted/prepared**
- [ ] Confirmation numbers or receipts recorded where available

## When QA fails
Send the work back to the producing agent (or redo the phase) with the specific failure, re-run the check, and log both in the activity log. If it still fails after the retry budget, report it as incomplete in the handover.
