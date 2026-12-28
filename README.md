# MooShell 🐮

I like nushell's approach to shelling a lot, however it has accumulated too many
features, so even if it has such a nice idea in the core, it is too bloated
🐮. I believe we can trim the excess fat and end up with a nice shell
language.


## Philosophy

In my opinion the bloat is caused by a misdirection in how much nushell should do
and was fueled by AI slop crisis we are in right now. So in this repo, we value
elegance, minimalism, and human-crafted code.


## Removed
Removed:
- MCP
- idx
- explore
- tui
- native clipboard
- system-clipboard feature
- generate completions
- polars plugin
- query plugin
- matrix
- random pass
- config flatten

Remove TODO(maybe):
- run
- nu-check examples
- @structured
- record * commands

Wishlist
- better plugin interface


## Debloating metrics

nushell is version 0.117.0, which mooshell was forked from. mooshell has
everything in the Removed list taken out.

| Metric                             |   nushell |  mooshell | Change |
| ---------------------------------- | --------: | --------: | -----: |
| Clean release build                |     444 s |     285 s |   -36% |
| Packages in `Cargo.lock`           |     1,032 |       700 |   -32% |
| `nu` binary (release)              |  85.4 MiB |  61.5 MiB |   -28% |
| Target directory (release)         | 2,073 MiB | 1,509 MiB |   -27% |
| Crates compiled for `nu`           |       591 |       447 |   -24% |
| Lines of Rust                      |   496,051 |   409,959 |   -17% |
| Peak memory at startup             |  32.1 MiB |  28.6 MiB |   -11% |
| Built-in commands                  |       542 |       489 |   -10% |
| Startup, no config                 |   15.0 ms |   14.1 ms |    -6% |

### After each removal

Each row includes the removals above it.

| Removed                  |   Lines | Packages | Crates | Release build | `nu` binary |
| ------------------------ | ------: | -------: | -----: | ------------: | ----------: |
| (nushell)                | 496,051 |    1,032 |    591 |         444 s |    85.4 MiB |
| MCP                      | 493,278 |    1,021 |    561 |         401 s |    77.5 MiB |
| idx                      | 490,959 |      982 |    516 |         325 s |    69.6 MiB |
| explore, tui             | 462,337 |      941 |    480 |         312 s |    64.1 MiB |
| native clipboard         | 461,666 |      941 |    461 |         297 s |    63.0 MiB |
| system-clipboard feature | 461,654 |      920 |    461 |         294 s |    63.0 MiB |
| generate completions     | 456,073 |      920 |    461 |         291 s |    62.6 MiB |
| polars plugin            | 416,986 |      753 |    461 |         290 s |    62.6 MiB |
| query plugin             | 413,606 |      709 |    461 |         289 s |    62.6 MiB |
| matrix                   | 410,537 |      701 |    454 |         286 s |    61.7 MiB |
| random pass              | 410,400 |      700 |    447 |         287 s |    61.6 MiB |
| config flatten           | 409,959 |      700 |    447 |         285 s |    61.5 MiB |

<!-- 

## Philosophy

Nu draws inspiration from projects like PowerShell, functional programming languages, and modern CLI tools.
Rather than thinking of files and data as raw streams of text, Nu looks at each input as something with structure.
For example, when you list the contents of a directory what you get back is a table of rows, where each row represents an item in that directory.
These values can be piped through a series of steps, in a series of commands called a 'pipeline'.

### Pipelines

In Unix, it's common to pipe between commands to split up a sophisticated command over multiple steps.
Nu takes this a step further and builds heavily on the idea of _pipelines_.
As in the Unix philosophy, Nu allows commands to output to stdout and read from stdin.
Additionally, commands can output structured data (you can think of this as a third kind of stream).
Commands that work in the pipeline fit into one of three categories:

-   Commands that produce a stream (e.g., `ls`)
-   Commands that filter a stream (e.g., `where type == "dir"`)
-   Commands that consume the output of the pipeline (e.g., `table`)

Commands are separated by the pipe symbol (`|`) to denote a pipeline flowing left to right.

```shell
ls | where type == "dir" | table
# => ╭────┬──────────┬──────┬─────────┬───────────────╮
# => │ #  │   name   │ type │  size   │   modified    │
# => ├────┼──────────┼──────┼─────────┼───────────────┤
# => │  0 │ .cargo   │ dir  │     0 B │ 9 minutes ago │
# => │  1 │ assets   │ dir  │     0 B │ 2 weeks ago   │
# => │  2 │ crates   │ dir  │ 4.0 KiB │ 2 weeks ago   │
# => │  3 │ docker   │ dir  │     0 B │ 2 weeks ago   │
# => │  4 │ docs     │ dir  │     0 B │ 2 weeks ago   │
# => │  5 │ images   │ dir  │     0 B │ 2 weeks ago   │
# => │  6 │ pkg_mgrs │ dir  │     0 B │ 2 weeks ago   │
# => │  7 │ samples  │ dir  │     0 B │ 2 weeks ago   │
# => │  8 │ src      │ dir  │ 4.0 KiB │ 2 weeks ago   │
# => │  9 │ target   │ dir  │     0 B │ a day ago     │
# => │ 10 │ tests    │ dir  │ 4.0 KiB │ 2 weeks ago   │
# => │ 11 │ wix      │ dir  │     0 B │ 2 weeks ago   │
# => ╰────┴──────────┴──────┴─────────┴───────────────╯
```

