\# WFSL Governance Chain — Canonical Demonstration



This repository provides a \*\*reproducible, deterministic demonstration\*\* that WFSL governance components compose into a single enforced execution chain.



It is not a library.  

It is not a framework.  

It is \*\*evidence\*\*.



---



\## What this proves



\- Independent WFSL components can enforce each other without trust.

\- Execution safety, evidence emission, and surface admission compose deterministically.

\- Failure in any layer collapses the chain and is observable.

\- Success is verifiable locally and in CI without proprietary tooling.



---



\## What this does NOT claim



\- This does not claim security completeness.

\- This does not claim correctness of downstream applications.

\- This does not claim prevention of all misuse.

\- This does not rely on trust in WFSL, Paul Wynn, or maintainers.



It demonstrates \*\*enforcement mechanics\*\*, not business guarantees.



---



\## Components involved



This chain executes the following WFSL components in strict order:



1\. \*\*wfsl-shell-guard\*\*  

&nbsp;  Execution safety preflight. Blocks contaminated invocation.



2\. \*\*wfsl-evidence-guard\*\*  

&nbsp;  Deterministic evidence emission. Produces verifiable artefacts.



3\. \*\*wfsl-admission-guard\*\*  

&nbsp;  Deny-by-default surface enforcement. No implicit exposure.



Each component runs independently.  

Each component can fail independently.  

The chain only passes if \*\*all pass\*\*.



---



\## How to run locally (Windows / PowerShell)



From this repository root:



```powershell

pwsh -NoProfile -ExecutionPolicy Bypass -File ..\\wfsl-shell-guard\\src\\guard.ps1

pwsh -NoProfile -ExecutionPolicy Bypass -File ..\\wfsl-evidence-guard\\verify.ps1

pwsh -NoProfile -ExecutionPolicy Bypass -File ..\\wfsl-admission-guard\\verify.ps1



