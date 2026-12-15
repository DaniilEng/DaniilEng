# Equipment request review

[← Back to profile](README.md)

These fictional examples define the behavior I want to test before writing the parser. They are separate from the 30 requests planned for evaluation.

| Request | Expected decision | Reason |
| --- | --- | --- |
| “Please quote four DP-10 pressure sensors.” | Record DP-10 × 4. | Both the model and quantity are explicit. |
| “Same DP-10 sensors as last time, please.” | Ask how many. | The previous order is unavailable. |
| “We need 5 BP-24 units. The specification lists 8. We’ll confirm later.” | Keep both numbers in the review note. Leave the order quantity blank. | Neither number is confirmed. |
| “Please quote two H-7 panels and three BP-24 units.” | Create two lines, H-7 × 2 and BP-24 × 3. | Each quantity belongs to a different item. |
| “Correction to request 1. Make it six instead of four.” | Link the revision to request 1. If the original is missing, ask for it. | A correction must not create a second order. |

## How I’ll evaluate the parser

I’ll label each unseen request before running either method. I’ll count fully correct records, ambiguous requests accepted without review, and clear requests sent for unnecessary review. The last two counts capture the trade-off between order accuracy and time spent checking drafts.

All quotes remain drafts for human approval.
