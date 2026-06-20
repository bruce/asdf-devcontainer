# asdf-devcontainer

A [Copier](https://copier.readthedocs.io/) template that adds devcontainer configuration to a project, using [asdf](https://asdf-vm.com/) to install tools from the project's `.tool-versions` file.

## Prerequisites

- [Copier](https://copier.readthedocs.io/) 9.0+
- A project with a `.tool-versions` file

Install Copier:

```sh
# macOS
brew install copier

# or with pipx
pipx install copier

# or with uv
uv tool install copier
```

## Usage

From your project root (where `.tool-versions` lives):

```sh
copier copy gh:bruce/asdf-devcontainer .
```

You will be prompted for:

| Question | Default | Description |
|----------|---------|-------------|
| `extra_packages` | _(empty)_ | Additional apk packages to install (space-separated) |

This generates a `.devcontainer/` directory in your project:

```
your-project/
├── .tool-versions
├── .copier-answers.yml
└── .devcontainer/
    ├── devcontainer.json
    ├── Dockerfile
    └── tool-deps/
        └── ...
```

## How it works

1. The Dockerfile uses Alpine Linux as the base image
2. Installs [asdf](https://asdf-vm.com/) (the Go-based version, v0.16+)
3. Reads your `.tool-versions` to determine which tools are needed
4. Looks up each tool in `.devcontainer/tool-deps/` for required system packages
5. Installs the system packages, adds asdf plugins, and runs `asdf install`

## Adding system dependencies for a tool

If a tool in your `.tool-versions` requires system packages to build, add a file to `.devcontainer/tool-deps/` named after the asdf plugin:

```sh
# .devcontainer/tool-deps/mytool
# Source: <link to where you found these deps>
# Brief description of why these are needed.
package-one
package-two-dev
```

Rules:
- File name must match the plugin name in `.tool-versions`
- One apk package per line
- Lines starting with `#` are comments
- If a tool has no deps (downloads prebuilt binaries), don't create a file

The template ships with dependency mappings for: `erlang`, `python`, `ruby`.

## Updating

When this template is updated, pull in changes with:

```sh
copier update
```


