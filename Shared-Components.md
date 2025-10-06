**Purpose.** Shared Components are reusable building blocks (schemas) that are applied consistently across all SFTI APIs. They enforce interoperability when multiple APIs are implemented by the same party and reduce divergence over time.

**Scope.** Shared Components reference established financial-industry standards (e.g., ISO 13616 IBAN, ISO 4217 Currency, ISO 20022) and are maintained centrally in the SFTI's `.github` repository.


## Motivation & Objectives
**Consistency** — identical data types and semantics across APIs.  
**Speed** — reuse of vetted components accelerates delivery and implementation of new SFTI APIs.  
**Compliance** — alignment to recognized standards (ISO, ISO 20022).  
**Governance** — controlled evolution with organization-wide acceptance.  


## Shared components
The source of truth for shared components is the `.github` repo.

```
.github/
  shared_components/
    ISO-13616-iban.yaml
    ISO-4217-currency.yaml
    ...
```

**Structure**
Each shared component contains metadata and the schema itself. Example (IBAN):

```yaml
name: International Bank Account Number (ISO 13616)
parameter: schema
description: The International Bank Account Number (IBAN) is used to uniquely identify an account of a customer. The IBAN contains of a two-letter country code, a two-digit check sum and an national bban part.
externalDocs:
  description: Wikikpedia IBAN
  url: https://en.wikipedia.org/wiki/International_Bank_Account_Number
# --
schema:
  description: The International Bank Account Number (IBAN).
  x-shared-component: .github/shared_components/ISO-13616-iban.yaml
  type: string
  pattern: ^[A-Z]{2}[0-9]{2}[a-zA-Z0-9]{1,30}$
  examples:
    - CH5481230000001998736
```
The first part (before `# --`) contains metadate of the shared component used for governance. The second part is the schema itself and should be used for implementation in specific APIs. Streams are advised to prioritize the use of shared components instead of individual stream definitions. If a stream decides to use a shared component the schema part must be copied unmodified. However the name of the component can be determined by the individual stream, since the `x-shared-component` reference ensures mapping to the shared component in the `.github` repo.

## Governance Process

### Changing a Shared Component

Goal: coordinate changes so all consuming APIs remain compatible.

**Process**
1. Change proposal (as GitHub issue) in `.github` repo: State motivation, list of affected API repos, and propose change.
2. Draft PR in `.github` repo: Update the component, adjust x-version, add CHANGELOG entry.
3. Discuss proposed change with Stream Leads, in doubt ask community for feedback 
4. All (at least all affected) Stream Leads must approve the PR by submitting a PR review.
5. Once approvals are complete the PR is merged, if rejected dismiss PR.
6. Propagation: Open PRs in each affected API repo to update the shared component.


###  Adding a New Shared Component

**Acceptance Criteria**
- Useful for at least 2 streams or reusable for future API development
- Aligned with a recognized standard

**Process**
1. Proposal issue in `.github` with use cases and norm references.
2. PR adding shared_components/<name>.yaml in `.github` repo.
3. Discuss proposed change with Stream Leads, in doubt ask community for feedback 
4. All Stream Leads must approve the PR by submitting a PR review and identify whether APIs are affected.
5. Once approvals are complete the PR is merged, if rejected dismiss PR.
6. Propagation: Open PRs in each affected API repo to update the shared component.

