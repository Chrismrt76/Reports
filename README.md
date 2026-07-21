# Lab Security Reports

This directory contains professional security assessment reports from authorized training labs and deliberately vulnerable course environments. Each report documents its scope, authorization, methodology, evidence, impact, and remediation recommendations.

## Available Reports

| Lab | Assessment | Findings | Report |
|---|---|---:|---|
| Hack Smarter Labs | Web Application Security Assessment | 11 | [View report](Hack-Smarter-Labs/README.md) |

## Testing References

| Reference | Description |
|---|---|
| [Reverse and Bind Shell Cheat Sheet](Shell-Cheat-Sheet/README.md) | Lab-only shell examples organized by file type, with setup, cleanup, and defensive notes |

## Repository Structure

Each lab is kept in its own directory:

```text
Reports/
├── README.md
├── Hack-Smarter-Labs/
│   ├── README.md
│   └── assets/
└── Shell-Cheat-Sheet/
    └── README.md
```

Future lab reports can be added as sibling directories and listed in the table above.

> All assessments in this collection must be limited to systems explicitly authorized for testing. Lab credentials, session tokens, and other sensitive material must not be published.
