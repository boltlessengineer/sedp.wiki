# 개요

사용자의 기기(모바일, 데스크탑 등)에서 동작하는 PWA 웹 앱의 클라이언트 사이드 코드를 다룹니다.

## 경로

`/client` 폴더를 기준으로 작업합니다.

# 개발 언어

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

# 코드

## index.html

```html
<!-- /client/index.html (line 8) -->
    <link rel="manifest" href="./manifest.json">
```

메인 `/client/index.html` 파일을 PWA 앱으로 만들기 위해 manifest 파일을 명시합니다.

```html
<!-- /client/index.html (line 21) -->
  <script src="index.js"></script>
```
ServiceWorker, WebPush 관련 로직을 처리할 JS 파일(`/client/index.js`)을 불러옵니다.

## manifest.json
경로 : /client/manifest.json
```json
{
  "name": "SEDP_Client",
  "short_name": "SEDP",
  "icons": [
    {
      "src": "/images/icons-512.png",
      "type": "image/png",
      "sizes": "512x512"
    }
  ],
  "theme_color": "#2196f3",
  "background_color": "#f3cb21",
  "display": "standalone",
  "orientation": "portrait",
  "start_url": "."
}
```

[TODO] 각 항목 설명

## index.js

```javascript
// /client/index.js
// line 1~2
var serverKey =
  "<서버키>";
```

서버와의 WebPush 통신 과정에서 사용할 서버키를 명시합니다.\
`<서버키>` 부분을 생성한 서버키로 교체해주시면 됩니다.

[TODO] 그 다음 코드들 설명

## serviceWorker.js

```javascript
// /client/serviceWorker.js (line 1~4)
self.addEventListener("notificationclick", (event) => {
  const notification = event.notification;
  notification.close();
});
```

푸시 알림을 클릭했을 때 동작하는 로직입니다.

```javascript
// /client/serviceWorker.js (line 6~16)
self.addEventListener("push", (event) => {
  const body = event.data.text();

  event.waitUntil(
    self.registration.showNotification("Notification", {
      body: body,
      vibrate: [100, 50, 100],
      requireInteraction: true,
    })
  );
});
```

[TODO] 코드 설명