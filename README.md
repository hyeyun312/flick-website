# FLICK — 빛으로 여는 한 컷

손전등 하나로, 일상의 무거운 장면을 유쾌한 상상으로 재해석해 새로운 시선을 제안하는 경험 브랜드 FLICK의 웹사이트입니다.

## 폴더 구성

```
index.html        사이트 전체 (HTML · CSS · JS가 한 파일에 들어 있음)
img/              이미지와 마지막 FLICK 영상 (flick-kids.mp4)
js/               GSAP, ScrollTrigger, Lenis, three.js
fonts/            Pretendard 웹폰트
.nojekyll         GitHub Pages가 파일을 그대로 쓰도록 하는 빈 파일
```

## GitHub Pages로 올리기

1. GitHub에서 새 저장소를 만듭니다 (예: `flick-website`, Public).
2. 이 폴더 안의 파일을 **전부** 저장소 맨 위에 올립니다. `index.html`이 저장소 최상단에 있어야 합니다.
   - 웹에서 올릴 때: 저장소 화면 → **Add file → Upload files** → 폴더 안 파일과 폴더를 끌어다 놓기 → **Commit changes**
   - `.nojekyll`은 숨김 파일이라 끌어다 놓기에서 빠질 수 있어요. 빠져도 사이트는 동작합니다.
3. 저장소 **Settings → Pages** → Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 두고 **Save**.
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 열립니다.

## 참고

- 로컬에서 볼 때는 `index.html`을 바로 더블클릭하면 영상·폰트가 막힐 수 있어요. 폴더에서 `python3 -m http.server` 를 실행한 뒤 `http://localhost:8000` 으로 여세요.
- 영문 장식 글꼴(Instrument Serif)만 Google Fonts에서 불러옵니다. 나머지는 모두 폴더 안에 들어 있습니다.
- FLICK House 버튼은 `https://claude.ai/artifact/Nskni4rM7ozTxZ7zcmDSh5` 로 연결됩니다. 주소를 바꾸려면 `index.html`에서 이 주소를 찾아 바꾸면 됩니다.
