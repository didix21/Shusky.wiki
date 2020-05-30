## Table of contents

- [Overview](#overview)
- [Available hooks](#available-hooks)
- [Shusky config keys](#shusky-config-keys)
    - [Run](#run)

## Overview

Example of `.shusky.yml` configuration:

```yaml
pre-push:
    - set -o pipefail && swift test 2>&1 | xcpretty --color
pre-commit:
    - swift run -c release swiftformat .
    - swift run -c release swiftlint lint .
    - git add -A
```

## Avaialable hooks

* applypatch-msg
* pre-applypatch
* post-applypatch
* pre-commit
* pre-merge-commit
* prepare-commit-msg
* commit-msg
* post-commit
* pre-rebase
* post-checkout
* post-merge
* pre-push

## Shusky config keys

<details><summary><code>verbose: bool</code>: Set if all commands are verbose or not. By default is true. It doesn't need to define if you want that all commands become verbose.</summary>
<p>

```yaml
verbose: false
pre-push:
    - set -o pipefail && swift test 2>&1 | xcpretty --color
pre-commit:
    - swift run -c release swiftformat .
    - swift run -c release swiftlint lint .
    - git add -A
```
</p>
</details>

### Run
<details><summary><code>run</code>: Special command for running advanced configurations in commands</summary>
<p>

```yaml
pre-commit:
    - swift run -c release --package-path BuildTools swiftformat .
    - swift run -c release --package-path BuildTools swiftlint lint .
    - run: 
        command: set -o pipefail && swift test 2>&1 | xcpretty --color
        verbose: false
        critical: false
```
</p>
</details>

<details><summary><code>verbose: bool</code>: Set if a concrete command is verbose or not.</summary>
<p>

```yaml
pre-commit:
    - swift run -c release --package-path BuildTools swiftformat .
    - swift run -c release --package-path BuildTools swiftlint lint .
    - run: 
        command: set -o pipefail && swift test 2>&1 | xcpretty --color
        verbose: false
```
</p>
</details>

<details><summary><code>critical: bool</code>: Set if a concrete command is critical or not. If not critical and the command fail will keep executing git hook. By default is true and there is no need to define it if you want that git hook stops when a command fails.</summary>
<p>

```yaml
pre-commit:
    - swift run -c release --package-path BuildTools swiftformat .
    - swift run -c release --package-path BuildTools swiftlint lint .
    - run: 
        command: set -o pipefail && swift test 2>&1 | xcpretty --color
        critical: false
```

If command fails will warn you:
![warn](https://github.com/didix21/Shusky/tree/master/docs/images/warn.png)

</p>
</details>
