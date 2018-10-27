## AVAudioEngine 클래스
엔진은 연결된 다수의 오디오 노드를 관리하며 동적인 노드 구성을 할 수 있다. 

### AVAudioEngine Workflow 
1. AVAudioEngine을 생성한다 
2. 다수의 노드를 생성한다
3. 생성된 다수의 노드를 `AVAudioEngine`에 부착한다
4. 노드 사이를 연결한다 
5. 엔진을 시작한다

## AVAudioNode 클래스 
노드는 다음 3가지 블럭들로 구성된다. N개의 입력과 M개의 출력은 버스로 지정된다.
모든 버스는 Audio Data Format을 가진다.

- Source - Player, 녹음기
- Process - Mixer, Effect 
- Destination - Speaker 

### Output Node 
AVAudioEngine은 OutputNode라 불리는 추상 목적지 노드를 가진다. 
OutputNode는 AudioData를 Output 하드웨어에게 전달하며, 독립적인 인스턴스는 생성할 수 없다

### Mixer Node 
N개의 입력을 하나의 출력으로 Processing 한다.
Volume은 각각의 InputBus, 또는 Processing된 OutputBus에서 조정된다.
Mixer 노드의 출력의 결과물을 다시 MixerNode의 Input으로 받을 수 있는데, 이를 Sub-Mixing 이라 한다

### Player Node 
파일 또는 버퍼의 데이터를 재생하는 역할을 한다. 이벤트를 스케줄링하여 특정한 시간에 재생되도록 할 수 있다.
