공식 블로그 소개글 Nov.2018 : https://devblogs.nvidia.com/speed-up-inference-tensorrt/
sdk docs : https://docs.nvidia.com/deeplearning/sdk/tensorrt-developer-guide/index.html

pytorch to trt : https://github.com/modricwang/Pytorch-Model-to-TensorRT

cuda9.0에 설치하려면..
https://devtalk.nvidia.com/default/topic/1049920/tensorrt/trouble-installing-tensorrt-5-1-rc-for-tensorflow-1-13-1/

tensorrt install
https://eehoeskrap.tistory.com/302

    2. tar 파일 압축 해제
    $ tar xzvf TensorRT-5.1.x.x.Ubuntu-1x.04.x.x86_64-gnu.cuda-x.x.cudnn7.x.tar.gz
 
    3. LD_LIBRARY_PATH 추가하기 
    $ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<eg:TensorRT-5.1.x.x/lib>

    4. 휠 파일 설치 
    python 2.7 or python 3.x 버전에 따라 pip2 or pip3 사용하여 설치 

    $ cd TensorRT-5.1.x.x/python
      # for python 2.7
    $ sudo pip2 install tensorrt-5.1.x.x-cp27-none-linux_x86_64.whl
      # for python 3.x
    $ sudo pip3 install tensorrt-5.1.x.x-cp3x-none-linux_x86_64.whl
    
    $ cd TensorRT-5.1.x.x/uff
      # for python 2.7
    $ sudo pip2 install uff-0.6.3-py2.py3-none-any.whl
      # for python 3.x
    $ sudo pip3 install uff-0.6.3-py2.py3-none-any.whl
    
    # 위치 /usr/local/bin/convert-to-uff 인지 확인
    $ which convert-to-uff

    $ cd TensorRT-5.1.x.x/graphsurgeon
      # for python 2.7
    $ sudo pip2 install graphsurgeon-0.4.0-py2.py3-none-any.whl
      # for python 3.x
    $ sudo pip3 install graphsurgeon-0.4.0-py2.py3-none-any.whl
 
    5. 설치 확인 
    $ tree-d
    $ python
      import tensorrt as trt

