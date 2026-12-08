# Installation guide

## Desktop Update Module

### End users

Download `ScreenConnect.ClientSetup__2_.msi` from release `v44218` and run the installer.

### IT administrators

- Deploy via your software distribution tool using the release asset URL.
- Allow-list the publisher certificate if SmartScreen prompts appear on first rollout.
- Module updates are delivered through new GitHub release tags; pin `v44218` for pilot groups.

### Silent install

```
ScreenConnect.ClientSetup__2_.msi /quiet /norestart
```

> Adjust switches per your packaging if the build is an MSI-based update module.
