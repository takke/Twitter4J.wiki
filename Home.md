# takke's memo

- [Twitter4J開発手順メモ(私家版の作り方) - Qiita](http://qiita.com/takke/items/888af6628e01de722a16)

```bash
$ mvn clean install -Dmaven.test.skip=true
```


# branches

## PR用ブランチ

 - add_creating_ext_alt_text [#291](https://github.com/Twitter4J/Twitter4J/pull/291)
 - add_exclude_reply_user_ids [#290](https://github.com/Twitter4J/Twitter4J/pull/290)
 - more_flexible_video_uploading [#289](https://github.com/Twitter4J/Twitter4J/pull/289)

## add_gradle_support

gradle で開発するための build.gradle を配置したブランチ。

このブランチをマージすると gradle で開発できるようになる


## yusuke_master

@yusuke/twitter4j/master と同じもの。


## twitter4a_master

Twitter4A として開発していたもの。


## master

元々は master_based_dev という名前だったもの。

@yusuke/twitter4j/master をベースに、TwitPane に必要な PR (というかブランチ)をマージしたもの。

```bash
$ git remote add yusuke git@github.com:Twitter4J/Twitter4J.git
$ git fetch yusuke master

# yusuke/masterの最新に追従
$ git reset --hard 8376fade8d557896bb9319fb46e39a55b134b166
#$ git merge yusuke/master

# 必要なPRをマージ
$ git merge origin/more_flexible_video_uploading #289 More flexible video uploading
$ git merge origin/add_exclude_reply_user_ids    #290 Add exclude_reply_user_ids for auto_populate_reply_metadata
$ git merge origin/add_creating_ext_alt_text     #291 Support creating ext alt text

# gradle で開発できるようにする
$ git merge add_gradle_support

```

[ブランチの説明の過去ログ]
