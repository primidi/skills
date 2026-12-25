# Home Repo Reference (3/4): Thin Harness Adapters & Cross-Platform Installers

Load this file only for the **Full Harness** tier. Adapters contain **zero business logic** — they only translate each harness's stdin/stdout schema into `core/` calls (see [full-core.md](full-core.md) and [SKILL.md](../SKILL.md)).

---

## 1. Antigravity Adapter (`adapters/antigravity/`)

#### File: `adapters/antigravity/plugin.json`

```json
{
  "name": "<HOME_REPO_NAME>",
  "description": "Thin Antigravity adapter for the vendor-neutral dual-mode Home Repo harness"
}
```

#### File: `adapters/antigravity/hooks.json`

```json
{
  "agent-home-session-context": {
    "SessionStart": [
      {
        "type": "command",
        "command": "node ./hooks/session-start.ts",
        "timeout": 10
      }
    ]
  },
  "agent-home-audit-guard": {
    "PreToolUse": [
      {
        "matcher": "write_file|edit_file|run_command",
        "hooks": [
          {
            "type": "command",
            "command": "node ./hooks/pre-tool-audit.ts",
            "timeout": 10
          }
        ]
      }
    ]
  },
  "agent-home-stop-verify": {
    "Stop": [
      {
        "type": "command",
        "command": "node ./hooks/stop-verify.ts",
        "timeout": 120
      }
    ]
  }
}
```

#### File: `adapters/antigravity/hooks/hook-io.ts`

```ts
import { readFileSync } from 'node:fs';

export function readStdin(): string {
  try {
    return readFileSync(0, 'utf8').trim();
  } catch {
    return '';
  }
}

export function writeJson(payload: Record<string, unknown>): void {
  process.stdout.write(JSON.stringify(payload) + '\n');
}
```

#### File: `adapters/antigravity/hooks/session-start.ts`

```ts
import { buildSessionContext } from '../../../core/load-context.ts';
import { readStdin, writeJson } from './hook-io.ts';

interface SessionStartInput {
  conversationId?: string;
  workspacePaths?: string[];
  cwd?: string;
}

function main(): void {
  const raw = readStdin();
  if (!raw) {
    writeJson({});
    return;
  }

  let input: SessionStartInput;
  try {
    input = JSON.parse(raw) as SessionStartInput;
  } catch {
    writeJson({});
    return;
  }

  const cwd = input.cwd || input.workspacePaths?.[0] || '';
  if (!cwd) {
    writeJson({});
    return;
  }

  const ctx = buildSessionContext(cwd);
  if (!ctx.shouldInject || !ctx.message) {
    writeJson({});
    return;
  }

  writeJson({
    injectSteps: [
      {
        systemMessage: {
          systemMessage: ctx.message,
        },
      },
    ],
  });
}

main();
```

#### File: `adapters/antigravity/hooks/pre-tool-audit.ts`

```ts
import { checkFileWrite, checkShellCommand } from '../../../core/audit-check.ts';
import { readStdin, writeJson } from './hook-io.ts';

interface PreToolUseInput {
  toolCall?: {
    id?: string;
    name?: string;
    args?: Record<string, unknown>;
  };
  workspacePaths?: string[];
  cwd?: string;
}

function pickString(obj: Record<string, unknown> | undefined, keys: string[]): string {
  if (!obj) return '';
  for (const k of keys) {
    const val = obj[k];
    if (typeof val === 'string' && val.length > 0) return val;
  }
  return '';
}

function main(): void {
  const raw = readStdin();
  if (!raw) {
    writeJson({ decision: 'allow' });
    return;
  }

  let input: PreToolUseInput;
  try {
    input = JSON.parse(raw) as PreToolUseInput;
  } catch {
    writeJson({ decision: 'allow' });
    return;
  }

  const cwd = input.cwd || input.workspacePaths?.[0] || '';
  const toolName = (input.toolCall?.name ?? '').toLowerCase();
  const args = input.toolCall?.args;

  if (!cwd || !toolName) {
    writeJson({ decision: 'allow' });
    return;
  }

  if (toolName === 'write_file' || toolName === 'edit_file') {
    const targetPath = pickString(args, ['Path', 'path', 'TargetFile', 'file_path']);
    if (!targetPath) {
      writeJson({ decision: 'allow' });
      return;
    }
    const result = checkFileWrite(cwd, targetPath);
    if (!result.allowed) {
      writeJson({ decision: 'deny', reason: result.reason });
      return;
    }
  } else if (toolName === 'run_command') {
    const cmdLine = pickString(args, ['CommandLine', 'commandLine', 'command']);
    if (cmdLine) {
      const result = checkShellCommand(cwd, cmdLine);
      if (!result.allowed) {
        writeJson({ decision: 'deny', reason: result.reason });
        return;
      }
    }
  }

  writeJson({ decision: 'allow' });
}

main();
```

