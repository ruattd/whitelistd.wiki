Build the project.

## 1. Clone the repository

Install [Git](https://git-scm.com/downloads) and execute:

```shell
git clone https://github.com/ruattd/whitelistd.git
```

## 2. Prepare your environment

- [JDK 17+](https://www.azul.com/downloads/?package=jdk#zulu) to run Gradle and compile Java codes.
- The `JAVA_HOME` environment variable (generally configured by JDK installer).
- JDK's `bin` directory in your `PATH` env.

You can execute the following command to check your environment:

```shell
javac -version
```

Your environment is OK if you get something like `javac 17.0.3` as output.

## 3. Start build

Change your working directory to the project's root directory, and execute:

```shell
./gradlew build
```

**For Windows users**: Do NOT use `cmd.exe` or you may get obfuscated codes.

**For Chinese users**: You may need some network tools.

Wait for it to finish the build and you can find the JAR in `build/publish` directory.