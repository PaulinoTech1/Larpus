# Windows to Ubuntu migration

Treat native Ubuntu as a new deployment target. The existing station uses a dedicated WSL2 distribution and rootless Podman. Review [the architecture](ARCHITECTURE.md) and [the release workflow](UPDATES.md) before porting host paths, mounts, credentials, or service startup.

## Before replacing Windows

1. Record the Git revision, active frozen release, runtime image and model versions, and storage locations. Preserve both the Git history and the working tree. GitHub restores the published source only.
2. Keep the checkout, release state, private knowledge, credentials, and WSL export in protected storage. Store a copy on a physical disk excluded from installation or on separate backup media. Confirm the disk by hardware identity in the installer. Keep credentials and owner data out of GitHub.
3. Verify the Git bundle by restoring refs in a scratch repository. Verify the WSL archive by reading it and rehearsing a restore in an isolated environment. An export taken while the distro is running needs application-level consistency checks before it can serve as a recovery point.
4. Identify any additional container volumes, Windows-host directories, and mounted datasets. A WSL export may omit data on external mounts. Preserve that data independently and keep the Windows installation until the restore checks pass.

## Restore and validate on Ubuntu

1. Clone the repository and restore local Git refs and working changes separately. Compare the saved working tree against its original base before reconciling it with newer GitHub commits.
2. Rebuild the Python and Node environments on Ubuntu. Review the scripts under deploy/windows-home for Windows drive mounts and WSL-specific startup assumptions. Rebuild the Podman deployment with equivalent service identities, private networking, and read-only mounts where required.
3. Restore model and voice assets, private knowledge, release state, and credentials with their intended ownership and permissions. Verify GPU support and test offline inference, voice, retrieval, and gateway authorization in an isolated candidate.
4. Prepare a frozen candidate only after the native host dependencies work. Check readiness, compare representative responses and service behavior, and rehearse rollback before authorizing activation. Retain the Windows recovery copies until the Ubuntu station passes those checks.

## Hermes integration

LARPUS runs as part of Hermes in the current setup. Include the Hermes profiles, connector code, and integration configuration in the private migration inventory. Record which profile is used and how it reaches the LARPUS backend. Treat account credentials and private workspace data as separate restore inputs.

On native Ubuntu 26.04, restore the integration with its existing access restrictions. Validate profile selection, a request through Hermes to LARPUS, and the expected behavior when the backend is unavailable before switching over.
