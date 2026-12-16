# hwpx_editor · 한글 문서 편집기

hwp·hwpx 문서를 웹 브라우저에서 열어 고치고 hwpx로 저장하는 편집기입니다.

**바로 쓰기: https://hwpxall.web.app**

## 기능

- hwp·hwpx 파일 열기(끌어다 놓기 가능), 새 문서 만들기, hwpx로 저장
- 글꼴, 글자 크기, 굵게·기울임·밑줄·취소선, 글자 색, 형광펜
- 정렬, 줄 간격, 왼쪽 여백, 쪽 나누기
- 표 넣기, 줄·칸 추가와 삭제, 그림 넣기
- 되돌리기·다시 실행, 화면 배율, 인쇄

암호가 걸린 문서는 열 수 없습니다. hwp 파일도 저장은 hwpx 형식으로 합니다.

## 개인정보

문서는 브라우저 안에서만 처리하며 서버로 보내지 않습니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `public/index.html` | 편집기 전체(단일 HTML 파일). 내려받아 바로 열어도 됩니다. |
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
