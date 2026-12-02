# Rainy's Blender Extensions

Catalog repo for automatic updating of Rainy's Blender extensions (`index.json`).

## `rainys_repo_deployer`

Opt-in helper package that adds a **Deploy Rainy's Extensions Repo** control in consuming add-on preferences. No longer runs on add-on enable.

### Release

1. Bump `version` in `pyproject.toml` and `__version__` in `rainys_repo_deployer/__init__.py` (must match).
2. Actions → **Create Release (rainys_repo_deployer)** → Run workflow (optional tag override; default `rainys-repo-deployer-v{version}`).
3. Publish the draft release so `rainys_repo_deployer-<ver>.zip` is downloadable for consumer sync workflows.

### Consumer integration

In each add-on repo:

1. Pin the version in `deps/rainys_repo_deployer.version` (e.g. `1.0.0`).
2. Run `.github/workflows/sync-rainys-repo-deployer.yml` (or edit the pin and push) to vendor `rainys_repo_deployer/` from the GitHub Release zip.
3. Register a host-unique Deploy operator and draw prefs:

```python
from . import rainys_repo_deployer

_deploy_op = None

def register():
    global _deploy_op
    _deploy_op = rainys_repo_deployer.register("my_addon.deploy_rainys_repo")

def unregister():
    global _deploy_op
    rainys_repo_deployer.unregister(_deploy_op)
    _deploy_op = None

# In AddonPreferences.draw:
rainys_repo_deployer.draw_preferences(
    layout,
    operator_id="my_addon.deploy_rainys_repo",
)
```

Dependabot tracks **github-actions** only for the sync workflow; bump the package by editing the version pin.