#### File: `adapters/antigravity/hooks/stop-verify.ts`

```ts
import { existsSync, mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { resolvePolicy } from '../../../core/resolve-policy.ts';
import { runVerification } from '../../../core/verify-runner.ts';
import { readStdin, writeJson } from './hook-io.ts';

interface StopInput {
  terminationReason?: string;
  continuationActive?: boolean;
  conversationId?: string;
  artifactDirectoryPath?: string;
  workspacePaths?: string[];
  cwd?: string;
}

interface RetryStateFile {
  [conversationId: string]: { retries: number };
}

function getStatePath(artifactDirectoryPath?: string): string {
  const baseDir = artifactDirectoryPath
    ? path.join(artifactDirectoryPath, 'scratch')
    : path.join(os.tmpdir(), 'agent-home-hook-state');
  mkdirSync(baseDir, { recursive: true });
  return path.join(baseDir, '.verify_state.json');
}

function loadState(statePath: string): RetryStateFile {
  if (!existsSync(statePath)) return {};
  try {
    return JSON.parse(readFileSync(statePath, 'utf8')) as RetryStateFile;
  } catch {
    return {};
  }
}

function saveState(statePath: string, state: RetryStateFile): void {
  try {
    writeFileSync(statePath, JSON.stringify(state, null, 2), 'utf8');
  } catch {
    // Non-fatal
  }
}

function main(): void {
  const raw = readStdin();
  if (!raw) {
    writeJson({});
    return;
  }

  let input: StopInput;
  try {
    input = JSON.parse(raw) as StopInput;
  } catch {
    writeJson({});
    return;
  }

  if (input.terminationReason && input.terminationReason !== 'NO_TOOL_CALL') {
    writeJson({});
    return;
  }

  const cwd = input.cwd || input.workspacePaths?.[0] || '';
  if (!cwd) {
    writeJson({});
    return;
  }

  const policy = resolvePolicy(cwd);
  const convId = input.conversationId || 'default';
  const statePath = getStatePath(input.artifactDirectoryPath);
  const state = loadState(statePath);

  let retries = input.continuationActive ? (state[convId]?.retries ?? 0) : 0;
  if (retries >= policy.maxVerifyRetries) {
    state[convId] = { retries: 0 };
    saveState(statePath, state);
    writeJson({});
    return;
  }

  const result = runVerification(cwd);
  if (result.status === 'fail') {
    retries += 1;
    state[convId] = { retries };
    saveState(statePath, state);

    const reason = [
      `Home Repo verification gate failed (attempt ${retries}/${policy.maxVerifyRetries}).`,
      result.summary,
      '',
      result.output,
      '',
      'Fix the errors above and verify cleanly before finishing.',
    ].join('\n');

    writeJson({ decision: 'continue', reason });
    return;
  }

  state[convId] = { retries: 0 };
  saveState(statePath, state);
  writeJson({});
}

main();
```

---

## 2. Claude Code Adapter (`adapters/claude-code/`)

#### File: `adapters/claude-code/settings.hooks.json`

Merge the `hooks` block below into `~/.claude/settings.json` (or let `adapters/install.ps1` / `adapters/install.sh` reference your resolved `<HOME_REPO>` path). Claude Code executes hooks in a POSIX shell (Git Bash on Windows); if invoking from `cmd.exe` or PowerShell, substitute `%AGENT_HOME_ROOT%` or `$env:AGENT_HOME_ROOT`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"$AGENT_HOME_ROOT/adapters/claude-code/hooks/session-start.ts\"",
            "timeout": 10
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node \"$AGENT_HOME_ROOT/adapters/claude-code/hooks/pre-tool-audit.ts\"",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"$AGENT_HOME_ROOT/adapters/claude-code/hooks/stop-verify.ts\"",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

#### File: `adapters/claude-code/hooks/hook-io.ts`

```ts
import { readFileSync } from 'node:fs';

export function readStdin(): string {
  try {
    return readFileSync(0, 'utf8').trim();
  } catch {
    return '';
  }
}

export function writeJson(payload: Record<string, unknown>): void {
  process.stdout.write(JSON.stringify(payload) + '\n');
}
```

#### File: `adapters/claude-code/hooks/session-start.ts`

