Recording이 진행중일 때, 하나의 Audio Queue Buffer는 microphone과 같은 input device에서 획득된 데이터로 채워진다. 
이 외에 Buffer Queue에 남아있는 나머지 버퍼들은 데이터가 채워질 순서를 기다리며 현재 버퍼 뒤에 줄 지어 대기하게 된다. 

Audio Queue는 오디오 데이터가 채워진 버퍼를 순서에 맞게 callback에 넘겨준다. <br/><br/>
<img width="600" src="https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/Art/recording_callback_function_2x.png"/> <br/>

1. Audio Queue는 버퍼를 획득한 데이터로 채운다 
2. 첫 번째 버퍼가 모두 차면, Audio Queue는 callback을 호출하여 꽉 채워진 버퍼를 넘긴다.
3. callback은 buffer의 내용을 오디오 파일에 쓴다. 동시에 Audio Queue는 다른 버퍼를 새로운 데이터로 채운다 
4. callback은 내용이 디스크에 모두 써진 버퍼를 다시 채워질 수 있도록 Audio Queue에 다시 넣는다. 이 과정을 사용자가 Recording을 중지할 때 까지 계속 반복한다