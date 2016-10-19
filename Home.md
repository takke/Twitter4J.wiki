# takke's memo

# branches

## master_based_dev

yusuke/master をベースに、TwitPane に必要な PR というかブランチをマージしたやつ。

```bash
$ git remote add Bunkerbewohner git@github.com:Bunkerbewohner/twitter4j.git
$ git fetch Bunkerbewohner

$ git checkout master_based_dev
$ git reset --hard 4ebca9
$ git merge origin/support_attachment_url
$ git merge origin/support_extended_tweets
$ git merge Bunkerbewohner/TFJ-886
$ git merge origin/remove_extended_media_entity
```

## dev
旧 TwitPane 用。OkHttp2 版。