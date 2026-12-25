# Home Repo Reference (4/4): TS/Node Starter Templates, Tests & Optional Playwright

Load Sections 1–2 for the **Full Harness** tier, and Section 3 (`tools/playwright/`) for either tier when optional zero-pollution frontend Playwright verification is enabled. See [SKILL.md](../SKILL.md) for workflow steps.

---

## 1. TS/Node Starter Templates (`templates/ts-node/`)

### File: `templates/ts-node/PROFILE.md`

```markdown
# <repo_name> — External Agent Profile (TS / Node)

## Inherits
- **Workspace Config:** `<HOME_REPO>/WORKSPACE.md`
- **Policy Mode:** `external-only`
- **External Code Harness:** `<HOME_REPO>/repos/<repo_name>/verify.mjs`
- **Read-Only Repo Standards:** `<e.g. AGENTS.md, docs/adr/* or none>`

## Overview
- **Stack:** TypeScript / Node.js
- **Package Manager:** `pnpm` | `yarn` | `npm`

## Version Control
- **Host:** `github` | `gitlab` | `bitbucket`
- **CLI / Plugin:** `gh` | `glab` | `<plugin>`
- **Default Target Branch:** `<e.g. main, develop, or active base branch>`
- **Default Assignee:** `<vcs-username>`
- **Default Reviewer(s):** `<username1>, <username2>`

## Verification Commands
- **Targeted Tests:** `<fast single-file test command>`
- **Full Service / Repo Tests:** `pnpm test` | `npm test`
- **Typecheck:** `pnpm run typecheck` | `npm run typecheck`
- **Lint:** `pnpm run lint` | `npm run lint`

## Runtime Verification (`feature-verify`)
- **Layer:** `frontend` | `backend` | `fullstack` | `library`
- **Dev / Start Command:** `<e.g. npm run dev | none>`
- **Base URL:** `<e.g. http://localhost:3000 | none>`
- **Healthcheck Path:** `<e.g. /health | / | none>`
- **Auth / Mock Note:** `<how local auth or mocking works>`
- **Backend Mutability:** `local-disposable` | `shared-staging` | `mocked`
- **Proof Capture:** `auto` | `screenshot` | `gif` | `video` | `off` (`maxSizeMb: 10`; `redactSelectors: none`)
- **API Client (Optional):** `bruno` (`mcp+cli`, collection: `<HOME_REPO>/repos/<repo_name>/bruno`, env: `local`) | `insomnia` | `newman` | `none`

## Pre-Commit Gates (`quality-gate`)
- **Standards Audit (`standards-audit`):** `enabled` | `disabled`
- **Feature Verify (`feature-verify`):** `enabled` | `disabled`
- **Security Audit (`security-audit`):** `enabled` | `disabled`

## Agent-Readiness Scorecard *(Optional)*
- **Build & Typecheck:** `Green` | `Yellow` | `Red` — `<note>`
- **Testability (`< 10s` targeted):** `Green` | `Yellow` | `Red` — `<note>`
- **Static Analysis:** `Green` | `Yellow` | `Red` — `<note>`
- **Runtime Proof:** `Green` | `Yellow` | `Red` — `<note>`
- **Footguns:** `<env vars, sacred dirs, flaky tests or none>`
- **Existing Harness Drift:** `<accurate / stale items overridden externally / rules promoted to ast-grep or none>`

## Architecture & Boundaries
- **Entry points:** `<paths>`
- **Domain invariants:** `<invariants>`
- **High-risk paths:** `<paths>`

## Feature Map (Optional — Consumed by `feature-verify`)
| Feature | Routes / Endpoints | Key Files | Verify Probe |
| :--- | :--- | :--- | :--- |
| `<feature>` | `<route or METHOD /path>` | `<src/...>` | `<curl / Playwright check>` |

## External Checks Active
- `verify.mjs` — runs external `ast-grep` rules (`rules/sgconfig.yml`), typecheck, lint, and targeted tests (auto-detects `pnpm`, `yarn`, or `npm`).
```

### File: `templates/ts-node/GOTCHAS.md`

```markdown
# <repo_name> — Gotchas (Judgment-Only)

> Keep this file short. If a gotcha can be enforced by `ast-grep`, lint, types, or a regression test, promote it out of here into `rules/` or tests via `compound-learn`.

- `<Example: Never call service X inside transaction Y>`
```

### File: `templates/ts-node/verify.mjs`

```js
import { spawnSync } from 'node:child_process';
import { existsSync, readFileSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const targetCwd = process.env.AGENT_HOME_TARGET_CWD || process.cwd();
const profileDir = process.env.AGENT_HOME_PROFILE_DIR || path.dirname(fileURLToPath(import.meta.url));
const astGrepBin = process.env.AGENT_HOME_AST_GREP_BIN || '';

function detectPackageManager(repoRoot) {
  const isWin = process.platform === 'win32';
  if (existsSync(path.join(repoRoot, 'pnpm-lock.yaml'))) {
    return { name: 'pnpm', bin: isWin ? 'pnpm.cmd' : 'pnpm' };
  }
  if (existsSync(path.join(repoRoot, 'yarn.lock'))) {
    return { name: 'yarn', bin: isWin ? 'yarn.cmd' : 'yarn' };
  }
  return { name: 'npm', bin: isWin ? 'npm.cmd' : 'npm' };
}

const pm = detectPackageManager(targetCwd);

function runStep(label, cmd, args) {
  const useShell = process.platform === 'win32' && /\.(cmd|bat)$/i.test(cmd);
  const res = spawnSync(cmd, args, {
    cwd: targetCwd,
    encoding: 'utf8',
    shell: useShell,
    timeout: 120_000,
  });
  if (res.status !== 0 || res.error) {
    console.error(`--- FAILED: ${label} ---`);
    if (res.stdout) console.error(res.stdout.trim());
    if (res.stderr) console.error(res.stderr.trim());
    if (res.error) console.error(res.error.message);
    return false;
  }
  console.log(`PASS: ${label}`);
  return true;
}

const pkgPath = path.join(targetCwd, 'package.json');
const scripts = existsSync(pkgPath) ? (JSON.parse(readFileSync(pkgPath, 'utf8')).scripts ?? {}) : {};

let allOk = true;

// 1. External ast-grep rules (deterministic, zero files inside target repo)
const sgConfig = path.join(profileDir, 'rules', 'sgconfig.yml');
if (existsSync(sgConfig) && astGrepBin) {
  allOk = runStep('ast-grep scan', astGrepBin, ['scan', '--config', sgConfig, targetCwd]) && allOk;
}

// 2. Typecheck
if (scripts.typecheck) {
  allOk = runStep(`${pm.name} run typecheck`, pm.bin, ['run', 'typecheck']) && allOk;
}

// 3. Lint
if (scripts.lint) {
  allOk = runStep(`${pm.name} run lint`, pm.bin, ['run', 'lint']) && allOk;
}

// 4. Fast unit tests (customize to a targeted command if full suite is slow)
if (scripts.test) {
  allOk = runStep(`${pm.name} test`, pm.bin, ['test']) && allOk;
}

process.exit(allOk ? 0 : 1);
```

### File: `templates/ts-node/rules/sgconfig.yml`

```yaml
ruleDirs:
  - ./rules
```

### File: `templates/ts-node/rules/rules/no-console-log.yml`

```yaml
id: no-console-log
language: TypeScript
severity: error
message: "Avoid console.log in production TypeScript code; use the project's structured logger or remove debug logs."
rule:
  pattern: console.log($$$ARGS)
ignores:
  - "**/*.test.ts"
  - "**/*.spec.ts"
  - "**/scripts/**"
