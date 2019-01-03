lstm 코드는 아래와 같이 표현될 수 있습니다.

`output, (hidden, cell) = lstm(input, (hidden, cell))`

문제는 lstm 동작에서 stacked 상황과 bidirection이 섞여있는 경우 output, hidden, cell이 어떻게 출력되는지 알기 어려운데요,

그림으로 그려봤습니다.

<img src="https://github.com/tkwoo/archive/blob/master/picture/stackedLSTM.png" width=850>

아래를 돌려보면 더 좋습니다.

    model = nn.LSTM(5,10,2,batch_first=True,bidirectional=True)
    o,(h,c) = model(torch.randn(2,2,5))
    print(h[2]==o[:,-1,:10])
    print(h[3]==o[:,0,10:])