# GitUI With Mouse

A fork of [gitui](https://github.com/gitui-org/gitui) with mouse support.

![demo](./demo.gif)

## What is different?

1. It supports mouse (of course, self explanatory)
2. Panes are split 30:70 instead of 50:50
3. You can open the Log tab on a commit: `gitui --commit <revision>` or `-c` (SHA, branch, tag or e.g. `HEAD~3`)

## Installation

The fastest way is to install with `cargo` (needs Rust 1.88 or newer):

```sh
cargo install --git https://github.com/f4th4n/gitui-with-mouse --locked
```

Then run `gitui` inside any git repository.
