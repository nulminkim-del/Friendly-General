# CLAUDE.md

단일 HTML 파일 프로젝트. 빌드 도구·패키지 매니저·서버 없이 브라우저에서 직접 열어 사용한다.

**실행:** `start "" "기간계산기.html"` (Windows) / `open 기간계산기.html` (macOS)

## 구조

`기간계산기.html` 한 파일에 HTML/CSS/JS가 포함된 SPA. 탭 전환은 `switchTab(idx)` (`['tab0'~'tab4']`).

| 탭 | 기능 | 핵심 함수 |
|---|---|---|
| 0 | 기간 만료일 계산 | `calcExpiry()` |
| 1 | 연령 계산 (만 나이) | `calcAge()` |
| 2 | 두 날짜 사이 기간 | `calcBetween()` |
| 3 | 기간 역산 | `calcReverse()` |
| 4 | 감사 임기 | `calcAuditor()` |

## 핵심 규칙

- 초일 불산입(제157조): 기본값, 기산점 다음날부터 기산
- 월·연 만료일: `expiryByMonth` / `expiryByYear` — 제160조②③ (대응일 없으면 말일)
- 공휴일 순연(제161조): `nextWorkday(d)` — 역산 탭에는 미적용
- 날짜 유효성 검증: `new Date(2000, m-1, d)` 기준 (윤년, 2월 29일 허용)

## 공휴일 데이터

`HOLIDAYS` Set과 `HOLIDAY_NAMES` 객체 두 곳 모두 업데이트할 것 (2024~2027 하드코딩).
