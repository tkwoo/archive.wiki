원격으로 서버에 접속해서 코드를 수정해야할 때, vim 쓸 수도 있지만... 익숙하지 않아서..
GUI가 있는 vscode를 사용해서 원격 코드 수정을 해봅시다.

참조: https://medium.com/@prtdomingo/editing-files-in-your-linux-virtual-machine-made-a-lot-easier-with-remote-vscode-6bb98d0639a4

1. [local] Launch Visual Studio Code, or install it here if you don’t have it yet
2. [local] Go to the ‘Extensions’ page and search for ‘Remote VSCode’
3. [local] Install the extension and re-launch Visual Studio Code
4. [server] In your Linux Machine, execute the following command in your terminal to install rmate<br>

    $ sudo wget -O /usr/local/bin/rmate https://raw.github.com/aurora/rmate/master/rmate<br>
    $ sudo chmod a+x /usr/local/bin/rmate

5. [local] Go back to your Visual Studio Code and open up the command palette (CTRL+P for Windows and CMD+P for Mac) then execute the >Remote: Start Server command.
6. [local] Once the server is ready, open up a new terminal and connect to your Linux Machine using the following command:<br>

    $ ssh -R 52698:127.0.0.1:52698 user@server.ip

7. [server] In your terminal, execute the rmate command with the file that you want to open up in your Visual Studio Code in your local machine<br>

    $ rmate demo.py