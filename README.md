## Repository Governance and Controls

This section explains how branch policies and repository permissions are configured, along with the reasoning behind each decision.

---

## 1. Why Branch Policies are Required

In a team repository, the problem is not just writing code, but how changes are introduced into shared branches.

Some common risks include:
- unreviewed code getting merged
- broken or unstable code reaching the main branch
- feedback from reviewers being ignored
- accidental or unsafe changes affecting production
- users bypassing the intended process

Because of this, branch policies are applied on important branches such as:
- `main`
- `release`
- `hotfix`

Feature branches are not treated the same way, since they are isolated to individual developers and do not impact the entire team directly.

---

## 2. Branch Policies

### Minimum Reviewers

At least 1 reviewer is required before merging into `main`.

Reason:
If a developer is allowed to merge their own changes without review, there is a higher chance of introducing bugs, security issues, or incomplete logic. A reviewer provides a second level of validation.

Why not 0 reviewers:
That would make pull requests meaningless, as anyone could merge without checks.

Why not too many reviewers:
It slows down development unnecessarily unless the repository is highly critical.

---

### Comment Resolution

All review comments must be resolved before merging.

Reason:
Review comments are not just suggestions; they are part of the validation process. If unresolved comments are ignored, the purpose of review is lost.

---

### Build Validation

Pull requests can be configured to trigger a pipeline before merging.

Reason:
Even if code looks correct during review, it may fail during build, testing, or runtime. Automated validation ensures technical correctness.

Example checks:
- build success
- unit tests
- linting
- dependency validation

Without this, broken code could still be merged.

---

### Required Reviewers (for critical repositories)

Certain repositories may require specific reviewers.

Reason:
Some changes require domain expertise (for example, infrastructure or pipeline changes). General reviewers may not be sufficient in such cases.

This is usually applied to:
- infra repositories
- shared libraries
- pipeline templates

---

### Merge Strategy

The merge strategy is controlled to maintain clean and understandable commit history.

Reason:
A clean history helps in debugging, auditing, and understanding changes over time.

Example:
Using squash merge avoids multiple unnecessary commits and keeps history simple.

---

### Bypass Policies

Bypass permissions are restricted to a very limited set of users.

Reason:
If users can bypass policies freely, all protections become ineffective. Bypass should only be used in rare emergency situations such as urgent production fixes.

---

## 3. Repository Permissions

Permissions define who can perform specific actions in the repository.

---

### Developer Access

Developers are allowed to:
- read the repository
- contribute (push changes to feature branches)
- create branches
- raise pull requests

Developers are restricted from:
- force pushing to `main`
- bypassing branch policies
- managing repository permissions
- deleting the repository

Reason:
Developers need flexibility to work on code, but critical actions must be controlled to avoid misuse or accidental damage.

---

### Admin / DevOps Access

A limited group is allowed to:
- configure branch policies
- manage repository permissions
- perform critical or emergency changes

Reason:
These actions impact the overall governance and security of the repository and should be restricted to trusted users only.

---

## 4. Force Push Policy

Force push is not allowed on protected branches like `main`.

Reason:
Force push rewrites commit history. This can:
- remove existing commits
- overwrite other developers’ work
- make debugging difficult
- reduce auditability

In shared branches, maintaining history is critical.

---

## 5. Why Permissions Alone Are Not Enough

Permissions answer the question:
"Who can perform an action?"

But they do not control:
"How changes are validated before merging?"

Example:
A developer may have permission to push code, but that does not mean the code should be merged without review.

So both are required:
- permissions → control access  
- branch policies → control process  

---

## 6. Balancing Security and Development

Security should not completely block development.

If restrictions are too strict:
- development slows down
- small changes take longer
- teams may try to bypass the system

So controls are applied based on repository type and risk level.

---

### Application Repositories

- 1 reviewer required  
- build validation enabled  
- force push restricted on main  
- bypass not allowed for developers  

Reason:
Frequent changes happen, but still need controlled validation.

---

### Infrastructure Repositories

- stronger reviewer requirements  
- stricter access control  
- limited contributors  

Reason:
Changes here have a larger impact on systems.

---

### Template / Shared Repositories

- very restricted write access  
- only platform/DevOps team can modify  

Reason:
A single change can affect multiple pipelines or services.

---

## 7. How Decisions Are Made

Each setting is selected based on:

- risk involved  
- impact of changes  
- importance of the branch or repository  

Examples:

- Minimum reviewers → avoids unreviewed changes  
- Build validation → avoids broken builds  
- Restrict force push → preserves history  
- Restrict bypass → ensures policies are effective  

---

## 8. Summary

Branch policies ensure that changes are reviewed and validated before entering important branches.

Repository permissions ensure that only authorized users can perform specific actions.

Together, they provide a controlled and secure development workflow.


## Pipeline Security and Controls

This section explains how pipelines are secured, what risks exist, and why specific controls are applied.

---

## 1. What is a Pipeline

A pipeline is the automation flow that handles:

- building the code  
- running tests  
- creating artifacts or container images  
- deploying to environments (dev, stage, prod)  

Example flow:

- Developer raises a pull request  
- Pipeline runs build and validation  
- After merge, deployment pipeline runs  

Pipelines are not just configuration files. They define how code is executed and deployed.

---

## 2. Why Pipeline Security is Required

Pipelines have access to execution logic, secrets, and external systems.

If not properly secured, they can be misused to:

- skip validation steps  
- deploy unapproved code  
- expose secrets  
- access cloud resources  
- modify deployment behavior  
- impact multiple environments  

So pipeline security is required to control what automation is allowed to do.

---

