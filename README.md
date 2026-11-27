<div align="center">

**한국어** · [English](./README.en.md)

# 윤성국 | Frontend Engineer

### FEYS-LAB
<sub>Frontend · Yoon Seongguk Lab</sub>

### 복잡한 제품을 검증 가능한 구조로 바꾸고,
### 해결 과정을 팀이 다시 사용할 수 있는 자산으로 남깁니다.

`React` · `TypeScript` · `Next.js` · `Testing` · `Frontend Architecture`

[Portfolio](https://seonggukyoon-portfolio.vercel.app/) · [Resume](https://app.notion.com/p/Frontend-Engineer-2240958387f480318d17ff5cad933e03) · [Email](mailto:ym0520047@gmail.com)

</div>

---

## 👋 About Me

안녕하세요. React와 TypeScript를 기반으로 웹 제품을 개발하는 6년차 프론트엔드 엔지니어 윤성국입니다.

B2C 웹과 WebView, 운영 Admin, 엔터프라이즈 제품을 개발했습니다. 로그인·본인인증 같은 사용자 진입 기능부터 데이터 조회·결과 화면, 운영 관리 기능까지 제품의 주요 영역을 담당했습니다. 현재는 브라우저 렌더링 SDK와 이를 활용하는 웹 제품을 만들고 있습니다.

코드를 작성할 때는 동작 여부뿐 아니라 변경 전후의 결과를 확인할 수 있는 기준을 함께 만듭니다. 운영 중 발견한 문제는 테스트와 자동화에 반영하고, 해결 과정은 문서로 남겨 재발 가능성을 줄입니다.

---

## 🧭 What I Do

- **제품 개발**: React·Next.js·TypeScript로 B2C 웹, WebView, 운영 Admin과 B2B 엔터프라이즈 제품을 개발하며 WebView와 앱의 통신 인터페이스도 설계했습니다.
- **상태와 데이터 흐름**: TanStack Query로 서버 상태를 관리하고, Zustand·Redux·Jotai를 제품 규모와 상태의 성격에 맞게 사용합니다.
- **컴포넌트와 라이브러리**: 반복되는 UI와 제품 기능을 재사용 가능한 컴포넌트·npm 패키지로 만들고, Storybook을 통해 디자이너·기획자와 동작 기준을 공유합니다.
- **품질 자동화**: 실제 장애와 회귀 사례를 테스트로 전환하고, Vitest·Testing Library·Playwright 검증을 CI에 연결합니다.
- **성능과 접근성**: 번들·렌더링 비용을 측정하고 지연 로딩·폰트·이미지를 최적화하며 Lighthouse와 브라우저 테스트로 확인합니다.

---

## 🏢 Current Work

### Sonix Health — B2B Enterprise Web

의료기관에서 사용하는 AI 분석 제품과 운영 도구의 프론트엔드를 개발하고 있습니다. 외부 뷰어 라이브러리를 자체 SDK로 전환했으며, 제품 요구사항에 맞는 렌더링·디코딩·측정 기능과 패키지 배포 환경을 함께 관리합니다.

- **15만 LOC 규모의 제품 프론트엔드**를 기능 단위로 분리하고 TypeScript 검증 범위 확대
- 실제 장애와 회귀 사례를 반영한 **CI 검증 단계 10개** 운영
- Vitest·Testing Library 컴포넌트 테스트와 Playwright E2E 시나리오를 여러 서비스에서 재사용할 수 있는 구조로 설계
- 공통 권한·라우팅·미들웨어 구조를 설계하고 여러 프론트엔드 서비스에 적용
- **17개 서비스의 기술 문서와 ADR 276건**을 하나의 문서 허브에서 관리

[Ontact Health](https://www.ontacthealth.com/kr/index.php) · [Sonix Health](https://www.sonixhealth.ai/ko)

---

## 🧸 Selected Projects

<table>
  <tr>
    <td width="33.33%" valign="top">
      <a href="https://feys-arcade.vercel.app"><img src="./assets/projects/feys-arcade.png" alt="FEYS 다락 오락실 표지" width="100%" /></a>
      <br /><strong>FEYS Arcade</strong><br />
      <sub>직접 만든 브라우저 게임 10종을 설치 없이 바로 하는 게임 허브</sub><br />
      <a href="https://feys-arcade.vercel.app">Play</a> · <a href="https://feys-assets.vercel.app">Assets</a>
    </td>
    <td width="33.33%" valign="top">
      <a href="https://github.com/gook-lab/orca-agent-scheduler"><img src="./assets/projects/agent-scheduler.png" alt="Agent Scheduler 패널 — 터미널별 예약 목록" width="100%" /></a>
      <br /><strong>Agent Scheduler</strong><br />
      <sub>Orca 터미널의 AI 에이전트에게 정해진 시각에 프롬프트를 보내는 플러그인</sub><br />
      <a href="https://github.com/gook-lab/orca-agent-scheduler">Code</a> · <a href="https://github.com/gook-lab/orca-agent-scheduler/releases">Releases</a>
    </td>
    <td width="33.33%" valign="top">
      <a href="https://pig-ma.vercel.app"><img src="./assets/projects/pig-ma.png" alt="pig-ma 무한 캔버스" width="100%" /></a>
      <br /><strong>pig-ma</strong><br />
      <sub>도형·텍스트·커넥터·댓글을 한 화면에서 다루는 무한 캔버스</sub><br />
      <a href="https://github.com/gook-lab/pig-ma">Code</a> · <a href="https://pig-ma.vercel.app">Demo</a>
    </td>
  </tr>
</table>

### 🕹️ FEYS Arcade — 브라우저 게임 10종 · 공용 에셋 허브

[FEYS 다락 오락실](https://feys-arcade.vercel.app)은 직접 만든 게임을 한곳에 모은 허브입니다. 게임마다 배포 상태와 최근 업데이트를 모아 카드에 보여 주고, 패치 노트를 한국어·영어로 함께 제공합니다. 게임에 쓰는 3D 모델·스프라이트·사운드는 [에셋 허브](https://feys-assets.vercel.app)에서 묶음 단위로 버전과 라이선스를 관리합니다.

| Game | Description | Stack |
| --- | --- | --- |
| [균열 던전](https://rift-dungeon.vercel.app) | 띄우고 받아치며 연타를 쌓는 2.5D 픽셀 벨트스크롤 액션 | Phaser 3 · TypeScript |
| [등불수호대](https://lantern-keep.vercel.app) | 영웅으로 싸우고 타워를 키워 등불을 지키는 3D 타워 디펜스 | three.js · React · TypeScript |
| [달무리](https://moonhalo-gamma.vercel.app) | 무기 두 개를 합쳐 새 무기로 키우는 3D 무리 생존 | three.js · TypeScript |
| [크립트 서바이버즈](https://crypt-survivors-delta.vercel.app) · [Code](https://github.com/gook-lab/crypt-survivors) | 렌더러 없는 시뮬레이션으로 밸런스를 검증하는 불릿헤븐 로그라이트 | PixiJS 8 · JavaScript · Vitest |
| [물풍선 대작전](https://water-balloon-arcade-ebon.vercel.app) · [Code](https://github.com/gook-lab/water-balloon-arcade) | 격자 위 물줄기로 상대를 가두는 2D 픽셀 아케이드 | React · JavaScript · Canvas |
| [도깨비 원정](https://dokkaebi-quest.vercel.app) | 무공을 이어 맞히며 강호를 누비는 무협 횡스크롤 RPG | Phaser 3 · React · Supabase |
| [유화 여행자](https://oil-forest.vercel.app) · [Code](https://github.com/gook-lab/oil-traveler) | 지도에서 고른 곳을 유화 속 풍경처럼 걷는 탐험 | three.js · JavaScript |
| [도토리섬](https://dotori-isle.vercel.app) | 현실 시계에 맞춰 섬의 하루가 흐르는 생활 시뮬레이션 | React Three Fiber · TypeScript |
| [복셀 던전](https://voxel-dungeon.vercel.app) | 복셀 월드를 캐고 지으며 쿼터뷰 던전으로 이어지는 샌드박스 | React Three Fiber · TypeScript |
| [드래곤 크립트](https://dungeon-craft-nine.vercel.app) | 쓰러뜨릴지 살려 보낼지 고르는 던전 RPG | PixiJS · JavaScript |

### 🧰 Libraries & Tools — 컴포넌트 · 캔버스 · 개발 도구

| Project | Description | Stack |
| --- | --- | --- |
| [modul](https://github.com/gook-lab/modul) | 제품별 스타일 확장을 열어 둔 헤드리스 React 컴포넌트 라이브러리 | React · TypeScript · Radix UI · Storybook |
| [pig-ma](https://github.com/gook-lab/pig-ma) · [Demo](https://pig-ma.vercel.app) | 도형·리치 텍스트·커넥터·댓글을 지원하는 무한 캔버스 라이브러리 | React · Konva · Zustand · Tiptap |
| [Agent Scheduler](https://github.com/gook-lab/orca-agent-scheduler) | Orca 터미널의 Claude Code·Codex·Gemini CLI에 정해진 시각에 프롬프트를 보내는 플러그인. 터미널이 쉬는 때를 기다려 보내고 결과를 한 줄로 남깁니다 | TypeScript · Orca Plugin API |
| [SysPulse](https://github.com/gook-lab/syspulse) | AI 개발 세션과 프로세스의 자원 사용량·입력 대기·워크트리를 함께 살펴보는 macOS 메뉴 막대 앱 | Swift · SwiftUI · AppKit |

### 🌱 Apps — 일상에서 쓰는 웹앱

| Project | Description | Stack |
| --- | --- | --- |
| [myeongri-seojae](https://github.com/gook-lab/myeongri-seojae) · [Demo](https://saju-blond-six.vercel.app) | 대운과 시기별 흐름을 살펴보는 명리 서비스 | React · TypeScript · Tailwind CSS |
| [nihongo](https://github.com/gook-lab/nihongo) · [Demo](https://nihan-go-test.netlify.app/) | 간격 반복 학습과 AI 튜터를 결합한 일본어 학습 PWA | React · Firebase · IndexedDB · Gemini |
| [점심 고르기](https://github.com/gook-lab/lunch-app) · [Demo](https://lunch-app-fawn.vercel.app) | 후보 추첨과 게임 연출을 분리해 팀이 함께 점심을 정하는 웹앱 | React · TypeScript · Firebase · Kakao Maps |
| [룸 시뮬레이터](https://github.com/gook-lab/room-simulator) · [Demo](https://roomcast-flame.vercel.app) | 2D 평면도를 그리고 1인칭으로 걸어 보는 3D 인테리어 배치 도구 | React · React Three Fiber · Zustand |

더 많은 프로젝트와 구현 과정은 [포트폴리오](https://seonggukyoon-portfolio.vercel.app/)에서 확인할 수 있습니다.

---

## 🛠️ Skills

| Category | Technologies |
| --- | --- |
| Language | TypeScript · JavaScript |
| Framework & Library | React · Next.js · Vite · Vue.js |
| State & Data | TanStack Query · Zustand · Redux · Jotai |
| UI | Tailwind CSS · Radix UI · Emotion · Storybook |
| Testing & Monitoring | Vitest · Testing Library · Playwright · Sentry |
| Rendering | WebGL2 · WebCodecs · Canvas · PixiJS |
| Delivery | GitHub Actions · GitLab CI · npm · Nexus · Vercel |

---

## 🔍 How I Work

- 변경 전후 결과를 비교할 수 있는 기준을 먼저 정합니다.
- 장애와 회귀 사례를 테스트로 남겨 다음 변경에서도 같은 문제를 확인합니다.
- 반복되는 해결 과정은 문서와 공용 도구로 정리해 팀이 다시 사용할 수 있게 합니다.
- 기획자·디자이너와 요구사항, UX, 기술적 제약을 함께 확인하고 구현 가능한 대안을 제안합니다.

---

<div align="center">

결과의 근거를 확인하고, 복잡한 문제를 검증 가능한 설계와 기술로 해결합니다.

</div>
