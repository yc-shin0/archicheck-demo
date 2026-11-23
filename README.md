<img width="1920" height="1080" alt="스크린샷(199)" src="https://github.com/user-attachments/assets/f6b3d685-0e55-47d0-b1b2-b6ec9d1a3c28" /># archicheck-demo

[ArchiCheck](https://github.com/Jindahye/archicheck)의 동작을 검증하기 위한 **E2E 테스트용 저장소**입니다.
ArchiCheck 팀 프로젝트에서 GitHub 연동(Webhook 수신·서명 검증, GitHub API 클라이언트, PR 코멘트)을 맡아 구현했고,
이 저장소로 실제 PR → Webhook → 분석 → PR 코멘트 흐름을 테스트했습니다.

## 테스트 시나리오
| 구분 | 내용 |
|---|---|
| 설계 규칙 | `docs/architecture.md`: Controller → Service → Repository 순서로만 호출, Service는 DB 직접 접근 금지 |
| 검사 대상 지정 | `.archicheck.yml`로 설계 문서 지정 |
| 테스트 PR | [PR #1](../../pull/1): `UserService`가 Repository를 거치지 않고 `sqlite3`로 DB에 직접 접근 |

## 결과
PR #1을 열면 Webhook 수신 → 서명 검증 → 리포트 생성 → PR 코멘트 게시까지
GitHub 연동 흐름이 끝까지 동작하는 것을 확인했습니다.

![PR 코멘트]! [Uploading 스크린샷(199).png…]()


이 테스트에서는 "변경 분석 실패" 코멘트가 달리는 것이 의도된 결과이며,
분석이 실패해도 PR에 실패 사실과 리포트 ID를 남겨 원인을 추적할 수 있게 처리했습니다.

> 영남대 Agentic AI × 네이버클라우드 과정(2026.11) 팀 프로젝트입니다.
> 과정 종료 후 배포 서버(NCP)는 회수되어 현재는 동작하지 않습니다.
