# Home Repo Reference (2/4): Full Harness Root, Rules & Vendor-Neutral Core

Load this file only for the **Full Harness** tier (extends [lite.md](lite.md), replacing `.gitignore` and `README.md` with the Full Harness versions below). Every TypeScript file runs directly on Node 22.6+ (`--noEmit`, `erasableSyntaxOnly: true`) with zero build step and zero adapter imports. See [SKILL.md](../SKILL.md) for workflow steps.

---

## 1. Full Harness Root & Dogfooded `ast-grep` Rules

### File: `.gitignore` *(Full Harness)*

```gitignore
node_modules/
.worktrees/
*.log
.DS_Store
repos/*
!repos/.gitkeep
repos.local.json
adapters/antigravity/skills
```

### File: `README.md` *(Full Harness)*

````markdown
# <HOME_REPO_NAME>

Vendor-neutral, auditor-safe engineering harness (Full Harness tier) with externalized `ast-grep` rules, cross-platform hook adapters, and mechanical verification gates.

> See [VISION.md](./VISION.md) for invariants and [BACKLOG.md](./BACKLOG.md) for the evidence-gated deferred queue.

## Structure

- `VISION.md` / `WORKSPACE.md` / `BACKLOG.md` — Charter, shared defaults, and friction queue.
- `repos.local.example.json` — Example schema for your gitignored `repos.local.json` policy registry.
- `core/` — Vendor-neutral TypeScript CLIs (`resolve-policy.ts`, `audit-check.ts`, `load-context.ts`, `verify-runner.ts`, `pr-prepare.ts`). Zero adapter imports.
- `rules/` + `sgconfig.yml` — Dogfooded `ast-grep` architecture and hygiene rules.
- `adapters/` — Thin hook translators for Antigravity and Claude Code + `install.ps1` / `install.sh`.
- `templates/ts-node/` — Starter `PROFILE.md`, `GOTCHAS.md`, `verify.mjs` (`pnpm`/`yarn`/`npm` aware), and `ast-grep` ruleset.
- `repos/<repo>/` — Gitignored per-repo external brains.
- `tests/` — Automated architecture (`architecture.test.ts`) and harness (`harness.test.ts`) suites (`node --test`).

## Quick Commands (Node 22.6+)

```bash
# Typecheck + ast-grep + architecture & harness tests
npm run verify

# Inspect resolved policy for any repository
node "$AGENT_HOME_ROOT/core/resolve-policy.ts" --cwd /path/to/repo

# Test audit firewall against a file write or shell command
node "$AGENT_HOME_ROOT/core/audit-check.ts" --cwd /path/to/repo --target AGENTS.md

# Run verification manually against any repository
node "$AGENT_HOME_ROOT/core/verify-runner.ts" --cwd /path/to/repo --force

# Check out a PR/MR into an isolated worktree for review
node "$AGENT_HOME_ROOT/core/pr-prepare.ts" --cwd /path/to/repo --pr 123
node "$AGENT_HOME_ROOT/core/pr-prepare.ts" --cwd /path/to/repo --pr 123 --cleanup
```

## Install Adapters & Env Var

- **Windows (PowerShell):** `powershell -NoProfile -ExecutionPolicy Bypass -File adapters/install.ps1 -Adapter all`
- **macOS / Linux (Bash):** `bash adapters/install.sh --adapter all`
````

### File: `package.json`

```json
{
  "name": "<HOME_REPO_NAME>",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "description": "Vendor-neutral, auditor-safe Home Repo harness with externalized verification and ast-grep rules",
  "engines": {
    "node": ">=22.6.0"
  },
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint:ast": "ast-grep scan --config sgconfig.yml core adapters",
    "test": "node --test tests/*.test.ts",
    "verify": "npm run typecheck && npm run lint:ast && npm test"
  },
  "dependencies": {
    "@ast-grep/cli": "^0.39.0"
  },
  "devDependencies": {
    "@types/node": "^22.15.0",
    "typescript": "^5.8.3"
  }
}
```

### File: `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noEmit": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["core/**/*.ts", "adapters/**/*.ts", "tests/**/*.ts"]
}
```

### File: `sgconfig.yml`

```yaml
ruleDirs:
  - ./rules
```

### File: `rules/no-adapter-in-core.yml`

```yaml
id: no-adapter-in-core
language: TypeScript
severity: error
message: "core/ must stay vendor-neutral and never import from adapters/."
files:
  - "core/**/*.ts"
rule:
  kind: import_statement
  has:
    kind: string
    stopBy: end
    regex: "adapters[/\\\\]"
```

### File: `rules/no-hardcoded-path.yml`

```yaml
id: no-hardcoded-path
language: TypeScript
severity: error
message: "Never hardcode machine-specific drive or home paths; derive paths from HOME_ROOT or env vars."
rule:
  kind: string_fragment
  regex: "^([A-Za-z]:[/\\\\]|/(Users|home)/[^/]+/)"
ignores:
  - "tests/**"
