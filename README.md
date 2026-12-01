# app-template


## using this as a template (remove me!)

1. `name` in `pyproject.toml` and `openhost.toml`, and the description in both.
2. Rename the package if you want something other than `server` (update
   `[tool.hatch.build.targets.wheel]`, `[tool.mypy]`, `[tool.ruff.lint.isort]`,
   the `Dockerfile` CMD, and `tests/conftest.py`).
3. Fill in this README and `openhost.toml` (resources, data, public paths).
4. Build your app in `src/server/`.

## development

```bash
just setup   # install deps, pre-commit hooks, and the playwright chromium browser
just run     # run locally on http://localhost:8080
just test    # run the test suite
just check   # lint, format, typecheck
```

Python work uses [uv](https://docs.astral.sh/uv/). Use `uv add <pkg>` to add a
dependency and `uv add --group dev <pkg>` for a dev-only one.

CI (`.github/workflows/ci.yml`) runs the test suite on every PR and push to main via the reusable
`.github/workflows/app-test.yml`. An app repo can either keep its own copy of `app-test.yml` (what you get by copying
this template; `ci.yml` calls `./.github/workflows/app-test.yml`), or delete it and call the template's shared copy,
so it picks up fixes without duplicating the workflow:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    uses: cloud-in-a-bottle/app-template/.github/workflows/app-test.yml@main
```

Apps in the `cloud-in-a-bottle` org can also publish their image: the reusable `.github/workflows/app-image.yml`
builds `./Dockerfile` (or the `dockerfile` input), pushes it to `registry.cloudinabottle.org/<repo name>:<commit sha>`
(and `:main`), and signs it with cosign keyless. The registry only takes pushes from org repos on main, so add it after
the tests, for pushes only:

```yaml
  image:
    needs: test
    if: github.event_name == 'push'
    uses: cloud-in-a-bottle/app-template/.github/workflows/app-image.yml@main
    permissions:
      contents: read
      id-token: write
```

The workflow's header comment shows how to verify a signature.

To release, also add the reusable `.github/workflows/app-release.yml` after the image job. When the manifest's
`[app] version` has no `v<version>` tag yet, it creates one on the commit, so a tag always names a commit whose image
is published and signed. Set `[app] release_tag_format = "semver"` so Cloud in a Bottle installs and updates the app
to its latest tag; with `[runtime.container] prebuilt_image` also set (which requires it), it pulls that tag's image
instead of building. The image job also tags a commit that's about to be released `:latest`, which Cloud in a Bottle
checks to tell whether a newer release is out. Bump the major version for changes an owner must approve, the minor for
upstream updates, and the patch for our own changes.

```yaml
  release:
    needs: image
    uses: cloud-in-a-bottle/app-template/.github/workflows/app-release.yml@main
    permissions:
      contents: write
```

`just test` uses the OpenHost test harness (the `openhost[test-harness]` package),
which builds the Dockerfile and runs the app under **podman** (so podman must be
running on the host) fronted by the real OpenHost router. `stack.url` requires
owner auth (use `stack.owner_session` for requests, or `stack.playwright_login(page)`
for browser tests); `stack.app_url` hits the container directly. See `tests/` for the
`stack` fixture.
