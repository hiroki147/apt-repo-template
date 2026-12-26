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

Before the first deployment, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. Then rerun the workflow from the Actions tab if needed.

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

---

# GitHub Pages APT リポジトリテンプレート

`incoming/` ディレクトリに Debian パッケージ（`.deb`）を追加すると、GitHub Actions が `Packages` と `Packages.gz` を自動生成し、GitHub Pages で公開します。

## パッケージを追加する

```sh
mkdir -p incoming
cp /path/to/package.deb incoming/
git add incoming/
git commit -m "Debianパッケージを追加"
git push
```

`incoming/` の変更を `main` ブランチに push すると、自動でリポジトリを更新します。GitHub の **Actions** タブから **Publish APT repository** を手動実行することもできます。

## GitHub Pages を有効にする

初回の公開前に、リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選択してください。設定後、必要に応じて **Actions** タブからワークフローを再実行します。

公開が完了すると、リポジトリは次の URL で利用できます。

<https://hiroki147.github.io/apt-repo-template/>

Debian 系システムでは、次のコマンドで APT ソースを追加できます。

```sh
echo 'deb [trusted=yes] https://hiroki147.github.io/apt-repo-template/ ./' \
  | sudo tee /etc/apt/sources.list.d/apt-repo-template.list
sudo apt update
```

`sudo apt install パッケージ名` でインストールできます。パッケージ名は `.deb` のファイル名ではなく、パッケージの Debian メタデータに基づきます。

> **セキュリティに関する注意:** このテンプレートが公開する APT リポジトリには署名がありません。`[trusted=yes]` はリポジトリ署名の検証を無効にするため、そのリスクを理解したうえで利用してください。本番用途では、リポジトリのメタデータに署名し、署名鍵を安全に配布してください。
