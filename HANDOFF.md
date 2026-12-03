# [인수인계 가이드] 티니핑 생성기 (Teenieping Generator)

> **To. Antigravity (AI Coding Assistant)**
> 이 문서는 '티니핑 생성기' 프로젝트의 현재 아키텍처, 데이터 모델, 핵심 로직 및 제약 사항을 담고 있습니다. 이 문서를 컨텍스트로 삼아 사용자의 후속 요구사항(기능 추가, 리팩토링, 버그 수정 등)을 이어서 작업해 주세요.

---

## 1. 프로젝트 개요
- **목적**: 사용자가 다수의 티니핑 이미지, 프로필 사진, 텍스트 정보를 조합해 규격화된 '이름표'를 대량으로 디자인하고 일괄 생성/출력하는 오프라인 스튜디오 도구.
- **기술 스택**: 순수 HTML, CSS, Vanilla JavaScript (외부 라이브러리, 프레임워크, npm, 빌드 도구 일절 사용 안 함).
- **스타일 분리**: `css/main.css` (오피스 은폐 모드와 티니핑 모드를 일체형으로 포함하는 메인 UI 스타일시트)
- **실행 환경**: 로컬 브라우저 (Chrome 최신). 별도의 백엔드 서버 없이 브라우저 단에서 모든 이미지 디코딩, 파일 압축, 렌더링을 처리.

## 2. 절대 지켜야 할 아키텍처 원칙 (Constraints)
1. **단일 렌더링 파이프라인**: 캔버스 미리보기, 전체 보기 그리드, 단건/일괄 300 DPI PNG 저장, A4 인쇄 시트 생성은 **반드시 `renderCardToCanvas()` 단일 함수 하나만 공유**하여 렌더링 결과물의 100% 일치를 보장해야 합니다.
2. **Vanilla JS 유지**: ZIP 파일 생성조차 외부 라이브러리(`JSZip` 등) 없이 순수 JS(CRC32 및 Store 플래그)로 직접 구현되어 있습니다. 이 기조를 유지하세요.
3. **직관적 UI/UX**: 복잡한 X/Y 수치 입력창 대신, 캔버스 직접 드래그&드롭, 모서리 핸들 리사이징, 슬라이더(`range`), 원클릭 프리셋 버튼을 통해 제어하도록 설계되었습니다.
4. **메모리 최적화**: 업로드된 다량의 Base64 이미지는 `imageCache (Map)`에 `HTMLImageElement`로 캐싱해 두고 렌더링하며, Undo/Redo 스택(`historyStack`)에는 무거운 이미지 데이터를 제외한 JSON 스냅샷만 저장합니다.

## 3. 핵심 데이터 모델 (State Object)
전역 상태 객체인 `state`는 다음의 구조를 가집니다:

```json
{
  "spec": { 
    "widthMm": 90, "heightMm": 55, 
    "printMarginMm": 10, "printGapMm": 2, "showCropMarks": true 
  },
  "library": { 
    "teeniepings": [], "profiles": [], "backgrounds": [], "fonts": [] 
  },
  "cards": [
    {
      "id": "card_...",
      "teeniepingId": "tp_...",
      "profileId": "pf_...",
      "name": "김하츄", "role": "매니저", "dept": "이모션 왕국",
      "customTexts": [
        { "id": "txt_...", "text": "자유 텍스트", "x": 0.33, "y": 0.78, "w": 0.32, "h": 0.12, "fontSizeMm": 2.8, ... }
      ],
      "background": { "type": "gradient", "color1": "#...", "color2": "#...", "radiusMm": 4, ... },
      "elements": {
        "teenieping": { "x": 0.65, "y": 0.1, "w": 0.29, "h": 0.8 },
        "profile": { "x": 0.06, "y": 0.16, "w": 0.24, "h": 0.68, "shape": "circle", ... },
        "name": { "x": 0.33, "y": 0.18, "w": 0.31, "h": 0.22, "fontSizeMm": 6.2, ... }
        // role, dept 포함
      }
    }
  ],
  "activeCardIndex": 0,
  "selectedElementKey": "name", // 선택된 요소 (캔버스 드래그 및 우측 패널 동기화 기준)
  "currentView": "editor",      // 'editor' | 'grid' | 'print'
  "isSecretMode": false         // false: 단정한 '스마트 이름표 생성기'(은폐) | true: 화려한 '티니핑 생성기'
}
```

## 4. 은폐 모드 (Camouflage Mode) & 시크릿 모드 전환
1. **기본 상태 (오피스 은폐 모드)**:
   - 외부 시선이나 업무 환경을 고려하여 기본적으로 "티니핑" 단어와 공주풍 핑크빛 UI가 완전히 은폐됩니다.
   - 단정한 모던 블루/슬레이트 그레이 스타일과 '스마트 명찰·이름표 생성기' 명칭으로 작동합니다.
   - 캔버스 더미 이미지도 깔끔한 비즈니스 엠블럼 아이콘으로 렌더링됩니다.
