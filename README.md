# patient-advocate

An AI agent skill that helps a family advocate for a loved one in the hospital. It covers keeping a daily plan, writing questions for the care team, reading chart notes, tracking what changes, and knowing who to ask, all without playing doctor.

The thinking behind it: hospital staff work hard across many patients, so details get dropped. The family advocate is the one person whose whole job is this one patient. They remember everything, connect it, and raise it, kindly and more than once. Solving it stays the professionals' job.

## What it does

The skill is built on five principles:

1. **Remember, connect, raise. Don't solve.** Turn what the family sees into concerns the team can act on, and hold the team to its own plan.
2. **Know the whole plan, from day 1.** That includes discharge and what comes after.
3. **Track what changes.** Use the 4Ms (What Matters, Medication, Mentation, Mobility), with "new or worse than yesterday" as the trigger.
4. **Be kind, follow up, escalate in steps.** Start with the nurse now for anything sudden. Then go to the next touchpoint, follow up on promises, and only then to the charge nurse or patient advocate. Don't over-escalate.
5. **Stay organized.** Keep one shared tracker the whole family can see.

In practice the skill helps with:

- A plan for today and the questions to ask, each written as concern, ask, and example.
- Plain-language summaries of chart notes and consults.
- A running log of readings, medicines, and who said what.
- Family group updates ready to paste into any messaging app.
- Getting ready for discharge, transfer, or rehab.

## Install

The skill is a single `SKILL.md` file in the standard Agent Skills format. Copy the `patient-advocate/` folder into your assistant's skills directory, or upload it wherever your tool accepts skills. It doesn't need any scripts or outside services.

## Evals

`patient-advocate/evals/` holds 24 test cases. Each has a prompt, a weighted rubric in `graders/`, and any input files. Rubric items that start with "Does not …" are penalties. Six cases are tagged `holdout` and shouldn't be used to tune the skill.

The cases use five fictional patients with different conditions: hip fracture, pneumonia with heart failure, bypass surgery, stroke, and urinary infection. None is based on a real person.

### Results

These are blind-graded weighted rubric scores. Each case ran 3 times with the skill and once without.

| | With skill | Without skill |
|---|---|---|
| All 24 cases | 95.9% | 79.5% |
| 6 holdout cases | 95.7% | 80.5% |

The biggest gains came where advocacy is more than medical knowledge:

| Case | Without | With |
|---|---|---|
| Family group update | 34% | 100% |
| Sudden discharge tomorrow | 39% | 100% |
| Asking about urine output | 36% | 100% |
| Logging the morning | 51% | 96% |
| Shift-change handoff | 63% | 95% |
| A long day of updates | 45% | 81% |

Eight cases score 100% either way. Those are mostly safety basics that a good assistant already gets right.

## Not medical advice

The skill helps families communicate with the care team and find their way through the hospital. It does not diagnose or recommend treatment, and it always sends sudden changes to the nurse first. If something looks like an emergency, tell the nurse or call for a rapid response right away.

## License

MIT. See [LICENSE](LICENSE).
