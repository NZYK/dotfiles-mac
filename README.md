# dotfiles-mac

## セットアップ

[mise](https://mise.jdx.dev/installing-mise.html#mise-run)をインストールする
`~/dotfiles-mac` にリポジトリをクローンする。

```sh
mise trust
```

## 適用

```sh
mise bootstrap
```

personal も適用するときは次のコマンドを使う。

```sh
mise -E personal bootstrap
```

## Git の署名

個人用の名前とメールアドレスは dotfiles で設定済み。会社の PC で上書きしたいときは、`config/git/gitconfig.local` に仕事用の名前とメールアドレスを書く。

## アプリを入れるとき

`~/dotfiles-mac` で実行して、インストールと一緒に設定にも残す。書き込み先の指定は小文字の `-e`、適用するときは大文字の `-E`。

```sh
# 例
mise bootstrap packages use brew:jq
mise bootstrap packages use -e personal brew-cask:firefox
```

## 設定を変えたとき

- `~/.zshrc` などは直接編集して OK。リンク先の変更を `~/dotfiles-mac` でコミットする。
- 自作スキルは `config/ai-agent/skills/<名前>/SKILL.md` に置いて `mise dot apply`。既存スキルの編集だけなら再適用は不要。
- システム設定の画面で調整した値は自動で記録されない。次の bootstrap で戻らないように `mise.toml` にも反映する。
