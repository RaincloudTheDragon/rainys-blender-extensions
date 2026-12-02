# Rainy's Blender Extensions

Catalog repo for automatic updating of Rainy's Blender extensions (`index.json`).

## `rainys_extensions_repo`

Opt-in helper package that adds a **Deploy Rainy's Extensions Repo** control in consuming add-on preferences. No longer runs on add-on enable.

### Release

1. Bump `version` in `pyproject.toml` and `__version__` in `rainys_extensions_repo/__init__.py`.
2. Tag and push: `rainys-extensions-repo-v1.0.0`
3. The release workflow uploads `rainys_extensions_repo-<ver>.zip` (vendor tree for add-ons).

### Consumer integration

In each add-on repo:

1. Pin the version in `deps/rainys_extensions_repo.version` (e.g. `1.0.0`).
2. Run `.github/workflows/sync-rainys-extensions-repo.yml` (or edit the pin and push) to vendor `rainys_extensions_repo/` from the GitHub Release zip.
3. Register a host-unique Deploy operator and draw prefs:

```python
from . import rainys_extensions_repo

_deploy_op = None

def register():
    global _deploy_op
    _deploy_op = rainys_extensions_repo.register("my_addon.deploy_rainys_extensions_repo")

def unregister():
    global _deploy_op
    rainys_extensions_repo.unregister(_deploy_op)
    _deploy_op = None

# In AddonPreferences.draw:
rainys_extensions_repo.draw_preferences(
    layout,
    operator_id="my_addon.deploy_rainys_extensions_repo",
)
```

Dependabot tracks **github-actions** only for the sync workflow; bump the package by editing the version pin.
