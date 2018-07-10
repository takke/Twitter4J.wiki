# takke's memo

- [Twitter4J開発手順メモ(私家版の作り方) - Qiita](http://qiita.com/takke/items/888af6628e01de722a16)

```bash
$ mvn clean install -Dmaven.test.skip=true
```


# branches

## yusuke_master

@yusuke/twitter4j/master と同じもの。

## master

https://github.com/takke/twitter4j/commits/master

元々は master_based_dev という名前だったもの。

@yusuke/twitter4j/master をベースに、TwitPane に必要な PR (というかブランチ)をマージしたもの。

```bash
$ git remote add Bunkerbewohner git@github.com:Bunkerbewohner/twitter4j.git
$ git fetch Bunkerbewohner

$ git remote add moko256 git@github.com:moko256/twitter4j.git
$ git fetch moko256

#$ git remote add krallus git@github.com:krallus/twitter4j.git
#$ git fetch krallus

$ git checkout master_based_dev
#$ git reset --hard 4ebca9
#$ git merge origin/support_extended_tweets      #250 2016/12/24 yusuke/master マージ済み
#$ git merge origin/remove_extended_media_entity #247 2016/12/24 yusuke/master マージ済み

$ git reset --hard f2ff1ea
$ git merge origin/support_attachment_url            #248 Support attachment_url
$ git merge Bunkerbewohner/TFJ-886                   #232 add "tweet_volume" to Trend
$ git merge origin/support_create_message            #260 Support direct messages events api (create message with attach media)
$ git merge moko256/add_size_of_profile_banner       #265 profile_bannerのURLを取得できるサイズの追加
$ git merge origin/add_size_of_profile_image_400x400 #271 add 400x400 size of profile image
#$ git merge krallus/use-codepoints-for-entity-index-sliding #263 Use codepoints for entity index sliding
$ git merge care_empty_string_of_profile_image       #275 care empty string of profile image url
$ git merge moko256/add_getter_of_okhttpclient       #274 AlternativeHttpClientImplのインスタンスからOkHttpClientを取得できるようにgetterの追加
$ git merge origin/support_quoted_status_permalink   #280 Support quoted_status_permalink
$ git merge origin/switch_to_gradle                  #未PR gradle対応
```
