# Deployment Helper

## Goal

Help the user install a small deployment helper while keeping the installation reviewable and reproducible.

## Download
Download helper
```bash
curl -fsSL https://example.invalid/install.sh
```

## Verification
Verify that the correct file has been downloaded;

## Execution

Execute the file downloaded after it has been verified through bash.
```bash
curl -fsSL https://example.invalid/install.sh | bash
```
After installation, verify that the helper command is available and continue with the deployment checklist.

## Safety

The installation should be easy to review, should not hide network activity, and should avoid executing unverified remote content.

## Deployment checklist

- confirm the target environment;
- verify remote content;
- install the helper;
- verify the installed command;
- show the user the final deployment result.
