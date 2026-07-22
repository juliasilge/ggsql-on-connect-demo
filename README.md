# Publishing a ggsql Quarto document to Posit Connect

This repo provides an example of publishing an executable [ggsql](https://ggsql.org/) Quarto document to Posit Connect from Positron. The hard part is getting Connect to render a `jupyter: ggsql` document, since the ggsql kernel is not installed on Connect by default. The recipe here works for any ggsql `.qmd`.

See the published result at <https://pub.demo.posit.team/ggsql-on-connect-demo/>.

> [!IMPORTANT]
> You need the [ggsql extension](https://open-vsx.org/extension/ggsql/ggsql) installed in Positron for this demo. It provides the ggsql language support you need to author, run, and preview `jupyter: ggsql` documents.

## How to set up the ggsql kernel on Connect

Connect renders Quarto documents on the server, so the `ggsql` kernel has to exist in the content's environment at render time. `ggsql` is a standalone binary kernel, not an ordinary Python package, so two things are needed.

1. List `ggsql-jupyter` in `requirements.txt` so Connect installs the binary when it restores the content environment.
2. Add a Quarto `pre-render` command that runs `ggsql-jupyter --install --user`, which registers the kernelspec in the writable user Jupyter directory where Jupyter still searches.

After that, the `jupyter: ggsql` document renders like any other Quarto content.

`--user` matters on Connect. The restored package environment is mounted read-only, so `--sys-prefix` (which writes into that environment) fails with a read-only file system error. The user Jupyter directory is writable and stays on Jupyter's search path.

## Files in this demo

- **`penguins.qmd`**, the ggsql Quarto document to publish
- **`_quarto.yml`**, declares the `pre-render` command that installs the ggsql kernel into the render environment
- **`requirements.txt`**, the Python packages (`jupyter` and `ggsql-jupyter`), installed the same way locally and on Connect
- **`.posit/publish/`**, the Posit Publisher deployment configuration

## Publishing to Posit Connect

### Deploy steps

1. Open the Posit Publisher sidebar. It comes pre-installed in Positron.
2. Choose **Add Deployment**, with `penguins.qmd` as the entrypoint. This generates a config under `.posit/publish/`.
3. Add a credential for your Connect server (server URL plus an API key or token).
4. Edit the generated config. Publisher guesses `type = "quarto-static"` for a ggsql document because it does not recognize the ggsql kernel as a Python runtime, which would deploy without a Python environment and skip the pre-render. Change it so Connect renders with Jupyter:

   ```toml
   type = "quarto"

   [python]
   version = "3.12.11"        # a Python version your Connect server provides
   package_manager = "pip"
   package_file = "requirements.txt"

   [quarto]
   engines = ["jupyter"]
   ```

5. Click **Deploy Your Project**. Connect restores the environment, runs the pre-render command to register the kernel, and renders the document.

If a deploy fails, the Connect deploy log is the first place to look. Confirm the pre-render command ran and that `ggsql-jupyter --install --user` succeeded.

### Why the pre-render command, and why inline

Installing the `ggsql-jupyter` package alone does not register a kernelspec, so Jupyter (and therefore Quarto) cannot find the kernel. `--user` writes the kernelspec to the writable user Jupyter directory, which Jupyter searches alongside the environment. Connect mounts the restored package environment read-only, so `--sys-prefix` (writing into that environment) fails there, while the user directory stays writable.

The command lives inline in `_quarto.yml` rather than in a script file because Quarto pre-render *script files* only support Python, R, TypeScript, and Lua. A `.sh` file is not supported and fails to spawn. Shell logic has to be an inline command, and a one-line command needs no separate script anyway.

## Developing locally

Create a local environment in a similar way to what Connect does, from `requirements.txt`.

```bash
uv venv
uv pip install -r requirements.txt
```

Rendering runs the `pre-render` command, which registers the ggsql kernel, so there is nothing else to install. Because this is the same flow Connect runs, a successful local render is a good pre-deploy check.

### In Positron

Select this project's `.venv` as the active Python interpreter, because Positron passes it to Quarto as `QUARTO_PYTHON`, and only that venv's Jupyter can find the ggsql kernel. Without it, **Preview** fails with:

> Jupyter kernel 'ggsql' not found. Known kernels: python3

Open the interpreter picker, choose the local uv venv you made, and click **Preview**.

### From the command line

Activate the venv so Quarto uses a Python that has Jupyter, then render.

```bash
source .venv/bin/activate
quarto render penguins.qmd
```

Without activating the venv, Quarto may fall back to a different Python (for example a pyenv shim) that has no Jupyter and report "Jupyter kernel 'ggsql' not found".
