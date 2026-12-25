# Release review record

Copy this into a private issue or your own notes. If you’re shipping solo, a few lines are enough. Keep credentials, customer details and raw logs out of the record.

## What’s changing?

- Feature and intended behavior
- Production hostname and build
- Reviewer and date
- Last working build and how to roll back
- Services this change uses, including any that send messages or move money

## What did you review?

Start with the [eight essentials](README.md#eight-launch-essentials). Add a row for each relevant [stack item](README.md#choose-your-stack).

Use **Reviewed** when you have evidence, **Open** for work left to do, **Blocked** when you can’t confirm something and **Not applicable** when it doesn’t apply. Write down why.

| Area | State | How do you know? | Who follows up, and when? |
| --- | --- | --- | --- |
| Deployment and rollback | Open | | |
| Private keys | Open | | |
| Published files | Open | | |
| Customer data | Open | | |
| Roles | Open | | |
| File access | Open | | |
| Logs | Open | | |
| Release decision | Open | | |

For example, a blocked row might read “Preview email delivery | Blocked | Only the account owner can confirm the destination inbox | Sam, before Friday’s demo.”

## What can ship?

- Ship, hold or ship with a feature turned off? Why?
- What would make you roll back, and who can do it?
- If you’re holding a feature, what needs to happen before you turn it on?

When something changes, add a dated note with the new build and what you confirmed. Keep the original decision so you can see why it changed.
