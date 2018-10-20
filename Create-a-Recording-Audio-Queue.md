어떻게 RecordingAudioQueue를 생성하는지 설명한다. `AudioQueueNewInput` 메서드는 Callback을 사용하며 CustomStructure는 이전 단계에서 구성된다

```
AudioQueueNewInput (                              // 1
    &aqData.mDataFormat,                          // 2
    HandleInputBuffer,                            // 3
    &aqData,                                      // 4
    NULL,                                         // 5
    kCFRunLoopCommonModes,                        // 6
    0,                                            // 7
    &aqData.mQueue                                // 8
);
```

1. `AudioQueueNewInput` 메서드는 New Recording Audio Input Queue를 생성한다
2. 위에서 설정한 Audio Data Format을 입력한다
3. RecordingAudioQueue에 사용할 Callback 함수를 설정한다
4. RecordingAudioQueue를 위한 커스텀 구조체를 입력한다
5. Callback이 호출될 run loop를 설정한다. NULL은 기본으로 설정된 행동을 한다는 의미는 내부 스레드에서 Callback이 호출 됨을 의미한다. 이는 AudioQueue가 Application의 사용자 스레드가 사용자가 녹음을 중지할 때 까지 대기하는 동안 녹음할 수 있음 을 의미한다
6. Callback이 호출 될 run loop mode를 지정한다. 일반적으로 kCFRunLoopCommonModes 상수가 입력된다
7. 0이 입력되어야 한다
8. 출력될 때 사용되며, 새롭게 할당된 Recording Audio Queue 이다

#### Recording Audio 
```
aqData.mCurrentPacket = 0;                           // 1
aqData.mIsRunning = true;                            // 2
 
AudioQueueStart (                                    // 3
    aqData.mQueue,                                   // 4
    NULL                                             // 5
);
// Wait, on user interface thread, until user stops the recording
AudioQueueStop (                                     // 6
    aqData.mQueue,                                   // 7
    true                                             // 8
);
 
aqData.mIsRunning = false;                           // 9
```
1. Audio file에 녹화한 데이터를 쓰기 전에 packet index를 0으로 초기화한다
2. 상태 관리를 위한 커스텀 객체가 Audio Queue가 현재 동작중임을 나타내기 위해 상태를 running으로 설정한다. 이 플래그는 RecordingAudioCallback에 의하여 사용된다
3. `AudioQueueStart` 함수는 자신의 스레드 위에서 AudioQueue를 실행한다
4. 시작할 AudioQueue를 지정한다
5. 바로 시작됨을 나타내기 위해 NULL을 지정한다
6. `AudioQueueStop` 함수는 RecordingAudioQueue를 멈추고 다시 설정하도록 한다
7. 멈추고 다시 설정할 AudioQueue 
8. 멈춤을 동기화하기 위해 true로 설정한다. 관련 내용은 [이 문서](https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/AboutAudioQueues/AboutAudioQueues.html#//apple_ref/doc/uid/TP40005343-CH5-SW17)를 참조한다
9. 상태 관리를 위한 커스텀 객체가 더 이상 실행되고 있지 않음을 표시하기 위해 false로 설정한다

#### Clean up After Recording
Recording이 모두 끝나면 AudioQueue를 Dispose하고 AudioFile을 닫아야 한다. 
```
AudioQueueDispose (                                 // 1
    aqData.mQueue,                                  // 2
    true                                            // 3
);
 
AudioFileClose (aqData.mAudioFile);                 // 4
```
1. `AudioQueueDispose` 함수는 AudioQueue와 AudioQueue의 리소스를 모두 Dispose한다 (AudioQueueBuffer도 포함된다)
2. Dispose할 AudioQueue를 지정한다
3. 동시에 AudioQueue를 Dispose 하기 위해 true로 설정한다
4. Recording에 사용한 AudioFile을 Close 한다. 