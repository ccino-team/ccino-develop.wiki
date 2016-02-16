**GitHub-Flow**<br>
http://qiita.com/tbpgr/items/4ff76ef35c4ff0ec8314

**masterブランチ**<br>
・masterブランチは「常に正常」という状態を作る。<br>
・masterブランチはいつでもissueブランチ（ローカルブランチ）にmergeすることが可能。<br>
・masterブランチへ直接のPushは絶対しない<br>


**issueブランチ（ローカルブランチ）**<br>
・issue単位で、masterブランチから派生(checkout)したissueブランチを作成し、作業する。<br>
・ブランチ名はissueの種別（タグ）に応じて、下記の規則とする。<br>

```
environment（環境設定）の場合：env/issue番号
feature（機能）の場合：feature/issue番号
design（デザイン）の場合：design/issue番号
bug（障害）の場合：bug/issue番号
test（要テスト）の場合：test/issue番号
```
※ 派生元は常に最新のmasterブランチにする。

```
$ git checkout master
$ git pull
$ git checkout -b feature/123
```
※ commitはなるべくこまめに行う。何を行ったかの説明をメッセージに残す。

```
$ git status
$ git add
$ git commit -m "common.css 背景色を変更"
$ git commit -m "add User model"
````
※ pushはどのタイミングで行っても良いが、なるべくこまめに行う。

```
$ git push --set-upstream origin design/6   (first time)
$ git push
Pull Request
```

**Pull Request**<br>
・issueブランチをmasterにマージしても良いと判断したら、Pull Requestを作成する。<br>
・Pull Request後、レビューを行い、masterにマージ、または再修正依頼を行う。
