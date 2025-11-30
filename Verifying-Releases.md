# Verifying StormtrooperX Releases

StormtrooperX uses GitHub's build provenance attestation to provide cryptographic proof that releases are authentic and built from the official repository.

## What is Build Provenance?

Build provenance attestations provide:
- **Authenticity**: Cryptographic proof the artifact was built by GitHub Actions from our repository
- **Integrity**: Verification that the artifact hasn't been tampered with
- **Transparency**: Details about when, where, and how the artifact was built
- **Supply Chain Security**: Protection against malicious artifacts claiming to be official releases

## Verifying a Release

### Prerequisites

Install the GitHub CLI (`gh`):
- **macOS**: `brew install gh`
- **Linux**: See [GitHub CLI installation](https://github.com/cli/cli#installation)
- **Windows**: Download from [GitHub CLI releases](https://github.com/cli/cli/releases)

### Verification Steps

1. **Download the JAR file** from a release:
   ```bash
   wget https://github.com/GooberCraft/StormtrooperX/releases/download/v1.6.0/StormtrooperX-1.6.0.jar
   ```

2. **Verify the attestation**:
   ```bash
   gh attestation verify StormtrooperX-1.6.0.jar --repo GooberCraft/StormtrooperX
   ```

3. **Successful verification** will show:
   ```
   ✓ Verification succeeded!

   sha256:abc123... was attested by:
   REPO                          PREDICATE_TYPE                  WORKFLOW
   GooberCraft/StormtrooperX    https://slsa.dev/provenance/v1  .github/workflows/release.yml@refs/tags/v1.6.0
   ```

### What Gets Verified?

The attestation verifies:
- ✅ The artifact was built in the official GooberCraft/StormtrooperX repository
- ✅ The build was triggered by a release tag (e.g., `v1.6.0`)
- ✅ The artifact was built using the official `release.yml` workflow
- ✅ The artifact hash matches the build output
- ✅ The artifact hasn't been modified since it was built

### Verification Failures

If verification fails, you'll see an error message. Common reasons:
- ❌ **Artifact not found**: Wrong file name or version
- ❌ **No attestation**: File wasn't built with attestation (pre-1.6.1 releases)
- ❌ **Signature mismatch**: File has been modified or corrupted
- ❌ **Wrong repository**: Artifact wasn't built from the official repository

**If verification fails, DO NOT use the artifact!** Download from the official [releases page](https://github.com/GooberCraft/StormtrooperX/releases).

## Advanced Verification

### Inspect Attestation Details

View detailed provenance information:
```bash
gh attestation verify StormtrooperX-1.6.0.jar --repo GooberCraft/StormtrooperX --format json | jq
```

This shows:
- Exact commit SHA that built the artifact
- Build timestamp
- GitHub Actions runner environment
- Complete build workflow details
- SLSA provenance metadata

### Verify Without GitHub CLI

1. **Download the attestation bundle**:
   ```bash
   gh attestation download StormtrooperX-1.6.0.jar --repo GooberCraft/StormtrooperX
   ```

2. **Use Sigstore's cosign** (advanced):
   ```bash
   cosign verify-blob StormtrooperX-1.6.0.jar \
     --bundle StormtrooperX-1.6.0.jar.sigstore.json \
     --certificate-identity-regexp="^https://github.com/GooberCraft/StormtrooperX" \
     --certificate-oidc-issuer="https://token.actions.githubusercontent.com"
   ```

## Automated Verification

### CI/CD Integration

Verify artifacts in your deployment pipeline:
```bash
#!/bin/bash
set -e

VERSION="1.6.0"
JAR="StormtrooperX-${VERSION}.jar"

# Download
wget "https://github.com/GooberCraft/StormtrooperX/releases/download/v${VERSION}/${JAR}"

# Verify
gh attestation verify "${JAR}" --repo GooberCraft/StormtrooperX

# Deploy only if verification succeeds
cp "${JAR}" /path/to/server/plugins/
```

### Docker/Kubernetes

```dockerfile
FROM eclipse-temurin:11-jre

# Install GitHub CLI
RUN apt-get update && apt-get install -y gh

# Copy verification script
COPY verify-and-install.sh /usr/local/bin/

# Verify and install plugin
RUN verify-and-install.sh
```

## Security Best Practices

1. **Always verify** artifacts downloaded from third-party mirrors or CDNs
2. **Automate verification** in your deployment scripts
3. **Pin versions** in production environments
4. **Check signatures** even for updates
5. **Report suspicious artifacts** to our [security team](https://github.com/GooberCraft/StormtrooperX/security)

## Frequently Asked Questions

### Q: Which releases have attestations?
**A**: All releases starting from v1.6.1 include build provenance attestations. Earlier releases do not have attestations.

### Q: Can I verify older releases?
**A**: Releases before v1.6.1 were built before attestations were implemented and cannot be verified using this method. We recommend upgrading to the latest version.

### Q: What if I can't install the GitHub CLI?
**A**: You can view attestations on the GitHub web interface:
1. Go to the [releases page](https://github.com/GooberCraft/StormtrooperX/releases)
2. Click on a release version (v1.6.1 or later)
3. Look for the attestation badge near the download link
4. Click it to view provenance details

### Q: Are attestations required?
**A**: No, but they're highly recommended for production environments and security-conscious users. Attestations provide strong guarantees about artifact authenticity.

### Q: What is SLSA?
**A**: [SLSA](https://slsa.dev) (Supply-chain Levels for Software Artifacts) is a security framework for ensuring the integrity of software artifacts. Our attestations use SLSA provenance format.

## Learn More

- [GitHub Artifact Attestations Documentation](https://docs.github.com/en/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds)
- [SLSA Framework](https://slsa.dev)
- [Sigstore Project](https://www.sigstore.dev)
- [Supply Chain Security Best Practices](https://github.com/ossf/wg-best-practices-os-developers)

## Reporting Issues

If you encounter issues with attestation verification:
1. Check you're using the latest version of GitHub CLI
2. Verify you have network access to GitHub
3. Try downloading the artifact again
4. [Open an issue](https://github.com/GooberCraft/StormtrooperX/issues) with verification output

For security concerns, please use our [security policy](https://github.com/GooberCraft/StormtrooperX/security/policy).
