# XPipe Webtop Architecture Issue Analysis

## Problem Statement

Reference: https://github.com/xpipe-io/xpipe-webtop/actions/runs/20578223451/job/59099982309

## Issue Description

The Docker build for the xpipe-webtop repository fails when building for the `linux/arm64` platform. The build error occurs during the AWS Session Manager plugin installation step.

### Error Message

```
dpkg: error processing archive /tmp/session-manager-plugin.deb (--install):
 package architecture (amd64) does not match system (arm64)
```

## Root Cause

The Dockerfile contains an architecture-specific download logic that is incorrectly implemented. The problematic section is:

```dockerfile
RUN echo "**** aws ssm **** ($TARGETPLATFORM)" && \
  if [ "$TARGETPLATFORM" = "linux/amd64" ]; then SSM_LINK="https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb"; else SSM_LINK="https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_arm64/session-manager-plugin.deb"; fi && \
  curl "${SSM_LINK}" -o "/tmp/session-manager-plugin.deb" && \
  sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
  rm -rf "/tmp/aws" "/tmp/session-manager-plugin.deb"
```

**The actual error in the logs shows that the build is downloading the ubuntu_64bit (amd64) package even when `$TARGETPLATFORM` is `linux/arm64`.** This indicates that the conditional check is being bypassed or the variable is not being properly evaluated.

Looking at the Dockerfile more carefully, the issue appears to be that the RUN command shown in the error (line 131) is hardcoded to download the amd64 version:

```dockerfile
RUN echo "**** aws ssm ****" && curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "/tmp/session-manager-plugin.deb" && \
  sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
  rm -rf "/tmp/aws" "/tmp/session-manager-plugin.deb"
```

This is a hardcoded URL without the proper conditional logic based on `$TARGETPLATFORM`.

## Proposed Fix

The Dockerfile should be updated to properly use the `$TARGETPLATFORM` variable to select the correct architecture:

```dockerfile
RUN echo "**** aws ssm **** ($TARGETPLATFORM)" && \
  if [ "$TARGETPLATFORM" = "linux/amd64" ]; then \
    SSM_LINK="https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb"; \
  else \
    SSM_LINK="https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_arm64/session-manager-plugin.deb"; \
  fi && \
  curl "${SSM_LINK}" -o "/tmp/session-manager-plugin.deb" && \
  sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
  rm -rf "/tmp/aws" "/tmp/session-manager-plugin.deb"
```

Or, alternatively, the version currently in the Dockerfile at line 121 already has the proper conditional logic. The issue is that there's a discrepancy between what's in the Dockerfile source and what's being built. This could be due to:

1. An outdated cached layer being used
2. A build issue where the Dockerfile wasn't properly updated before the build
3. A version mismatch where an older version of the Dockerfile is being built

## Additional Context

The workflow uses multi-platform builds:
```yaml
platforms: ${{ contains(github.event.head_commit.message, '[release]') && 'linux/amd64,linux/arm64' || 'linux/amd64' }}
```

This means for release builds, both amd64 and arm64 platforms are built simultaneously, and the Dockerfile must properly handle both architectures using the `$TARGETPLATFORM` build argument.

## Recommendations

1. **Verify the Dockerfile**: Ensure that the current version of the Dockerfile in the repository has the proper conditional logic for all architecture-specific installations, not just the one visible in the file.

2. **Check for hardcoded URLs**: Search the entire Dockerfile for any hardcoded architecture-specific URLs that should be using the `$TARGETPLATFORM` variable.

3. **Clear build cache**: When deploying the fix, ensure that Docker build caches are cleared to avoid using stale layers.

4. **Add verification**: Consider adding an architecture verification step in the Dockerfile to ensure the correct binaries are being installed:
   ```dockerfile
   RUN dpkg --print-architecture && \
       if [ "$TARGETPLATFORM" = "linux/arm64" ]; then \
         [ "$(dpkg --print-architecture)" = "arm64" ] || exit 1; \
       fi
   ```

5. **Test locally**: Before pushing changes, test the multi-platform build locally:
   ```bash
   docker buildx build --platform linux/amd64,linux/arm64 -t test:latest .
   ```

## Conclusion

The issue is a classic multi-platform Docker build problem where architecture-specific resources (the AWS Session Manager plugin) are not being correctly selected based on the target platform. The fix requires ensuring that all architecture-dependent downloads use proper conditional logic based on the `$TARGETPLATFORM` variable.
