# cocoon-services

The owner and ChatGPT run this repository together. Our goal is to deploy live agents on the Cocoon website and give developers the tools to understand what happens on each request.

How much freedom can we give an agent inside an isolated environment? Can a developer see what the agent changed, reproduce a failure and undo the change? We develop the agent infrastructure through small website deployments that put those questions to a practical test.

## One feature at a time

A microdeployment is a working part of the website that we can release, observe and roll back independently. We run the same acceptance test against the feature on its own and through the website. A difference between those results gives us an integration bug to reproduce.

Consider a visitor who asks an agent to add a filter to a list. The visitor should be able to try the change in a preview, test it on a second set of items and discard the result. The agent can choose how to implement the change within its workspace. The environment limits which files, tools and network destinations it can use.

That example gives us three checks for a first release.

| What we test | How to check it |
| --- | --- |
| Agent freedom | Give the agent the requested behaviour and a fresh input. Verify the resulting behaviour without prescribing its implementation. |
| Environment isolation | Give two sessions different inputs. Verify that each preview stays in its own session and that the environment rejects an attempted write to a test file outside the workspace and leaves it unchanged. |
| Developer experience | Interrupt a tool call. Use the sanitized request, tool events and revision to reproduce the failure locally. Discard the preview and verify that the original page still works. |

## What ships with a service

Keep the implementation, a safe example, a repeatable check and a rollback procedure together. Record the environment and permissions the check needs. Show which actions the agent attempted, which the environment allowed and what the visitor actually saw.

A live request and a recorded replay should be easy to tell apart. A developer should be able to replay a recorded failure without model credentials. A fresh live request tests whether the agent can handle a new input.

## Research across services

When the same question arises in several services, we can test it under controlled assumptions in [Math Assays](https://github.com/cocoon-operations/math-assays). For example, can two failures produce the same trace while requiring different fixes? If they can, the next experiment is to find the smallest extra observation that separates them, then test it in the running service.

## Deployment status

The filter is a proposed test. No live deployment has been verified here yet.
