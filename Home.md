# takke's memo

- [Twitter4J開発手順メモ(私家版の作り方) - Qiita](http://qiita.com/takke/items/888af6628e01de722a16)

```bash
$ mvn clean install -Dmaven.test.skip=true
```


# branches

## 各ブランチについて

 * PR用ブランチ
   - add_creating_ext_alt_text [#291](https://github.com/Twitter4J/Twitter4J/pull/291)
   - add_exclude_reply_user_ids [#290](https://github.com/Twitter4J/Twitter4J/pull/290)
   - more_flexible_video_uploading [#289](https://github.com/Twitter4J/Twitter4J/pull/289)
   - remove_user_obsolete_values [#325](https://github.com/Twitter4J/Twitter4J/pull/325)
 * add_gradle_support
   - gradle で開発するための build.gradle を配置したブランチ。
   - このブランチをマージすると gradle (つまり AndroidStudio) で開発できるようになる
 * twitter4a_master
   - Twitter4A として開発していたもの。


## master

Twitter4J/master をベースに、TwitPane に必要な PR (というかブランチ)をマージしたもの。

```bash
$ git remote add yusuke git@github.com:Twitter4J/Twitter4J.git
$ git fetch yusuke master

$ git remote add SingingBush git@github.com:SingingBush/Twitter4J.git
$ git fetch SingingBush bugfix/299_compile_error


# Twitter4J/masterの最新に追従
$ git reset --hard 8376fade8d557896bb9319fb46e39a55b134b166
#$ git merge yusuke/master

# 必要なPRをマージ
$ git merge origin/add_creating_ext_alt_text     #291 Support creating ext alt text
$ git merge origin/add_exclude_reply_user_ids    #290 Add exclude_reply_user_ids for auto_populate_reply_metadata
$ git merge origin/more_flexible_video_uploading #289 More flexible video uploading

$ git merge SingingBush/bugfix/299_compile_error #301 fix #299 re duplicated interface methods

$ git merge origin/remove_user_obsolete_values                  #325 Remove user obsolete values
$ git merge origin/add_okhttp_builder_callback_to_support_tls12 #329 Add OnBuildOkHttpClientCallback to support TLS 1.2
$ git merge origin/add_additional_media_info                    #344 Add additional_media_info for video


# gradle で開発できるようにする
$ git merge origin/add_gradle_support

```


- Twitter4J v4.0.6 ベースの頃のマージ手順は [ブランチの説明の過去ログ](https://github.com/takke/Twitter4J/wiki/%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AE%E8%AA%AC%E6%98%8E%E3%81%AE%E9%81%8E%E5%8E%BB%E3%83%AD%E3%82%B0) 参照。

## この master を使いたい

### bintray 版
https://bintray.com/takke/maven/twitter4j-takke-mod

[ ![Download](https://api.bintray.com/packages/takke/maven/twitter4j-takke-mod/images/download.svg) ](https://bintray.com/takke/maven/twitter4j-takke-mod/_latestVersion)

```gradle
allprojects {
    repositories {
        maven { url 'https://dl.bintray.com/takke/maven' }
    }
}
```

```gradle
dependencies {
    implementation 'org.twitter4j:twitter4j-core:$LATEST_VERSION'
}
```

### jitpack 版

こちらからどうぞ⇒ https://jitpack.io/#takke/Twitter4J/-SNAPSHOT

https://jitpack.io/com/github/takke/twitter4j/-SNAPSHOT/maven-metadata.xml あたりを叩くとビルドされ、サブプロジェクト選べるっぽい。

- Add the JitPack repository to your build file
```gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

- Add the dependency
```gradle
dependencies {
    implementation 'com.github.takke.twitter4j:twitter4j-core:-SNAPSHOT'
}
```