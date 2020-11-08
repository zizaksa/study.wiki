# Shell
리눅스에는 Shell 프로그램을 이용하여 컴퓨터와 커맨드를 주고받아 사용자가 원하는 동작을 하도록 도와줍니다. 다양한 shell들이 있지만 본문에서는 리눅스 쉘을 사용하는 것 대신 Windows 에서 사용하는 **Git Bash**를 기준으로 커맨드를 설명하고자 합니다. 어떤 커맨드가 있고 어떤 동작을 하는지 알아야 개발이 수월해집니다. 기본적인 스크립트부터 알아봅니다.

# Git Bash
Git Bash를 실행하면 다음과 같은 창이 나타납니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/6/git-bash.png)

1번 사각형에 나와있는 정보는 현재 시스템에 대한 정보입니다. 중요한 정보는 없으니 넘어갑니다. 2번 사각형에 나와있는 정보는 현재 디렉토리(폴더)의 경로입니다. 여기서 `~`의 의미는 **홈 디렉토리**라는 의미입니다. OS에는 각각 사용자 계정이 존재하고, 각 사용자는 홈 디렉토리를 하나 갖습니다. Windows의 경우 `C:\Users\<계정명>`이 홈 디렉토리입니다. 즉 `~`는 `C:\Users\<계정명>`을 축약한 형태라고 보면 됩니다. 참고로 Linux에서는 `~`가 홈 디렉토리를 가리키고, Windows의 경우 `HOMEPATH`의 이름의 환경변수가 가리킵니다.

3번은 커맨드를 입력하는 공간입니다.

Git Bash는 Windows에서도 Linux Bash 환경의 쉘을 사용할 수 있도록 제작되었습니다. Git Bash에서 사용하는 명령어들은 명령 프롬프트나 PowerShell에는 적용이 안될 수 있다는 점 참고해주시기 바랍니다.

## 현재 디렉토리
현재 프로그램이 가리키는 디렉토리가 어디인지 확인해보려면 다음 명령어를 입력하시면 됩니다.

```sh
$ pwd
```

Print Working Directory의 의미로 현재 작업 디렉토리를 출력합니다.

```sh
/c/Users/W12046
```

