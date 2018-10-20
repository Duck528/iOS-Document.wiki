```
// AudioQueue.h 파일에 정의됨 
AudioQueueInputCallback (
    void                               *inUserData,
    AudioQueueRef                      inAQ,
    AudioQueueBufferRef                inBuffer,
    const AudioTimeStamp               *inStartTime,
    UInt32                             inNumberPacketDescriptions,
    const AudioStreamPacketDescription *inPacketDescs
);
```

Recording Audio Queue는 callback이 write하기 위해 필요한 모든 것을 채워주며 callback을 호출한다. 즉, 위 필드 중에 비어있는 데이터는 없다. 

<b>inUserData</b>
<br/>
Audio Queue와 Buffer의 상태 정보를 가지는 사용자 정의 구조체로, 현재 쓰기 중인 오디오 파일 정보와 오디오 데이터 형식이 기재된다.

<b>inAQ</b>
<br/>
callback을 호출하는 AudioQueue 레퍼런스 

<b>inBuffer</b>
<br/>
Audio Queue에 의해 쓰여진 오디오 데이터를 가지는 Audio Queue Buffer로, callback이 필요로 하는 데이터를 가진다. 데이터는 개발자가 기재한 포맷으로 형변환되어 있다. 

<b>inStartTimer</b>
<br/>
callback은 사용하지 않는 매개변수 

<b>inNumberPacketDescriptions </b>
<br/>
If you are recording to a VBR (variable bitrate) format, the audio queue supplies a value for this parameter to your callback, which in turn passes it on to the AudioFileWritePackets function. CBR (constant bitrate) formats don’t use packet descriptions. For a CBR recording, the audio queue sets this and the inPacketDescs parameter to NULL.
즉, VBR(variable bitrate)로 Recording 할 경우 사용된다

<b>inPacketDescs</b>
<br/>
the audio queue supplies the value for this parameter, if the audio data is in a VBR format, and your callback passes it on to the AudioFileWritePackets function (declared in the AudioFile.h header file)
즉, VBR(variable bitrate)로 Recording 할 경우 사용된다


<br/>
[참조 사이트](https://developer.apple.com/documentation/audiotoolbox/1501687-audioqueuenewinput)