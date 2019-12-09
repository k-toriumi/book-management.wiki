### Micronaut CLI

micronautの新規プロジェクトを作成する。

``` sh:sh
$ mn create-app my-demo-app
```
新規作成されたプロジェクトには、micronaut-cli.ymlが作成され、そこにどのような設定でプロジェクトを作成したか出力される。

micronaut-cli.yml
``` yml:yml
profile: service
defaultPackage: my.demo.app
---
testFramework: junit
sourceLanguage: java
```
アプリケーション名にパッケージ（.区切り）をつけることで、アプリケーション名とは別にパッケージ名を設定できる。
``` yml:yml
$ mn create-app example.my-demo-app
```

#### インタラクティブモード
引数なしで「mn」を実行すると、インタラクティブモードが起動する。<br>
インタラクティブモードではTAB補完が有効になる。

``` sh:sh
$ mn
| Starting interactive mode...
| Enter a command name to run. Use TAB for completion:
mn>
```

###### ヘルプ
``` sh:sh
mn> help
Usage: mn [-hnvVx] [COMMAND]
Micronaut CLI command line interface for generating projects and services.
Commonly used commands are:
  create-app NAME
  create-cli-app NAME
  create-federation NAME --services SERVICE_NAME[,SERVICE_NAME]...
  create-function NAME
Options:
  -h, --help           Show this help message and exit.
  -n, --plain-output   Use plain text instead of ANSI colors and styles.
  -v, --verbose        Create verbose output.
  -V, --version        Print version information and exit.
  -x, --stacktrace     Show full stack trace when exceptions occur.
Commands:
  create-app         Creates an application
  create-cli-app     Creates a command line application
  create-federation  Creates a federation of services
  create-function    Creates a serverless function application
  create-profile     Creates a profile
  help               Prints help information for a specific command
  list-profiles      Lists the available profiles
  profile-info       Display information about a given profile
```