```ts
import { buildSessionContext } from '../../../core/load-context.ts';
import { readStdin, writeJson } from './hook-io.ts';

interface ClaudeSessionStartInput {
  session_id?: string;
  cwd?: string;
}

function main(): void {
  const raw = readStdin();
  if (!raw) {
    writeJson({});
    return;
  }

  let input: ClaudeSessionStartInput;
  try {
    input = JSON.parse(raw) as ClaudeSessionStartInput;
  } catch {
    writeJson({});
    return;
  }

  const cwd = input.cwd || process.cwd();
  const ctx = buildSessionContext(cwd);
  if (!ctx.shouldInject || !ctx.message) {
    writeJson({});
    return;
  }

  writeJson({
    hookSpecificOutput: {
      hookEventName: 'SessionStart',
      additionalContext: ctx.message,
    },
  });
}

main();
```

#### File: `adapters/claude-code/hooks/pre-tool-audit.ts`

```ts
import { checkFileWrite, checkShellCommand } from '../../../core/audit-check.ts';
import { readStdin, writeJson } from './hook-io.ts';

interface ClaudePreToolUseInput {
  cwd?: string;
  tool_name?: string;
  tool_input?: Record<string, unknown>;
}

function pickString(obj: Record<string, unknown> | undefined, keys: string[]): string {
  if (!obj) return '';
  for (const k of keys) {
    const val = obj[k];
    if (typeof val === 'string' && val.length > 0) return val;
  }
  return '';
}

function main(): void {
  const raw = readStdin();
  if (!raw) {
    writeJson({});
    return;
  }

  let input: ClaudePreToolUseInput;
  try {
    input = JSON.parse(raw) as ClaudePreToolUseInput;
  } catch {
    writeJson({});
    return;
  }

  const cwd = input.cwd || process.cwd();
  const toolName = (input.tool_name ?? '').toLowerCase();
  const toolInput = input.tool_input;

  if (!cwd || !toolName) {
    writeJson({});
    return;
  }

  if (toolName === 'write' || toolName === 'edit' || toolName === 'multiedit') {
    const targetPath = pickString(toolInput, ['file_path', 'path', 'target_file']);
    if (targetPath) {
      const result = checkFileWrite(cwd, targetPath);
      if (!result.allowed) {
        writeJson({
          hookSpecificOutput: {
            hookEventName: 'PreToolUse',
            permissionDecision: 'deny',
            permissionDecisionReason: result.reason,
          },
        });
        return;
      }
    }
  } else if (toolName === 'bash') {
    const cmdLine = pickString(toolInput, ['command', 'cmd']);
    if (cmdLine) {
      const result = checkShellCommand(cwd, cmdLine);
      if (!result.allowed) {
        writeJson({
          hookSpecificOutput: {
            hookEventName: 'PreToolUse',
            permissionDecision: 'deny',
            permissionDecisionReason: result.reason,
          },
        });
        return;
      }
    }
  }

  writeJson({});
}

main();
```

#### File: `adapters/claude-code/hooks/stop-verify.ts`

```ts
import { existsSync, mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { resolvePolicy } from '../../../core/resolve-policy.ts';
import { runVerification } from '../../../core/verify-runner.ts';
import { readStdin, writeJson } from './hook-io.ts';

interface ClaudeStopInput {
  session_id?: string;
  cwd?: string;
  stop_hook_active?: boolean;
}

interface RetryStateFile {
  [sessionId: string]: { retries: number };
}

function getStatePath(): string {
  const baseDir = path.join(os.tmpdir(), 'agent-home-claude-state');
  mkdirSync(baseDir, { recursive: true });
  return path.join(baseDir, '.verify_state.json');
}

function loadState(statePath: string): RetryStateFile {
  if (!existsSync(statePath)) return {};
  try {
    return JSON.parse(readFileSync(statePath, 'utf8')) as RetryStateFile;
  } catch {
    return {};
  }
}

function saveState(statePath: string, state: RetryStateFile): void {
  try {
    writeFileSync(statePath, JSON.stringify(state, null, 2), 'utf8');
  } catch {
    // Non-fatal
  }
}

function main(): void {
  const raw = readStdin();
  if (!raw) {
    writeJson({});
    return;
  }

  let input: ClaudeStopInput;
  try {
    input = JSON.parse(raw) as ClaudeStopInput;
  } catch {
    writeJson({});
    return;
  }

  const cwd = input.cwd || process.cwd();
  const policy = resolvePolicy(cwd);
  const sessionId = input.session_id || 'default';
  const statePath = getStatePath();
  const state = loadState(statePath);

  let retries = input.stop_hook_active ? (state[sessionId]?.retries ?? 0) : 0;
  if (retries >= policy.maxVerifyRetries) {
    state[sessionId] = { retries: 0 };
    saveState(statePath, state);
    writeJson({});
    return;
  }

  const result = runVerification(cwd);
  if (result.status === 'fail') {
    retries += 1;
    state[sessionId] = { retries };
    saveState(statePath, state);

    const reason = [
      `Home Repo verification gate failed (attempt ${retries}/${policy.maxVerifyRetries}).`,
      result.summary,
      '',
      result.output,
      '',
      'Fix the errors above and verify cleanly before finishing.',
    ].join('\n');

    writeJson({ decision: 'block', reason });
    return;
  }

  state[sessionId] = { retries: 0 };
  saveState(statePath, state);
  writeJson({});
}

main();
```

