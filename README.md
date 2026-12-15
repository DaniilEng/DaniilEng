![Daniil Belousov · Commissioning Engineer · Process Control and Automation](assets/header.png)

I’m a commissioning engineer specializing in industrial process control and automation (АСУ ТП). My current work focuses on gas analyzers and two types of industrial systems (БВП and БПП).

I’m learning Python to build tools for engineering teams, starting with two everyday tasks — reviewing equipment requests and finding answers in technical manuals.

## Field experience

<img src="assets/plc.png" alt="PLC" width="84"> <img src="assets/scada.png" alt="SCADA" width="113"> <img src="assets/hmi.png" alt="HMI" width="85"> <img src="assets/linux.png" alt="Linux" width="94">

- Supervised installation work on site and commissioned industrial control systems.
- Troubleshot equipment and trained operators.
- Worked on control cabinets for magnetic suspension systems.
- Built and configured control cabinets from scratch, including wiring the low-current circuits.
- Worked with analog and digital signals and configured process data displays on operator workstations.

My work also includes configuring TREI controllers, programming PLCs and using Alpha.Platform SCADA. I build operator screens for OWEN and Weintek panels and work with Astra Linux.

## What I’m learning

**Python** for data validation · **APIs** for connecting services · **Local AI** for document search

## Project notebook

### Equipment request review · Test design

> “We need 5 BP-24 power supplies. The specification lists 8. We’ll confirm the quantity later.”

Which number should go into the quote? I’d leave the quantity blank and flag the conflict for review. My first experiment will compare Python rules with a language model on 30 unseen requests, tracking how often each method misses an ambiguity.

[Explore five sample requests and expected decisions →](request-cases.md)

### Offline manual search · Planned

I want an engineer to be able to check every answer against a specific section of a manual, even without internet access. I’ll test a local model on 15 questions about five sample manuals. Five questions will have no documented answer, so I can check when the model should say it doesn’t know.
