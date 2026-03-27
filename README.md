# Programming With Data — Mid-Term (Retail Helpbot)

**Module:** CM2015 Programming with Data
**Year:** 2 · Semester 1
**Assessment:** Mid-Term Assignment
**Programme:** BSc Computer Science — University of London

---

## Overview

**Ash Retail Customer Support Assistant** — a conversational chatbot built in Python designed for retail environments. It helps customers check stock availability, answer in-store questions, and handle common enquiries through a natural language interface. Built progressively across 4 stages, covering lists, dictionaries, file handling, and NLTK text preprocessing.

---

## Features

- Responds to customer queries using intent matching
- Stock availability lookups from JSON data store
- Regular expression-based input parsing
- NLTK-powered text preprocessing (tokenisation, stemming)
- Persistent data loaded from `shop.json` and `intents.json`

---

## Repository Structure

```
├── Chatbot-Labs-Final-PWD-Submission.ipynb   # Main Jupyter notebook (all 4 stages)
├── intents.json                               # Intent definitions and responses
├── shop.json                                  # Shop inventory data
└── Retail Helpbot – Programming With Data – Project Submission.pdf
```

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** NLTK, json, re
- **Environment:** Jupyter Notebook

---

## How to Run

1. Install dependencies:
   ```bash
   pip install nltk jupyter
   ```
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open `Chatbot-Labs-Final-PWD-Submission.ipynb` and run all cells

---

## Development Stages

| Stage | Concepts Covered |
|-------|-----------------|
| Part 1 | Lists, conditions, string concatenation |
| Part 2 | Dictionaries, regular expressions |
| Part 3 | File handling (`shop.json`, `intents.json`) |
| Part 4 | NLTK, tokenisation, text preprocessing |
