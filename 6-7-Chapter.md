6장 (서버 설정 방법) 
- App의 Push Notification 설정이 Enable인지 Disable인지 구분하여 처리하지 않도록 한다. 만약 Disable 되었다면 알림은 모두 무시된다 

7장 
- AppDelegate의 `didFinishLaunchingWithOptions` 메서드에서 APNs에 등록 메서드를 호출하여 등록이 성공하면 `didRegisterForRemoteNotificationsWithDeviceToken` 메서드가 호출되며 이 메서드 안에서 애플리케이션 서버에 발급받은 토큰 정보를 전송한다
