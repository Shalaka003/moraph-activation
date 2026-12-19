# Activation checkpoint · Moraph

**Catch the signup win that loses paying users.** A growth PM can compare onboarding experiments with the same visitor denominator and a fixed conversion window.

[Open the interactive concept](https://shalaka003.github.io/moraph-activation/) · [One-page proposal](brief.pdf) · [Product reference](https://careers.moraph.com/jobs/associate-product-manager-freemium-and-self-serve-new-york)

![Interactive preview of Activation checkpoint](preview.png)

## Try both paths

Start in **Experiment 03 · 1,000 visitors**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Hold rollout | 600 signups produced 36 paid accounts. The baseline produced 40. Inspect the first session before expanding. |
| Continue test | 56 paid accounts beat 40 in the comparison group. Check retention at the same maturity before rollout. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

The comparison group has 1,000 visitors, 500 signups, 300 activations and 40 upgrades. The first variant wins on signup and loses on upgrades. I’d test a guided first task with free access intact. An activation means completing that task once.

## Pilot and rollback

**Primary measure** · Paid accounts per eligible visitor

Randomize new visitors within acquisition channel, wait 30 days and reconcile upgrades with Billing. Check refunds and support contacts. A 1,000 visitor floor is only a screening rule. Size the experiment before launch and require a reliable lift before shipping.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Moraph. No production connections, transactions or live writes.
