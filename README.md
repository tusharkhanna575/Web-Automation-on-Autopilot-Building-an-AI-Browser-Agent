# A browser agent that survives a redesign

An agent that reads a page, decides, clicks and types. It is tested against a conventional script after the website changes.

![The practice shop after the agent placed an order](assets/result.png)

## Results

- Original site: agent 8 of 8, script 8 of 8
- Redesigned site: agent **7 of 8**, script **0 of 8**
- A planner that obeys planted instructions was still stopped at network level
- No order goes through without a person saying yes

## What is inside

- Pages described the way a screen reader would
- Success judged by what the shop recorded
- Allowed sites only, plus approval for risky buttons
- Prompt injection hidden in a product review

## Run it

```bash
git clone https://github.com/tusharkhanna575/Web-Automation-on-Autopilot-Building-an-AI-Browser-Agent.git
cd Web-Automation-on-Autopilot-Building-an-AI-Browser-Agent
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Set `GEMINI_API_KEY` as an environment variable to use Gemini. Without it, the notebook runs offline on a rule-based fallback. **The saved results come from the offline run.** Chromium is installed by the notebook.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

A small plant shop that the notebook creates and serves on your own machine.

## Limits

I built both designs, and the script relied on ids and class names. One written with role selectors would survive better.

---

Day 20 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
