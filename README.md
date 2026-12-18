# Team MVC Repository

> Software Engineering 1

This repository holds Team MVC's work for Software Engineering 1: topic proposals, lab work, and project files.

## Team

| Member | Role | Branch |
| --- | --- | --- |
| Vince Rico | Project manager, Developer | `rico-dev` |
| Christopher Urbina | Lead Developer | `urbina-dev` |
| Josiah Makie Arejola | Developer, Design | `arejola-dev` |

## Repository layout

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── README.md
│   └── topic_bank_submission/
│       ├── main.tex
│       ├── topic_bank_submission.pdf
│       ├── arejola_sign.png
│       ├── rico_sign.png
│       └── urbina_sign.png
├── Topic Proposal/
│   ├── dengue-prediction-proposal.md
│   ├── laptop-price-estimator-proposal.md
│   └── physique check.md
└── labs/
    ├── lab01/
    │   └── README.md
    ├── lab02/
    │   ├── lab02.ipynb
    │   └── REPORT.md
    └── lab03/
        ├── lab03-1.ipynb
        ├── resnet18_finetuned.pt
        └── TOPIC_BANK.md
```

## How we work

- **Branches:** each member works only on their own branch (`rico-dev`, `urbina-dev`, `arejola-dev`). `main` is protected.
- **Pull requests:** every change goes through a Pull Request into `main`. Vince reviews and merges.
- **Commits:** short, clear messages, for example `Add topic proposal draft`.
- **Syncing:** before starting new work, run `git checkout main`, `git pull`, `git checkout your-branch`, then `git merge main`.

## Docs

Project documents are in [`docs`](docs).

Topic bank submission (LaTeX source, signed PDF, and signatures): [`docs/topic_bank_submission`](docs/topic_bank_submission)

## Topic proposals

Our proposals are in [`Topic Proposal`](Topic%20Proposal):

- [Dengue Prediction Proposal](Topic%20Proposal/dengue-prediction-proposal.md)
- [Laptop Price Estimator (2nd Hand)](Topic%20Proposal/laptop-price-estimator-proposal.md)
- [Physique Check](Topic%20Proposal/physique%20check.md)

## Labs

- [Lab 01](labs/lab01/README.md)
- [Lab 02](labs/lab02) (notebook and report)
- [Lab 03](labs/lab03) (notebook, fine-tuned model, and topic bank)