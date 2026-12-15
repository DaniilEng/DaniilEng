# Daniil Belousov

**Industrial automation engineer** · PLCs, SCADA, HMI and Linux

I commission industrial control systems, troubleshoot equipment and train operators. Before I automate a task, I ask what the system should do when two inputs disagree.

I'm learning Python and exploring how AI can help engineering teams handle equipment requests and search technical manuals.

## First project · Equipment request review

One of my first test cases is a fictional request with two conflicting quantities.

> We need 5 BP-24 power supplies. The specification lists 8. We'll confirm the quantity later.

| Field | Expected result |
| --- | --- |
| Model | BP-24 |
| Quantity | Unconfirmed |
| Next step | Ask the customer to confirm the quantity before quoting. |

I plan to compare Python rules with a language model on 30 unseen requests. The most important error to catch is a confident answer when the customer left something unresolved.

## Next experiment · Offline manual search

Can a local model answer questions about equipment and point to the exact section of a manual? I'll test it on five sample manuals, including questions the documents can't answer.
