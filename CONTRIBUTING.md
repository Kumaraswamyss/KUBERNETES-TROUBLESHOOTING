# Contributing

Thank you for helping improve this Kubernetes troubleshooting reference.

## File format

Create or update one Markdown file per issue. Keep the following structure:

```markdown
# N. Error: Error name

## What it means
Explain the symptom and what it indicates.

## Troubleshooting
- Investigation step 1
- Investigation step 2
- Investigation step 3

## Example commands
```bash
kubectl ...
```

## Important notes / practical add-ons
- Mention version-specific behavior, production risks, or verification steps.
```

## Contribution guidelines

- Prefer diagnostic commands before commands that change cluster state.
- Explain destructive or disruptive commands and include safer alternatives.
- Identify Kubernetes-version-specific behavior.
- Never include real credentials, tokens, kubeconfig contents, private IPs, or organization secrets.
- Keep examples generic and replace environment-specific values with placeholders.
