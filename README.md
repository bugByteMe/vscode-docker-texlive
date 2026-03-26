# vscode-texlive-docker workflow

This workspace is configured to compile LaTeX projects in a Docker container using VS Code + TeX Workshop.

## What is included

- `.devcontainer/devcontainer.json`
  - Uses image: `texlive/texlive:latest`
  - Uses a fixed container name: `texlive-${localWorkspaceFolderBasename}`
  - Clears proxy environment variables inside the container context
  - Installs VS Code extension: `James-Yu.latex-workshop`
- `.vscode/settings.json`
  - Configures TeX Workshop to build with `latexmk`
  - Sets manual build mode (no auto-build)
- `.vscode/extensions.json`
  - Recommends TeX Workshop extension

## Usage

1. Open this folder in VS Code.
2. Run `Dev Containers: Reopen in Container`.
3. Open your `.tex` file.
4. Click TeX Workshop's build button (play icon) to compile PDF.

## Notes about container reuse

- Container name format is `texlive-[foldername]`.
- Reopen typically reuses the existing container.
- `Rebuild and Reopen in Container` recreates the container.
