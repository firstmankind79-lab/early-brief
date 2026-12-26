# 미리 알림

공개된 소식을 매시간 모아 딥시크가 고르고 요약합니다. 결과는 `out/state.json`에 저장됩니다.

- API 키: 저장소의 Settings → Secrets and variables → Actions 에 `HIVE_API_KEY`(하이브 키) 또는 `DEEPSEEK_API_KEY`(딥시크 공식 키) 가운데 하나만 넣습니다. 키를 파일에 적지 마세요.
- 바로 돌리기: Actions → 미리 알림 → Run workflow
- 모을 곳 바꾸기: `sources.json`에서 빼고 싶은 곳을 `"on": false`로 바꿉니다.