```

### File: `templates/ts-node/rules/rules/no-as-any.yml`

```yaml
id: no-as-any
language: TypeScript
severity: error
message: "Avoid `as any` type assertions; narrow with a type guard, `unknown`, or proper typing."
rule:
  pattern: $EXPR as any
ignores:
  - "**/*.test.ts"
  - "**/*.spec.ts"
```

---

## 2. Automated Harness & Architecture Tests (`tests/`)

### File: `tests/architecture.test.ts`

```ts
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { existsSync, readdirSync, readFileSync, statSync } from 'node:fs';
import path from 'node:path';
import { describe, it } from 'node:test';
import { HOME_ROOT } from '../core/resolve-policy.ts';

function listFiles(dir: string, extFilter?: string[]): string[] {
  if (!existsSync(dir)) return [];
  const results: string[] = [];
  for (const entry of readdirSync(dir)) {
    const full = path.join(dir, entry);
    const stat = statSync(full);
    if (stat.isDirectory()) {
      results.push(...listFiles(full, extFilter));
    } else if (!extFilter || extFilter.some((ext) => entry.endsWith(ext))) {
      results.push(full);
    }
  }
  return results;
}

function lineCount(filePath: string): number {
  return readFileSync(filePath, 'utf8').split(/\r?\n/).length;
}

