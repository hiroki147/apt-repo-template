# GitHub Pages APT repository template

Upload Debian `.deb` packages under `incoming/`; GitHub Actions creates `Packages` and `Packages.gz` and publishes them with GitHub Pages.

## Add packages

```sh
mkdir -p incoming
cp /path/to/package.deb incoming/
git add incoming/
git commit -m "Add Debian package"
git push
```

Every push that changes `incoming/` publishes the repository. You can also run **Publish APT repository** manually from the Actions tab.

## Enable GitHub Pages

The workflow uses GitHub Actions to deploy Pages. If the first run says Pages is not enabled, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**, then rerun the workflow.

Once deployment completes, this repository is available at:

<https://hiroki147.github.io/apt-repo-template/>

Add this source on a Debian-based system:

```sh
echo 'deb [trusted=yes] https://hiroki147.github.io/apt-repo-template/ ./' \
  | sudo tee /etc/apt/sources.list.d/apt-repo-template.list
sudo apt update
```

Install a package with `sudo apt install PACKAGE_NAME`. The package name is taken from its Debian metadata, not necessarily its `.deb` filename.

> **Security:** this template publishes an unsigned APT repository; `[trusted=yes]` disables repository signature verification. Use it only where that tradeoff is acceptable. For production use, sign the repository metadata and distribute the signing key securely.
