# pooshe-up 테스트 사이트 (`/test/`)

- 주소: https://yungkuang0420.github.io/daily-pose/test/
- 본 사이트(https://yungkuang0420.github.io/daily-pose/)를 건드리지 않고 수정·실험해 보는 공간입니다.
- `test/poses-history.json` 은 `test/index.html` 이 `./poses-history.json` 으로 읽는 독립 사본입니다. 여기서 포즈를 고치거나 지워도 본 사이트 데이터에는 영향이 없습니다.
- 이미지는 `../poses/...` 로 본 사이트의 기존 이미지 폴더를 그대로 참조합니다(중복 복사 없음). 테스트 전용 새 이미지를 쓸 때는 `test/poses/` 에 넣고 `image` 값을 `../test/poses/파일명.png` 처럼 적으면 됩니다.
- `[테스트]` 표시와 `TEST` 배지는 `test/index.html` 안의 `테스트 사이트 전용` 주석 블록(`TEST`, `TITLE_PREFIX`, `IMG_PREFIX`)으로 모여 있습니다.

## 본 사이트에 반영할 때
1. `test/index.html` 에서 `테스트 사이트 전용` 주석이 붙은 블록(설정 변수, CSS, TEST 배지, 푸터 안내)을 제거합니다.
2. 이미지 경로가 `../poses/...` 대신 `poses/...` 가 되도록 `IMG_PREFIX`(또는 static `img` 의 `src`)를 원래대로 돌립니다.
3. 바뀐 내용을 루트의 `index.html` / `poses-history.json` 으로 옮깁니다.
