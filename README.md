# Data Projects

## Structure

Each data project lives in its own subfolder, typically initialized as a **separate git repo** (`git init` inside it). This keeps dependencies, history, and releases independent.

```
data_projects/
├── README.md              ← you are here
├── PROJECT_TEMPLATE.md    ← scaffold template for new projects
│
├── project-alpha/         ← sub-repo (contains its own .git/)
│   ├── README.md
│   └── ...
│
├── project-beta/          ← sub-repo
│   └── ...
```

## Starting a New Project

1. **Create the folder:**
   ```bash
   mkdir my-new-project && cd my-new-project && git init -b main
   ```

2. **Copy the template:**
   ```bash
   cp ../PROJECT_TEMPLATE.md ./README.md
   # Fill in the sections, then commit
   ```

3. **Document at root:** Update this parent `README.md` with a one-liner for quick discovery:
   | Project | Description | Status |
   |---------|-------------|--------|
   | [alpha](project-alpha/) | ... | 🟡 WIP |

## Sub-Project README Requirements

Every sub-project must have its own `README.md` covering:
- **Purpose** – what problem it solves / question it answers
- **Data sources** – where the data comes from (URLs, DBs, files)
- **Setup** – dependencies & how to run it (`pip install`, `poetry install`, etc.)
- **Outputs** – artifacts generated (datasets, models, reports)
