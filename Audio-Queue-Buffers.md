Audio Queue Buffer는 Data Structure로 AudioQueue.h에 정의된 AudioQueueBuffer 타입이다. 
```
typedef struct AudioQueueBuffer {
    const UInt32   mAudioDataBytesCapacity;
    void *const    mAudioData;
    UInt32         mAudioDataByteSize;
    void           *mUserData;
} AudioQueueBuffer;
typedef AudioQueueBuffer *AudioQueueBufferRef;
```

<b>mAudioData</b> <br/>
이 데이터 필드는 Audio Queue Buffer 그 자체를 가리키며, 재생되거나 녹음되는 오디오 데이터의 일시적인 블록을 위한 컨테이너 역할을 하는 메모리 블록이다. 이 이외의 다른 데이터는 Audio Queue가 Buffer를 관리하는데 도움을 주는 역할을 한다

Audio Queue는 많은 수의 버퍼를 사용할 수 있으며, Application이 얼마나 많은 수의 버퍼를 사용할지 정하게 된다. 일반적인 Buffer의 수는 3이며, 이는 하나의 버퍼가 디스크에 써지는 동안에 나머지 버퍼는 새로운 데이터로 채울 수 있음 을 의미한다. 마지막 세번째 버퍼는 Disk I/O 시간이 지연될 때 보충으로 사용될 수 있다.

Audio Queue는 Buffer를 위한 메모리 관리를 수행한다. 
- AudioQueueAllocateBuffer 메서드를 호출할 때 Audio Queue는 Buffer들을 할당한다. 
- AudioQueueDispose 메서드를 호출함으로써 Audio Queue를 할당해제 할 때, Audio Queue는 Buffer의 메모리를 해제하게 된다 

이러한 특징은 응용프로그램에 추가된 Recording과 Playback 특징을 더 견고하게 만들어 주며 리소스 사용을 더 최적화한다. 