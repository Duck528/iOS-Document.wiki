AudioQueue를 위해 사용할 Audio data format을 어떻게 설정하는지 설명한다. AudioQueue는 file에 recording된 데이터를 저장하기 위해 이 format을 사용한다

```
AQRecorderState aqData;                                       // 1
 
aqData.mDataFormat.mFormatID         = kAudioFormatLinearPCM; // 2
aqData.mDataFormat.mSampleRate       = 44100.0;               // 3
aqData.mDataFormat.mChannelsPerFrame = 2;                     // 4
aqData.mDataFormat.mBitsPerChannel   = 16;                    // 5
aqData.mDataFormat.mBytesPerPacket   =                        // 6
   aqData.mDataFormat.mBytesPerFrame =
      aqData.mDataFormat.mChannelsPerFrame * sizeof (SInt16);
aqData.mDataFormat.mFramesPerPacket  = 1;                     // 7
 
AudioFileTypeID fileType             = kAudioFileAIFFType;    // 8
aqData.mDataFormat.mFormatFlags =                             // 9
    kLinearPCMFormatFlagIsBigEndian
    | kLinearPCMFormatFlagIsSignedInteger
    | kLinearPCMFormatFlagIsPacked;
```
1. AudioQueue의 상태를 관리하기 위한 커스텀 클래스의 객체를 생성한다. 그 구조체의 `mDataFormat` 필드는 `AudioStreamBasicDescription` 구조체를 포함한다. `mDataFormat` 필드에 설정된 값은 AudioQueue를 위한 audio format의 초기 설정 및 녹음된 데이터를 저장할 파일의 format을 제공한다. 
2. `kAudioFormatLinearPCM`으로 audio data format 타입을 설정한다. 더 자세한 내용은 [이 문서](https://developer.apple.com/documentation/coreaudio/core_audio_data_types)를 참고한다
3. Sample 비율을 44.1 kHz로 설정한다
4. 채널의 개수를 2로 설정한다
5. 각 채널의 depth를 16으로 설정한다
6. 각 Packet의 바이트의 수를 정의한다. 각 프레임마다의 바이트를 4로 설정한다. 즉, 각 샘플당 2채널 x 2바이트가 된다
7. 각 프레임 당 Packet의 수를 설정한다. 
8. 파일 타입을 `AIFF`로 설정한다. 사용할 수 있는 파일 타입은 `AudioFile.h`에 기술된다. 개발자는 어떤 파일 타입이던 코덱이 설치되어 있으면 사용할 수 있다. 자세한 내용은 [이 문서](https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioQueueProgrammingGuide/AboutAudioQueues/AboutAudioQueues.html#//apple_ref/doc/uid/TP40005343-CH5-SW14)를 참고한다
9. 각 파일 타입에 필요한 flat를 설정한다