---

## 3. Manual / Other Harness Adapter Contract

Any other coding harness (Cursor, Codex, Windsurf, or manual CLI workflows) integrates by calling `core/*.ts` directly via Node 22+:

| Lifecycle Event | Core CLI Invocation | Contract |
| :--- | :--- | :--- |
| **Session Start** | `node "$AGENT_HOME_ROOT/core/load-context.ts" --cwd <repo> --json` | Read `shouldInject` & `message`; inject into system context |
| **Pre-Write Audit** | `node "$AGENT_HOME_ROOT/core/audit-check.ts" --cwd <repo> --target <path>` | Exit `0` = allow, Exit `2` = deny (`reason` in JSON stdout) |
| **Pre-Shell Audit** | `node "$AGENT_HOME_ROOT/core/audit-check.ts" --cwd <repo> --command "<cmd>"` | Exit `0` = allow, Exit `2` = deny (`reason` in JSON stdout) |
| **Stop / Pre-Commit Verify** | `node "$AGENT_HOME_ROOT/core/verify-runner.ts" --cwd <repo> --json` | Exit `0` = pass/skipped, Exit `1` = fail (`output` in JSON stdout) |
| **Isolated PR Review** | `node "$AGENT_HOME_ROOT/core/pr-prepare.ts" --cwd <repo> --pr <num>` | Creates worktree in `.worktrees/`; pass `--cleanup` when finished |

---

## 4. Cross-Platform Installers

#### File: `adapters/install.ps1`

```powershell
<#
.SYNOPSIS
  Sets the user Home Repo env var (default AGENT_HOME_ROOT) and links selected adapters (antigravity, claude-code, or all).
  Idempotent and requires no administrator privileges.
#>
param(
  [ValidateSet('antigravity', 'claude-code', 'all')]
  [string]$Adapter = 'antigravity',
  [string]$EnvVar = 'AGENT_HOME_ROOT',
  [switch]$Uninstall
)

$ErrorActionPreference = 'Stop'
$homeRoot = Split-Path -Parent $PSScriptRoot
$repoSlug = Split-Path -Leaf $homeRoot

function Ensure-Junction {
  param(
    [Parameter(Mandatory = $true)][string]$LinkPath,
    [Parameter(Mandatory = $true)][string]$TargetPath,
    [Parameter(Mandatory = $true)][string]$Label
  )
  $parentDir = Split-Path -Parent $LinkPath
  if (-not (Test-Path $parentDir)) {
    New-Item -ItemType Directory -Path $parentDir -Force | Out-Null
  }
  if (Test-Path $LinkPath) {
    $item = Get-Item -LiteralPath $LinkPath -Force
    if ($item.LinkType -eq 'Junction') {
      $currentTarget = ($item.Target | Select-Object -First 1)
      if ($currentTarget -and ($currentTarget.TrimEnd('\') -ieq $TargetPath.TrimEnd('\'))) {
        Write-Output "Already linked ($Label): $LinkPath -> $currentTarget"
        return
      }
      $item.Delete()
    } else {
      throw "Path already exists and is not a junction ($Label): $LinkPath"
    }
  }
  New-Item -ItemType Junction -Path $LinkPath -Target $TargetPath | Out-Null
  Write-Output "Linked ($Label): $LinkPath -> $TargetPath"
}

function Remove-JunctionIfPresent {
  param(
    [Parameter(Mandatory = $true)][string]$LinkPath,
    [Parameter(Mandatory = $true)][string]$Label
  )
  if (Test-Path $LinkPath) {
    $item = Get-Item -LiteralPath $LinkPath -Force
    if ($item.LinkType -ne 'Junction') {
      throw "Refusing to remove non-junction path ($Label): $LinkPath"
    }
    $item.Delete()
    Write-Output "Removed junction ($Label): $LinkPath"
  } else {
    Write-Output "Nothing to remove ($Label): $LinkPath"
  }
}

$antigravitySource = Join-Path $homeRoot 'adapters\antigravity'
$antigravityPluginLink = Join-Path (Join-Path $HOME '.gemini\config\plugins') $repoSlug
$claudeSnippet = Join-Path $homeRoot 'adapters\claude-code\settings.hooks.json'

if ($Uninstall) {
  if ($Adapter -in @('antigravity', 'all')) {
    Remove-JunctionIfPresent -LinkPath $antigravityPluginLink -Label 'Antigravity plugin'
  }
  if ($Adapter -in @('claude-code', 'all')) {
    Write-Output "Remove the Home Repo hook entries from $(Join-Path $HOME '.claude\settings.json') manually if added."
  }
  $existingEnv = [Environment]::GetEnvironmentVariable($EnvVar, 'User')
  if ($existingEnv -and ($existingEnv.TrimEnd('\') -ieq $homeRoot.TrimEnd('\'))) {
    [Environment]::SetEnvironmentVariable($EnvVar, $null, 'User')
    Write-Output "Cleared user env $EnvVar"
  }
  exit 0
}

[Environment]::SetEnvironmentVariable($EnvVar, $homeRoot, 'User')
Set-Item -Path "Env:$EnvVar" -Value $homeRoot
Write-Output "Set user env $EnvVar = $homeRoot"

if ($Adapter -in @('antigravity', 'all') -and (Test-Path $antigravitySource)) {
  Ensure-Junction -LinkPath $antigravityPluginLink -TargetPath $antigravitySource -Label 'Antigravity plugin'
}

if ($Adapter -in @('claude-code', 'all') -and (Test-Path $claudeSnippet)) {
  Write-Output "Claude Code hooks ready: merge $claudeSnippet into $(Join-Path $HOME '.claude\settings.json')"
}
```

