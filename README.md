# ApexCode

A Windows desktop build based on the MIT-licensed [OpenCode](https://github.com/anomalyco/opencode) project.

## Windows build

Pushing the build workflow starts a Windows x64 build. When it succeeds, the workflow publishes `ApexCode.exe` as a GitHub Release asset. The executable is a renamed build of the upstream OpenCode desktop application; upstream product branding inside the interface may still say OpenCode in this first build.

## Upstream

- Source: https://github.com/anomalyco/opencode
- License: MIT (see the upstream repository for license and notices)

This repository contains the build automation and project notes; the upstream source is fetched by the Windows build workflow.
