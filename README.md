# hwpx_editor · 한글 문서 편집기

hwp·hwpx 문서를 웹 브라우저에서 열어 고치고 hwpx로 저장하는 편집기입니다.

**바로 쓰기: https://hwpxall.web.app**

## 기능

- hwp·hwpx 파일 열기(끌어다 놓기 가능), 새 문서 만들기, hwpx로 저장
- 글꼴, 글자 크기, 굵게·기울임·밑줄·취소선, 글자 색, 형광펜
- 정렬, 줄 간격, 왼쪽 여백, 쪽 나누기
- 표 넣기, 줄·칸 추가와 삭제, 그림 넣기
- 찾기·바꾸기(표 안의 글자 포함), 되돌리기·다시 실행, 화면 배율, 인쇄

암호가 걸린 문서는 열 수 없습니다. hwp 파일도 저장은 hwpx 형식으로 합니다.

저장 형식은 한글 2024와 같은 hwpx 5.1.2(XML 1.5)입니다. 이전 버전으로 만든 hwpx도 저장하면 이 형식으로 올라가며, 더 새로운 버전의 문서는 원래 버전을 유지합니다.

## 단축키

한글 2024의 단축키를 따릅니다. 전체 목록은 편집기에서 `F1`을 누르면 볼 수 있습니다.

- 파일: `Alt+N` 새 문서, `Alt+O` 불러오기, `Alt+S` 저장, `Alt+V` 다른 이름으로 저장
- 글자: `Ctrl+B` 진하게, `Alt+Shift+E`/`R` 크게/작게, `Alt+Shift+W`/`N` 자간 넓게/좁게, `Ctrl+M, R` 빨강
- 문단: `Ctrl+Shift+M`/`L`/`R`/`C` 정렬, `Alt+Shift+Z`/`A` 줄 간격 넓게/좁게
- 편집: `Ctrl+Shift+Z` 다시 실행, `Ctrl+Y` 한 줄 지우기, `Alt+C` 모양 복사, `Ctrl+F` 찾기, `Ctrl+H` 찾아 바꾸기, `Ctrl+L` 다시 찾기

편집기가 열려 있는 동안 새로 고침(`F5`), 즐겨찾기(`Ctrl+D`) 같은 브라우저 단축키는 동작하지 않습니다. 다만 일반 탭의 `Ctrl+N`·`Ctrl+T`·`Ctrl+W`와 여기에 `Shift`를 더한 키는 웹 페이지가 막을 수 없습니다. 다음 중 하나를 쓰세요.

- 전체 화면(`F11`) 또는 **앱 설치**로 만든 앱 창에서 실행: 이 키들도 편집기로 들어옵니다(Chrome, Edge).
- 일반 탭에서는 `Alt`를 더해 누르기: 표 만들기 `Ctrl+Alt+N, T`

## 개인정보

문서는 브라우저 안에서만 처리하며 서버로 보내지 않습니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `public/index.html` | 편집기 전체(단일 HTML 파일). 내려받아 바로 열어도 됩니다. |
| `public/manifest.webmanifest`, `public/icon-*.png` | 앱 설치 정보와 아이콘 |
| `firebase.json` | Firebase Hosting 설정 |
| `licenses/` | 내장 라이브러리의 라이선스 |

## 배포

```sh
firebase deploy --only hosting
```

## 내장 라이브러리

- [JSZip](https://github.com/Stuk/jszip) 3.10.1: MIT 또는 GPLv3
- [pako](https://github.com/nodeca/pako) 2.1.0: MIT, Zlib
- [js-cfb](https://github.com/SheetJS/js-cfb) 1.2.2: Apache-2.0

한글과컴퓨터와 관련이 없는 개인 프로젝트입니다.

## 라이선스

[MIT](LICENSE). 내장 라이브러리에는 각각의 라이선스가 적용됩니다(`licenses/` 참고).