#### File: `adapters/install.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ADAPTER="antigravity"
ENV_VAR="AGENT_HOME_ROOT"
UNINSTALL=0

while [[ $# -gt 0 ]]; do
  case "$1" in
    --adapter) ADAPTER="$2"; shift 2 ;;
    --env-var) ENV_VAR="$2"; shift 2 ;;
    --uninstall) UNINSTALL=1; shift ;;
    *) echo "Unknown option: $1" >&2; exit 1 ;;
  esac
done

case "$ADAPTER" in
  antigravity|claude-code|all) ;;
  *) echo "Invalid --adapter '$ADAPTER'. Expected: antigravity | claude-code | all" >&2; exit 1 ;;
esac

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
HOME_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
REPO_SLUG="$(basename "$HOME_ROOT")"
AG_SOURCE="$HOME_ROOT/adapters/antigravity"
AG_LINK="$HOME/.gemini/config/plugins/$REPO_SLUG"
CLAUDE_SNIPPET="$HOME_ROOT/adapters/claude-code/settings.hooks.json"

if [[ "$UNINSTALL" -eq 1 ]]; then
  if [[ "$ADAPTER" == "antigravity" || "$ADAPTER" == "all" ]]; then
    if [[ -L "$AG_LINK" ]]; then
      rm "$AG_LINK"
      echo "Removed symlink (Antigravity plugin): $AG_LINK"
    fi
  fi
  if [[ "$ADAPTER" == "claude-code" || "$ADAPTER" == "all" ]]; then
    echo "Remove Home Repo hook entries from $HOME/.claude/settings.json if added."
  fi
  echo "Remove 'export $ENV_VAR=...' from your shell profile (~/.zshrc or ~/.bashrc) if added."
  exit 0
fi

if [[ "$ADAPTER" == "antigravity" || "$ADAPTER" == "all" ]] && [[ -d "$AG_SOURCE" ]]; then
  mkdir -p "$(dirname "$AG_LINK")"
  ln -sfn "$AG_SOURCE" "$AG_LINK"
  echo "Linked (Antigravity plugin): $AG_LINK -> $AG_SOURCE"
fi

if [[ "$ADAPTER" == "claude-code" || "$ADAPTER" == "all" ]] && [[ -f "$CLAUDE_SNIPPET" ]]; then
  echo "Claude Code hooks ready: merge $CLAUDE_SNIPPET into $HOME/.claude/settings.json"
fi

EXPORT_LINE="export ${ENV_VAR}=\"${HOME_ROOT}\""
echo "Add to your shell profile (~/.zshrc or ~/.bashrc):"
echo "  $EXPORT_LINE"
```
