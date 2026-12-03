# Credits

이 저장소에 들어온 외부 유래 구성 요소의 출처를 기록합니다.

## context-pack

K2 Lee의 [AI 코딩 에이전트 성능을 확 올리는 실전 스킬: Context Pack 만들기](https://www.keyflow.me/ko/@ekyu/post/2026-07-05-ai-코딩-에이전트-성능을-확-올리는-실전-스킬-context-pack-만들기)를 참고했습니다.
다섯 작업 문서(task·files·rules·tests·done), 읽기와 수정 범위 구분, 제외 범위·중단 조건·검증 한계·
변경하지 않은 영역 보고, 리뷰에 diff를 연결하는 아이디어를 반영했습니다.
원문의 별도 라이선스를 확인하지 못해 문단·예제 코드·셸 스크립트는 복제하지 않았습니다.
한국어 절차·템플릿과 Python 생성기·검사는 직접 작성했습니다.

프로젝트 도입 후 AI의 내용 자동 작성, 기존 계획 정본 재사용, 다른 kit와의 역할 연결은 이 플러그인의 확장입니다.
작성자가 관리하는 세 프로젝트에서 사용한 근거/가설 구분, 환경별 검증·확인 한계, 짧은 루트 지침과
상세 문서 연결 방식을 일반화했으며, 프로젝트 고유 규칙·경로·실데이터는 넣지 않았습니다.

원문 16장은 전역 규칙(AGENTS.md)과 작업별 맥락(Context Pack)을 섞지 말라는 경계를 제시합니다.
그 경계는 반영했고, 전역 규칙 쪽은 원문이 다루지 않는 영역이라 따로 설계했습니다.
루트 지침의 절 차례와 절별 작성 기준, 루트·스킬·결정 기록·개인 파일의 배치 기준, 읽는 도구에 따른
진입점 선택(`AGENTS.md` 본체 + `CLAUDE.md` 브리지 또는 그 반대)은 작성자가 관리하는 세 프로젝트의
구조에서 일반화한 것입니다. 각 프로젝트의 모듈명·API·경로·운영 설정은 넣지 않았습니다.

스킬 발견·참조 파일 구조는 [Claude Code Skills](https://code.claude.com/docs/en/skills),
프로젝트 지침 연결은 [Claude Code Memory](https://code.claude.com/docs/en/memory),
패키징은 [Plugin Reference](https://code.claude.com/docs/en/plugins-reference)를 확인했습니다.

## ui-contract

K2 Lee의 [Figma UI를 Codex와 Claude로 수치까지 정확하게 구현하는 법](https://www.keyflow.me/ko/@ekyu/post/2026-07-16-figma-ui를-codex와-claude로-수치까지-정확하게-구현하는-법)을 참고했습니다.
구현 전에 수치를 계약 파일로 고정한다는 발상, 레이아웃 계약·디자인 토큰·컴포넌트 매핑·애매함 보고로
나누는 구성, 추출과 구현을 갈라 "아직 코드를 쓰지 말라"고 못 박는 순서, "pixel perfect가 아니라
contract matching"이라는 목표 재정의, 허용 오차를 두고 스크린샷으로 검증하는 방식,
SwiftUI·Compose에서 자주 틀리는 지점 목록을 반영했습니다.
원문의 별도 라이선스를 확인하지 못해 문단·예제 코드·JSON 예시는 복제하지 않았습니다.
한국어 절차와 템플릿은 직접 작성했습니다.

렌더링 실패와 UI 불일치를 가르는 것(환경 문제·준비 문제·화면 문제)은 같은 저자의
[Xcode MCP와 RenderPreview](https://www.keyflow.me/ko/@ekyu/post/2026-07-21-xcode-mcp와-renderpreview-ai가-swiftui-화면을-직접-렌더링하고-검증하는-방법)에서
가져왔습니다. 원문은 렌더링 결과를 `passed`·`failed`·`environment_error` 세 상태로 나눕니다.
그 구분만 반영했고, 원문의 `render-request.json`·`render-result.json`과 래퍼 스크립트는
도입하지 않았습니다. 작업 하나에 계약 파일이 더 늘어나는 비용이 얻는 것보다 크다고 봤습니다.

Flutter의 `width: 0.0`이 물리 1픽셀 테두리를 그린다는 것과 그때 생기는 겹침 현상은
[BorderSide.width 문서](https://api.flutter.dev/flutter/painting/BorderSide/width.html)가 출처입니다.

원문이 다루지 않는 부분은 이 플러그인의 확장입니다. 레이아웃 계약을 컴포넌트마다 다른 키 대신
**중첩 `children` 구조와 `unresolved` 배열**로 고정한 것, 디자인 토큰에 코드 토큰을 잇는 `codeRef`를
둔 것, 입력 종류(디자인 MCP / Dev Mode 복사값 / 스크린샷)에 따라 동작을 가르고
**스크린샷뿐이면 계약 파일을 만들지 않게** 한 것, Flutter 매핑과 함정, 디자인 MCP 도구별 역할 구분과
가져온 코드를 수치만 꺼내 쓰라는 경계, 리뷰 심각도 세 단계와 `blocked`일 때 애매함 보고로 돌아가는
규칙이 여기에 해당합니다. 작업 범위·완료 보고는 `context-pack`에, 세션 분리는 `agent-orchestrator`에
맡기고 같은 정책을 두 벌 만들지 않았습니다.

## ui-polish

Damir Sokolovsky(**[@heydamir](https://github.com/heydamir)**)의
**[unslop](https://github.com/heydamir/unslop)** 을 참고했습니다.
원본은 **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** 으로 배포됩니다.
**이 플러그인은 원본을 모바일과 한국어 화면에 맞게 고쳐 쓴 것입니다.**

원본에서 온 것은 절차의 뼈대입니다. 진단 → 방향 다섯 줄(Product·Character·World·Moments·Signature)
→ 아홉 단계(간격·색·아이콘·문구·글자·배치·디테일·비주얼·모션) → 검수의 순서,
방향을 쓰고 멈춰 사용자 답을 기다리는 규칙, 슬롭 정도에 따라 범위를 가르는 세 모드,
이미 좋은 화면은 바꾸지 않는다는 원칙이 여기에 해당합니다.
문단·예제 코드·토큰 값·진단 목록 본문은 복제하지 않았습니다. 한국어 절차는 직접 작성했습니다.
원본의 스냅샷 스크립트와 스토리 영상 기능은 웹 전용이라 가져오지 않았습니다.

**바꾼 것**은 이 플러그인의 내용 대부분입니다. 플랫폼 보정(`:hover` 가 없는 환경,
`box-shadow` 대신 elevation, 터치 타깃 하한, 글자 크기 설정, 모션 줄이기, safe area),
한국어 보정(굵기를 영문 기준으로 낮추지 않기, 어절 단위 줄바꿈, 받침을 고려한 줄 높이,
조사가 붙는 동적 문구, 금액 열의 고정폭 숫자), 디자인 소스 → 테마 토큰 → 화면 경로,
새 화면이 생겼을 때 묻기만 하는 알림 훅이 여기에 해당합니다.
`ui-contract` 와 역할을 나눈 것도 이 저장소의 선택입니다.

플랫폼별 API 는 각 공식 문서에서 확인했습니다 — Compose 의 `LineBreak`,
SwiftUI 의 `monospacedDigit()`, Flutter 의 `FontFeature.tabularFigures()`.
한국어 보정의 판단 기준은 작성자가 관리하는 프로젝트에서 겪은 것을 일반화했으며,
각 프로젝트의 클래스명·모듈명·실데이터는 넣지 않았습니다.

## docs/ 문서 사이트

`docs/index.html` 의 디자인은 위와 같은 **[unslop](https://github.com/heydamir/unslop)**
(Damir Sokolovsky, **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**) 의 절차를 따라
다시 만들었습니다. 진단 → 방향 다섯 줄 → 아홉 단계(간격·색·아이콘·문구·글자·배치·디테일·비주얼·모션)
→ 검수의 순서와, 토큰 표의 시작값(중립 램프, 타입 스케일, 반경, 모션 곡선)이 거기서 왔습니다.

페이지에 원본의 문장이나 코드를 옮기지는 않았습니다. 색·글꼴·배치·문구는 이 저장소의 제품에서
끌어낸 것입니다. 플러그인별 설명과 진행 순서는 각 플러그인의 README·SKILL.md 에서 옮겼고,
훅 판정 136건은 `scripts/gen-cases.py` 가 훅 테스트에서 그대로 생성합니다.

이전 판은 `docs/v1/` 에 그대로 남겨 두었습니다. 같은 절차로 만든 것이라 출처는 위와 같고,
그쪽 히어로의 터미널 출력은 `plugins/git-guard/hooks/protected-branch-guard.sh` 가
실제로 내보내는 문구입니다.

본문 글꼴은 **[Pretendard](https://github.com/orioncactus/pretendard)** (길형진,
**[SIL Open Font License 1.1](https://github.com/orioncactus/pretendard/blob/main/LICENSE)**),
고정폭은 **[JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)** (SIL OFL 1.1) 입니다.
아이콘은 **[lucide](https://github.com/lucide-icons/lucide)** (ISC) 의 글리프를 그대로 인라인했습니다.

## android-review

`android` CLI 사용법은 설치된 CLI의 `android skills --help`, `android skills add --help`,
`android skills list` 출력을 직접 확인해 적었습니다. Gradle 데몬 관련 내용은
[Gradle 공식 문서](https://docs.gradle.org/current/userguide/gradle_daemon.html)가 출처입니다.

## android-guard · git-guard

훅 계약 — `${CLAUDE_PLUGIN_ROOT}` 경로, exit 2 차단, stdin을 먼저 비운 뒤 opt-out 확인,
훅별 `*_DISABLE_*` 환경 변수, 경고는 `hookSpecificOutput.additionalContext` JSON —
은 [cc-agents-kit](https://github.com/AndrewDongminYoo/cc-agents-kit)의 `guard-hooks`
플러그인(Apache-2.0)에서 확립된 방식을 따른 것입니다.

같은 규약을 쓰는 이유는 함께 설치해도 충돌하지 않게 하기 위해서입니다.
셸 스크립트와 테스트 하네스는 직접 작성했습니다. 코드를 파생시키면 Apache-2.0 고지를
여기에 추가합니다.

`gradle-cache-guard`가 안내하는 데몬 확인 순서도 위 Gradle 공식 문서가 출처입니다.

## 구조 참고

- [AndrewDongminYoo/cc-agents-kit](https://github.com/AndrewDongminYoo/cc-agents-kit) — Apache-2.0.
  "플러그인 하나는 문제 하나" 원칙, `CREDITS.md`를 두는 관례, 훅마다 테스트를 두는 관례
- [taehwandev/tao-agent-os](https://github.com/taehwandev/tao-agent-os) —
  스킬 프론트매터에 `status`를 두어 성숙도를 표시하는 관례

## maestro-e2e

동작 설명은 설치된 [Maestro CLI](https://github.com/mobile-dev-inc/maestro)(Apache-2.0) 2.1.0의 `--help` 출력과,
Android 에뮬레이터·실기기와 iOS 26 시뮬레이터에서 직접 돌려 본 결과로 적었습니다. `id:` 전체 일치 매칭,
`launchApp` 권한 기본값이 APK 전송을 일으키는 것, iOS 실행 인자 전달과 `tabItem` id 전달이 여기에 해당합니다. Maestro 코드는 가져오지 않았습니다.

CI 템플릿은 [android-emulator-runner](https://github.com/ReactiveCircus/android-emulator-runner)(Apache-2.0)를
Action으로 **사용**할 뿐 코드를 포함하지 않습니다. 템플릿 스크립트와 Flow는 작성자의 다른 저장소에서 쓰던 것을
일반화했습니다.

## explain-diff

[Geoffrey Litt의 explain-diff gist](https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524)에서
페이지 구성(배경·직관·코드·퀴즈 5문항), 날짜로 시작하는 파일명을 저장소 밖에 두는 방식, 그림 원칙(그림 종류를 몇 가지로
정해 되풀이, ASCII 그림 금지, 코드 블록 줄바꿈 확인)을 가져왔습니다. gist에 라이선스 표기가 없어 원문은 옮기지 않고
한국어로 새로 썼습니다. Notion 버전은 가져오지 않았습니다. 퀴즈 골격 코드와 점검 목록은 직접 작성했습니다.
퀴즈 정답이 보기의 위치나 길이로 드러나지 않게 하는 규칙은 같은 gist 댓글(Butanium, fm1randa)의 지적을 반영했습니다.
