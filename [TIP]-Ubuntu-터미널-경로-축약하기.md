기본 값이 절대 경로로 출력되기 때문에 디렉토리를 타고 들어가면 경로가 길어져서 보기 귀찮음..

https://blankspace-dev.tistory.com/260

    export PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\W\[\033[00m\]\$ '

해주자