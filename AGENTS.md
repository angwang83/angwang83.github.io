# 개발 로그 사이트 편집 규칙 (AI 공용)

이 저장소는 GitHub Pages로 바로 공개되는 개인 개발 로그예요(https://angwang83.github.io).
Claude와 ChatGPT가 함께 고쳐요. 내용은 모두 `index.html` 한 파일의 `<script>` 안 데이터에 있어요.

## 데이터 위치 (`index.html`)

| 이름 | 내용 |
| --- | --- |
| `PROJECTS` | 프로젝트 카드 (상태, 소개, 표, 장난감 목록) |
| `LOG` | 개발 로그. **최신 글이 맨 위** |
| `HISTORY` | “이전 모습” (아이콘·스토어 화면 기록, 오래된 것부터) |
| `FAQ` | “출시하며 자주 헷갈린 것” |
| `TODO` | 할 일 체크리스트 (`[1, …]` 완료, `[0, …]` 남음) |

## 로그 한 건 형식

```js
{"p": "nyang", "date": "12월 1일", "time": "19:10", "title": "제목", "tags": ["그래픽", "ChatGPT"],
 "text": "무엇을 왜 했는지 한두 문장.", "items": ["세부 내용"], "fix": ["문제", "해결"]}
```

- `p`: 프로젝트 id (`nyang` 냥냥 놀이터, `archer` 궁수게임)
- `time`, `items`, `fix`는 없어도 돼요. `fix`는 꼭 [문제, 해결] 두 개
- **작업한 AI를 태그로 꼭 넣기**: `"Claude"` 또는 `"ChatGPT"` (둘이 함께 했으면 둘 다)
- 다른 태그는 있는 것을 재사용: 출시, TV, Android, 그래픽, 성능, 안정성, 사운드, UX, 물리, 테스트
- 날짜 순서(최신이 위)에 맞는 자리에 넣기

## 이미 적혀 있는 ChatGPT 작업 (중복으로 새로 쓰지 말고, 필요하면 내용을 보강)

- 11월 20일 첫 APK 시도: Python(Kivy/buildozer) 빌드 (codex/android-apk)
- 12월 1일 수족관을 열대 수조로, 장면 다듬기 (잉어·강아지풀·민들레·나비)
- 12월 2일 새 로고와 글씨 디자인 (Claude 기록에 함께 표시)
- 12월 14일 민들레 구름과 솜털, 효과음 다듬기 / 새 구름 이미지(ChatGPT로 만든 이미지)
- 12월 15일 사진처럼 새로 그린 장면과 성능 개선
- 12월 16일 잉어 연못 세로 전용 배경 (Claude 확인 내용과 한 건으로 기록)
- 12월 18일 TV 주의 안내 다시 닫기 버그 발견 (ChatGPT DOT, Claude 수정 기록과 한 건으로 기록)

## 웹 버전 (`nyang/phone`, `nyang/tv`, `nyang/aquarium`)

- 앱 저장소 메인의 `phone/index.html`, `phone/pebbles-tall.webp`, `tv/index.html`, `aquarium/` 를 그대로 복사한 것이에요.
- 여기서 직접 고치지 말고, 앱 저장소를 고친 뒤 다시 복사해요. 복사한 뒤 장난감 7개가 모두 열리는지 확인해요.

## 공개 사이트라서 지킬 것

- 넣지 않기: 비밀번호, 서명 키와 키 파일 이름, 광고 단위 ID, 이메일·전화번호, PC 경로,
  비공개 저장소 이름, 테스터 정보, 개발용 숨은 기능의 조작 방법(예: TV 숨은 성능 표시 리모컨 코드), 아직 안 한 보안 작업
- `app-ads.txt`는 AdMob이 읽어 가는 파일이라 지우거나 바꾸지 않기
- 문체: 쉬운 한국어 “~해요”체, 짧은 문장

## 고친 뒤 확인

- 스크립트 문법: `node -e "const s=require('fs').readFileSync('index.html','utf8');new Function(s.match(/<script>([\s\S]*?)<\/script>/)[1])"`
- 브라우저로 열어 로그 태그(Claude·ChatGPT)로 걸러 보기
- 푸터의 “마지막 업데이트” 날짜 갱신
