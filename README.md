<div align="center">
<img src="public/banner.svg" alt="banner" width="100%" />
<img src="public/version-badge.svg" alt="banner" height="25" />
<img src="public/status-badge.svg" alt="banner" height="25" />
<img src="public/framework-badge.svg" alt="banner" height="25" />
</div>

A self-contained toolkit built in [Sesi](https://www.npmjs.com/package/@misterscan/sesi) for (but not limited to) shell automation, git workflows, process management, scheduling, and file operations.

## Structure

```
index.sesi           Main automation library — git, npm, brew, HTTP, encryption,
                      process health, scheduling, backups, and more
example.sesi         Safe, read-only example script run via `npm start`
env.example          Environment variable template
```

## Setup

```bash
sesi install Misterscan/shell-automation#v1.0.6
cp sesi_modules/shell-automation/env.example .env   # then fill in real values
```

If installing via Github directly:

```bash
git clone https://github.com/Misterscan/shell-automation.git
cd shell-automation
npm install
cp env.example .env
```

`.env` is auto-encrypted via `dotenvx` at runtime; `GEMINI_API_KEY` and `SESI_PASSWORD` are resolved automatically. `SESI_SAFE_MODE` is set to `false` for shell access (you can set this to `false` manually and run `l` or `--local` in your scripts for temporary unsandboxed access at runtime.)

## Commands (Local Use)

Run the default script (`example.sesi`):

```bash
npm start
```

Run any Sesi file directly:

```bash
npm run sesi <filename>.sesi
```

Run inline Sesi code:

```bash
npm run eval "print 'Hello from eval'"
```

Show CLI help:

```bash
npm run help
```

Lint the workspace:

```bash
npm run lint
```

Encrypt / decrypt a file (AES-256-CBC):

```bash
npm run encrypt <filename>
npm run decrypt <filename>
```

## Using the library (`sesi install`)

Import whichever functions you need from `index.sesi` with a destructured import:

```sesi
allow "shell-automation" in with {
    health_check, count_files, env_get, backup_dir
}

health_check(["node", "npm"])
count_files("./", "sesi")
env_get("USER")
backup_dir("./bin", "./backups_safe")
```

You can also import the whole module under a namespace instead:

```sesi
allow "shell-automation" in with shell

shell.health_check(["node", "npm"])
shell.backup_dir("./bin", "./backups_safe")
```

`shell_tools()` (also in `index.sesi`) registers every function above via `define_tool` for agent/tool-calling runtimes.

> You can also import the file locally by calling the file directly in your script with `allow "index" in with {...} or Name`.

### Function reference (`index.sesi`)

**Git & packaging**
| Function | Purpose |
|---|---|
| `git_commit_and_push(message)` | `git add`, `commit`, and `push` in one call |
| `zip_directory(sourceDir, zipPath)` | Compress a folder to a zip (zip or PowerShell fallback) |
| `run_command_log(command, logPath)` | Execute a shell command and log its output |

**HTTP & downloads**
| Function | Purpose |
|---|---|
| `download_from(url, outputPath)` | Download a file via curl |
| `upload_to(url, filePath)` | Upload a file via curl POST |
| `POST(url, apiKey, contentType, userAgent, data)` | Native HTTP POST with optional bearer auth |
| `GET(url)` | Native HTTP GET |

**Package managers**
| Function | Purpose |
|---|---|
| `brew_check_updates()` / `brew_update_all()` | Check/update Homebrew formulae and casks |
| `brew_install(pkg)` / `brew_update_package(pkg)` | Install/update a single Homebrew package |
| `update_node_dependencies()` | Update via `npm` or `yarn`, auto-detected |
| `npm_install(pkg?, global?)` / `npm_uninstall(pkg, global)` / `npm_update()` | Manage npm dependencies |
| `npm_audit_and_fix()` | Run `npm audit` and auto-apply fixes |
| `npm_run(scriptName)` | Run an npm script and capture output |
| `run_sesi(scriptPath, localMode, checkMode, logPath?)` | Run a Sesi script with logging and sandbox controls |

**Directory watching & scheduling**
| Function | Purpose |
|---|---|
| `snapshot_dir(dir)` / `watch_dir(dir, stateFile, intervalMs, maxChecks, onChange)` | Poll a directory for changes and react |
| `spawn_watch_dir(dir, stateFile, intervalMs, onChange)` | Run a directory watcher as a background process |
| `run_after(delayMs, command)` | Run a command once after a delay |
| `run_interval(command, intervalMs, repetitions)` | Run a command repeatedly on an interval |
| `spawn_scheduled(command, intervalMs, repetitions, workerPath)` | Run a repeating schedule as a background process |

**Environment & process health**
| Function | Purpose |
|---|---|
| `env_get(name)` / `env_set(name, value)` / `env_list()` | Cross-platform environment variable access |
| `process_running(name)` / `health_check(names)` | Check if process(es) are running |
| `kill_process(name)` / `restart_process(name, startCommand)` | Terminate/restart a process by name |

**Files & backups**
| Function | Purpose |
|---|---|
| `backup_dir(sourceDir, backupFolder)` | Timestamped zip backup of a directory |
| `scan_files(rootDir, extension)` / `count_files(rootDir, extension)` | Recursively find/count files by extension |
| `diff_files(fileA, fileB, reportPath)` | Unified diff between two files |

**Encryption**
| Function | Purpose |
|---|---|
| `encrypt_file(filePath, password)` / `decrypt_file(filePath, password)` | AES-256-CBC encrypt/decrypt a file in-place |
| `with_encrypted(filePath, password, command)` | Encrypt → run command → decrypt |
| `with_decrypted(filePath, password, command)` | Decrypt → run command → re-encrypt |
| `encrypt_dir(dir, password)` / `decrypt_dir(dir, password)` | Batch encrypt/decrypt files in a directory |

**Tool registry**
| Function | Purpose |
|---|---|
| `shell_tools()` | Registers every function above as a named, described tool (for agent/tool-calling use) |
