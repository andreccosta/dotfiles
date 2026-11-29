# dotfiles

This repo uses [GNU Stow](https://www.gnu.org/software/stow/) to manage symlinks into `$HOME`. Common cross-system files live in the `home` Stow package, and platform-specific packages are only installed on matching systems.

## Install

```console
$ mkdir -p ~/code/src/github.com/andreccosta
$ git clone https://github.com/andreccosta/dotfiles.git ~/code/src/github.com/andreccosta/dotfiles
$ cd ~/code/src/github.com/andreccosta/dotfiles
$ ./install.sh
```

Or directly:

```console
$ ./dot install
```

Install only specific packages when needed:

```console
$ ./dot install home
$ ./dot install home nvim
```

On macOS, then install Brewfile packages and apply defaults:

```console
$ ./dot macos
```

## Sync after changes

```console
$ ./dot install
```

## Update tools

```console
$ ./dot update
```

- macOS: `brew update && brew upgrade`, then `mise up`
- Linux (Debian/Ubuntu): `sudo apt-get update && sudo apt-get upgrade -y`, then `mise up`
- Linux (Arch): `paru -Syu` or `yay -Syu` if available, then `mise up`

After `mise up`, `./dot update` runs `pi update --all` if `pi` is on `PATH`.

## macOS bootstrap

```console
$ ./dot macos
```

## Test

Install the repo-local ShellCheck version and run the tests with mise:

```console
$ mise install
$ mise run test
```

Tests also require `file` and GNU Stow installed on the system. `./test.sh`
still works directly when these dependencies and ShellCheck are on `PATH`.

## Rex

The `rex` package tracks `~/.config/rex/init.lua`. It swaps the default shortcuts:

- **Cmd+N**: new session
- **Cmd+Shift+N**: new app window

Install and reload it with:

```sh
./dot install rex
rex config check
rex config reload
```

### Resuming agents after a server restart

Rex resumes agents through Program Resume (OSC 7577). Claude reports through
the hook Rex installs in `~/.claude/settings.json`; Pi reports natively. Rex
runs a reported command without asking only when a trust rule matches it, so
`init.lua` adds one for `pi --session <uuid>`.

## Agent skills

Shared agent skills live in the `agents` Stow package. See [stow/agents/README.md](stow/agents/README.md) for the `second-opinion` workflow.
