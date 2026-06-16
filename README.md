# Test Physics Repo

📖 **[Documentation](https://carlosm-silva.github.io/test_physics_repo/)**

## Setup

```bash
cookiecutter gh:carlosm-silva/physics-project-template
cd test_physics_repo
just bootstrap
conda activate test_physics_repo

just check

gh repo create test_physics_repo --public --source=. --push

# one-time setup — enable GitHub Pages on the new repo. Wait for the docs workflow to complete
gh api repos/carlosm-silva/test_physics_repo/pages \
  --method POST \
  --field 'source[branch]=gh-pages' \
  --field 'source[path]=/'
```

After a successful run, the docs will be visible at:
```
https://carlosm-silva.github.io/test_physics_repo/
```

## Common tasks

```bash
just check    # full quality gate (mirrors CI)
just test     # tests only
just docs     # serve docs locally
just fix      # auto-fix lint and format issues
just lock     # update environment.lock.yml
```