Windows 에서 보는 경로와는 달리 보입니다. Windows는 `\`을 사용하여 `C:\Windows\System32`와 같은 경로를 사용하고 있지만 보다시피 `/c/Users/...` 처럼 슬래시를 사용하고 있다는 점을 알아야 합니다.

## 디렉토리 변경
다른 디렉토리에서 작업을 원하면 디렉토리를 바꿔야 합니다. 디렉토리 변경 커맨드는 다음과 같습니다.

```sh
$ cd <원하는 폴더명>
```

그러면 위에서 설명했다시피 현재 디렉토리의 정보가 바뀝니다. (혹은 pwd로 출력하여 바뀌었는지 확인합니다.)
 
![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/6/git-bash-cd.png)

참고로 디렉토리 참조 시 **현재 디렉토리**와 **상위 디렉토리**는 다음과 같이 이름이 예약되어 있습니다.

| 구분 | 이름
|------|-----
| 현재 디렉토리 | `.`
| 상위 디렉토리 | `..`

따라서 상위 디렉토리로 옮기고 싶다면 `cd ..`를 입력하시면 됩니다.

## 파일 목록
현재 디렉토리 내에 속해있는 파일들을 보고싶다면 다음을 입력합니다.

```sh
$ ls
```

그러면 폴더 내의 파일들이 출력됩니다.

```sh
desktop.ini  'Microsoft Edge.lnk'*   project/
```

또한 `ls` 명령어 뒤에 폴더명을 입력해서 해당 디렉토리 내의 파일들을 볼 수 있습니다.

```sh
$ ls sample
sample1 sample2
```

파일들의 상세한 정보를 얻고싶다면 뒤에 `l` 옵션을 붙이고, 숨겨진 폴더까지 얻고싶다면 `a` 옵션을 추가하면 됩니다. 커맨드 옵션에 대해서는 아래 **커맨드 옵션** 항목에서 다루겠습니다.

## 디렉토리 생성
디렉토리 생성은 다음 명령어를 입력하면 됩니다.

```sh
mkdir <디렉토리명>
```

디렉토리명은 몇가지 규칙에 따라 허용되지 않는 문자(\/?<> 등)는 이름으로 입력할 수 없습니다.

## 파일 제거
파일 제거는 다음과 같습니다.

```sh
rm <파일명>
```

디렉토리를 제거하기 위해서는 `r`옵션을 붙여야 하고, 이때 디렉토리는 비어있어야 합니다. 만약 강제로 지우고싶다면 `f` 옵션까지 붙여 입력하시면 됩니다.

## 파일 복사
파일 복사는 다음과 같습니다.

```sh
cp <복사할 대상> <원하는 위치>
```

예를 들어 /hello/world 경로의 파일을 /target/file 로 복사 & 붙여넣고 싶다면 다음과 같이 입력합니다.
```sh
cp /hello/world /target/file
```

## 파일 이동
파일을 그냥 이동시키기 위해서는 다음을 입력하시면 됩니다.

```sh
mv <대상> <위치>
```

`mv`는 파일 이름을 변경할 때도 사용할 수 있습니다.

## 커맨드 옵션

각 커맨드는 옵션을 붙여서 기능을 조금 달리할 수 있습니다. 기본적으로 `-` 또는 `--`를 입력하여 옵션을 붙입니다. `-`는 옵션명이 한 글자일 경우에 사용되고, `--`는 하나의 옵션이 한 글자가 아니라 여러 글자일 경우 사용됩니다. 또한 `-`로 붙일 수 있는 옵션은 한번에 붙일 수 있습니다. 이해가 되지 않으니 예시로 설명드리겠습니다.

**`ls` 명령어에 `a` 옵션 붙이기**
```sh
$ ls -a
```

**`ls` 명령어에 `a` 옵션과 `l` 옵션 붙이기**
```sh
$ ls -a -l
```

또는

```sh
$ ls -al
```

**`ls` 명령어에 `all` 옵션 붙이기**
```sh
$ ls --all
```
여기서 `all` 옵션은 `a` 옵션과 같은 옵션입니다. (`-a` = `--all`)

## Help
각 명령어는 명령어의 사용법을 내장시켜 확인할 수 있습니다. `-h` 옵션 또는 `--help`를 추가하여 명령어를 입력해보시기 바랍니다. 출력되는 결과물에는 해당 명령어가 어떤 역할을 하는지, 옵션은 어떤 옵션이 있고 어떤 역할을 하는지 잘 적혀있습니다.

```sh
$ cd --help
cd: cd [-L|[-P [-e]] [-@]] [dir]
    Change the shell working directory.

    Change the current directory to DIR.  The default DIR is the value of the
    HOME shell variable.

    The variable CDPATH defines the search path for the directory containing
    DIR.  Alternative directory names in CDPATH are separated by a colon (:).
    A null directory name is the same as the current directory.  If DIR begins
    with a slash (/), then CDPATH is not used.

    If the directory is not found, and the shell option `cdable_vars' is set,
    the word is assumed to be  a variable name.  If that variable has a value,
    its value is used for DIR.

    Options:
      -L        force symbolic links to be followed: resolve symbolic
                links in DIR after processing instances of `..'
      -P        use the physical directory structure without following
                symbolic links: resolve symbolic links in DIR before
                processing instances of `..'
      -e        if the -P option is supplied, and the current working
                directory cannot be determined successfully, exit with
                a non-zero status
      -@        on systems that support it, present a file with extended
                attributes as a directory containing the file attributes

    The default is to follow symbolic links, as if `-L' were specified.
    `..' is processed by removing the immediately previous pathname component
    back to a slash or the beginning of DIR.

    Exit Status:
    Returns 0 if the directory is changed, and if $PWD is set successfully when
    -P is used; non-zero otherwise.
```