## 3. Key Risks in Pipelines

### Unauthorized Pipeline Editing

If pipeline YAML is freely editable:

- validation steps can be removed  
- tests can be skipped  
- unsafe commands can be added  
- secrets may be exposed  

---

### Unauthorized Pipeline Execution

If anyone can trigger pipelines:

- unapproved deployments may occur  
- production flows can be triggered  
- shared resources can be misused  

---

### Secret Exposure

Pipelines use sensitive values such as:

- API keys  
- passwords  
- tokens  
- connection strings  

If not handled correctly, these can be exposed through logs or scripts.

---

### Overpowered Service Connections

Service connections provide access to:

- Azure subscriptions  
- container registries  
- Kubernetes clusters  

If broadly accessible, they increase the risk of unauthorized actions.

---

### Shared Template Risk

If multiple pipelines use a shared template:

- a single change can affect many services  
- validation or deployment logic may be altered across projects  

---

## 4. What Needs to be Secured

The following pipeline components must be protected:

- pipeline YAML files (`azure-pipelines.yml`)  
- shared template repositories  
- pipeline execution permissions  
- service connections  
- variable groups and secrets  
- environments (dev, stage, prod)  
- agent pools  

Each of these controls a part of execution or access.

---

## 5. Pipeline Definition Security

Pipeline YAML defines:

- commands to run  
- build steps  
- deployment steps  
- secret usage  
- environment targets  

Example risk:

- removing test steps  
- exposing secrets using echo  
- deploying to production directly  

Reason:
Pipeline definition controls execution behavior, so it must be treated as a sensitive configuration.

---

## 6. Controlling Pipeline Editing

Editing pipelines should be restricted.

Reason:
Changing a pipeline is equivalent to changing how the system builds or deploys.

Only authorized users should be allowed to:
- modify pipeline logic  
- update shared templates  

---

## 7. Controlling Pipeline Execution

Not all users should be allowed to run pipelines.

Reason:
Running a pipeline can:

- trigger deployments  
- consume shared resources  
- use privileged connections  

Execution permissions should be limited, especially for deployment pipelines.

---

## 8. Service Connection Security

Service connections are used to access external systems such as:

- Azure subscriptions  
- AKS clusters  
- ACR  
- Key Vault  

Reason:
They provide real access to infrastructure.

Controls:
- restrict which pipelines can use them  
- restrict which users can manage them  

This reduces the risk of unauthorized access.

---

## 9. Secret and Variable Security

Sensitive values are stored in:

- pipeline variables  
- variable groups  
- Key Vault integrations  

Reason:
These values are used during pipeline execution and must not be exposed.

Risks:
- printing secrets in logs  
- misuse in scripts  

Controls:
- limit access to variable groups  
- use secret masking  
- restrict who can modify them  

---

## 10. Environment Security

Environments represent deployment targets:

- dev  
- stage  
- prod  

Reason:
Deployment impact varies based on environment.

Controls:
- approvals before deployment  
- restricted deployment permissions  

Example:
Production deployments should require approval before execution.

---

## 11. Agent Pool Security

Agents execute pipeline jobs.

Reason:
If agent access is not controlled:

- jobs may run in unintended environments  
- shared infrastructure may be misused  

Controls:
- restrict access to agent pools  
- use separate agents for sensitive workloads  

---

## 12. Shared Template Repository Security

Shared pipeline templates are used across multiple services.

Example:
- platform templates used by multiple applications  

Reason:
A single change in template affects multiple pipelines.

Controls:
- restrict write access  
- require strong review process  

Only platform or DevOps teams should manage these repositories.

---

## 13. Why Developers Should Not Have Full Pipeline Access

Developers need pipeline visibility, but not full control.

Allowed:
- view pipeline runs  
- debug failures  
- run CI pipelines  

Restricted:
- modify shared templates  
- use production service connections  
- bypass deployment approvals  

Reason:
Pipeline access can indirectly grant infrastructure control.

---

## 14. Difference Between Repo Security and Pipeline Security

Repository security controls:

- who can push code  
- who can merge changes  
- branch protection  

Pipeline security controls:

- who can execute automation  
- who can deploy  
- who can access secrets and infrastructure  

Both are required for a secure workflow.

---

## 15. Recommended Access Model

### Application Pipelines

- developers can run CI pipelines  
- pipeline changes go through PR  
- build validation is required  
- secrets are restricted  

Reason:
Supports development while maintaining control.

---

### Deployment Pipelines

- restricted editing access  
- approvals required for production  
- limited service connection usage  

Reason:
Deployment has higher impact.

---

### Shared Template Pipelines

- read access for most users  
- write access only for platform/DevOps  
- strict review process  

Reason:
Changes affect multiple services.

---

## 16. Decision Model (Setting → Risk → Reason)

Examples:

- Restrict pipeline editing  
  Risk: unauthorized changes to automation  
  Reason: pipeline defines execution behavior  

- Restrict service connection usage  
  Risk: unauthorized cloud access  
  Reason: controls access to infrastructure  

- Protect variable groups  
  Risk: secret exposure  
  Reason: sensitive values must remain secure  

- Add production approvals  
  Risk: accidental deployment  
  Reason: production requires higher control  

- Restrict template repo access  
  Risk: large-scale impact  
  Reason: shared usage across projects  

---

## 17. Summary

Pipeline security ensures that automation is controlled and safe.

It includes:

- controlling who can edit pipelines  
- controlling who can run pipelines  
- securing secrets and connections  
- enforcing approvals for deployments  

Pipelines have access to execution logic, secrets, and infrastructure, so they must be secured as carefully as the repository itself.
