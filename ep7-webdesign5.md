# 클로드 웹디자인 도구 5개 — 다 알려줌 7편 설명서

전부 공개한다. DM으로 안 보낸다. 검증일 2027-01-02.

## 판정표
| 도구 | 판정 | 한 줄 이유 |
|---|---|---|
| Astryx | 조건부 | Meta 디자인 시스템, MIT. 단 React 19+ 전용 + Beta |
| Hallmark | 설치 | 테마 50개 실측 확인, MIT, AI 티 제거 |
| 21st Dev MCP | 조건부 | 무료 하루 코드 2개 제한, 계정 필요 |
| Hairline | 설치(특수용) | 커서 반응 선 그림 33종, MIT |
| Unslop | 조건부 | 9단계 다듬기, 단 이미 비슷한 ui_polish 있음, CC BY 4.0 |

## 1. Astryx
- 공식: https://github.com/meta/astryx
- React 19 프로젝트에서:
  ```
  npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
  npm install -D @astryxdesign/cli
  npx @astryxdesign/cli init
  ```
- 함정: React 19 미만 불가, CLI Node 22.13+, Beta라 API 변경 가능. 테마 7종.

## 2. Hallmark
- 공식: https://github.com/Nutlope/hallmark
- 설치(Node 18+): `npx skills add nutlope/hallmark -g`
- 실측: 테마 파일 50개 직접 셈. 저장소 클론은 124MB(이미지 포함)라 클론보다 스킬 설치 권장.

## 3. 21st Dev MCP
- 공식: https://21st.dev/llms.txt
- 설치: `npx -y @21st-dev/cli@latest setup` (브라우저 로그인) 또는
  `claude mcp add --scope user --transport http 21st https://21st.dev/api/mcp`
- 함정: 무료 하루 unlock 2회(웹/MCP/CLI 합산). React/Tailwind 중심. 컴포넌트 라이선스는 개별 확인.

## 4. Hairline
- 공식: https://github.com/lucasmarkes/hairline
- 설치: `npx skills add lucasmarkes/hairline` 또는 `npm i @lucasmarkes/hairline`
- 커서 반응 선 그림 33종, 의존성 없음. 모바일에선 효과 약함.

## 5. Unslop
- 공식: https://github.com/heydamir/unslop
- 설치: `claude plugin marketplace add heydamir/unslop` → `claude plugin install unslop@heydamir`
- 9단계: 간격→색→아이콘→문구→타이포→레이아웃→디테일→비주얼→모션. CC BY 4.0 출처 표기.

## 확인 못 한 것
Astryx 실설치, 21st 컴포넌트별 라이선스·한도 소진 동작, Hairline/Unslop 실행 품질은 검증 안 했다. 이유는 research 기록 참고.
