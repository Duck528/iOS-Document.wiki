레코딩에 사용할 AudioQueue 버퍼를 준비하기 전에, 이전에 작성한 `DeriveBufferSize` 함수를 사용한다. 이 함수는 사용할 Recording AudioQueue에 사이즈를 할당한다.

```
DeriveBufferSize (                               // 1
    aqData.mQueue,                               // 2
    aqData.mDataFormat,                          // 3
    0.5,                                         // 4
    &aqData.bufferByteSize                       // 5
);
``` 
1. `DeriveBufferSize` 함수는 AudioQueue Buffer에 적절한 사이즈를 할당한다
2. 버퍼 사이즈를 할당한 AudioQueue를 나타낸다 
3. Recording 할 파일의 Audio 데이터 포맷을 기입한다
4. 각 AudioQueue Buffer가 가져야 할 Audio 시간을 설정한다. 일반적으로 1/2 초가 사용된다
5. 출력으로 사용될 땐 각 AudioQueue Buffer의 바이트 사이즈이다. 값은 AudioQueue를 위한 커스텀 구조체에 위치한다.