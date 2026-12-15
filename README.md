![Daniil Belousov · Applied AI and Automation](assets/header.png)

I’m a commissioning engineer moving into **AI engineering**. I’m learning Python to build tools that help engineers review equipment requests and find reliable answers in technical manuals.

I’m especially interested in local language models and AI agents that know when to ask a person for clarification.

## Project notebook

### Equipment request review · Test design

> “We need 5 BP-24 power supplies. The specification lists 8. We’ll confirm the quantity later.”

Which number should go into the quote? I’d leave the quantity blank and flag the conflict for review. My first experiment will compare Python rules with a language model on 30 unseen requests, tracking how often each method misses an ambiguity.

[Explore five sample requests and expected decisions →](request-cases.md)

### Offline manual search · Planned

I want an engineer to be able to check every answer against a specific section of a manual, even without internet access. I’ll test a local model on 15 questions about five sample manuals. Five questions will have no documented answer, so I can check when the model should say it doesn’t know.

## Industrial automation background

<img src="assets/plc.png" alt="PLC" width="84"> <img src="assets/scada.png" alt="SCADA" width="113"> <img src="assets/hmi.png" alt="HMI" width="85"> <img src="assets/linux.png" alt="Linux" width="94">

I commission industrial control systems and work with gas analyzers. My experience includes supervising on-site installation, building control cabinets, programming PLCs and configuring operator interfaces. I also work with Astra Linux.
