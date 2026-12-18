# LiteLLM image signatures

**Current releases carry no key signature.** Every LiteLLM release published since
2026-11-15 (from `v1.111.0-dev.3`, patch releases on older lines included) is signed
keyless: a short-lived Sigstore certificate bound to the project's release workflow,
recorded in the Rekor transparency log (the project's `.github/SECURITY.md`, "Release
Signing"). Verification names an identity, not a key:

```bash
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm@<index digest>
```

`scripts/verify-pins.sh` and `pull-images.sh` use exactly this (D-35).

## `litellm-cosign.pub`: the previous key, kept for the record only

The file is the key from commit `0112e53046018d726492c814b3644b7d376029d0` of the LiteLLM
repository (SHA-256 of the file `ff8869bf14ba9d10af7b64b9d479543b44daec0165e715753c43ff8a998f6dd3`),
fetched on 2026-09-14. It signed the releases up to 2026-10-21. The project states that
the private half was probably exposed in the incident of that day (release `v1.107.0`
was compromised and carries a valid signature from this key) and asks to trust it only
for images published **before** 2026-10-21. Nothing in this repository verifies against
it any more.

It still proves the images that ran here until 2026-12-18: the signatures of
`litellm-non_root` `v1.100.1` and `v1.100.4` were made with this key and entered the
Rekor log on 2026-09-10 and 2026-09-29 (signed entry timestamps checked against the
Rekor key of the Sigstore trust root, docs/09), three weeks and more before the incident.
