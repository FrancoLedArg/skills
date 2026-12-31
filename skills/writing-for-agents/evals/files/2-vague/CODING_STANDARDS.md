# Coding standards

## Review

The review happens before the merge and is done by an agent that did not write the code. It walks the flow and accounts for every piece that exists because a test failed; one that masks a symptom whose cause lives elsewhere is a finding, resolved at the origin. A part with no backing in the library's docs is a finding too, even when green, unless it was raised. Exercise the awkward moments of anything asynchronous: departure, return, failure, doubles. Unrequested behaviour goes, or is raised. To raise is to open an issue labelled `needs-owner` and stop the ticket. Findings are closed in one pass. What no rule and no page speaks of is minor and goes in the report. Mind the usual limits.
