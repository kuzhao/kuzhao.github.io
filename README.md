# hugo-site
<!-- [START BADGES] -->
<!-- Please keep comment here to allow auto update -->
[![build](https://img.shields.io/github/actions/workflow/status/kuzhao/kuzhao.github.io/hugo.yml)](https://github.com/kuzhao/kuzhao.github.io/actions/workflows/hugo.yml)
<!-- [END BADGES] -->
Personal blog source files, to be rendered via [Hugo](https://gohugo.io) before getting hosted at github.io.

## Developing in GitHub Codespaces

Create a Codespace from this repository. The development container installs the
same Hugo version used by the deployment workflow, along with Go, Node.js, and
Dart Sass. Initialize the theme submodule once:

```sh
git submodule update --init --recursive
```

To preview the site, run:

```sh
hugo server --bind 0.0.0.0 \
  --baseURL "https://${CODESPACE_NAME}-1313.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}" \
  --appendPort=false --liveReloadPort=443
```

Open the forwarded port 1313 from the Ports tab. Run `hugo --minify` to build
the site.
