#### PUSH Notification 커스터 마이징
- Notification Content extension 타겟을 추가 해야 함 
- 3D 터치를 사용하여 볼 수 있음

#### PUSH를 사용한 텍스트 입력
- UNTextInputNotificationAction을 카테고리에 추가하면 텍스트 입력이 가능함
- 입력받은 텍스트는 didReceive(_:completionHandler:)에서 response를 UNTextInputNotificationResponse로 캐스팅 한 뒤 userText 프로퍼티에 접근하여 사용할 수 있음

#### Attachment
- notification.request.content.attachments를 사용하여 ServiceExtension에서 content에 추가한 attachments를
didReceive 메서드에서 접근할 수 있음 

#### Video Attachment
- `ContentExtension의 optional 프로퍼티인 mediaPlayPauseButtonType: UNNotificationContentExtensionMediaPlayPauseButtonType` 구현 필요 