### Repo란? ###
Repo는 구글에서 제공하는 git 레파지토리 관리를 위한 유틸

manifest(일종의 설정파일)을 정의하여 git 레파지토리를 checkout받거나 하는등의 일련의 작업에 있어서
편의를 가져올 수 있다는게 장점.

#### 사용 방법 ####
* 설치
```C
$ mkdir ~/bin
$ echo "export PATH+=:$HOME/bin" >> ~/.bashrc
$ source ~/.bashrc
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
```

* repo init

git clone에 해당하는 작업.
> repo init -u ssh://[레파지토리 URL]/manifest -b [브렌치]    (마스터를 통째로 받으려면 -b 뒤로 생략)

위 명령을 실행하면 URL에 접근해서 manifest에 설정된 default.xml파일을 읽어서 git clone할 준비를 하는것

* repo sync

repo init 을 통해 clone할 준비를 했으면 (( $ repo sync -j8 )) 과 같은 명령을 통해서 클론 시작

* repo start
> repo start [브렌치] --all