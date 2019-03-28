https://github.com/tkwoo/archive/wiki/Weight-Standardization

이거 보고 한 번 정리해야겠다 싶어서..

![](https://bloglunit.files.wordpress.com/2018/04/ec8aa4ed81aceba6b0ec83b7-2018-04-11-ec98a4ed9b84-3-07-41.png?w=1400) [출처] 루닛 블로그

입력이 N H W C 일때,
gamma, beta, mean, var 의 shape 은?

BN : (C,) (C,) (C,) (C,) <br>
LN : (N,) (N,) (N,) (N,) <br>
IN : (N, C) (N, C) (N, C) (N, C) <br>
GN : (N, C/G) (N, C/G) (N, C/G) (N, C/G) --> 이건 확실히 계산을 안해봐서 확신이 없네용.. G/C 인가.. <br>