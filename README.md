# Cydia / Sileo repository template

Upload jailbreak `.deb` packages under `incoming/`; GitHub Actions organizes them into a Cydia/Sileo-compatible APT repository and publishes it with GitHub Pages.

## Add jailbreak packages

```sh
mkdir -p incoming
cp /path/to/package.deb incoming/
git add incoming/
git commit -m "Add jailbreak package"
git push
```

The package's Debian metadata supplies its package name and architecture. The workflow publishes it under `debian/pool/main/<first-letter>/<package-name>/` and generates `Packages` and `Packages.gz` under `debian/dists/stable/main/binary-<architecture>/`. An optional `site/CydiaIcon.png` is published at the repository root.

Every push that changes `incoming/` publishes the repository. You can also run **Publish APT repository** manually from the Actions tab.

## Enable GitHub Pages

Before the first deployment, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. Then rerun the workflow from the Actions tab if needed.

Once deployment completes, this repository is available at:

<https://hiroki147.github.io/apt-repo-template/>

Add this repository URL in Cydia or Sileo:

<https://hiroki147.github.io/apt-repo-template/debian>

The APT distribution is `stable` and the component is `main`.

The repository metadata is unsigned. Add only repositories you trust.

---

# Cydia / Sileo リポジトリテンプレート

`incoming/` ディレクトリに脱獄用パッケージ（`.deb`）を追加すると、GitHub Actions が Cydia / Sileo 向けの APT リポジトリ形式に整理して GitHub Pages で公開します。

## パッケージを追加する

```sh
mkdir -p incoming
cp /path/to/package.deb incoming/
git add incoming/
git commit -m "脱獄用パッケージを追加"
git push
```

パッケージの Debian メタデータからパッケージ名とアーキテクチャを取得します。パッケージ本体は `debian/pool/main/<先頭文字>/<パッケージ名>/` に配置し、`Packages` と `Packages.gz` は `debian/dists/stable/main/binary-<アーキテクチャ>/` に生成します。`site/CydiaIcon.png` を置くと、リポジトリのルートに公開されます（任意）。

`incoming/` の変更を `main` ブランチに push すると、自動でリポジトリを更新します。GitHub の **Actions** タブから **Publish APT repository** を手動実行することもできます。

## GitHub Pages を有効にする

初回の公開前に、リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選択してください。設定後、必要に応じて **Actions** タブからワークフローを再実行します。

公開が完了すると、リポジトリは次の URL で利用できます。

<https://hiroki147.github.io/apt-repo-template/>

パッケージマネージャーのソース画面で、次の URL を追加してください。

<https://hiroki147.github.io/apt-repo-template/debian>

APT の distribution は `stable`、component は `main` です。

リポジトリのメタデータには署名がありません。信頼できるリポジトリのみ追加してください。
