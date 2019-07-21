## Package Ananas Analytics Desktop from Source

```
gradle pack -PJDK_HOME=[Target platform JDK 8 HOME] \
  -Pplatform=[mac|linux|win] \
  -DANANAS_ENV=production \
  -Dorg.gradle.java.home=[JDK 8 HOME] \
  -Pmajor=0 -Pminor=0 -Ppatch=0 -Prelease=true
```

To avoid install and configure Java in the host environment (especially for non-technical user), Ananas Desktop embeds JVM 8 with it. When building the binary, you need to specify a JDK 8 HOME for your target platform (through `-DJDK_HOME`). This provides you the possibility to build cross-platform binaries on a single host.

For example, if you want to build *Ananas Desktop* binary for `Windows` on `Linux`. You need to first download Windows JDK 8 to your computer, and specify the path with `-DJDK_HOME`.

You have to specify a JDK 8 Home for your host platform (through `-Dorg.gradle.java.home`) so that Gradle can build the java source correctly.

Once the build is done, the binary can be found in `bin` directory.

## Package Ananas Command Line

```shell
gradle :runner:shadowJar \
  -Dorg.gradle.java.home=[JDK 8 HOME] \
  -Dtarget=cli \
  -Pmajor=0 -Pminor=0 -Ppatch=0 -Prelease=true
```

The compiled jar can be found in `runner/build/libs/`


