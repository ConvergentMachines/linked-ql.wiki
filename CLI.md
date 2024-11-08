
The Linked QL CLI is a beautiful little utility that comes with your Linked QL installation. It gives you a seamless command-line interface over some of Linked QL's most powerful features: Automatic Schema Savepoints and Rollbacks and Diff-Based Migrations!

The command name is `linkedql`.

## Overview

The `linkedql` command operates at the scope of your Linked QL installation, and so, for non-global installation of Linked QL, you'll need the `npx` prefix to run. E.g.

```cmd
npx linkedql commit
```

If you have chosen a different location for your "database" directory (where you have your `schema.json` and `driver.js` files defined) other than the default `./database` location, you can use the `--dir` flag along with each command to point Linked QL to this location:

```cmd
npx linkedql commit --dir="./src/database-stuff"
```

*(Relative paths will resolve against your current working directory (CWD).)*

To turn off prompts and get Linked QL to take a predefined *sensible-default* action, use the flag `--yes`:

```cmd
npx linkedql commit --yes
```

## Commands

+ Command: [`linkedql commit`](LinkedQL-Commit)
+ Command: [`linkedql rollback`](LinkedQL-Rollback)
+ Command: [`linkedql rollforward`](LinkedQL-Rollforward)
+ Command: [`linkedql restore`](LinkedQL-Restore)
+ Command: [`linkedql refresh`](LinkedQL-Refresh)
+ Command: [`linkedql generate`](LinkedQL-Generate)
+ Command: [`linkedql savepoints`](LinkedQL-Savepoints)
+ Command: [`linkedql dump-histories`](LinkedQL-Dump-Histories)
+ Command: [`linkedql clear-histories`](LinkedQL-Clear-Histories)
+ Command: [`linkedql replicate`](LinkedQL-Replicate)