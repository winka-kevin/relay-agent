# Runbook: [Operation Name]

## Overview
Brief description of the operation and when it's performed.

## Prerequisites
- Required access or permissions
- Dependencies (services, tools)
- Pre-flight checks

## Step-by-Step Instructions

### 1. [First Step]
```bash
command or code here
```
Expected output: ...

### 2. [Second Step]
Description of what happens...

### 3. [Verification]
How to verify the operation succeeded

## Rollback Procedure
If something goes wrong, how to revert the changes:
1. Step 1
2. Step 2

## Troubleshooting

### Issue: [Common Problem]
**Symptom:** What you might see
**Solution:** How to fix it

## References
- Relevant ADRs
- External documentation
- Related runbooks

---

## Example: Deploy to Production

### Prerequisites
- Access to production credentials
- Deployment branch pushed to origin
- Tests passing in CI

### Instructions
1. Verify CI pipeline passed
2. Create release tag: `git tag v1.2.3`
3. Push tag: `git push origin v1.2.3`
4. Monitor deployment in production dashboard

### Verification
- Check service health endpoint
- Verify key metrics
- Test critical user flows

### Rollback
Revert to previous tag and redeploy
