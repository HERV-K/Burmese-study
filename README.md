# 미얀마어 문자·회화 학습 워크북 (GitHub Pages PWA)

로컬 HTML 빌드나 파일 전송 없이, **Google AI Studio → GitHub 업로드 → 폰(PWA) 즉시 학습** 흐름으로 운영하는 미얀마어 학습 웹앱입니다.

## 최초 1회 설정 (5분)
1. GitHub에서 새 저장소 생성 (**Public** 선택).
2. 이 폴더 안의 모든 파일(`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `lessons/`)을 저장소 루트에 업로드.
3. 저장소 상단 **Settings → Pages → Branch: `main`, Folder: `/ (root)` → Save**.
4. 1~2분 뒤 생성된 `https://<아이디>.github.io/<저장소명>/` 주소를 스마트폰 브라우저에서 열고 **홈 화면에 추가**하여 앱처럼 사용합니다.

## 새 레슨 추가 루틴 (30초)
1. 웹앱 상단 **⚙️ AI Studio · 추가** 버튼 → **AI Studio 다음 레슨 프롬프트 복사** 클릭.
2. Google AI Studio(System Instructions + Structured Output 스키마 적용)에 붙여넣고 원하는 주제 입력 → JSON 생성.
3. 웹앱 **⚙️ AI Studio · 추가** 모달에 JSON 붙여넣기 → **검증 및 업로드 파일 생성** 클릭.
4. 다운로드된 **`l0X.json`**과 갱신된 **`index.json`** 2개 파일을 GitHub 저장소의 `lessons/` 폴더에 업로드(덮어쓰기)하면 1분 뒤 폰에 자동 반영됩니다.
