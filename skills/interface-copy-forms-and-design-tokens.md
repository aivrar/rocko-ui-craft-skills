---
name: interface-copy-forms-and-design-tokens
description: "Write concise action-oriented labels, constructive error recovery, safe destructive confirmations, inline form validation, and design token specs."
---

# Interface Copy, Forms, and Design Tokens

## Write for decisions
Start each action label with a concrete verb and object: “Save draft”, “Invite member”, or “Export report”. Name the result rather than the implementation mechanism. Use the same term for the same object across navigation, forms, confirmation dialogs, and empty states. A concise label is useful only if it remains clear out of context; “Continue” may need supporting text that names the next step. Do not use a vague “Yes” button when “Delete draft” communicates the consequence.

Treat empty, loading, success, partial-success, and failure copy as part of the component contract. An empty state explains what belongs there and offers the next useful action. Loading text describes the work without inventing a completion estimate. A success message confirms the actual observed outcome. If a background job was only queued, say “Export queued” rather than “Export complete”. Keep tone calm and practical, especially when users need to recover.

## Structure forms before validating
Give every field a persistent visible label; a placeholder is an example, not the label. Put format requirements and constraints before the user submits. Use autocomplete and inputmode values that match the field's purpose. Let users paste passwords and verification codes. Do not split a code into many focus traps unless the implementation supports paste, correction, screen readers, and predictable backspace behavior.

Choose validation timing by error cost. Validate a completed field on blur when feedback is useful, and revalidate after edits once it has an error. Do not show an error while a user is still entering an otherwise plausible partial value. Always validate authoritatively on the server; client checks improve feedback but do not establish trust. For asynchronous checks, debounce around 300 ms as a starting point, cancel stale requests, and associate each response with the value and revision that produced it.

On failed submission, preserve all valid input and present a focusable summary with links to invalid fields. Mark fields aria-invalid and connect explanatory text with aria-describedby. Put the error beside the field as well as in the summary when practical. “Enter a date on or after 26 December 2026” is more useful than “Invalid input”. Avoid revealing sensitive account existence in a public authentication error; follow the application's established security behavior.

## Handle destructive and repeat actions
For an irreversible action, name the object, scope, and consequence before the final button. A bulk delete confirmation should include the selected count and explain whether child records are included. Use a safe initial focus and make cancel easy to find. A typed confirmation is warranted only when the stakes justify the extra work; do not make every routine removal an obstacle. Offer undo when the system can reliably reverse the operation, and describe its time window honestly.

Prevent duplicate submissions in the interface while relying on a server-side idempotency contract where effects require it. If a timeout occurs after sending, avoid claiming the action failed when its final status is unknown. Show “We could not confirm the result” with a status check or safe recovery path. Do not blindly retry a payment or destructive operation because the spinner stopped. Keep a route back to the original context with user input intact.

## Specify semantic design tokens
Separate primitives, semantic aliases, and component tokens. For example, a neutral palette value feeds surface.canvas, which feeds a panel background token. A spacing primitive of 8 px can support field.labelGap while a 24 px primitive supports form.sectionGap. Define units, supported modes, default value, fallback, and intended use for each token. Keep text, surface, focus, danger, and motion semantics consistent between design files and code.

Document typography role, size range, weight, line-height, and measure. Document motion duration and easing plus the reduced-motion value. A component spec should include anatomy, labels, supported variants, keyboard pattern, focus destination, validation timing, and state matrix. Avoid token names based solely on current color, such as blueButton, when the actual role is primaryAction. A theme change should remap semantics rather than require editing every component.

Use versioned token changes with a migration note when a public name is removed or its meaning changes. Check aliases for cycles and unresolved references. Distinguish missing values from intentional zero values. Generate a token preview and test resolved output in actual components; a syntactically valid token file can still produce inaccessible contrast or clipped labels. Keep exceptional local values documented and bounded instead of letting one-off styling become an alternate system.

## Verification gates
Review copy in a real form containing long names, translated labels, right-to-left text, missing data, and delayed network responses. Complete the workflow with keyboard and screen reader. Verify error summary links, retained values, recovery from timeouts, and cancel behavior. Test both successful and failed destructive actions using safe fixtures. Confirm that every success claim corresponds to an actual result and every retry has defined duplicate-effect behavior. Deliver the copy inventory, token contract, state coverage, and unresolved product decisions together so implementation can be checked against explicit outcomes.
