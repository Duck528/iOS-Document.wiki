### 1장
PUSH Notification은 사용자의 설정에 의해 전달되지 않음을 유의하며, 과도한 사용은 사용자 경험에 오히려 좋지 않으므로 자제해서 사용해야 한다 

### 2장
- PUSH Notification은 주체에 따라 Local, Remote PUSH Notification으로 구분된다 
- Apple은 Remote Notification 전송을 위해 APNs(Apple Push Notification Service)를 미리 만들어 제공한다 
- Remote Notification을 전송하기 위해 APNs 에서 발급받은 토큰이 필요하다
- Local Notification은 디바이스에서 스케쥴링되는 Notification을 의미하며 타이머 등을 사용해 스케줄링 할 수 있다 

### 3장
- Push Notification에 사용되는 데이터를 `PlayLoad`라 부르며, 이 안에 Notification에 대한 모든 정보가 담기게 된다 
- `Payload`의 최대 크기는 4kb 이며 이 보다 더 클 경우 APNs는 요청을 무시한다 
- `Payload`는 JSON 형태로 전달되며 이 안에 예약된 `Key`를 사용해 데이터를 전달한다 
- `Alert`는 Notification에 보여질 Title 및 Body를 정의한다. 이 안에 `thread_identifier`를 사용해 Grouping Notification을 지정할 수 있다 
- `Badge`는 Notification의 Title 왼 편에 보여지는 App Icon을 의미하며 숫자를 지정하여 표시한다. 만약 0을 사용할 경우 보여지지 않음을 의미한다
- `Sound`는 PUSH Notification을 받았을 때 나오는 소리를 의미하며 파일이름과 확장자를 사용해 나타낸다. 주로 `caf` 확장자를 사용하며 Mac에서 터미널 명령어를 사용해 `MP3` 형식을 `CAF`로 변환할 수 있다 
