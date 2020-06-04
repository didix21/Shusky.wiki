## Installation overview

Shusky requires a `.shusky.yml` file. This file must contain the hooks you want to install. If the hook is not defined in this file shusky is not going to install it. If you delete a hook from the `.shusky.yml` that was previously installed and run `shusky install` is going to delete it.

For installing shusky you must run:
```bash
swift run -c release shusky install
```

## Flags


<details><summary><code>--all</code>: Install all git hooks.</summary>
<p>

```bash
swift run -c release shusky install --all
```
</p>
</details>


## Subcommands

<details><summary><code>-h, --help</code>: will display help</summary>
<p>

```bash
swift run -c release shusky install -h
```
</p>
</details>

<details><summary><code>--package-path</code>: Set Swift Package Manager path, if Package.swift is not in the root.</summary>

<p>

```bash
swift run -c release --package-path BuildTools shusky install --package-path BuildTools
```
</p>
</details>




