# 휴가 신청 페이지

직원들이 GitHub Pages의 한 페이지에서 휴가 일정을 확인하고 희망 휴가를 제출하는 프로젝트입니다. 데이터는 Supabase(회사 계정 infinique.kr 프로젝트)에 저장합니다.

Employees can check and submit vacation periods from one GitHub Pages screen. Data is stored in Supabase (infinique.kr project).

## 사용 방식

1. 이름 버튼을 누릅니다. 이름 아래에 남은 휴가 일수(`잔여 N일`)가 표시됩니다.
2. `안씀` 또는 휴가 일수를 누릅니다. 남은 일수보다 긴 일수는 누를 수 없습니다.
3. 휴가를 쓰는 경우 달력에서 시작일을 누릅니다. 날짜를 누르면 해당 구간이 바로 추가됩니다.
4. 총 12일 안에서 필요한 만큼 구간을 나눠 추가합니다.
5. 선택 내용이 맞으면 `저장`을 누릅니다.

`안씀`을 저장하면 해당 이름의 기존 휴가 일정이 삭제됩니다.
휴가 일수는 주말과 공휴일을 제외한 근무일 기준으로 계산됩니다.

## 파일 구성

- `index.html`: 화면 마크업 (왼쪽 신청 패널, 오른쪽 달력)
- `style.css`: 화면 스타일
- `script.js`: 달력 렌더링, 날짜 선택, Supabase 조회·저장
- `code.gs`: 이전 Google Sheets 방식의 Apps Script (현재 사용하지 않음, 참고용)

## Supabase 구성

프로젝트: `infinique.kr` (`umzfjxrrotvwcmurzduz`)

| 테이블 | 내용 |
| --- | --- |
| `vacation_members` | 인원 이름·색상·순서. `active`를 끄면 화면에서 빠집니다. |
| `vacation_settings` | `max_days` 한 사람당 최대 휴가 일수 (현재 12) |
| `vacation_periods` | 저장된 휴가 구간 |
| `vacation_status` | `안씀` 선택 여부 |
| `vacation_holidays` | 근무일 계산에서 빼는 공휴일 (2025~2028) |

페이지는 `vacation_data`, `vacation_save`, `vacation_clear`, `vacation_reset` 함수로만 읽고 씁니다. 이름·일수·겹침·총 일수 검증은 함수 안에서 처리합니다. 테이블에 직접 쓰는 것은 막혀 있습니다.

인원 추가·제외, 최대 일수 변경, 공휴일 추가는 Supabase 대시보드의 Table Editor에서 바로 바꾸면 되고 코드 수정이나 재배포가 필요 없습니다.

## 배포

`main` 브랜치에 올리면 GitHub Pages(https://mindfiber.github.io/va/)에 자동 반영됩니다.
