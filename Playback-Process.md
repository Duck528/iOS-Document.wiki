재생이 될 때, 하나의 Audio Queue Buffer는 스피커와 같은 출력 장치로 보내진다. Buffer Queue에 들어있는 나머지 버퍼들은 재생될 순서를 기다리며 정렬되어 있게 된다. 

Audio Queue는 재생된 버퍼를 재생된 순서대로 callback에 보낸다. callback은 새로운 오디오 데이터를 버퍼로 부터 읽어들이고 다시 Audio Queue에 넣는다. <br/><br/>

<img width="600" src="https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/Art/playback_callback_function_2x.png"/>

1. Application은 Playback Audio Queue를 준비한다. Application은 Audio Queue의 Buffer를 위해 callback을 한 번 호출하여 버퍼에 데이터를 채우고 Buffer Queue에 데이터가 채워진 버퍼를 넣는다. 이러한 준비 과정은 사용자가 AudioQueueStart 메서드를 호출하는 즉시 재생이 될 수 있도록 도와준다. 
2. Audio Queue는 출력장치에 첫 번째 버퍼를 보낸다. 첫 번째 버퍼가 재생이 되자마자, Playback Audio Queue는 위 단계를 계속 반복한다. 