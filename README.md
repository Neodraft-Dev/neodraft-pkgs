# neodraft-pkgs

The community list of Neodraft **Doodles** (`.doodle`, blocks) and **Buckrams** (`.buckram`, tools).
Neodraft downloads `index.json` only when someone opens **Browse community packages**: an anonymous HTTPS GET with no account, cookies or tracking.

## Publish a package

1. Build your package in Neodraft (**Packages → Build from folder…**) and attach the `.doodle`/`.buckram` file to a **GitHub release** in your own repo (free).
2. Open a pull request here that adds:
   - `packages/<id>/package.json` (the first time only):
     ```json
     { "id": "hello-shapes", "name": "Hello Shapes", "kind": "doodle",
       "description": "Area and perimeter blocks.", "owners": ["your-github-name"] }
     ```
   - `packages/<id>/<version>.json`:
     ```json
     { "version": "1.0.0", "url": "https://github.com/you/hello-shapes/releases/download/v1.0.0/hello-shapes.doodle",
       "sha256": "<shasum -a 256 hello-shapes.doodle>", "neodraft": ">=0.1.0 <1.0.0" }
     ```
3. The bots do the rest:

| Bot | One job |
|---|---|
| schema-bot | Files are well-formed, and published versions are never changed or removed |
| owner-bot | You own the id (the first PR to an id claims it) |
| hash-bot | Downloads the file and checks the SHA-256, the `NDPK` header and the manifest |
| merge-bot | Turns on auto-merge; GitHub merges once the three checks pass |
| index-bot | Rebuilds `index.json` after every merge |

Neodraft also scans every package on the person's computer before loading it and asks before a package touches files, the internet or other programs. The registry checks are a first line, not the only one.

## Repository settings (one-time, free)

- Settings → General: **Allow auto-merge** on, squash merging only.
- Branch protection for `main`: require the status checks `schema-bot / check`, `owner-bot / check` and `hash-bot / check`, and require branches to be up to date.
- Actions → General → Workflow permissions: read and write (for index-bot).

Format details: see https://neodraft.pages.dev/docs/packages.html.
