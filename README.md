<p align="center"><img src=".github/header.svg" alt="blood-snippets: Command templates with parameters and a TOML snippet store" width="100%"></p>

# blood-snippets

[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-snippets.svg)](https://bloodpkg.org/pkg/msalexms/blood-snippets/)

[![CI](https://github.com/msalexms/blood-snippets/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-snippets/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-snippets?color=d3202f)](https://github.com/msalexms/blood-snippets/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Command snippets for Blood.**

`{{name:default}}` command templates and a small snippet store that reads and writes the TOML file of ams-term. For programs that let people keep the commands they repeat.

Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.2.0`](https://github.com/msalexms/blood-snippets/tree/v0.2.0). Blood is pre-alpha, so expect this library to change with it.

## Features

- Lists the parameters of a command, each once and in order, with their defaults.
- Fills them with your values or the defaults.
- Leaves Go templates such as Docker's `{{.Names}}` alone.
- Reads and writes the store as TOML.
- `append` adds a snippet without rewriting what the file has.
- Comes with ten starting snippets for system, network, Docker and Git commands.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "snippets", source: .Git { url: "https://github.com/msalexms/blood-snippets", tag: "v0.2.1" } }
]
```

Then run `blood pkg lock`.

## Quick start

Fill a template and round-trip the store:

```blood
namespace app

pub fn main() -> u8 {
    provide { std.sys.Host } {
        let values: Map<str, str> = Map.new()
        values.insert("pod", "api-0")
        let command = snippets.render("kubectl -n {{ns:default}} logs {{pod}}", values)
        say("$command\n")

        let store = snippets.Store.default_seeded()
        let saved = store.to_toml()
        let loaded = try { snippets.Store.from_toml(saved)? } catch { _ => return 1 }
        say("${loaded.snippets.len()} snippets\n")
    }
    0
}

fn say(text: str) needs { std.sys.Stdio } {
    let _ = try { std.sys.Stdio.write_out(std.bytes.of_str(text))?; true } catch { _ => false }
}
```

## Guide

A parameter is `{{name}}` or `{{name:default}}`. The name starts with a letter or `_` and goes on with
letters, digits, `_` or `-`. A placeholder with no value and no default stays as written.

The store does not touch the file system: read and write the TOML text yourself. `from_toml` skips
entries without an `id` or a `command`. To add to a file that somebody edits by hand, use `append`.

## API

| Item | What it does |
| --- | --- |
| `params(command)` | The parameters (`Param`: `name`, `default_value`) |
| `render(command, values)` | The command with the placeholders filled |
| `Snippet`, `Store` | One entry and the list of them |
| `Store.default_seeded()` | The ten starting snippets |
| `Store.from_toml(text)`, `store.to_toml()` | Read (fails with `Invalid`) and write |
| `store.upsert(snippet)`, `store.remove(id)` | Change the list |
| `append(text, snippet)` | The file text with one snippet more |

## Platforms

Windows and Linux. The code makes no system calls; CI runs the tests on Linux. The starting snippets are
commands for Linux servers.

## Limits

- `render` inserts values as they are, without quoting them for a shell.
- `to_toml` writes only the fields of `Snippet`: comments and unknown keys of a file read with
  `from_toml` are not kept.

## Development

```sh
blood pkg fetch
blood test
```

## Related

- [blood-sessions](https://github.com/msalexms/blood-sessions): saved SSH sessions to run the commands on.
- [blood-settings](https://github.com/msalexms/blood-settings): ams-term settings and terminal themes as data.

## Licence

MIT, see [LICENSE](LICENSE).
