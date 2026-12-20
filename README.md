# [leotan.cn](https://leotan.cn)

Personal site for Yuanhong Tan. The HTML, CSS, portrait and font are all in `public/`. No build step or package installation is required.

## Preview

Open `public/index.html` directly, or run `python -m http.server 8000 --directory public --bind 127.0.0.1` and visit http://127.0.0.1:8000/.

## Publishing

Cloudflare Pages project `leotan-cn` serves `public/` from `main`. Check the deployment commit against `git rev-parse HEAD` and preview the result at https://leotan-cn.pages.dev/.

If Git integration is unavailable, a maintainer can publish the current remote branch with `cf pages deployments create leotan-cn --branch main`. This fetches GitHub's copy, so push the commit first.
