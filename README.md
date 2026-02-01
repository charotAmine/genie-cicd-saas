# Genie Spaces Configuration

This repository contains Databricks Genie space configurations managed by **Genie Management Portal**.

## 📁 Structure

```
spaces/
└── {space-name}/
    ├── dev/space.yaml    # Development environment
    └── prod/space.yaml   # Production environment
```

## 🌍 Environments

No environments configured yet.

## 🚀 Workflow

1. **Edit** a space in the portal → creates a branch with dev config
2. **Test** changes using the dev clone in the development workspace
3. **Push to Prod** → creates PR to main and deploys to production

## 📝 How It Works

The Genie Management Portal handles all deployments directly:
- Changes are tested in the dev environment clone
- When you "Push to Prod", the portal:
  - Commits the config to `spaces/{name}/prod/space.yaml`
  - Creates a PR to main for tracking
  - Runs `spaceops push` to deploy immediately

## 🔧 Local Development

```bash
pip install spaceops

# Validate
spaceops validate spaces/my-space/dev/space.yaml

# Deploy manually
export DATABRICKS_HOST="https://your-workspace.databricks.com"
export DATABRICKS_TOKEN="dapi..."
spaceops push spaces/my-space/prod/space.yaml
```

---
Managed by [Genie Management Portal](https://github.com/charotAmine/databricks-geniecicd)