Because most of the time you'll want to see the output of a pipeline, `table` is assumed.
We could have also written the above:

```shell
ls | where type == "dir"
```

Being able to use the same commands and compose them differently is an important philosophy in Nu.
For example, we could use the built-in `ps` command to get a list of the running processes, using the same `where` as above.

```shell
ps | where cpu > 0
# => ╭───┬───────┬──────┬───────────┬──────┬─────────┬───────┬────────────┬──────────╮
# => │ # │  pid  │ ppid │   name    │ user │ status  │  cpu  │  cpu_time  │   mem    │
# => ├───┼───────┼──────┼───────────┼──────┼─────────┼───────┼────────────┼──────────┤
# => │ 0 │  2240 │ 9872 │ Slack.exe │ dev  │ Running │ 16.40 │ 1min 12sec │ 178.3 MB │
# => │ 1 │ 16948 │ 9872 │ Slack.exe │ dev  │ Running │ 16.32 │      48sec │ 205.0 MB │
# => │ 2 │ 17700 │ 4632 │ nu.exe    │ dev  │ Running │  3.77 │       2sec │  26.1 MB │
# => ╰───┴───────┴──────┴───────────┴──────┴─────────┴───────┴────────────┴──────────╯
```

### Opening files

Nu can load file and URL contents as raw text or structured data (if it recognizes the format).
For example, you can load a .toml file as structured data and explore it:

```shell
open Cargo.toml
# => ╭──────────────────┬────────────────────╮
# => │ bin              │ [table 1 row]      │
# => │ dependencies     │ {record 25 fields} │
# => │ dev-dependencies │ {record 8 fields}  │
# => │ features         │ {record 10 fields} │
# => │ package          │ {record 13 fields} │
# => │ patch            │ {record 1 field}   │
# => │ profile          │ {record 3 fields}  │
# => │ target           │ {record 3 fields}  │
# => │ workspace        │ {record 1 field}   │
# => ╰──────────────────┴────────────────────╯
```

We can pipe this into a command that gets the contents of one of the columns:

```shell
open Cargo.toml | get package
# => ╭───────────────┬────────────────────────────────────╮
# => │ authors       │ [list 1 item]                      │
# => │ default-run   │ nu                                 │
# => │ description   │ A new type of shell                │
# => │ documentation │ https://www.nushell.sh/book/       │
# => │ edition       │ 2018                               │
# => │ exclude       │ [list 1 item]                      │
# => │ homepage      │ https://www.nushell.sh             │
# => │ license       │ MIT                                │
# => │ metadata      │ {record 1 field}                   │
# => │ name          │ nu                                 │
# => │ repository    │ https://github.com/nushell/nushell │
# => │ rust-version  │ 1.60                               │
# => │ version       │ 0.72.0                             │
# => ╰───────────────┴────────────────────────────────────╯
```

And if needed we can drill down further:

```shell
open Cargo.toml | get package.version
# => 0.72.0
```

### Plugins

Nu supports plugins that offer additional functionality to the shell and follow the same structured data model that built-in commands use. There are a few examples in the `crates/nu_plugins_*` directories.

Plugins are binaries that are available in your path and follow a `nu_plugin_*` naming convention.
These binaries interact with nu via a simple JSON-RPC protocol where the command identifies itself and passes along its configuration, making it available for use.
If the plugin is a filter, data streams to it one element at a time, and it can stream data back in return via stdin/stdout.
If the plugin is a sink, it is given the full vector of final data and is given free reign over stdin/stdout to use as it pleases.

The [awesome-nu repo](https://github.com/nushell/awesome-nu#plugins) lists a variety of nu-plugins while the [showcase repo](https://github.com/nushell/showcase) *shows* off informative blog posts that have been written about Nushell along with videos that highlight technical
topics that have been presented.

## Goals

Nu adheres closely to a set of goals that make up its design philosophy. As features are added, they are checked against these goals.

-   First and foremost, Nu is cross-platform. Commands and techniques should work across platforms and Nu has [first-class support for Windows, macOS, and Linux](devdocs/PLATFORM_SUPPORT.md).

-   Nu ensures compatibility with existing platform-specific executables.

-   Nu's workflow and tools should have the usability expected of modern software in 2022 (and beyond).

-   Nu views data as either structured or unstructured. It is a structured shell like PowerShell.

-   Finally, Nu views data functionally. Rather than using mutation, pipelines act as a means to load, change, and save data without mutable state.

## Contributing

See [Contributing](CONTRIBUTING.md) for details. Thanks to all the people who already contributed!

<a href="https://github.com/nushell/nushell/graphs/contributors">
  <img src="https://contributors-img.web.app/image?repo=nushell/nushell&max=750&columns=20" />
</a>

-->

## License

The project is made available under the MIT license. See the `LICENSE` file for more information. 
