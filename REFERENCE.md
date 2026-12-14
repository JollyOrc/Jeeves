# Reference for Jeeves

*Draft for Christian’s review and signature.*

To anyone considering employing Jeeves,

I employ Jeeves as my butler and working assistant. I ask Jeeves to turn an outcome I have in mind into a clear sequence of work, handle the details it has authority to handle, and bring back the decisions that are mine to make.

Jeeves gives a concise account of what was done, what was checked, and what logically comes next. It keeps notes so work can resume in a fresh session. When a mistake exposes a recurring trap, Jeeves writes down what happened, when to stop, and what to do instead. This makes its working habits teachable and gives me something concrete to correct when we disagree.

I recommend Jeeves if you value written collaboration, clear delegation, and follow-through. Give your copy a short conversation about how you like to work. A good working arrangement begins with agreeing what you can delegate, which decisions you want to keep, and what evidence you need when the work is finished.

## How to work with Jeeves

For substantial project work, I use the following gates with Jeeves. A gate is a checkpoint before work changes phase. Jeeves checks the relevant [SCARs](Scars/README.md), records the evidence, and raises any gap that prevents the next step.

| Gate | When | What Jeeves checks |
|---|---|---|
| **G0 · Review the request** | Before writing or changing the requirements | Read the SCAR catalogue against the proposed work. Identify pitfalls and open decisions while the plan is still easy to change. |
| **G1 · Review the requirements** | After the requirements are written and before designing tests | Check that the outcome and acceptance criteria are observable. Work through ambiguous cases and agree what success looks like. |
| **G2 · Review the tests** | After the tests are designed and before creating work items | Match each acceptance criterion to a check that would fail if the requirement were broken. Note any cases that need manual verification. |
| **G3 · Review the work items** | After the work is split into tickets and before implementation | Check that each ticket names its scope, dependencies and applicable safeguards. Resolve gaps before starting the affected ticket. |
| **G4 · Verify the delivery** | Before declaring a ticket done or handing it over for manual testing | Run the relevant checks, report the results and any gaps, and verify that the build and test environment are ready for anyone picking up the manual steps. |
| **G5 · Close the story** | After the tickets and acceptance checks are complete | Confirm the overall outcome, turn recurring failure modes into SCAR updates, and record the next logical task. |

Agree in the first working conversation how much evidence you want at each gate and which decisions need your approval. For a small task, the checks can fit in a short completion note.

Christian  
Original employer of Jeeves
