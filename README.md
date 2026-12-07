# SpotDiff — 가족사진 틀린그림찾기

사진 한 장을 넣으면 **틀린그림찾기 퍼즐**을 자동으로 만들어 주는 아주 작은 macOS 앱입니다.

- 눈에 띄는 물체를 스스로 찾아 **사라짐 · 색 변경 · 위치 이동 · 좌우반전 · 크기 변경**으로 바꿉니다.
- 사람(얼굴·몸)은 건드리지 않습니다.
- 차이 개수(3~10개)와 차이 유형을 고를 수 있고, 힌트 · 정답 보기 · 타이머 · 실수 카운트를 지원합니다.
- 원본 / 변경본 / 정답 좌표(JSON)로 내보내 인쇄용 퍼즐로도 쓸 수 있습니다.
- 모든 처리는 Mac 안에서만 이루어집니다. App Sandbox가 켜져 있고 네트워크 권한이 없습니다.

## 설치

```bash
brew install --cask bemoregt/tap/spotdiff
```

(Apple Silicon / Intel 모두 지원하는 유니버설 빌드입니다. macOS 14 Sonoma 이상)

설치 후 Applications 폴더에서 아이콘으로 실행하셔도 됩니다.

```bash
open -a SpotDiff
```

## 랜딩 페이지

https://bemoregt.github.io/spotdiff/
