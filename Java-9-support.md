# Java 9 support

As Java 9 [is coming out in 4 days](http://www.java9countdown.xyz/) at the time of writing, I implemented initial Java 9 support in used libraries ([LegacyLauncher fork](https://github.com/OrionMinecraft/LegacyLauncher/commit/c9ee92c225451c7f24f6712c2bf149d8cb600fa3) and [Shuriken](https://github.com/mikroskeem/Shuriken/commit/54da2f6b92196a7f61349fe2fa14ccc411be871b)) and [Orion](https://github.com/OrionMinecraft/Orion/commit/0c2911dc911a4b373696dd706dc0308fb27c393e)

I used Java version:
```
java version "9"
Java(TM) SE Runtime Environment (build 9+181)
Java HotSpot(TM) 64-Bit Server VM (build 9+181, mixed mode)
```

Flags required to get Java start up with Orion:
`--illegal-access=deny --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/jdk.internal.loader=ALL-UNNAMED`

I must note that SpongeMixin [is not working with Java 9 yet](https://github.com/SpongePowered/Mixin/commit/b08f87e202a111a03e416a7a2480d622f33f2008#diff-ef4f617273266677b340ade76a13bb22R654).