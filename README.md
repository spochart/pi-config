# pi-config

Personal configuration for [pi](https://pi.dev), tracked as a git repo so the same
setup can be installed on any machine. The repo root *is* pi's config directory
(`~/.pi/agent`), so installing it means cloning it into place.

## Installing on a fresh machine

### 1. Prerequisites

- Node.js 22.19 or newer
- pnpm (`settings.json` sets `npmCommand` to `pnpm`)
- Access to this repository. The remote uses SSH, so the machine needs an SSH key
  added to GitHub, or use the HTTPS URL instead.

### 2. Install pi

Check whether pi is already installed. Some servers have a system-wide
installation that this config should use rather than adding a second copy.

```bash
command -v pi && pi --version
```

If that prints a path and a version, skip to step 3. Otherwise install it:

```bash
command -v pi || curl -fsSL https://pi.dev/install.sh | sh
```

See the pi README for the npm and Windows alternatives.

### 3. Clone the config into pi's config directory

```bash
git clone git@github.com:spochart/pi-config.git ~/.pi/agent
```

The target directory must not already exist. If pi has been run before and
created `~/.pi/agent`, move it aside first and copy back any `auth.json` you want
to keep after cloning.

### 4. Start pi

```bash
pi
```

On startup, pi reads `settings.json` and installs the listed packages into
`~/.pi/agent/npm/` with pnpm. If a package fails to install, pi warns about it
and retries on the next start or `/reload`. To install them up front instead:

```bash
pi update --extensions
```

### 5. Log in

- `/login` inside pi to connect the model provider. The config defaults to the
  `opencode-go` provider with the `glm-5.4` model.
- The Linear MCP server in `mcp.json` uses OAuth. Run `/mcp login linear` inside pi
  (or `pi mcp login linear`) to open the authorization page. The MDN server needs no
  authentication.

### 6. Verify

```bash
pi list
```

Inside pi, run `/extensions` and `/skills` to check that the extensions and skills
have loaded.
