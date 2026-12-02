# MY EARTH

메모를 쓸수록 나만의 지구가 만들어지는 웹 프로토타입입니다. 처음엔 어두운 야간 지구에서 시작하고, 메모를 저장할 때마다 지표면에 빛이 하나씩 켜집니다.

- `index.html` 파일 하나로 되어 있어요 (three.js와 지구 텍스처는 CDN에서 불러옴).
- GitHub Pages: Settings → Pages → Branch에서 이 브랜치의 `/ (root)`를 선택하면 바로 열립니다.
- 메모는 브라우저 localStorage(`myearth.v1`)에 저장돼요.
- 위치 정하기: `analyzeMemo()`(주제 분석)와 `placeMemo()`(좌표 결정)로 나뉘어 있어요. AI 분석으로 바꾸려면 `analyzeMemo()`만 교체하면 됩니다.
