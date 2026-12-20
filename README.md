# ChipmunkCozy 사이트

ChipmunkCozy 앱의 정적 소개 사이트와 개인정보 처리방침입니다. 빌드 과정 없이 저장소 루트를 그대로 정적 호스팅에 올리면 됩니다.

```sh
python3 -m http.server 4174 --bind 127.0.0.1
```

브라우저에서 http://127.0.0.1:4174/ 를 엽니다.

- `index.html` 앱 소개
- `privacy.html` 개인정보 처리방침
- `assets/` 앱 화면 캡처와 아이콘. 앱 저장소에서 `?capture`, `?capture=ui` 로 열어 찍은 화면입니다.
