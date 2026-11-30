# EighthNail

Deterministic guardrails and containment harness for autonomous AI agents—stopping hallucinations and unauthorized tool calls before they happen.

* **Website:** [eighthnail.com](https://eighthnail.com)
* **GitHub:** [ThickCoffee/eighthnail-placeholder](https://github.com/ThickCoffee/eighthnail-placeholder)
* **Contact:** ops@eighthnail.com

*Namespace reserved. Initial release coming soon.*

## Publishing to PyPI

Releases publish via [Trusted Publishing](https://docs.pypi.org/trusted-publishers/) (OIDC). No long-lived API tokens are stored in GitHub.

### One-time setup

1. **GitHub Environment** — In the repo settings, create an environment named `pypi`.
   - Add required reviewers (recommended).
   - Restrict deployment to tags matching `v*` when available.
2. **PyPI Trusted Publisher** — Prefer a pending publisher if the project does not exist yet:
   - PyPI → Account settings → Publishing → pending publisher
   - Project name: `eighthnail`
   - Owner: `ThickCoffee`
   - Repository: `eighthnail-placeholder`
   - Workflow: `release.yml`
   - Environment: `pypi`

   If the project already exists, add the same publisher under the project’s Publishing settings instead.
3. After the first successful Trusted Publish, delete any one-time PyPI API tokens used for a manual claim.

### Release a version

1. Bump `version` in `pyproject.toml` and `eighthnail/__init__.py` to match (e.g. `0.0.1`).
2. Commit and push to `main`.
3. Create and push an annotated tag matching that version:

```powershell
git tag -a v0.0.1 -m "Release v0.0.1"
git push origin v0.0.1
```

4. The `release.yml` workflow builds the package and uploads to PyPI using OIDC.
5. Confirm: https://pypi.org/project/eighthnail/

### Manual first claim (fallback)

Only if you cannot use a pending publisher:

```powershell
python -m build
python -m twine upload dist\*
```

Use username `__token__` and a short-lived PyPI API token, then configure Trusted Publishing and delete the token immediately.
