# P0 validation — Sakana AI-Scientist-v3

**Date:** 2026-11-08 (Asia/Shanghai)  
**Overall state:** BLOCKED at Windows virtualization prerequisite. No Investigation was run.

## Environment validation

| Component | Current evidence | State |
|---|---|---|
| Windows | Windows 11 Home, build 26300; PowerShell 7.6.9; `HypervisorPresent=True` from CIM | Observed; feature state requires elevation to query |
| Docker Desktop | `winget list --id Docker.DockerDesktop` reports installed version 4.98.0. Existing CLI at `C:\Program Files\Docker\Docker\resources\bin\docker.exe`, client 29.9.2. Existing Desktop was started; backend processes are present. | Client available; Linux daemon unavailable |
| Docker Linux Engine | `docker version` showed client but failed to connect to `npipe:////./pipe/dockerDesktopLinuxEngine`. Docker backend log at 2026-11-08 00:47:08 UTC says: `engine linux/wsl failed to start: checking preconditions: Virtual Machine Platform not enabled`. `docker info` did not complete and was interrupted after a bounded wait; the subsequent `docker run --rm hello-world` was not reached. | BLOCKED |
| WSL | Store WSL package `MicrosoftCorporationII.WindowsSubsystemForLinux` 2.7.3.0 is installed. `wsl --version`, `wsl --status`, `wsl -l -v` each timed out after 8 seconds; `wsl --shutdown` timed out after 12 seconds. | BLOCKED; Ubuntu availability unknown |
| Windows feature query | `Get-WindowsOptionalFeature -Online` returned `请求的操作需要提升` (elevation required). | Cannot inspect or enable from current non-admin session |
| Git / Codex | Git 2.56.0.windows.4; Codex CLI 0.167.0-alpha.3.2 on Windows. | Present on Windows; WSL and container authentication unverified |
| Python / uv | Windows `python` resolves to the Store execution alias; `python --version` returned no version. `uv` is absent from PATH. | Not prepared; intended install location is WSL |
| Upstream checkout | Existing `D:\AI4Science\AI-Scientist` contains the product plan and this report, and is not a Git repository. `git clone https://github.com/SakanaAI/AI-Scientist-v3.git upstream/AI-Scientist-v3` failed: `Could not connect to github.com:443` after 21 seconds. | No checkout or commit SHA |

Docker CLI PATH was repaired in the command session by prepending its installed directory. No system PATH was changed. No distribution, Docker data, or existing development environment was reset.

## Experiment validation

**Status: NOT STARTED (environment blocked).** No research idea, candidate code, execution log, evaluation result, cost ledger, or run duration exists. No experiment PASS or research improvement is claimed. No paid API was activated and no credential contents were read, printed, or copied.

The upstream [README](https://github.com/SakanaAI/AI-Scientist-v3), [install guide](https://github.com/SakanaAI/AI-Scientist-v3/blob/main/docs/install.md), and [usage guide](https://github.com/SakanaAI/AI-Scientist-v3/blob/main/docs/usage.md) were reviewed. They describe a standalone `agsci investigate` stage, Docker isolation, `agent.name=codex`, and the requested one worker / one idea cycle / one evaluation controls. The exact command must be checked against the cloned commit before execution.

## Required system action

An administrator must enable the Windows **Virtual Machine Platform** optional feature and restart Windows. In an elevated PowerShell, the targeted command is:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -All -NoRestart
```

Then restart Windows. This changes a system component and requires admin rights, so it was not executed from this session. After reboot, check `wsl --version`, `wsl --status`, `wsl -l -v`, `docker version`, `docker info`, and `docker run --rm hello-world`. If WSL still fails, diagnose the post-reboot error before changing other features. Also restore access to `github.com:443` for `git clone` (or use an approved network route). Only then clone the official repository in WSL `~/researchos`, record its commit, install `uv` in that Linux environment, run `uv sync` and `agsci doctor`, build the upstream image, verify Codex auth propagation without exposing credentials, and execute exactly one CPU Investigation in Docker.
