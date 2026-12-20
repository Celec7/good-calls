# Public claims and disclosure

Method for the public-surface review in [SKILL.md](../SKILL.md). Public text is behavior, so it is judged like behavior.

## Two questions

1. **Accuracy:** does the public text match what the code enforces and what was observed?
2. **Disclosure:** does the public surface expose information that should not be public?

When the claim is unintended, change the behavior rather than wording that hides the gap. When the behavior is correct and the wording is wrong, narrow the claim to the enforced scope.

## Public-surface scope

Inspect public docs, examples, metadata, package contents, screenshots, recordings, sample data, and claims. Include public history, branch and PR metadata, and already-published artifacts. A later commit or removal does not erase accessible history; treat an exposed artifact as disclosed.

## Strong claims and measurement context

Strong claims such as `only`, `never`, `always`, `anonymous`, `private`, and `secure` require code enforcement plus a test or an authoritative external source. If neither exists, narrow the claim to what is enforced and tested.

Performance and quality figures state what was measured, the version and environment, and where the result is recorded. Do not publish a figure from another workload or a neighboring component as a fact about this one.

## Third-party lists

A list of third-party tools or services states the selection criteria, the effect of being on the list, the order rule, and that listing does not imply endorsement. Do not present a list as exhaustive or evaluative without evidence.

## Sample content

Sample data, screenshots, and recordings are public content. Check them for credentials, personal data, customer names, internal URLs, and anything not clearly synthetic and approved. When a confidential artifact may already be published, report the exposure rather than only editing the visible copy.

## Owner escalation

Stop and name the project owner for legal, brand, security-disclosure, and release decisions. Report unresolved accuracy or disclosure risk; do not approve it on the owner's behalf.
