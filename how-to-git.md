# How to Git

## gitの運営方法

* 初期設定

```
$ git init
or
$ git clone <リモートURL>
```


* 変更ファイルステージング(-Aは変更ファイルすべて)

```
$ git add -A
or
$ git add <ファイル名>
```


* ステータスの確認

```
$ git status
```


* コミット(オプションは自由に)

```
$ git commit -m "コミットメッセージ"
```


* コミットログの確認

```
$ git log
```


* リモートリポジトリ設定

```
$ git remote add origin <リモートURL>
```


* リモートリポジトリ変更

```
$ git remote set-url origin <URL>
```


* ブランチ作成 & ブランチ切り替え

```
$ git checkout -b <ブランチ名>
```


* ブランチ確認(リモートも含む)

```
$ git branch -a
```


* リモートへプッシュ

```
$ git push origin <ブランチ名>
```


* originのURL確認

```
$ git remote -v
```


* コミットのリセット(HEAD^はひとつ前のコミットを差す)

```
$ git reset --hard HEAD^
or
$ git reset <コミットログ>
```


* 変更ファイルを変更前に戻す

```
$ git checkout <ファイル名>
```


* git add取り消し

```
$ git reset HEAD <addしたファイル名>
```


* ローカルをリモートに強制一致
※この時チェックアウトしているブランチが指定のリモートブランチになるので注意

```
$ git fetch origin

$ git reset --hard origin/<ブランチ名>
```


* 変更ファイルを一時退避
※saveは省略可(cloud9だとつけないとだめ)

```
$ git stash (save)
```


* stashしたファイルを適応

```
$ git stash apply
```


* リモートブランチの削除
※not existが出たらgit fetch origin

```
$ git push --delete origin <ブランチ名>
```


* 腐ったリモートブランチを消す

```
$ git remote show origin
→問題アリは「stale」

$ git remote prune origin
```


* ローカル & リモートブランチ名の変更

```
$ git branch -m A B (AからBに名前変更)

$ git push origin B

$ git push --delete origin A
or
$ git push origin :A
```


* 指定コミットをなかったことにする(削除したコミットログが残る)

```
$ git revert <コミット番号>
```

* 直前のコミットまで変更をすべて戻す

```
$ git checkout -f
```