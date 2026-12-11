# .github

This is the [organization profile repository](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile) for **UW-Madison DSI**. It controls the [org landing page](https://github.com/UW-Madison-DSI).

## Edit the Org Profile

- To change the text, edit `profile/README.md`.
- To change the banner design, edit `profile/template.html`.

## Banner Refresh

The `refresh-banner.yml` workflow regenerates `profile/banner.png` with the live counts of public repos and contributors. It runs:

- every day at 06:00 UTC.
- when you push a change to the template, the render script, `package.json`, or the workflow.

The workflow uses the built-in `GITHUB_TOKEN`. It needs no other secrets.

## Setup

1. Go to Settings > Actions > General > Workflow permissions. Select **Read and write**.
2. In the Actions tab, run the banner workflow manually to make the first banner.
