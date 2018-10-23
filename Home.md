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

[その他]



```bash
$ git remote add Bunkerbewohner git@github.com:Bunkerbewohner/twitter4j.git
$ git fetch Bunkerbewohner TFJ-886

$ git remote add moko256 git@github.com:moko256/twitter4j.git
$ git fetch moko256

$ git remote add aniketdivekar git@github.com:aniketdivekar/twitter4j.git
$ git fetch aniketdivekar master

$ git remote add akshanshjain95 git@github.com:akshanshjain95/twitter4j.git
$ git fetch akshanshjain95 patch-2

$ git remote add IEnoobong git@github.com:IEnoobong/twitter4j.git
$ git fetch IEnoobong master

$ git remote add abhishek1203 git@github.com:abhishek1203/twitter4j.git
$ git fetch abhishek1203 master

# video support
$ git remote add dk8996 git@github.com:dk8996/twitter4j.git
$ git fetch dk8996 pr-chuncked-support

$ git remote add sportagraph git@github.com:sportagraph/twitter4j.git
$ git fetch sportagraph chunked-upload-support


$ git checkout master

$ git reset --hard f2ff1ea
$ git merge origin/support_attachment_url            #248 Support attachment_url
$ git merge Bunkerbewohner/TFJ-886                   #232 add "tweet_volume" to Trend
$ git merge origin/support_create_message            #260 Support direct messages events api (create message with attach media)
$ git merge moko256/add_size_of_profile_banner       #265 profile_bannerのURLを取得できるサイズの追加
$ git merge origin/add_size_of_profile_image_400x400 #271 add 400x400 size of profile image
$ git merge care_empty_string_of_profile_image       #275 care empty string of profile image url
$ git merge moko256/add_getter_of_okhttpclient       #274 AlternativeHttpClientImplのインスタンスからOkHttpClientを取得できるようにgetterの追加
$ git merge origin/support_quoted_status_permalink   #280 Support quoted_status_permalink
$ git merge origin/switch_to_gradle                  #未PR gradle対応
$ git merge origin/readme                            #未PR README.mdなど
# 4.1.0-beta1 ここまで

$ git merge aniketdivekar/master                     #243 adding un-retweet api
$ git merge akshanshjain95/patch-2                   #268 Fix javadoc of EntitySupport
$ git merge --no-commit IEnoobong/master             #266 Make StreamListener public (for Kotlin)
# 4.1.0-beta2 ここまで

$ git merge --no-commit abhishek1203/master          #262 Support auto_populate_reply_metadata
$ git merge origin/add_exclude_reply_user_ids        #- Add exclude_reply_user_ids


$ git merge --no-commit dk8996/pr-chuncked-support         #255 Adding Chuncked video support (Async)
$ git merge --no-commit sportagraph/chunked-upload-support #258 Added support for chunked upload (again)
```
