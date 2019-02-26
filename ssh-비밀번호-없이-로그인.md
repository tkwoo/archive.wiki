https://blog.asamaru.net/2016/01/26/ssh-login-without-password/

공개키 등록 방식

    ssh-keygen -t rsa
    ssh-copy-id -i ~/.ssh/id_rsa.pub [user]@[host]


