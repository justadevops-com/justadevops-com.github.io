---
title: "tflocker: lock a Terraform state by hand"
date: 2026-12-24
summary: A small command-line tool that stops anyone from running plan or apply on a Terraform or OpenTofu state until you remove the lock.
---

Terraform and OpenTofu lock a state while they work on it, then release it as soon as they finish. Sometimes you need the lock to last longer: during a migration, an incident or a deployment freeze.

They have a command to remove a lock, `force-unlock`, but none to create one. I built [tflocker](https://github.com/justadevops-com/tflocker) to do that.

## Lock a state

Run `tflocker` from the folder that contains your `backend.tf`, with a message for your teammates:

```console
$ tflocker "Database migration, ask Victor"
Lock information:
	ID: 8601cc01-623e-484a-bc7d-0c8639f449c3
	Operation: Manual lock
	Info: Database migration, ask Victor
	Who: victor
	Version: 1.0.0
	Created: 2026-12-24T16:18:47Z
	Path: my-states/network/terraform.tfstate
```

From then on, `plan` and `apply` fail on that state, and the error shows who locked it and why.

If the state is already locked, `tflocker` stops and leaves the existing lock in place.

## Check, update or remove the lock

```sh
tflocker --print
tflocker --update "Migration done, checking the data"
tflocker --delete
```

`--update` only changes locks created by `tflocker`. `--delete` shows the lock and asks you to confirm.

**Be careful with `--delete`:** it can remove any lock, including one held by a running `apply`. Before you confirm, check that `Operation` says `Manual lock`.

## How it works

`tflocker` reads the `backend` block to find your state, then writes the lock where Terraform and OpenTofu look for it. Your teammates don't need to install anything.

## Before you use it

- It currently only supports the `s3` backend.
- Backend values must be written in the file. Values passed with `-backend-config` are not read.
- If someone starts an `apply` at the same moment as you create a lock, one lock can overwrite the other. Run `tflocker --print` afterwards to check that yours is in place.

## Install it

You need Python 3.11 or later, and AWS credentials that can access the lock.

```sh
uv tool install git+https://github.com/justadevops-com/tflocker
pip install git+https://github.com/justadevops-com/tflocker
```

The [README](https://github.com/justadevops-com/tflocker#readme) covers the AWS permissions and the other options.
