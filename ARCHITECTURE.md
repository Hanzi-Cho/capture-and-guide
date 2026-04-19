# Capture & Guide - Architecture Design

본 문서는 브라우저 DOM 위에 복잡한 애니메이션 UI를 얹고 직접 멀티모달 API(GPT/Gemini)와 통신하는 **Capture & Guide** 익스텐션의 시스템 아키텍처를 정의합니다.

## 1. 익스텐션 프레임워크 비교 및 추천

기존 `study-lol-extension`과 같은 Vanilla JS 셋업은 단순한 DOM 조작에는 적합하나, 상태 관리(State)가 필요한 복잡한 UI(하단 고정 채팅창, 화면 요소 위 툴팁/박스, 캡처 영역 지정 도구 등)를 모두 `document.createElement`로 구현하기엔 유지보수성이 현저히 떨어집니다.

**결론: Plasmo (React + TypeScript) 도입 강력 추천**
- **이유 1**: Content Scripts 내부로 React 컴포넌트(UI)를 격리된 Shadow DOM 형태로 안전하게 주입하는 기능이 내장되어 기존 웹페이지의 CSS와 충돌하지 않습니다.
- **이유 2**: API 호출 로직 분리, 스토리지 관리(API Key 저장 등) 기능이 훅(Hook) 형태로 깔끔하게 제공됩니다.
- **이유 3**: 모던 웹 개발자 경험에 맞는 HMR(Hot Module Replacement) 지원으로 새로고침 없이 즉각적인 UI 디버깅이 가능합니다.

---

## 2. Core Architecture Diagram

```mermaid
graph TD
    subgraph Web Page [Current Browser Tab]
        DOM[Original Website DOM]
        subgraph Injected React UI (Shadow DOM)
            CU[Floating Chat UI <br/> input, model switch]
            GO[Guide Overlay UI <br/> glows, tooltips]
            CO[Capture Overlay UI <br/> drag select area]
        end
    end

    subgraph Service Worker [Background.js]
        API_MGR[API Manager <br/> Gemini / GPT-4V]
        CAP_MGR[Screen Capture Manager <br/> chrome.tabs API]
    end

    subgraph Chrome Storage
        STORE[(API Keys & Settings)]
    end

    %% Flow %%
    CU -- "1. Request Action via shortcut or chat" --> CAP_MGR
    CAP_MGR -- "2. Trigger Screen Capture" --> ChromeAPI((Browser Engine))
    ChromeAPI -- "3. Return Base64 Image" --> CAP_MGR
    CAP_MGR -- "4. Sends Image + Text" --> API_MGR
    STORE -- "Reads API Keys" --> API_MGR
    API_MGR -- "Call LLM API" --> ExternalAPI((OpenAI/Google Endpoint))
    ExternalAPI -- "Return JSON Steps" --> API_MGR
    API_MGR -- "5. Forward Steps data" --> GO
    GO -- "6. Render target animations" --> DOM
    DOM -. "7. User clicks/mutates" .-> GO
    GO -- "8. Trigger next step" --> GO
```

---

## 3. 핵심 컴포넌트 구조 (Plasmo 기준)

### 3.1. `background.ts` (Event Page / Service Worker)
- **책임**: 무거운 논리 수행 및 외부 외부망 통신, 익스텐션 고유 API 호출.
- Content Script에서 CORS 제약으로 직접 호출하기 어려운 외부 API를 대신 호출합니다.
- `chrome.tabs.captureVisibleTab`을 수행해 스크린샷 퀄리티 및 데이터 축출 딜레이를 최소화합니다.

### 3.2. `contents/chat-dock.tsx` (바텀 채팅 UI)
- **책임**: 사용자와의 직접적인 소통 창구. (Gemini/GPT 선택 토글, 프롬프트 입력창 제공)
- 페이지 하단에 Fixed (고정) 포지션으로 표시되며, React의 `useState`를 이용해 채팅 로그 형식을 그립니다.

### 3.3. `contents/interactive-guide.tsx` (애니메이션 가이드)
- **책임**: 수신된 `Task Steps`를 DOM 트리에 매핑하고 시각적 인디케이터(애니메이션) 송출.
- `getBoundingClientRect()`을 이용해 현재 스크롤 위치 대비 정확한 요소 위치를 계산하여 Highlight 렌더링.
- MutationObserver를 통해 페이지 이동이나 컴포넌트 비동기 로딩으로 타겟 요소가 늦게 뜰 때를 대비.

### 3.4. `options.tsx` (설정 페이지)
- **책임**: API 토큰 저장 및 전역 설정 관리.
- 유출 방지를 위해 Plasmo Storage(Storage API 래퍼) 활용하여 브라우저 로컬 구역에 암호화 보관.

---

## 4. 데이터 플로우 디자인 요약
1. **요청 발동**: `Alt+S` 혹은 하단 채팅창 발화 시, `Capture Overlay`가 나타남. 
2. **범위 수집**: 유저가 특정 버튼/영역 드래그로 선택.
3. **취합 및 전송**: 
   - 화면 전체 스크린샷 (배경 상황)
   - 크롭된 영역 정보 (사용자 인터랙션 초점)
   - 질문 텍스트
   - 위 정보가 Background.ts로 전달 후 Vision API 연동.
4. **결과 해석**: API 응답은 "Action(예: click), Selector(예: `.btn-submit`), Description(예: '결제 제출 버튼')" 형태로 강제 규격화(JSON Schema 지시).
5. **UI 인터랙션 가동**: 전달받은 JSON Step 배열 값에 따라 `Guide Overlay`가 첫 요소를 향해 포인팅 애니메이션 및 진행 로직 개시.
