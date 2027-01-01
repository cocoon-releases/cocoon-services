# cocoon-services

Cocoon builds its website one working feature at a time. Each microdeployment gives visitors something they can use and gives us a way to test the implementation that will run on the site.

A microdeployment is the smallest change we can release, observe and roll back on its own. It can be a browser interaction or a service behind the website’s API. The check runs against the same code a visitor uses.

## What counts as a working feature?

Start with an action a visitor can take. State what they should observe, then try a second input that would expose a hard-coded result.

Consider a filter that gives each selection a shareable URL. Choose a tag, copy the link and open it in a fresh tab. Then repeat with a tag whose results differ. If the page restores the first selection both times, the second test catches a bug the first one missed.

This is an example of a proposed check. There are no verified deployments listed yet.

## What belongs with each implementation?

| Question | Evidence |
| --- | --- |
| What changes for the visitor? | A short description of the action, the previous behaviour and the expected result. |
| How can someone repeat the test? | A public example, the command or interaction to run, and a second input that could reveal a failure. |
| What happens when a dependency fails? | A reproducible failure case, the visible fallback and a way to undo the change. |
| What actually ran? | The revision, the test result and its limits. Label local execution, recorded replay and a live response separately. |
| Where can someone try it? | Once released, a working link and the result of checking the deployed revision. |

## From experiment to website

Run the check against the implementation in this repository. When the website adopts that feature, repeat the check through the visitor’s actual route. A difference between the two results identifies an integration problem worth keeping as a regression test.

When a feature depends on a mathematical claim, link to the relevant experiment in [Math Assays](https://github.com/cocoon-operations/math-assays). Keep the assumptions and proof there. Keep the observable behaviour, implementation and tests here.