```

---

## 2. Vendor-Neutral `core/` TypeScript CLIs

### File: `core/resolve-policy.ts`

```ts
import { execFileSync } from 'node:child_process';
import { existsSync, readFileSync, realpathSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

export type RepoMode = 'external-only' | 'in-repo';

export interface PolicyMatcher {
  remotePattern?: string;
  pathPattern?: string;
  mode: RepoMode;
}

export interface RepoOverride {
  mode: RepoMode;
  maxVerifyRetries?: number;
}

export interface ReposConfig {
  defaultMode: RepoMode;
  maxVerifyRetries?: number;
  matchers?: PolicyMatcher[];
  overrides?: Record<string, RepoOverride>;
}

export interface ResolvedPolicy {
  cwd: string;
  repoRoot: string;
  isGitRepo: boolean;
  repoName: string;
  remoteUrl: string;
  mode: RepoMode;
  maxVerifyRetries: number;
  isHomeRepo: boolean;
  profileDir: string;
  hasWorkspaceConfig: boolean;
  hasExternalProfile: boolean;
  hasExternalGotchas: boolean;
  hasExternalVerify: boolean;
  hasExternalAstGrep: boolean;
  hasInRepoHarness: boolean;
}

const THIS_FILE = realpathSync(fileURLToPath(import.meta.url));
export const HOME_ROOT = path.resolve(path.dirname(THIS_FILE), '..');
export const HOME_ENV_VAR = 'AGENT_HOME_ROOT';
export const CONFIG_ENV_VAR = 'AGENT_HOME_CONFIG';
export const REPOS_DIR_ENV_VAR = 'AGENT_HOME_REPOS_DIR';
const DEFAULT_MAX_RETRIES = 3;

export function normalizePath(inputPath: string): string {
  const resolved = path.resolve(inputPath);
  const unified = resolved.replace(/\\/g, '/').replace(/\/+$/, '');
  return process.platform === 'win32' ? unified.toLowerCase() : unified;
}

function safeGit(args: string[], cwd: string): string | null {
  try {
    const out = execFileSync('git', args, {
      cwd,
      encoding: 'utf8',
      stdio: ['ignore', 'pipe', 'ignore'],
      timeout: 5000,
    });
    return out.trim();
  } catch {
    return null;
  }
}

function parseRepoMode(value: unknown, fallback: RepoMode): RepoMode {
  return value === 'in-repo' || value === 'external-only' ? value : fallback;
}

function parseMaxRetries(value: unknown, fallback: number): number {
  return typeof value === 'number' && Number.isInteger(value) && value >= 1 ? value : fallback;
}

function deduplicateMatchers(rawMatchers: unknown): PolicyMatcher[] {
  if (!Array.isArray(rawMatchers)) return [];
  const valid: PolicyMatcher[] = [];
  for (const item of rawMatchers) {
    if (!item || typeof item !== 'object') continue;
    const candidate = item as Partial<PolicyMatcher>;
    if (candidate.mode !== 'in-repo' && candidate.mode !== 'external-only') continue;
    const remotePattern = typeof candidate.remotePattern === 'string' ? candidate.remotePattern : undefined;
    const pathPattern = typeof candidate.pathPattern === 'string' ? candidate.pathPattern : undefined;
    if (!remotePattern && !pathPattern) continue;
    valid.push({ mode: candidate.mode, remotePattern, pathPattern });
  }

  // Keep the last occurrence of identical matchers to preserve later-wins precedence
  const seen = new Set<string>();
  const dedupedReversed: PolicyMatcher[] = [];
  for (let i = valid.length - 1; i >= 0; i--) {
    const m = valid[i];
    const key = `${m.mode}|${m.remotePattern ?? ''}|${m.pathPattern ?? ''}`;
    if (!seen.has(key)) {
      seen.add(key);
      dedupedReversed.push(m);
    }
  }
  return dedupedReversed.reverse();
}

function safeRegexTest(pattern: string, value: string): boolean {
  try {
    return new RegExp(pattern, 'i').test(value);
  } catch (err) {
    const msg = err instanceof Error ? err.message : String(err);
    process.stderr.write(`[agent-home] Ignoring invalid regex "${pattern}": ${msg}\n`);
    return false;
  }
}

export function findGitRoot(cwd: string): { repoRoot: string; isGitRepo: boolean } {
  const resolvedCwd = path.resolve(cwd);
  if (!existsSync(resolvedCwd)) {
    return { repoRoot: resolvedCwd, isGitRepo: false };
  }
  const top = safeGit(['rev-parse', '--show-toplevel'], resolvedCwd);
  if (top) {
    return { repoRoot: path.resolve(top), isGitRepo: true };
  }
  return { repoRoot: resolvedCwd, isGitRepo: false };
}

export function getGitRemote(repoRoot: string): string {
  return safeGit(['remote', 'get-url', 'origin'], repoRoot) ?? '';
}

export function loadReposConfig(configPath?: string): ReposConfig {
  const target = configPath ?? process.env[CONFIG_ENV_VAR] ?? path.join(HOME_ROOT, 'repos.local.json');
  const failSafe: ReposConfig = {
    defaultMode: 'external-only',
    maxVerifyRetries: DEFAULT_MAX_RETRIES,
    matchers: [],
    overrides: {},
  };

  if (!existsSync(target)) {
    return failSafe;
  }

  try {
    const raw = readFileSync(target, 'utf8');
    const parsed = JSON.parse(raw) as Partial<ReposConfig>;
    if (!parsed || typeof parsed !== 'object' || Array.isArray(parsed)) {
      process.stderr.write(`[agent-home] Invalid config object in "${target}"; falling back to external-only.\n`);
      return failSafe;
    }

    const overrides: Record<string, RepoOverride> = {};
    if (parsed.overrides && typeof parsed.overrides === 'object' && !Array.isArray(parsed.overrides)) {
      for (const [k, v] of Object.entries(parsed.overrides)) {
        if (v && typeof v === 'object' && (v.mode === 'in-repo' || v.mode === 'external-only')) {
          overrides[k] = {
            mode: v.mode,
            maxVerifyRetries:
              v.maxVerifyRetries === undefined ? undefined : parseMaxRetries(v.maxVerifyRetries, DEFAULT_MAX_RETRIES),
          };
        }
      }
    }

    return {
      defaultMode: parseRepoMode(parsed.defaultMode, 'external-only'),
      maxVerifyRetries: parseMaxRetries(parsed.maxVerifyRetries, DEFAULT_MAX_RETRIES),
      matchers: deduplicateMatchers(parsed.matchers),
      overrides,
    };
  } catch (err) {
    const msg = err instanceof Error ? err.message : String(err);
    process.stderr.write(`[agent-home] Failed to parse "${target}" (${msg}); falling back to external-only.\n`);
    return failSafe;
  }
}

export function resolvePolicy(cwd: string, configPath?: string): ResolvedPolicy {
  const config = loadReposConfig(configPath);
  const { repoRoot, isGitRepo } = findGitRoot(cwd);
  const remoteUrl = isGitRepo ? getGitRemote(repoRoot) : '';
  const rawName = path.basename(repoRoot) || 'unknown-repo';
  const repoName = rawName.replace(/[^a-zA-Z0-9._-]/g, '-');
  const isHomeRepo = normalizePath(repoRoot) === normalizePath(HOME_ROOT);

  let mode: RepoMode = config.defaultMode;
  let maxVerifyRetries = config.maxVerifyRetries ?? DEFAULT_MAX_RETRIES;

  for (const matcher of config.matchers ?? []) {
    let matched = false;
    if (matcher.remotePattern && remoteUrl && safeRegexTest(matcher.remotePattern, remoteUrl)) {
      matched = true;
    }
    if (matcher.pathPattern) {
      const normalizedForward = repoRoot.replace(/\\/g, '/');
      if (safeRegexTest(matcher.pathPattern, repoRoot) || safeRegexTest(matcher.pathPattern, normalizedForward)) {
        matched = true;
      }
    }
    if (matched) {
      mode = matcher.mode;
    }
  }

  const overrides = config.overrides ?? {};
  const overrideKey = Object.keys(overrides).find((k) =>
    process.platform === 'win32' ? k.toLowerCase() === repoName.toLowerCase() : k === repoName
  );
  if (overrideKey) {
    const ov = overrides[overrideKey];
    if (ov) {
      mode = ov.mode;
      if (typeof ov.maxVerifyRetries === 'number') {
        maxVerifyRetries = ov.maxVerifyRetries;
      }
    }
  }

  if (isHomeRepo) {
    mode = 'in-repo';
  }

  const reposRoot = process.env[REPOS_DIR_ENV_VAR] ?? path.join(HOME_ROOT, 'repos');
  const profileDir = path.join(reposRoot, repoName);

  const hasInRepoHarness =
    existsSync(path.join(repoRoot, 'AGENTS.md')) ||
    existsSync(path.join(repoRoot, 'GEMINI.md')) ||
    existsSync(path.join(repoRoot, 'CLAUDE.md')) ||
    existsSync(path.join(repoRoot, '.cursorrules')) ||
    existsSync(path.join(repoRoot, '.agents'));

  return {
    cwd: path.resolve(cwd),
    repoRoot,
    isGitRepo,
    repoName,
    remoteUrl,
    mode,
    maxVerifyRetries,
    isHomeRepo,
    profileDir,
    hasWorkspaceConfig: existsSync(path.join(HOME_ROOT, 'WORKSPACE.md')),
    hasExternalProfile: existsSync(path.join(profileDir, 'PROFILE.md')),
    hasExternalGotchas: existsSync(path.join(profileDir, 'GOTCHAS.md')),
    hasExternalVerify: existsSync(path.join(profileDir, 'verify.mjs')),
    hasExternalAstGrep: existsSync(path.join(profileDir, 'rules', 'sgconfig.yml')),
    hasInRepoHarness,
  };
}

function main(): void {
  const args = process.argv.slice(2);
  let cwd = process.cwd();
  let configPath: string | undefined;

  for (let i = 0; i < args.length; i++) {
    if (args[i] === '--cwd' && args[i + 1]) {
      cwd = args[++i];
    } else if (args[i] === '--config' && args[i + 1]) {
      configPath = args[++i];
    }
  }

  const policy = resolvePolicy(cwd, configPath);
  process.stdout.write(JSON.stringify(policy, null, 2) + '\n');
}

if (process.argv[1] && normalizePath(process.argv[1]) === normalizePath(THIS_FILE)) {
  main();
}
```

### File: `core/audit-check.ts`

```ts
import { realpathSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { HOME_ROOT, normalizePath, resolvePolicy, type ResolvedPolicy } from './resolve-policy.ts';

export interface AuditCheckResult {
  allowed: boolean;
  reason?: string;
  policy: ResolvedPolicy;
}

const FORBIDDEN_DIRS = new Set([
  '.agents',
  '.agent',
  '_agents',
  '_agent',
  '.claude',
  '.cursor',
  '.codex',
  '.windsurf',
]);

const FORBIDDEN_FILES = new Set([
  'agents.md',
  'gemini.md',
  'claude.md',
  '.cursorrules',
  '.windsurfrules',
  'agents.toml',
]);

function escapeRegex(value: string): string {
  return value.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}

function buildShellWritePatterns(): RegExp[] {
  const dirTokens = [...FORBIDDEN_DIRS].map((d) => `${escapeRegex(d)}(?:[\\\\/]|$|[\\s"'])`);
  const fileTokens = [...FORBIDDEN_FILES].map((f) => `${escapeRegex(f)}(?:$|[\\s"'])`);
  const targetTokens = `(?:${[...dirTokens, ...fileTokens].join('|')})`;
  const sep = `(?:\\s+[^\\r\\n;|&]*?[\\s"'\\\\/=:]|\\s+)`;

  return [
    new RegExp(
      `(?:>|>>|Out-File|Set-Content|Add-Content|New-Item|mkdir|md|tee|touch)${sep}${targetTokens}`,
      'i'
    ),
    new RegExp(`(?:Copy-Item|Move-Item|cp|mv)${sep}${targetTokens}`, 'i'),
  ];
}

const SHELL_WRITE_PATTERNS = buildShellWritePatterns();

export function isPathInside(parentDir: string, candidatePath: string): boolean {
  const parent = normalizePath(parentDir);
  const candidate = normalizePath(candidatePath);
  return candidate === parent || candidate.startsWith(parent + '/');
}

export function isForbiddenHarnessPath(repoRoot: string, targetPath: string): boolean {
  const absoluteTarget = path.isAbsolute(targetPath)
    ? targetPath
    : path.resolve(repoRoot, targetPath);

  if (isPathInside(HOME_ROOT, absoluteTarget)) {
    return false;
  }

  if (!isPathInside(repoRoot, absoluteTarget)) {
    return false;
  }

  const rel = path.relative(repoRoot, absoluteTarget).replace(/\\/g, '/');
  const segments = rel.split('/').filter(Boolean);

  for (const seg of segments) {
    if (FORBIDDEN_DIRS.has(seg.toLowerCase())) {
      return true;
    }
  }

  const basename = segments[segments.length - 1]?.toLowerCase() ?? '';
  return FORBIDDEN_FILES.has(basename);
}

export function checkFileWrite(
  cwd: string,
  targetPath: string,
  configPath?: string
): AuditCheckResult {
  const policy = resolvePolicy(cwd, configPath);

  if (policy.mode !== 'external-only') {
    return { allowed: true, policy };
  }

  if (isForbiddenHarnessPath(policy.repoRoot, targetPath)) {
    return {
      allowed: false,
      policy,
      reason:
        `Audit policy (mode=external-only) blocks creating or editing AI harness files inside "${policy.repoName}". ` +
        `Store repo profiles, rules, and verification scripts externally in "${policy.profileDir}" instead ` +
        `(or switch "${policy.repoName}" to "in-repo" in ${path.join(HOME_ROOT, 'repos.local.json')} if permitted).`,
    };
  }

  return { allowed: true, policy };
}

function stripHomePaths(segment: string): string {
  const normalizedSegment = segment.replace(/\\/g, '/');
  const homeForward = HOME_ROOT.replace(/\\/g, '/').replace(/\/+$/, '');
  const flags = process.platform === 'win32' ? 'gi' : 'g';
  const homePathRe = new RegExp(`${escapeRegex(homeForward)}(?:/[^\\s"'\`]+)?`, flags);
  return normalizedSegment.replace(homePathRe, '<HOME_SAFE_PATH>');
}

export function checkShellCommand(
  cwd: string,
  commandLine: string,
  configPath?: string
): AuditCheckResult {
  const policy = resolvePolicy(cwd, configPath);

  if (policy.mode !== 'external-only') {
    return { allowed: true, policy };
  }

  // Evaluate each chained command segment independently so referencing HOME_ROOT
  // in one segment (or as a copy source) cannot bypass checks on target-repo writes.
  const segments = commandLine.split(/[;\r\n|&]+/);
  for (const rawSegment of segments) {
    const sanitized = stripHomePaths(rawSegment).trim();
    if (!sanitized) continue;

    for (const pattern of SHELL_WRITE_PATTERNS) {
      if (pattern.test(sanitized)) {
        return {
          allowed: false,
          policy,
          reason:
            `Audit policy (mode=external-only) blocked a shell command that appears to write AI harness files inside "${policy.repoName}". ` +
            `Write external harness files to "${policy.profileDir}" instead.`,
        };
      }
    }
  }

  return { allowed: true, policy };
}

const THIS_FILE = realpathSync(fileURLToPath(import.meta.url));

function main(): void {
  const args = process.argv.slice(2);
  let cwd = process.cwd();
  let target = '';
  let command = '';
  let configPath: string | undefined;

  for (let i = 0; i < args.length; i++) {
    if (args[i] === '--cwd' && args[i + 1]) {
      cwd = args[++i];
    } else if (args[i] === '--target' && args[i + 1]) {
      target = args[++i];
    } else if (args[i] === '--command' && args[i + 1]) {
      command = args[++i];
    } else if (args[i] === '--config' && args[i + 1]) {
      configPath = args[++i];
    }
  }

  const result = command
    ? checkShellCommand(cwd, command, configPath)
    : checkFileWrite(cwd, target, configPath);

  process.stdout.write(JSON.stringify(result, null, 2) + '\n');
  process.exit(result.allowed ? 0 : 2);
}

if (process.argv[1] && normalizePath(process.argv[1]) === normalizePath(THIS_FILE)) {
  main();
}
```

### File: `core/load-context.ts`

```ts
import { existsSync, readFileSync, realpathSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import {
  HOME_ENV_VAR,
  HOME_ROOT,
  normalizePath,
  resolvePolicy,
  type ResolvedPolicy,
} from './resolve-policy.ts';

export interface ContextResult {
  shouldInject: boolean;
  message: string;
  policy: ResolvedPolicy;
}

const MAX_INJECT_CHARS = 12000;

function readTrimmed(filePath: string, maxChars: number): string {
  if (!existsSync(filePath)) return '';
  const content = readFileSync(filePath, 'utf8').trim();
  if (content.length <= maxChars) return content;
  return content.slice(0, maxChars) + '\n... [truncated]';
}

export function buildSessionContext(cwd: string, configPath?: string): ContextResult {
  const policy = resolvePolicy(cwd, configPath);

  if (policy.isHomeRepo) {
    const sections: string[] = [
      `[agent-home] Active repository is the Home Repo itself (mode=in-repo) | ${HOME_ENV_VAR}: ${HOME_ROOT}\n` +
        `Run \`npm run verify\` (typecheck + ast-grep + tests) before finishing changes.`,
    ];
    const handoff = readTrimmed(path.join(HOME_ROOT, 'HANDOFF.md'), 6000);
    if (handoff) {
      sections.push('--- HANDOFF.md ---\n' + handoff);
    }
    return { shouldInject: true, policy, message: sections.join('\n\n') };
  }

  const workspaceCfg = readTrimmed(path.join(HOME_ROOT, 'WORKSPACE.md'), 2500);

  if (policy.mode === 'external-only') {
    if (policy.hasExternalProfile) {
      const sections: string[] = [
        `[agent-home] Repo: ${policy.repoName} | Policy: external-only (audited)`,
        `${HOME_ENV_VAR}: ${HOME_ROOT}`,
        `External profile dir: ${policy.profileDir}`,
        `AUDIT RULE: Never create or modify AGENTS.md, GEMINI.md, CLAUDE.md, .agents/, .claude/, or .cursor/ inside "${policy.repoRoot}".`,
      ];

      if (workspaceCfg) {
        sections.push('--- WORKSPACE.md ---\n' + workspaceCfg);
      }

      const profile = readTrimmed(path.join(policy.profileDir, 'PROFILE.md'), 6000);
      if (profile) {
        sections.push('--- PROFILE.md ---\n' + profile);
      }

      const gotchas = readTrimmed(path.join(policy.profileDir, 'GOTCHAS.md'), 3000);
      if (gotchas) {
        sections.push('--- GOTCHAS.md ---\n' + gotchas);
      }

      const full = sections.join('\n\n');
      return {
        shouldInject: true,
        policy,
        message: full.length <= MAX_INJECT_CHARS ? full : full.slice(0, MAX_INJECT_CHARS) + '\n... [truncated]',
      };
    }

    const existingHarnessHint = policy.hasInRepoHarness
      ? `Existing in-repo harness file(s) detected (e.g. AGENTS.md / CLAUDE.md / .agents/) — run \`onboard\` (workflow profile) ` +
        `and \`repo-readiness\` to audit drift and absorb verified facts externally in ${policy.profileDir} without editing in-repo files.\n`
      : '';

    return {
      shouldInject: true,
      policy,
      message:
        `[agent-home] Repo: ${policy.repoName} | Policy: external-only (NOT YET ONBOARDED)\n` +
        `${HOME_ENV_VAR}: ${HOME_ROOT}\n` +
        `No external profile found at ${policy.profileDir}.\n` +
        existingHarnessHint +
        `Before making non-trivial code changes, run \`onboard\` (workflow/toolchain PROFILE.md) and \`repo-readiness\` ` +
        `(6-pillar readiness scan, GOTCHAS.md, verify.mjs, and ast-grep rules) externally in ${policy.profileDir}.\n` +
        `AUDIT RULE: Do NOT write .agents/ or AGENTS.md inside "${policy.repoRoot}". ` +
        `(If this repo permits in-repo harness files, configure mode="in-repo" in ${path.join(HOME_ROOT, 'repos.local.json')}.)`,
    };
  }

  // mode === 'in-repo'
  if (policy.hasInRepoHarness) {
    const localNotes = readTrimmed(path.join(policy.profileDir, 'LOCAL.md'), 4000);
    if (localNotes) {
      return {
        shouldInject: true,
        policy,
        message:
          `[agent-home] Repo: ${policy.repoName} | Policy: in-repo (personal LOCAL.md)\n` +
          `${HOME_ENV_VAR}: ${HOME_ROOT}\n\n${localNotes}`,
      };
    }
    return { shouldInject: false, policy, message: '' };
  }

  return {
    shouldInject: true,
    policy,
    message:
      `[agent-home] Repo: ${policy.repoName} | Policy: in-repo (NO HARNESS YET)\n` +
      `${HOME_ENV_VAR}: ${HOME_ROOT}\n` +
      `In-repo harness files are permitted here. Run \`onboard\` (PROFILE.md) and \`repo-readiness\` ` +
      `(readiness scan, GOTCHAS.md, and verification checks) inside "${policy.repoRoot}".`,
  };
}

const THIS_FILE = realpathSync(fileURLToPath(import.meta.url));

function main(): void {
  const args = process.argv.slice(2);
  let cwd = process.cwd();
  let configPath: string | undefined;
  let jsonMode = false;

  for (let i = 0; i < args.length; i++) {
    if (args[i] === '--cwd' && args[i + 1]) {
      cwd = args[++i];
    } else if (args[i] === '--config' && args[i + 1]) {
      configPath = args[++i];
    } else if (args[i] === '--json') {
      jsonMode = true;
    }
  }

  const res = buildSessionContext(cwd, configPath);
  if (jsonMode) {
    process.stdout.write(JSON.stringify(res, null, 2) + '\n');
  } else if (res.shouldInject) {
    process.stdout.write(res.message + '\n');
  }
}

if (process.argv[1] && normalizePath(process.argv[1]) === normalizePath(THIS_FILE)) {
  main();
}
```

### File: `core/verify-runner.ts`

```ts
import { execFileSync, spawnSync } from 'node:child_process';
import { existsSync, readFileSync, realpathSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import {
  HOME_ENV_VAR,
  HOME_ROOT,
  normalizePath,
  resolvePolicy,
  type ResolvedPolicy,
} from './resolve-policy.ts';

export type PackageManagerName = 'pnpm' | 'yarn' | 'npm';

export interface PackageManagerInfo {
  name: PackageManagerName;
  bin: string;
}

export interface VerifyOptions {
  configPath?: string;
  force?: boolean;
  runTests?: boolean;
}

export interface VerifyResult {
  status: 'pass' | 'fail' | 'skipped';
  summary: string;
  output: string;
  checksRun: string[];
  policy: ResolvedPolicy;
}

const MAX_OUTPUT_CHARS = 4000;

export function detectPackageManager(repoRoot: string): PackageManagerInfo {
  const isWin = process.platform === 'win32';
  if (existsSync(path.join(repoRoot, 'pnpm-lock.yaml'))) {
    return { name: 'pnpm', bin: isWin ? 'pnpm.cmd' : 'pnpm' };
  }
  if (existsSync(path.join(repoRoot, 'yarn.lock'))) {
    return { name: 'yarn', bin: isWin ? 'yarn.cmd' : 'yarn' };
  }
  return { name: 'npm', bin: isWin ? 'npm.cmd' : 'npm' };
}

export function findAstGrepBin(): string | null {
  const candidates =
    process.platform === 'win32'
      ? [
          path.join(HOME_ROOT, 'node_modules', '.bin', 'ast-grep.cmd'),
          path.join(HOME_ROOT, 'node_modules', '.bin', 'sg.cmd'),
        ]
      : [
          path.join(HOME_ROOT, 'node_modules', '.bin', 'ast-grep'),
          path.join(HOME_ROOT, 'node_modules', '.bin', 'sg'),
        ];

  for (const bin of candidates) {
    if (existsSync(bin)) return bin;
  }

  for (const globalName of ['ast-grep', 'sg']) {
    const probe = spawnSync(globalName, ['--version'], {
      encoding: 'utf8',
      shell: process.platform === 'win32',
      timeout: 5000,
    });
    if (probe.status === 0) return globalName;
  }

  return null;
}

export function getDirtyFiles(repoRoot: string): string[] {
  try {
    const out = execFileSync('git', ['status', '--porcelain'], {
      cwd: repoRoot,
      encoding: 'utf8',
      stdio: ['ignore', 'pipe', 'ignore'],
      timeout: 5000,
    });
    return out
      .split(/\r?\n/)
      .map((line) => line.trim())
      .filter(Boolean);
  } catch {
    return [];
  }
}

function runProcess(
  command: string,
  args: string[],
  cwd: string,
  envExtra?: Record<string, string>
): { ok: boolean; output: string } {
  const useShell = process.platform === 'win32' && /\.(cmd|bat)$/i.test(command);
  const res = spawnSync(command, args, {
    cwd,
    encoding: 'utf8',
    shell: useShell,
    timeout: 120_000,
    env: { ...process.env, ...envExtra },
  });

  const combined = [res.stdout ?? '', res.stderr ?? ''].filter(Boolean).join('\n').trim();
  const ok = res.status === 0 && !res.error;
  const errNote = res.error ? `\nProcess error: ${res.error.message}` : '';
  return { ok, output: (combined + errNote).trim() };
}

function readPackageScripts(repoRoot: string): Record<string, string> {
  const pkgPath = path.join(repoRoot, 'package.json');
  if (!existsSync(pkgPath)) return {};
  try {
    const parsed = JSON.parse(readFileSync(pkgPath, 'utf8')) as { scripts?: Record<string, string> };
    return parsed.scripts ?? {};
  } catch {
    return {};
  }
}

function trimOutput(text: string): string {
  if (text.length <= MAX_OUTPUT_CHARS) return text;
  return text.slice(0, MAX_OUTPUT_CHARS) + '\n... [output truncated]';
}

export function runVerification(cwd: string, options: VerifyOptions = {}): VerifyResult {
  const policy = resolvePolicy(cwd, options.configPath);
  const checksRun: string[] = [];
  const failures: string[] = [];

  if (!policy.isGitRepo && !options.force) {
    return {
      status: 'skipped',
      summary: 'Not a git repository; skipped verification.',
      output: '',
      checksRun,
      policy,
    };
  }

  if (policy.isGitRepo && !options.force) {
    const dirty = getDirtyFiles(policy.repoRoot);
    if (dirty.length === 0) {
      return {
        status: 'skipped',
        summary: 'Clean working tree; skipped verification.',
        output: '',
        checksRun,
        policy,
      };
    }
  }

  const astGrepBin = findAstGrepBin();
  const pm = detectPackageManager(policy.repoRoot);
  const sharedEnv: Record<string, string> = {
    [HOME_ENV_VAR]: HOME_ROOT,
    AGENT_HOME_TARGET_CWD: policy.repoRoot,
    AGENT_HOME_PROFILE_DIR: policy.profileDir,
    AGENT_HOME_REPO_MODE: policy.mode,
    AGENT_HOME_AST_GREP_BIN: astGrepBin ?? '',
    AGENT_HOME_PACKAGE_MANAGER: pm.name,
  };

  // 1. Prefer repo-native verify script in in-repo mode
  const inRepoVerifyScript = path.join(policy.repoRoot, '.agents', 'scripts', 'verify.mjs');
  if (policy.mode === 'in-repo' && existsSync(inRepoVerifyScript)) {
    checksRun.push('in-repo:.agents/scripts/verify.mjs');
    const res = runProcess('node', [inRepoVerifyScript], policy.repoRoot, sharedEnv);
    if (!res.ok) failures.push(`[in-repo verify.mjs]\n${res.output}`);
    return finalize(policy, checksRun, failures);
  }

  // 2. Prefer external verify.mjs in <HOME_REPO>/repos/<repo>/
  const externalVerifyScript = path.join(policy.profileDir, 'verify.mjs');
  if (existsSync(externalVerifyScript)) {
    checksRun.push(`external:${policy.repoName}/verify.mjs`);
    const res = runProcess('node', [externalVerifyScript], policy.repoRoot, sharedEnv);
    if (!res.ok) failures.push(`[external verify.mjs]\n${res.output}`);
    return finalize(policy, checksRun, failures);
  }

  // 3. Smart fallback for TS/Node + ast-grep
  const scripts = readPackageScripts(policy.repoRoot);
  const externalSgConfig = path.join(policy.profileDir, 'rules', 'sgconfig.yml');
  const inRepoSgConfig = path.join(policy.repoRoot, 'sgconfig.yml');
  const sgConfig = existsSync(externalSgConfig)
    ? externalSgConfig
    : policy.mode === 'in-repo' && existsSync(inRepoSgConfig)
      ? inRepoSgConfig
      : null;

  if (sgConfig && astGrepBin) {
    checksRun.push('ast-grep');
    const res = runProcess(astGrepBin, ['scan', '--config', sgConfig, policy.repoRoot], policy.repoRoot, sharedEnv);
    if (!res.ok) failures.push(`[ast-grep]\n${res.output}`);
  }

  if (policy.mode === 'in-repo' && scripts.verify) {
    checksRun.push(`${pm.name}:verify`);
    const res = runProcess(pm.bin, ['run', 'verify'], policy.repoRoot, sharedEnv);
    if (!res.ok) failures.push(`[${pm.name} run verify]\n${res.output}`);
  } else {
    if (scripts.typecheck) {
      checksRun.push(`${pm.name}:typecheck`);
      const res = runProcess(pm.bin, ['run', 'typecheck'], policy.repoRoot, sharedEnv);
      if (!res.ok) failures.push(`[${pm.name} run typecheck]\n${res.output}`);
    }
    if (scripts.lint) {
      checksRun.push(`${pm.name}:lint`);
      const res = runProcess(pm.bin, ['run', 'lint'], policy.repoRoot, sharedEnv);
      if (!res.ok) failures.push(`[${pm.name} run lint]\n${res.output}`);
    }
    if (options.runTests && scripts.test) {
      checksRun.push(`${pm.name}:test`);
      const res = runProcess(pm.bin, ['test'], policy.repoRoot, sharedEnv);
      if (!res.ok) failures.push(`[${pm.name} test]\n${res.output}`);
    }
  }

  if (checksRun.length === 0) {
    return {
      status: 'skipped',
      summary: `No verification scripts or ast-grep rules configured for "${policy.repoName}". Run repo-readiness (or onboard) to configure verify.mjs.`,
      output: '',
      checksRun,
      policy,
    };
  }

  return finalize(policy, checksRun, failures);
}

function finalize(
  policy: ResolvedPolicy,
  checksRun: string[],
  failures: string[]
): VerifyResult {
  if (failures.length > 0) {
    return {
      status: 'fail',
      summary: `Verification failed (${failures.length} of ${checksRun.length} check(s) failed): ${checksRun.join(', ')}`,
      output: trimOutput(failures.join('\n\n')),
      checksRun,
      policy,
    };
  }
  return {
    status: 'pass',
    summary: `All verification checks passed: ${checksRun.join(', ')}`,
    output: '',
    checksRun,
    policy,
  };
}

const THIS_FILE = realpathSync(fileURLToPath(import.meta.url));

function main(): void {
  const args = process.argv.slice(2);
  let cwd = process.cwd();
  let configPath: string | undefined;
  let force = false;
  let runTests = false;
  let jsonMode = false;

  for (let i = 0; i < args.length; i++) {
    if (args[i] === '--cwd' && args[i + 1]) {
      cwd = args[++i];
    } else if (args[i] === '--config' && args[i + 1]) {
      configPath = args[++i];
    } else if (args[i] === '--force') {
      force = true;
    } else if (args[i] === '--run-tests') {
      runTests = true;
    } else if (args[i] === '--json') {
      jsonMode = true;
    }
  }

  const res = runVerification(cwd, { configPath, force, runTests });
  if (jsonMode) {
    process.stdout.write(JSON.stringify(res, null, 2) + '\n');
  } else {
    process.stdout.write(res.summary + '\n');
    if (res.output) process.stdout.write('\n' + res.output + '\n');
  }
  process.exit(res.status === 'fail' ? 1 : 0);
}

if (process.argv[1] && normalizePath(process.argv[1]) === normalizePath(THIS_FILE)) {
  main();
}
```

### File: `core/pr-prepare.ts`

```ts
import { execFileSync } from 'node:child_process';
import { existsSync, mkdirSync, realpathSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { HOME_ROOT, normalizePath, resolvePolicy } from './resolve-policy.ts';

const THIS_FILE = realpathSync(fileURLToPath(import.meta.url));

function run(cmd: string, args: string[], cwd: string): string {
  return execFileSync(cmd, args, {
    cwd,
    encoding: 'utf8',
    stdio: ['ignore', 'pipe', 'pipe'],
  }).trim();
}

function main(): void {
  const args = process.argv.slice(2);
  let cwd = process.cwd();
  let prNumber = '';
  let customRef = '';
  let cleanup = false;

  for (let i = 0; i < args.length; i++) {
    if (args[i] === '--cwd' && args[i + 1]) {
      cwd = args[++i];
    } else if (args[i] === '--pr' && args[i + 1]) {
      prNumber = args[++i];
    } else if (args[i] === '--ref' && args[i + 1]) {
      customRef = args[++i];
    } else if (args[i] === '--cleanup') {
      cleanup = true;
    }
  }

  if (!prNumber || !/^\d+$/.test(prNumber)) {
    process.stderr.write(
      'Usage: node core/pr-prepare.ts --cwd <repo> --pr <number> [--ref <git-ref>] [--cleanup]\n'
    );
    process.exit(1);
  }

  const policy = resolvePolicy(cwd);
  if (!policy.isGitRepo) {
    process.stderr.write(`Error: "${cwd}" is not inside a git repository.\n`);
    process.exit(1);
  }

  const worktreesDir = path.join(HOME_ROOT, '.worktrees');
  const worktreePath = path.join(worktreesDir, `${policy.repoName}-pr-${prNumber}`);

  if (cleanup) {
    if (existsSync(worktreePath)) {
      run('git', ['worktree', 'remove', '--force', worktreePath], policy.repoRoot);
      process.stdout.write(`Removed worktree: ${worktreePath}\n`);
    } else {
      process.stdout.write(`No worktree found at: ${worktreePath}\n`);
    }
    return;
  }

  mkdirSync(worktreesDir, { recursive: true });
  if (existsSync(worktreePath)) {
    run('git', ['worktree', 'remove', '--force', worktreePath], policy.repoRoot);
  }

  const fetchRef = customRef || `pull/${prNumber}/head`;
  run('git', ['fetch', 'origin', fetchRef], policy.repoRoot);
  run('git', ['worktree', 'add', '--detach', worktreePath, 'FETCH_HEAD'], policy.repoRoot);

  let prMeta: unknown = null;
  try {
    const rawMeta = run(
      'gh',
      ['pr', 'view', prNumber, '--json', 'number,title,body,baseRefName,headRefName,author,url,files'],
      policy.repoRoot
    );
    prMeta = JSON.parse(rawMeta);
  } catch {
    prMeta = { note: 'CLI metadata unavailable; inspect git diff directly in worktree.' };
  }

  process.stdout.write(
    JSON.stringify(
      {
        repoName: policy.repoName,
        mode: policy.mode,
        worktreePath,
        profileDir: policy.profileDir,
        pr: prMeta,
      },
      null,
      2
    ) + '\n'
  );
}

if (process.argv[1] && normalizePath(process.argv[1]) === normalizePath(THIS_FILE)) {
  main();
}
```
