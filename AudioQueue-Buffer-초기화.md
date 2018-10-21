생성한 AudioQueue 에게 AudioQueue Buffers를 준비하도록 요청하는 방법을 기술한다. 

```
for (int i = 0; i < kNumberBuffers; ++i) {           // 1
    AudioQueueAllocateBuffer (                       // 2
        aqData.mQueue,                               // 3
        aqData.bufferByteSize,                       // 4
        &aqData.mBuffers[i]                          // 5
    );
 
    AudioQueueEnqueueBuffer (                        // 6
        aqData.mQueue,                               // 7
        aqData.mBuffers[i],                          // 8
        0,                                           // 9
        NULL                                         // 10
    );
}
```

1. AudioQueue의 각 버퍼를 순회한다 
2. `AudioQueueAllocateBuffer` 함수는 AudioQueue가 AudioQueue Buffer에 메모리를 할당하도록 만든다 
3. 이 Buffer를 소유하고 메모리를 할당할 AudioQueue를 지정한다
4. AudioQueue 버퍼에 할당될 메모리 사이즈를 지정한다.
5. 출력시에 새롭게 할당된 AudioBuffer를 의미한다. Buffer에 대한 포인터는 AudioQueue에 사용되는 커스텀 구조체에 위치한다
6. `AudioQueueEnqueueBuffer` 함수는 AudioQueue 안에 Buffer를 넣는다
7. Buffer를 넣을 AudioQueue를 지정한다
8. Enqueue할 AudioBuffer를 지정한다
9. Recording 할 AudioQueue Buffer를 Enqueue 할 때 사용되는 매개변수
10. Recording에는 사용되지 않는 매개변수