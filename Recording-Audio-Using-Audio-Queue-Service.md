Audio Queue Service를 사용하여 Recording을 할 때, 목적지는 파일, 네트워크, 메모리의 객체 등 어디든지 될 수 있다. 이 문서에선 가장 기초적인 디스크 파일에 녹음하는 방법을 기술한다. 

#### Recording 절차
1. 상태, Format, 경로 등의 정보를 관리하기 위한 커스텀 구조체를 정의한다
2. 실질적인 Recording을 수행하기 위핸 Audio Queue Callback을 정의한다
3. 선택적으로 Audio Queue Buffer 사이즈를 정의한다. 쿠키를 사용하는 형식으로 녹음하는 경우 매직 쿠키로 작업할 코드를 작성한다
4. 커스텀 구조체의 필드를 채운다. 이 작업에는 Audio Queue가 Recording 중인 파일의 스트림과 파일의 경로를 기재하는 작업이 포함된다
5. Recording Audio Queue를 생성하고 Audio Queue Buffer를 만들도록 요청한다. 또한 Recording할 파일을 생성한다
6. Audio Queue가 Recording을 시작하도록 요청한다
7. Recording이 완료되면, Audio Queue가 멈추고 파기될 것을 요청한다. Audio Queue가 Dispose될 때 Buffer도 같이 Dispose 된다. 

#### 상태관리를 위한 커스텀 구조체 정의
```
static const int kNumberBuffers = 3;                            // 1
struct AQRecorderState {
    AudioStreamBasicDescription  mDataFormat;                   // 2
    AudioQueueRef                mQueue;                        // 3
    AudioQueueBufferRef          mBuffers[kNumberBuffers];      // 4
    AudioFileID                  mAudioFile;                    // 5
    UInt32                       bufferByteSize;                // 6
    SInt64                       mCurrentPacket;                // 7
    bool                         mIsRunning;                    // 8
};
```

1. AudioQueue가 사용할 버퍼의 수를 정의한다. 디폴트 값은 3으로 자세한 내용은 [이 문서]()를 참조한다
2. `AudioStreamBasicDescription` 구조체는 디스크에 쓸 Audio 데이터 포맷을 나타낸다. 이 형식은 mQueue 필드로 지정된 Audio Queue에 의하여 사용된다. `mDataForat` 필드는 사용되는 Application의 코드에 의해 설정된다. AudioQueue의 `kAudioQueueProperty_StreamDescription` 프로퍼티를 쿼리하여 값을 업데이트 하는게 권장된다. 만약, MAC OS X v10.5라면 `kAudioConverterCurrentInputStreamDescription` 프로퍼티를 대신 사용한다
3. RecordingAudioQueue는 Application에 의해 생성하여 삽입된다
4. AudioQueue에 의해 관리되는 Buffer 들의 주소를 가리키는 포인터 배열이다
5. AudioFile 객체로 Application이 Audio 데이터를 녹음할 파일을 나타낸다
6. 각각의 AudioQueueBuffer 사이즈(단위 바이트)를 결정한다. 이 값은 이 예시에선 `DeriveBufferSize` 메서드에 의해 계산된다. 
7. 현재 AudioQueueBuffer 로 부터 쓰여지는 Packet의 인덱스를 가리킨다
8. AudioQueue가 현재 실행중인지 가리키는 Bool 변수 