2. **시크릿 모드 전환 (비밀 버튼 & 핫키)**:
   - **구석의 비밀 버튼**: 상단 헤더 바 최우측 끝의 은밀한 버전 텍스트(`v2.4.0`)를 누르면 화려하고 아기자기한 본래의 티니핑 UI 디자인과 문구로 100% 즉시 전환됩니다.
   - **브랜드 로고 트리플 클릭**: 좌측 상단 로고 영역을 3회 빠르게 클릭해도 동일하게 토글됩니다.
   - **보스 키 (단축키)**: `Ctrl + Shift + S` 또는 `Ctrl + Shift + T`를 누르면 언제 어디서든 0.1초 만에 은폐 모드 <-> 티니핑 모드를 즉각 교체할 수 있습니다.
   - 기존의 모든 캔버스 렌더링, 인쇄 시트, ZIP 생성, JSON 백업 및 편집 기능은 어떠한 손상도 없이 온전하게 유지됩니다.

## 5. 티니핑 도감(픽셔너리 `pictionary.html`) 연동 아키텍처
1. **시크릿 티니핑 모드 전용 버튼 노출**:
   - 티니핑 모드가 활성화되었을 때만 좌측 패널 상단 및 드롭존 아래에 `📖 도감(픽셔너리)` 버튼이 노출됩니다. (은폐 모드에서는 완전 비노출)
2. **인앱 팝업 모달 & 새 창 듀얼 지원**:
   - 이름표 생성기 화면 내에서 바로 볼 수 있는 넓은 임베디드 iframe 팝업(`#pictionaryModal`)을 지원하며, 새 창/새 탭 열기(`window.open`)도 함께 지원합니다.
3. **안전한 이미지 Data URL 변환 & `postMessage` 연동**:
   - `pictionary.html`에서 티니핑을 선택하면 외부 위키 이미지를 캔버스를 통해 깨끗한 Base64 Data URL로 인메모리 변환한 후 표준 `window.postMessage`로 전달합니다. (CORS 오염 방지 및 fallback SVG 지원)
   - `nametagMaker.html`은 수신된 티니핑 사진을 `state.library.teeniepings`에 캐싱/등록하고, 현재 활성 이름표의 이름/직책/소속/캐릭터에 즉시 자동 적용합니다.

---

## 6. UI 디자인 시안(테마) 추가 및 테스트 가이드라인

### 1. 스타일 아키텍처
- 모든 UI 스타일은 [`css/`](file:///c:/Users/darth/OneDrive/문서/headQuarter/nametag_maker/css) 디렉터리에서 독립된 파일로 관리됩니다.
- **기준 메인 버전**: [`css/main.css`](file:///c:/Users/darth/OneDrive/문서/headQuarter/nametag_maker/css/main.css)
- [`nametagMaker.html`](file:///c:/Users/darth/OneDrive/문서/headQuarter/nametag_maker/nametagMaker.html) 상단의 `<link id="appThemeStyle" rel="stylesheet" href="css/main.css" />`를 통해 주입됩니다.

### 2. 신규 시안 생성 규칙 (반드시 준수)
1. **파일명 규칙**: `css/theme-<시안명>.css`
   - 예시: `css/theme-bootstrap.css` (부트스트랩 엔터프라이즈풍), `css/theme-editorial.css` (스위스 미니멀풍), `css/theme-neobrutalism.css` (뉴브루탈리즘풍)
2. **이중 모드(Dual-Mode) 필수 보존**:
   각 시안은 반드시 다음 두 영역을 모두 구현하여, 은폐 모드 <-> 티니핑 모드 전환 시 시안의 개성이 유지되면서도 콘셉트가 자연스럽게 전환되어야 합니다.
   - `:root { ... }`: 해당 시안의 **오피스 은폐 모드** (단정하고 절제된 비즈니스 룩)
   - `body.teenieping-mode { ... }`: 해당 시안의 **티니핑 모드** (동일한 디자인 조형 언어를 유지하되 핑크/퍼플 등 화려한 색감으로 치환)
3. **핵심 CSS 변수 호환성 유지**:
   기존 컴포넌트들이 정상 렌더링되도록 아래의 필수 변수를 빠짐없이 정의/오버라이드해야 합니다:
   - 색상: `--bg-app`, `--bg-panel`, `--bg-soft`, `--bg-muted`, `--primary`, `--primary-hover`, `--primary-light`, `--accent`, `--border`, `--text-main`, `--text-sub`, `--brand-color`
   - 조형/효과: `--radius-sm`, `--radius-md`, `--shadow-card`, `--canvas-shadow`, `--stage-bg`

### 3. 시안 교체 및 테스트 방법
- **HTML에서 정적 교체**:
  [`nametagMaker.html`](file:///c:/Users/darth/OneDrive/문서/headQuarter/nametag_maker/nametagMaker.html) 8번째 줄의 `href` 속성을 테스트할 시안 경로(예: `css/theme-bootstrap.css`)로 변경.
- **브라우저 콘솔에서 동적 전환 (새로고침 없이 즉시 확인)**:
  ```javascript
  document.getElementById('appThemeStyle').href = 'css/theme-bootstrap.css';
  ```

### 4. 주의사항 (UI 스타일 vs 캔버스 결과물)
- 본 UI 스타일시트는 **에디터 도구의 인터페이스(상단 바, 사이드 패널, 모달, 버튼, 캔버스 배경 스테이지 등)**의 디자인을 제어합니다.
- 이름표 카드 자체(인쇄물 및 PNG 저장 결과물)는 `renderCardToCanvas()` 단일 파이프라인(JavaScript Canvas 2D)으로 그려지므로, UI 테마 변경이 실제 명찰 렌더링 결과물에 부작용을 일으키지 않습니다.