describe('Home Repo architectural & privacy boundaries', () => {
  it('enforces vendor-neutral core/ (no adapter imports and no harness protocol keys)', () => {
    const coreFiles = listFiles(path.join(HOME_ROOT, 'core'), ['.ts']);
    assert.ok(coreFiles.length > 0, 'Expected at least one core/*.ts file');

    const forbiddenTokens =
      /\b(injectSteps|continuationActive|toolCall|artifactDirectoryPath|hookSpecificOutput|permissionDecision)\b/;
    const adapterImport = /from\s+['"][^'"]*adapters[/\\]/;

    for (const file of coreFiles) {
      const content = readFileSync(file, 'utf8');
      const rel = path.relative(HOME_ROOT, file);
      assert.equal(adapterImport.test(content), false, `${rel} must not import from adapters/`);
      assert.equal(forbiddenTokens.test(content), false, `${rel} must not reference harness protocol keys`);
    }
  });

  it('preserves zero-build Node 22 TS compiler settings and allowlisted runtime dependencies', () => {
    const tsconfig = JSON.parse(readFileSync(path.join(HOME_ROOT, 'tsconfig.json'), 'utf8')) as {
      compilerOptions?: Record<string, unknown>;
    };
    assert.equal(tsconfig.compilerOptions?.strict, true, 'tsconfig must keep strict: true');
    assert.equal(tsconfig.compilerOptions?.noEmit, true, 'tsconfig must keep noEmit: true');
    assert.equal(
      tsconfig.compilerOptions?.erasableSyntaxOnly,
      true,
      'tsconfig must keep erasableSyntaxOnly: true'
    );

    const pkg = JSON.parse(readFileSync(path.join(HOME_ROOT, 'package.json'), 'utf8')) as {
      dependencies?: Record<string, string>;
      engines?: { node?: string };
    };
    assert.ok(pkg.engines?.node, 'package.json must declare engines.node');
    const runtimeDeps = Object.keys(pkg.dependencies ?? {}).sort();
    assert.deepEqual(
      runtimeDeps,
      ['@ast-grep/cli'],
      `Unexpected runtime dependencies in package.json: ${runtimeDeps.join(', ')}`
    );
  });

  it('enforces privacy hygiene in .gitignore and git index', () => {
    const gitignore = readFileSync(path.join(HOME_ROOT, '.gitignore'), 'utf8');
    for (const required of ['repos/*', '!repos/.gitkeep', 'repos.local.json']) {
      assert.ok(gitignore.includes(required), `.gitignore must include "${required}"`);
    }

    if (existsSync(path.join(HOME_ROOT, '.git'))) {
      const tracked = execFileSync('git', ['ls-files'], { cwd: HOME_ROOT, encoding: 'utf8' })
        .split(/\r?\n/)
        .filter(Boolean);

      for (const file of tracked) {
        assert.notEqual(file, 'repos.local.json', 'repos.local.json must never be tracked in git');
        if (file.startsWith('repos/')) {
          assert.equal(file, 'repos/.gitkeep', `Private external brain "${file}" must not be tracked in git`);
        }
      }
    }
  });

  it('enforces file-size budgets to prevent bloat', () => {
    const visionLines = lineCount(path.join(HOME_ROOT, 'VISION.md'));
    assert.ok(visionLines <= 80, `VISION.md has ${visionLines} lines (max 80)`);

    for (const file of listFiles(path.join(HOME_ROOT, 'core'), ['.ts'])) {
      const lines = lineCount(file);
      assert.ok(lines <= 350, `${path.relative(HOME_ROOT, file)} has ${lines} lines (max 350)`);
    }

    for (const adapter of ['antigravity', 'claude-code']) {
      const hooksDir = path.join(HOME_ROOT, 'adapters', adapter, 'hooks');
      for (const file of listFiles(hooksDir, ['.ts'])) {
        const lines = lineCount(file);
        assert.ok(lines <= 150, `${path.relative(HOME_ROOT, file)} has ${lines} lines (max 150)`);
      }
    }
  });

  it('forbids hardcoded machine paths in tracked source, adapters, and templates', () => {
    const rootsToScan = [
      path.join(HOME_ROOT, 'core'),
      path.join(HOME_ROOT, 'adapters'),
      path.join(HOME_ROOT, 'templates'),
    ];
    const singleFiles = ['README.md', 'VISION.md', 'BACKLOG.md', 'repos.local.example.json'].map((f) =>
      path.join(HOME_ROOT, f)
    );

    const files = [
      ...singleFiles.filter((f) => existsSync(f)),
      ...rootsToScan.flatMap((dir) => listFiles(dir)),
    ];

    const hardcodedMachinePath = /(?:\b[A-Za-z]:(?:\\|\/(?!\/))|\/(?:Users|home)\/[a-zA-Z0-9._-]+\/)/;
    for (const file of files) {
      const content = readFileSync(file, 'utf8');
      assert.equal(
        hardcodedMachinePath.test(content),
        false,
        `${path.relative(HOME_ROOT, file)} contains a hardcoded machine path`
      );
    }
  });
});
```

### File: `tests/harness.test.ts`

```ts
import assert from 'node:assert/strict';
import { execFileSync, spawnSync } from 'node:child_process';
import { cpSync, existsSync, mkdirSync, mkdtempSync, rmSync, writeFileSync } from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { after, before, describe, it } from 'node:test';
import { checkFileWrite, checkShellCommand } from '../core/audit-check.ts';
import {
  CONFIG_ENV_VAR,
  HOME_ENV_VAR,
  HOME_ROOT,
  loadReposConfig,
  REPOS_DIR_ENV_VAR,
  resolvePolicy,
} from '../core/resolve-policy.ts';
import { detectPackageManager, findAstGrepBin } from '../core/verify-runner.ts';

interface HookRunResult {
  status: number | null;
  stdout: string;
  stderr: string;
  json: Record<string, unknown>;
}

function runHook(
  adapterDir: string,
  scriptRelPath: string,
  stdinPayload: Record<string, unknown>,
  envExtra: Record<string, string>
): HookRunResult {
  const res = spawnSync('node', [scriptRelPath], {
    cwd: adapterDir,
    input: JSON.stringify(stdinPayload),
    encoding: 'utf8',
    timeout: 30_000,
    env: { ...process.env, ...envExtra },
  });

  const stdout = (res.stdout ?? '').trim();
  const stderr = (res.stderr ?? '').trim();
  assert.equal(
    res.status,
    0,
    `Hook ${scriptRelPath} exited with ${res.status}. stderr: ${stderr}\nstdout: ${stdout}`
  );
  assert.ok(stdout.length > 0, `Hook ${scriptRelPath} produced empty stdout`);
  return { status: res.status, stdout, stderr, json: JSON.parse(stdout) as Record<string, unknown> };
}

function initGitRepo(dir: string, remoteUrl?: string): void {
  mkdirSync(dir, { recursive: true });
  execFileSync('git', ['init'], { cwd: dir, stdio: 'ignore' });
  execFileSync('git', ['config', 'user.email', 'test@agent-home.local'], { cwd: dir, stdio: 'ignore' });
  execFileSync('git', ['config', 'user.name', 'agent-home-test'], { cwd: dir, stdio: 'ignore' });
  if (remoteUrl) {
    execFileSync('git', ['remote', 'add', 'origin', remoteUrl], { cwd: dir, stdio: 'ignore' });
  }
  writeFileSync(path.join(dir, 'README.md'), '# test repo\n', 'utf8');
  execFileSync('git', ['add', '.'], { cwd: dir, stdio: 'ignore' });
  execFileSync('git', ['commit', '-m', 'init'], { cwd: dir, stdio: 'ignore' });
}

describe('Home Repo Layer 1 harness self-test', () => {
  let tmpRoot = '';
  let auditedRepo = '';
  let unknownRepo = '';
  let permittedRepo = '';
  let testReposDir = '';
  let testConfigPath = '';
  let fakeArtifactsDir = '';
  let testEnv: Record<string, string> = {};

  before(() => {
    tmpRoot = mkdtempSync(path.join(os.tmpdir(), 'agent-home-test-'));
    auditedRepo = path.join(tmpRoot, 'audited-payments');
    unknownRepo = path.join(tmpRoot, 'mystery-service');
    permittedRepo = path.join(tmpRoot, 'open-playground');
    testReposDir = path.join(tmpRoot, 'external-brains');
    fakeArtifactsDir = path.join(tmpRoot, 'artifacts');
    testConfigPath = path.join(tmpRoot, 'repos.local.json');

    initGitRepo(auditedRepo, 'https://github.com/acme-corp/audited-payments.git');
    initGitRepo(unknownRepo);
    initGitRepo(permittedRepo, 'https://github.com/personal/open-playground.git');

    writeFileSync(path.join(permittedRepo, 'AGENTS.md'), '# Permitted Repo Rules\n', 'utf8');
    execFileSync('git', ['add', 'AGENTS.md'], { cwd: permittedRepo, stdio: 'ignore' });
    execFileSync('git', ['commit', '-m', 'add AGENTS.md'], { cwd: permittedRepo, stdio: 'ignore' });

    const auditedBrain = path.join(testReposDir, 'audited-payments');
    cpSync(path.join(HOME_ROOT, 'templates', 'ts-node'), auditedBrain, { recursive: true });
    writeFileSync(
      path.join(auditedBrain, 'PROFILE.md'),
      '# audited-payments Profile\nNever leak PII in logs.\n',
      'utf8'
    );
    writeFileSync(
      path.join(auditedBrain, 'GOTCHAS.md'),
      '- Always validate idempotency keys.\n',
      'utf8'
    );

    writeFileSync(
      testConfigPath,
      JSON.stringify(
        {
          defaultMode: 'external-only',
          maxVerifyRetries: 2,
          matchers: [
            { remotePattern: 'github\\.com[:/]acme-corp/.*', mode: 'external-only' },
            { remotePattern: 'github\\.com[:/]personal/.*', mode: 'in-repo' },
          ],
          overrides: {},
        },
        null,
        2
      ),
      'utf8'
    );

    testEnv = {
      [CONFIG_ENV_VAR]: testConfigPath,
      [REPOS_DIR_ENV_VAR]: testReposDir,
    };
  });

  after(() => {
    if (tmpRoot) rmSync(tmpRoot, { recursive: true, force: true });
  });

  it('Contract 1: resolves policy fail-safely (unknown & audited -> external-only, permitted -> in-repo)', () => {
    const prevRepos = process.env[REPOS_DIR_ENV_VAR];
    process.env[REPOS_DIR_ENV_VAR] = testReposDir;
    try {
      const unknownPol = resolvePolicy(unknownRepo, testConfigPath);
      assert.equal(unknownPol.mode, 'external-only');
      assert.equal(unknownPol.hasExternalProfile, false);

      const auditedPol = resolvePolicy(auditedRepo, testConfigPath);
      assert.equal(auditedPol.mode, 'external-only');
      assert.equal(auditedPol.hasExternalProfile, true);
      assert.equal(auditedPol.hasExternalAstGrep, true);

      const permittedPol = resolvePolicy(permittedRepo, testConfigPath);
      assert.equal(permittedPol.mode, 'in-repo');
      assert.equal(permittedPol.hasInRepoHarness, true);
    } finally {
      if (prevRepos === undefined) delete process.env[REPOS_DIR_ENV_VAR];
      else process.env[REPOS_DIR_ENV_VAR] = prevRepos;
    }
  });

  it('Contract 2: audit-check blocks .agents/ and AGENTS.md in external-only and allows normal code & in-repo', () => {
    assert.equal(checkFileWrite(auditedRepo, path.join(auditedRepo, 'AGENTS.md'), testConfigPath).allowed, false);
    assert.equal(
      checkFileWrite(auditedRepo, path.join(auditedRepo, '.agents', 'skills', 'x', 'SKILL.md'), testConfigPath).allowed,
      false
    );
    assert.equal(checkFileWrite(auditedRepo, path.join(auditedRepo, 'src', 'index.ts'), testConfigPath).allowed, true);
    assert.equal(checkFileWrite(permittedRepo, path.join(permittedRepo, 'AGENTS.md'), testConfigPath).allowed, true);

    assert.equal(
      checkShellCommand(auditedRepo, `echo "${HOME_ROOT}"; touch AGENTS.md`, testConfigPath).allowed,
      false
    );
    assert.equal(
      checkShellCommand(auditedRepo, `cp "${path.join(HOME_ROOT, 'VISION.md')}" ./AGENTS.md`, testConfigPath).allowed,
      false
    );
    assert.equal(
      checkShellCommand(auditedRepo, 'New-Item -ItemType File my-agents.md', testConfigPath).allowed,
      true
    );
  });

  it('Contract 3: Antigravity adapter translates SessionStart, PreToolUse, and Stop cleanly', () => {
    const agDir = path.join(HOME_ROOT, 'adapters', 'antigravity');
    if (!existsSync(agDir)) return;

    const onboarded = runHook(agDir, './hooks/session-start.ts', { cwd: auditedRepo }, testEnv);
    const steps = onboarded.json.injectSteps as Array<{ systemMessage: { systemMessage: string } }>;
    assert.equal(steps.length, 1);
    assert.match(steps[0].systemMessage.systemMessage, new RegExp(`${HOME_ENV_VAR}:`));
    assert.match(steps[0].systemMessage.systemMessage, /Never leak PII in logs/);

    const unonboarded = runHook(agDir, './hooks/session-start.ts', { cwd: unknownRepo }, testEnv);
    const uSteps = unonboarded.json.injectSteps as Array<{ systemMessage: { systemMessage: string } }>;
    assert.match(uSteps[0].systemMessage.systemMessage, /`onboard`/);
    assert.match(uSteps[0].systemMessage.systemMessage, /`repo-readiness`/);

    const deny = runHook(
      agDir,
      './hooks/pre-tool-audit.ts',
      { cwd: auditedRepo, toolCall: { name: 'write_file', args: { Path: path.join(auditedRepo, 'AGENTS.md') } } },
      testEnv
    );
    assert.equal(deny.json.decision, 'deny');

    const allow = runHook(
      agDir,
      './hooks/pre-tool-audit.ts',
      { cwd: auditedRepo, toolCall: { name: 'write_file', args: { Path: path.join(auditedRepo, 'src', 'ok.ts') } } },
      testEnv
    );
    assert.equal(allow.json.decision, 'allow');

    const cleanStop = runHook(
      agDir,
      './hooks/stop-verify.ts',
      {
        cwd: auditedRepo,
        conversationId: 'ag-clean',
        artifactDirectoryPath: fakeArtifactsDir,
        terminationReason: 'NO_TOOL_CALL',
        continuationActive: false,
      },
      testEnv
    );
    assert.deepEqual(cleanStop.json, {});
  });

  it('Contract 4: Claude Code adapter translates SessionStart and PreToolUse cleanly', () => {
    const ccDir = path.join(HOME_ROOT, 'adapters', 'claude-code');
    if (!existsSync(ccDir)) return;

    const session = runHook(ccDir, './hooks/session-start.ts', { cwd: auditedRepo, session_id: 'cc-1' }, testEnv);
    const out = session.json.hookSpecificOutput as { hookEventName: string; additionalContext: string };
    assert.equal(out.hookEventName, 'SessionStart');
    assert.match(out.additionalContext, /Never leak PII in logs/);

    const deny = runHook(
      ccDir,
      './hooks/pre-tool-audit.ts',
      { cwd: auditedRepo, tool_name: 'Write', tool_input: { file_path: path.join(auditedRepo, 'CLAUDE.md') } },
      testEnv
    );
    const denyOut = deny.json.hookSpecificOutput as { permissionDecision: string };
    assert.equal(denyOut.permissionDecision, 'deny');

    const allow = runHook(
      ccDir,
      './hooks/pre-tool-audit.ts',
      { cwd: auditedRepo, tool_name: 'Write', tool_input: { file_path: path.join(auditedRepo, 'src', 'app.ts') } },
      testEnv
    );
    assert.deepEqual(allow.json, {});
  });

  it('Contract 5: Stop gate catches failing checks, enforces retry cap, and passes when fixed', () => {
    const agDir = path.join(HOME_ROOT, 'adapters', 'antigravity');
    if (!existsSync(agDir)) return;

    const convId = 'test-conv-stop-gate';
    const srcDir = path.join(auditedRepo, 'src');
    mkdirSync(srcDir, { recursive: true });
    const badFile = path.join(srcDir, 'payment.ts');

    const hasAstGrep = Boolean(findAstGrepBin());
    const auditedBrain = path.join(testReposDir, 'audited-payments');

    if (!hasAstGrep) {
      // Offline fallback: verify deterministic failure/fix/retry-cap via verify.mjs
      writeFileSync(
        path.join(auditedBrain, 'verify.mjs'),
        `import { readFileSync } from 'node:fs';\nimport path from 'node:path';\nconst txt = readFileSync(path.join(process.env.AGENT_HOME_TARGET_CWD, 'src', 'payment.ts'), 'utf8');\nif (txt.includes('console.log')) { console.error('no-console-log violation'); process.exit(1); }\nprocess.exit(0);\n`,
        'utf8'
      );
    }

    writeFileSync(
      badFile,
      'export function charge(input: unknown) {\n  const val = input as any;\n  console.log(val);\n  return val;\n}\n',
      'utf8'
    );

    const fail1 = runHook(
      agDir,
      './hooks/stop-verify.ts',
      {
        cwd: auditedRepo,
        conversationId: convId,
        artifactDirectoryPath: fakeArtifactsDir,
        terminationReason: 'NO_TOOL_CALL',
        continuationActive: false,
      },
      testEnv
    );
    assert.equal(fail1.json.decision, 'continue');
    assert.match(String(fail1.json.reason), /no-console-log/);
    assert.match(String(fail1.json.reason), /attempt 1\/2/);

    const fail2 = runHook(
      agDir,
      './hooks/stop-verify.ts',
      {
        cwd: auditedRepo,
        conversationId: convId,
        artifactDirectoryPath: fakeArtifactsDir,
        terminationReason: 'NO_TOOL_CALL',
        continuationActive: true,
      },
      testEnv
    );
    assert.equal(fail2.json.decision, 'continue');
    assert.match(String(fail2.json.reason), /attempt 2\/2/);

    const capped = runHook(
      agDir,
      './hooks/stop-verify.ts',
      {
        cwd: auditedRepo,
        conversationId: convId,
        artifactDirectoryPath: fakeArtifactsDir,
        terminationReason: 'NO_TOOL_CALL',
        continuationActive: true,
      },
      testEnv
    );
    assert.deepEqual(capped.json, {});

    writeFileSync(badFile, 'export function charge(input: unknown): string {\n  return String(input);\n}\n', 'utf8');
    const fixed = runHook(
      agDir,
      './hooks/stop-verify.ts',
      {
        cwd: auditedRepo,
        conversationId: convId,
        artifactDirectoryPath: fakeArtifactsDir,
        terminationReason: 'NO_TOOL_CALL',
        continuationActive: false,
      },
      testEnv
    );
    assert.deepEqual(fixed.json, {});
  });

  it('Contract 6: resolve-policy handles malformed JSON, invalid regexes, and lockfile package-manager detection', () => {
    const brokenJsonPath = path.join(tmpRoot, 'broken.json');
    writeFileSync(brokenJsonPath, '{ not valid json', 'utf8');
    const brokenPolicy = resolvePolicy(auditedRepo, brokenJsonPath);
    assert.equal(brokenPolicy.mode, 'external-only');
    assert.equal(brokenPolicy.maxVerifyRetries, 3);

    const edgeConfigPath = path.join(tmpRoot, 'edge.json');
    writeFileSync(
      edgeConfigPath,
      JSON.stringify({
        defaultMode: 'external-only',
        matchers: [
          { remotePattern: '[unclosed-regex', mode: 'in-repo' },
          { remotePattern: 'github\\.com[:/]personal/.*', mode: 'in-repo' },
          { remotePattern: 'github\\.com[:/]personal/.*', mode: 'in-repo' },
        ],
        overrides: { 'mystery-service': { mode: 'in-repo', maxVerifyRetries: 5 } },
      }),
      'utf8'
    );
    assert.equal(loadReposConfig(edgeConfigPath).matchers?.length, 2);
    assert.equal(resolvePolicy(unknownRepo, edgeConfigPath).mode, 'in-repo');

    const pnpmDir = path.join(tmpRoot, 'pm-pnpm');
    const yarnDir = path.join(tmpRoot, 'pm-yarn');
    const npmDir = path.join(tmpRoot, 'pm-npm');
    mkdirSync(pnpmDir, { recursive: true });
    mkdirSync(yarnDir, { recursive: true });
    mkdirSync(npmDir, { recursive: true });
    writeFileSync(path.join(pnpmDir, 'pnpm-lock.yaml'), 'lockfileVersion: 9.0\n', 'utf8');
    writeFileSync(path.join(yarnDir, 'yarn.lock'), '# yarn\n', 'utf8');

    assert.equal(detectPackageManager(pnpmDir).name, 'pnpm');
    assert.equal(detectPackageManager(yarnDir).name, 'yarn');
    assert.equal(detectPackageManager(npmDir).name, 'npm');
  });
});
```

---

## 3. Optional External Playwright Tooling (`tools/playwright/`)

Scaffold only when the user enables external zero-repo-pollution frontend verification (referenced by `WORKSPACE.md` → `External Playwright Path`).

### File: `tools/playwright/README.md`

````markdown
# External Playwright Verification Harness

Provides a shared Playwright installation outside audited work repositories so `feature-verify` can run Tier 2 browser probes without modifying any target repo's `package.json` or lockfile.

## Setup

```bash
cd "$AGENT_HOME_ROOT/tools/playwright"
npm install
npx playwright install chromium
```
````

### File: `tools/playwright/package.json`

```json
{
  "name": "agent-home-playwright",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "dependencies": {
    "playwright": "^1.52.0"
  }
}
```
