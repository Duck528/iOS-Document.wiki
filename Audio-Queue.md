### Audio Queue 정의 및 아키텍쳐
- 오디오를 재생하고 녹화하기 위한 iOS 또는 Mac OS X의 객체
- `AudioQueueRef` 데이터 타입으로 나타나며, AudioQueue.h 헤더 파일에 정의되어 있다
- Audio Queue Buffer의 집합이며, 각각의 버퍼는 오디오 데이터에 대한 임시적인 저장공간이다
- Buffer Queue엔 Audio Buffer가 정렬되어 저장된다
- Audio Queue Callback
- 오디오 큐의 구조는 목적이 녹화인지, 재생인지에 따라 달라지며 그 차이는 Audio Queue가 Input과 Output에 어떻게 연결되는지 그리고 callback 메서드의 역할이 무엇인지로 나타난다
### Audio Queue 역할 
- 오디오 하드웨어와 연결한다 
- 메모리 관리
- 압축된 오디오 포맷에 대하여 필요할 경우 알 맞는 코덱을 선택해 사용
- 녹화와 재생 사이를 중재한다 

#### Recording Audio Queue 구조 
[Input Audio => Audio Queue => (callback) => Outgoing Audio]
<br/><br/>
<img width="600" src="https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/Art/recording_architecture_2x.png"/>
<br/>

Recording Audio Queue의 Input은 일반적으로 마이크와 같은 외부 오디오 하드웨어에 연결된다.
iOS의 오디오는 내장 마이크 또는 외부 마이크로 부터 입력된다. 
Recording Audio Queue의 Output은 개발자가 입력한 callback에 의해 결정된다. 
디스크에 녹음될 경우 callback은 Audio Queue로 부터 얻어진 데이터를 디스크의 오디오 파일에 쓰게 된다. 
하지만, callback 데이터를 메서드는 디스크에 쓰지 않고 직접적으로 애플리케이션에 전달할 수 있다.

Recording, Playback에 관계없이 모든 Audio queue는 하나 또는 여러개의 Audio Queue Buffer를 가진다.
이러한 Buffer는 Buffer Queue라 불리는 시퀀스에 채워진 순서에 따라 번호가 기재된 뒤 정렬되어 채워진다.
기재된 번호는 추후에 데이터를 Audio Queue에서 callback으로 넘겨지는 순서로 사용된다.

#### Playback Audio Queue 구조 
[Incoming audio =>(callback)=> Audio Queue => Outgoing Audio]
<br/><br/>
<img width="600" src="https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/Art/playback_architecture_2x.png"/>

재생을 위한 Audio Queue에서 callback은 주로 입력 처리에 사용된다.
callback은 디스크 또는 다른 소스에서 데이터를 획득하여 Audio Queue에 넘겨주는 책임을 가진다. 
또한 Playback callback은 재생할 데이터 유무를 판단하여 Audio Queue가 멈출지 말지를 결정한다. 

일반적으로 Playback Audio Queue의 출력은 스피커와 같은 외부 하드웨어와 연결된다. 
iOS의 경우 사용자에 의해 선택된 디바이스에 연결된다.
