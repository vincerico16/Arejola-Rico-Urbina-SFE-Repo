# Team MVC Repository

> Software Engineering 1

This repository holds Team MVC's work for Software Engineering 1: topic proposals, lab work, and project files.

## Team

| Member | Role |
| --- | --- |
| Vince Rico | Project manager, Developer |
| Christopher Urbina | Lead Developer |
| Josiah Makie Arejola | Developer, Design |

## Repository layout

```text
.
C:.
│   .gitignore
│   README.md
│   
├───docs
│   └───Topic Proposal
│           dengue-prediction-proposal.md
│           laptop-price-estimator-proposal.md
│           physique check.md
│           
└───labs
    ├───lab01
    │       README.md
    │       
    ├───lab02
    │       lab02.ipynb
    │       REPORT.md
    │       
    └───lab03
            lab03-1.ipynb
            resnet18_finetuned.pt
            TOPIC_BANK.md
            
```

## How we work

- **Branches:** each member works only on their own branch (`rico-dev`, `urbina-dev`, `arejola-dev`). `main` is protected.
- **Pull requests:** every change goes through a Pull Request into `main`. Vince reviews and merges.
- **Commits:** short, clear messages, for example `Add topic proposal draft`.
- **Syncing:** before starting new work, run `git checkout main`, `git pull`, `git checkout your-branch`, then `git merge main`.

## Topic proposals

Our proposals are in [`docs/Topic Proposal`](docs/Topic%20Proposal):

- [Dengue Prediction Proposal SFE1](docs/Topic%20Proposal/Dengue%20Prediction%20Proposal%20SFE1.md)
- [Laptop Price Estimator (2nd Hand)](docs/Topic%20Proposal/Laptop%20Price%20Estimator%20%282nd%20Hand%29.md)
- [Physique Check](docs/Topic%20Proposal/physique%20check.md)