#### Recording Audio Queue Callback 작성
```
static void HandleInputBuffer (
    void                                *aqData,             // 1
    AudioQueueRef                       inAQ,                // 2
    AudioQueueBufferRef                 inBuffer,            // 3
    const AudioTimeStamp                *inStartTime,        // 4
    UInt32                              inNumPackets,        // 5
    const AudioStreamPacketDescription  *inPacketDesc        // 6
)
```
1. 일반적으로 `aqData`는 AudioQueue를 위한 상태 정보를 담는 커스텀 구조체이다.
2. 이 callback을 소유하는 AudioQueue 객체를 가리킨다
3. 녹음될 Audio Data를 가지는 AudioQueueBuffer를 가리킨다
4. 간단한 녹음에는 사용되지 않는 프로퍼티로, 자세한 내용은 [이 문서](https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/AQRecord/RecordingAudio.html#//apple_ref/doc/uid/TP40005343-CH4-SW4)를 참조한다
5. 일반적으로 0은 CBR 데이터를 가리킨다. 자세한 내용은 [이 문서](https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/AQRecord/RecordingAudio.html#//apple_ref/doc/uid/TP40005343-CH4-SW4)를 참조한다
6. Packet Description을 필요로 하는 압축된 Audio 데이터 Format으로, Packet Description은 Buffer의 Packet을 위한 Encoder에 의해 생성된다 

#### Writing an Audio Queue Buffer to Disk 
Recording AudioQueue Callback의 첫 번째 임무는 Buffer를 디스크에 쓰는 일이다. 이 Buffer는 AudioQueue가 입력장치로 부터 받은 새로운 데이터를 막 채워넣기를 끝낸 Buffer이다. Callback은 `AudioFileWritePackets` 메서드를 사용한다. 
```
AudioFileWritePackets (                     // 1
    pAqData->mAudioFile,                    // 2
    false,                                  // 3
    inBuffer->mAudioDataByteSize,           // 4
    inPacketDesc,                           // 5
    pAqData->mCurrentPacket,                // 6
    &inNumPackets,                          // 7
    inBuffer->mAudioData                    // 8
);
```

1. 이 메서드는 `AudioFile.h` 헤더 파일에 정의되어 있으며 Buffer의 내용을 Audio DataFile에 저장한다
2. 데이터가 쓰여질 AudioFile을 가리킨다. 그리고 `pAqData` 변수는 상태 관리를 위해 만든 커스텀 객체를 가리킨다
3. `false`를 입력할 경우 데이터 캐싱이 되지 않음을 의미한다
4. Audio Data가 쓰여진 바이트의 수가 입력된다. `inBuffer` 변수는 Callback으로 넘어간 AudioQueueBuffer 나타낸다
5. AudioData를 위한 Packet Description 배열을 의미한다. NULL은 필요한 Packet Description이 없음을 의미한다. (CBR의 경우 필요하지 않음)
6. 쓰여질 Packet의 Index 정보
7. Input의 경우 Write할 Packet의 수, Output의 경우 Written된 Packet의 수
8. Audio 파일에 쓸 새로운 데이터

#### Enqueuing an Audio Queue Buffer 
AudioQueueBuffer의 데이터가 오디오 파일에 쓰여졌기 때문에, Callback은 Buffer를 AudioQueue에 Enqueueing 한다. 다시 AudioQueue로 돌아가면 새롭게 들어오는 데이터를 수용하길 기다린다. 

```
AudioQueueEnqueueBuffer (                    // 1
    pAqData->mQueue,                         // 2
    inBuffer,                                // 3
    0,                                       // 4
    NULL                                     // 5
);
```
1. `AudioQueueEnqueueBuffer` 메서드는 AudioQueueBuffer를 AudioQueue's Buffer Queue에 넣는다
2. AudioQueue에 지정된 AudioQueueBuffer를 Add한다. `pAqData` 변수는 AudioQueue의 상태를 관리하기 위한 사용자 지정 커스텀 구조체이다. 
3. Enqueue할 AudioQueueBuffer를 가리킨다
4. AudioQueueBuffer의 데이터의 Packet Description의 수이다. Recording에 이 변수는 사용되지 않기 때문에 0을 입력된다
5. AudioQueueBuffer의 데이터를 설명하는 Packet Descriptions의 배열이다. Recording엔 사용되지 않기 때문에 NULL로 설정한다

#### Recording Audio Queue Callback
```
static void HandleInputBuffer (
    void                                 *aqData,
    AudioQueueRef                        inAQ,
    AudioQueueBufferRef                  inBuffer,
    const AudioTimeStamp                 *inStartTime,
    UInt32                               inNumPackets,
    const AudioStreamPacketDescription   *inPacketDesc
) {
    AQRecorderState *pAqData = (AQRecorderState *) aqData;               // 1
 
    if (inNumPackets == 0 &&                                             // 2
          pAqData->mDataFormat.mBytesPerPacket != 0)
       inNumPackets =
           inBuffer->mAudioDataByteSize / pAqData->mDataFormat.mBytesPerPacket;
 
    if (AudioFileWritePackets (                                          // 3
            pAqData->mAudioFile,
            false,
            inBuffer->mAudioDataByteSize,
            inPacketDesc,
            pAqData->mCurrentPacket,
            &inNumPackets,
            inBuffer->mAudioData
        ) == noErr) {
            pAqData->mCurrentPacket += inNumPackets;                     // 4
    }
   if (pAqData->mIsRunning == 0)                                         // 5
      return;
 
    AudioQueueEnqueueBuffer (                                            // 6
        pAqData->mQueue,
        inBuffer,
        0,
        NULL
    );
}
```