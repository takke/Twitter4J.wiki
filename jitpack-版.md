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