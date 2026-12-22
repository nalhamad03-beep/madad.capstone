# Madad | Capstone Project

## Project overview
Madad is a small order-event Mini-Lakehouse built for a fulfilment team. It keeps the original arrivals, checks event quality and duplicates, and creates a Gold snapshot of eligible orders at 09:00 UTC. The dataset could support later late-shipment analysis; this project does not train or deploy a model.

## Data pipeline
JSONL source files → Delta Bronze → Delta Silver → point-in-time Delta Gold

- **Bronze:** keeps every arrival with its original JSON and source file.
- **Silver:** keeps valid unique events. Replays are recorded separately; invalid or conflicting records are quarantined.
- **Gold:** provides one row per eligible order and snapshot day. Both event time and arrival time must be before 09:00 UTC.

## Tools and data
The project uses synthetic workshop data with Google Colab CPU, PySpark, and Delta Lake. It does not use real orders or personal data.

## How to run
1. Open the [Madad notebook](https://colab.research.google.com/github/nalhamad03-beep/madad.capstone/blob/main/notebooks/Madad.ipynb).
2. Run Setup and wait for the Setup OK message.
3. Run the Day 1, Day 2, and Day 3 cells in order.
4. If the runtime restarts, run Setup again and replay the earlier days before continuing.

## Results
- Bronze arrivals: 17
- Unique Silver events: 12
- Quarantined records: 3
- Replays: 2
- Gold rows: 5
- Streaming and bulk results matched.
- Rereading with the same checkpoint processed no new files.

## Event notes
- A16 is a replay of E04, so it is not added as a second Silver event.
- E15 is valid and remains in Silver. It occurred at 08:55 but arrived at 10:05, so it is excluded from the 09:00 Gold snapshot.

## Project scope
This is a learning project using synthetic data. It is not a production streaming service and does not include a trained prediction model.
