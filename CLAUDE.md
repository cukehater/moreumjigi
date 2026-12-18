# 모름지기

막힌 순간을 1줄로 남기는 개인 성장 기록 도구. 웹 앱 + PWA, 한국어 전용, 라이트 테마 1개.

## 문서
- 동작·문구·상태 규칙: `docs/moreumjigi-design-spec.md` (설계서 v1.0, 이게 정답)
- 보이는 모습(값·크기·배치): `docs/design/README.md`
- 디자인 토큰: `docs/design/tokens.css` (같은 값의 `tokens.json`도 있음)

## 디자인 구현 규칙
- 색·글자·간격·둥글기·그림자는 `tokens.css` 변수만 쓴다. 새 색을 만들지 않는다.
- 화면을 만들면 `docs/design/screens/`의 같은 이름 PNG와 비교한다. 정확한 수치는 `docs/design/source/*.dc.html`의 인라인 스타일에서 찾는다.
- 아이콘은 `docs/design/icons/*.svg`를 쓴다. 아이콘 라이브러리를 새로 추가하지 않는다.
- 미해결 상태에 빨강·주황을 쓰지 않는다. 빨강(`--color-feedback-error`)은 오류·삭제에만 쓴다.
- 구현 순서는 `docs/design/README.md` 7장을 따른다. 상태별 화면(로딩·빈 상태·오류)은 디자인이 없으니 설계서 D1~D9 기준으로 만든다.
