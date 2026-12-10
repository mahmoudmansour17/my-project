Degree level: Bachelor’s

# Project proposal

an AI agent that plans vancomycin doses for invented patients, where every number comes from a tested drug-level model.

## 1. The problem and goal

(Explain the problem you want to solve and why it matters. Describe what you
want to improve, how you will measure improvement, and which limits or
requirements must be respected. A short example can help someone outside your
field understand the problem.)

**The problem and goal in my project:**

Vancomycin is a common hospital antibiotic for serious infections such as MRSA. Its safe window is narrow: too little drug and the bacteria may survive; too much and the kidneys can be damaged. Patients remove the drug at very different speeds, mainly through the kidneys, so the same dose can be right for one patient and dangerous for another.

My goal is to find, for an invented patient, a dosing plan (the dose, the time between doses, and whether to start with a larger first dose, called a loading dose) that keeps the drug in the safe range and follows every rule written in the patient's chart and the ward notes.

how to measure it: AUC24, the total drug exposure over 24 hours. The 2020 vancomycin guideline recommends 400–600 mg·h/L (based on couple of sources that i checked), assuming the bacteria's lowest drug level that stops them from growing is 1 mg/L. I also look at the exposure on the first day, because a loading dose is meant to reach the target quickly.

Limits : stay inside 400–600; follow the rules in the notes, for example fixed ward dosing times or a maximum single dose. Anything outside the guideline, and any case where no safe plan exists, goes to a doctor for approval.


## 2. The simulator

(Describe a program or model that could simulate your system and calculate what
happens under different conditions. Explain what inputs it takes and what
results it produces. State whether it can run on your computer and accept inputs
in a text file, such as JSON or YAML. If you have not chosen a simulator yet,
name an option you want to explore and explain what you need to check.)

**The simulator in my project:**

A small Python model that I will write with SciPy (free and open source): the standard one compartment drug model, which treats the body as tank. Each dose flows into the tank, and the drug is removed at a rate set by the patient's clearance, meaning how fast the kidneys remove it. The model estimates the clearance from the patient's age, weight, sex and creatinine (a blood test of kidney function) with the standard Cockcroft Gault equation.

**Input:** a JSON file with the patient's details and the dosing plan (dose, interval, loading dose). How long each dose drips in is set by the model with a fixed rule, not chosen by the agent.
**Output:** the drug level over time, the AUC24, the first-day exposure, the highest and lowest levels, and a pass or fail for each rule.
**Why it can be trusted:** it runs on my computer in milliseconds, needs no graphical interface, and gives the same answer every time. Its basic formula (after a dose, the level falls as C(t) = C₀ · e^(−k·t)) can be checked by hand, so I can write tests with known answers.
- **Still to check:** which published equation best represents the relation between kidney function to vancomycin clearance.

## 3. The agent's role

(Explain what the language-model-based agent will decide or change, and how it
will use the simulator's results to choose its next action. If known, list the
variables it may change and their allowed ranges. Explain what you expect the
language model to contribute: could a simple program that tries different
options and picks the best result achieve the same goal? Include one question
you still need to answer.)

**The agent in my project:**

**What it reads:** the invented patient's chart and free text notes, for example a new kidney test result on day 3, dialysis on Tuesday, "doses only at 06:00, 14:00 and 22:00 on this ward", or "kidneys at risk, aim for the lower half of the range".
**What it changes** (my assumptions are rough ranges): the dose (about 250–2000 mg), the interval (every 8, 12, 24 or 48 hours, only if it fits the ward's times), and the loading dose (none, or a larger first dose).
**The loop:** it turns the notes into rules, proposes a plan, runs the model, reads the result, changes one thing, and repeats until every check passes. When the notes change (for example a worse kidney test), it starts again. At the end it explains its choice using the model's numbers.
**Human checkpoints:** a doctor approves the final plan, and any case that is outside the guideline, has conflicting notes, or has no safe plan.
**What the AI adds:** once every rule is typed into code, a simple program that tries every combination would do just as well (the course's "for-loop test"). So the AI's value is in reading: turning free text notes into rules, noticing conflicts and new information, flagging what needs a doctor, and explaining its choices. The AI never calculates a drug level itself; the model computes every number.
**Open question:** when two notes conflict (for example the doctor asks for a dose every 12 hours, but the ward only gives doses at 06:00, 14:00 and 22:00), should the agent choose the safer option and explain why, or always stop and ask a human? 


## Explain your project to someone outside your field

(Now describe your whole project again, as if you were explaining it to someone
from another field who has no background in your topic. For example, if you
study chemical engineering, imagine explaining it to a physicist; if you study
aeronautical engineering, imagine explaining it to someone in medicine; if you
study data science, imagine explaining it to a materials engineer. In one or two
short paragraphs, connect all three parts: the problem you want to solve, how
the simulator helps you test ideas, and what the agent will decide or change.
Use everyday language, explain any technical terms you need, and avoid
unexplained abbreviations. Do not simply copy your answers above.)

**My project in simple words:**

Think of a patient's blood as a bathtub with the drain open. Each dose of the antibiotic is a bucket of water poured in, and the kidneys are the drain. If the water level stays too low, the infection is not treated; if it gets too high, it can damage the kidneys. The tricky part is that every patient's drain is different: weak kidneys drain slowly, so the same buckets overfill the tub. Doctors and pharmacists have to work out the right bucket size and how often to pour for each person. And for a very sick patient there is no time to let the tub fill up slowly, so they may start with one bigger bucket (a "loading dose").
In my project, an AI assistant reads an invented patient's file and the nurses' notes (for example, "this ward only gives doses at 6, 14 and 22 o'clock") and suggests a dose, how often to give it, and whether to start with a bigger first dose. A small, tested calculator then works out exactly how full the tub will be over the day. The AI reads the result, changes one thing, and tries again until the level stays in the safe range and every rule in the notes is respected. The AI never does the maths itself, and a human must approve the final plan. It is a practice system with invented patients, not something for real medical use.