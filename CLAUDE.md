# Study Tracker - Claude 개발 가이드

## 프로젝트 개요

IT 동아리 부원들의 공부 시간을 추적하는 서비스.
- **서버**: FastAPI + SQLite (Ubuntu)
- **클라이언트**: Python tkinter + pynput → PyInstaller로 Windows EXE 배포
- **인증**: JWT (python-jose)

## 디렉토리 구조

```
server/
├── main.py              # FastAPI 앱 진입점, superadmin 자동 생성, 클라이언트 배포, 백업 엔드포인트
├── models.py            # SQLAlchemy 모델 (User, Group, ActivityLog, Attendance, Absence, CheatLog, StudyGoal, Feedback, Notice)
├── auth.py              # JWT 토큰 생성·검증, 비밀번호 해싱, get_current_admin/get_current_superadmin
├── database.py          # DB 엔진, 세션, init_db, 자동 마이그레이션 (컬럼/테이블 추가)
├── backup.py            # DB 자동 백업 (매일 자정) + 자동 퇴근 (00:50) + 주간 랭킹 공지 (일요일 09:00)
├── routers/
│   ├── auth_router.py   # POST /auth/login (role, group_id JWT에 포함)
│   ├── api_router.py    # /api/* (heartbeat, checkin, checkout, absence, stats, cheat-report, change-password, attendance/live, feedback, notices, my-absence-stats, my-feedbacks)
│   └── admin_router.py  # /admin/* (유저 CRUD, 그룹 CRUD, 출퇴근·외출 조회, 치트 조회, goals CRUD, absence-stats, feedbacks, activity 수정, notices CRUD)
├── static/
│   ├── login.html       # 로그인 페이지 (/) + 클라이언트 다운로드 버튼
│   ├── admin.html       # 관리자 페이지 (/admin)
│   ├── dashboard.html   # 랭킹 대시보드 (/dashboard) — 일간/주간/월간, 출석 현황, 달성률
│   ├── me.html          # 내 통계 (/me) — 일별 차트, 주간 요약, 히트맵, 요일별 패턴, 외출 통계
│   └── feedback.html    # 피드백 제출 페이지 (/feedback)
└── client_dist/         # 배포용 EXE + version.txt (서버 시작 시 자동 생성)

client/
├── client.py            # Windows 클라이언트 (tkinter UI + pynput 감지 + VMware 화면 변화 감지 + 자동 업데이트 + 치트 감지 + 비밀번호 변경 + 공지 팝업 + 목표 달성/미달 알림 + JWT 만료 감지 + 앱 종료 시 자동 퇴근)
├── build.bat            # PyInstaller EXE 빌드 스크립트 (로컬 빌드용)
└── VERSION              # 클라이언트 버전 파일 (변경 시 GitHub Actions 빌드 트리거)

.github/workflows/
└── build-client.yml     # GitHub Actions: Windows EXE 자동 빌드 → Release 업로드
```

## 역할(Role) 체계

| Role | 권한 |
|------|------|
| `superadmin` | 모든 것 (그룹 생성/삭제, 모든 유저 관리, 클라이언트 배포, DB 백업, 기록 수정, 동물 관리) |
| `group_admin` | 자기 그룹의 member만 생성/수정/삭제/조회, 자기 그룹 목표 설정. 유저 생성 시 자기 그룹 자동 할당 (group_id 변경 불가) |
| `member` | 일반 유저 (출근/퇴근/외출/heartbeat/비밀번호 변경/피드백 제출) |

- superadmin 계정은 하나만 존재 (서버 첫 실행 시 자동 생성, 비밀번호는 `ADMIN_PASSWORD` 환경변수, 없으면 무작위 생성 후 로그 출력)
- superadmin 계정은 삭제·role 변경 불가

## 핵심 비즈니스 로직

### 활동 측정 규칙
- 출근 버튼 클릭 후부터만 측정 시작
- 키보드·마우스 이벤트 감지, **60초** 이상 입력 없으면 비활성 처리
- **VMware 화면 변화 감지**: 5초마다 VMware 창 캡처 → 픽셀 1% 이상 변화 시 활성으로 인정 (`win32gui` + `Pillow`)
- 외출 중·식사 시간에는 측정 중지
- **30초**마다 서버에 누적 활동 시간 전송 (heartbeat)
- 퇴근 시 / 앱 강제 종료 시 남은 버퍼 즉시 전송
- `time.sleep(1)` drift 방지: 실제 경과 시간(`elapsed`) 기반 누적

### 식사 시간 자동 제외
```python
MEAL_TIMES = {
    "weekday": [(12*60+40, 13*60+30), (17*60+30, 18*60+30)],
    "weekend": [(13*60, 14*60), (17*60, 18*60)],
}
```

### 치트 감지 (client.py)
10초마다 최근 30초 키 이벤트 분석:
1. **동일 키 75% 이상** → 키보드에 물건 올려두기로 판단
   - 예외: 마지막 다른 키 입력 후 **5초 이상 공백** 뒤 동일 키 반복 → 자리 비움 중 물건 올려진 것으로 판단, 치트 제외
2. **입력 간격 평균 <500ms + 표준편차 <30ms** → 매크로로 판단

감지 시: 활동 시간 카운트 중단 + UI 경고 표시 + 서버에 신고(`POST /api/cheat-report`)

### 자동 업데이트 (client.py)
앱 시작 시 `GET /client/version` 체크 → 버전 다르면 다운로드 후 .bat 스크립트로 자기 자신 교체

### 주간/월간 통계 (`GET /api/stats?period=weekly|monthly`)
- `period=daily` (기본): 해당 날짜 하루 집계
- `period=weekly`: target_date 기준 해당 주 월~일 `SUM(active_seconds)`
- `period=monthly`: 해당 월 전체 집계
- 응답에 `goal_minutes`, `achievement_rate`, **`lifetime_minutes`** 포함
- `lifetime_minutes`: 날짜 필터 없는 ALL-TIME 누적 공부시간 (알 부화 계산용)

### 알 부화 시스템
- `User` 모델에 `animal_type: Optional[int]` 컬럼 (0~7, NULL이면 username 해시로 자동 결정)
- `getEggType(username)`: `Array.from(username).reduce((s,c)=>s+c.charCodeAt(0),0) % 8` → 0~7 (fallback)
- `/api/stats` 응답에 `animal_type` 포함 — 프론트엔드는 API 값 우선, 없으면 username 해시 fallback
- 8종 동물: 고양이(0) 강아지(1) 햄스터(2) 토끼(3) 개구리(4) 여우(5) 판다(6) 코알라(7)
- 부화 단계 thresholds (누적 분): `[0, 300, 900, 1800]` (5h / 15h / 30h)
- 각 단계별 SVG 일러스트: 자는 알 → 금 가는 알 → 깨지는 알 → 동물
- SVG는 `width="100%" height="100%"` 속성 필수 (없으면 크기 0으로 렌더링됨)
- `lifetime_minutes`가 없는 유저(공부 기록 없음)도 `updateEggHero(0)` 호출해야 알 표시됨
- **동물 관리** (superadmin 전용): `PATCH /admin/users/{id}`에서 `animal_type` 수정 가능 (-1 전달 시 NULL로 초기화 = 자동 해시)

### 상점 / 포인트 사용처
- 포인트(💎) 적립: heartbeat 360초(6분)당 1점 + 연속 출석 보너스(3/7/14/30일)
- `ShopItem.slot` 5종 — 구매·인벤토리·장착 로직은 slot 무관하게 공통:
  | slot | 렌더링 | 비고 |
  |---|---|---|
  | `hat` / `top` / `accessory` | 펫 위 레이어 | svg_data = SVG |
  | `background` | 펫 **뒤** 레이어 | svg_data = SVG, viewBox는 펫과 동일한 `0 0 100 150` 필수 |
  | `title` | 랭킹·마이페이지의 이름 옆 칩 | svg_data 없음(`""`), `meta` JSON에 `{"color":"#rrggbb"}` |
- **`meta` 컬럼**: title 슬롯 전용 부가정보(JSON). 다른 슬롯은 NULL
- **뽑기**: `POST /api/shop/gacha` — 150💎/회, 중복이면 75💎 환급. 전체 보유 시 400
  - 포인트 차감은 조건부 원자적 UPDATE(`points >= cost`)로 race 방지 — 구매/캐릭터변경과 동일 패턴
- **캐릭터 변경**: `POST /api/shop/change-animal` — 500💎, 부화 진행도 초기화(`lifetime_seconds_offset`)
- 슬롯 라벨은 `api_router.SLOT_LABELS` 단일 정의 (admin_router가 import) — 새 슬롯 추가 시 여기만 수정
- 배경 SVG의 gradient `id`는 **전역 고유**해야 함 (여러 SVG가 같은 DOM에 주입되어 충돌)

### 목표 시간 (StudyGoal 모델)
- `group_id=NULL`: 전체 기본 목표 (기본값 480분)
- 특정 `group_id`: 해당 그룹 목표
- 그룹 목표 없으면 전체 기본 목표 사용
- `achievement_rate = active_minutes / (daily_goal * period_days) * 100`

### DB 자동 백업 및 스케줄러 (backup.py)
- **자동 백업**: 매일 자정 `shutil.copy2`로 DB 파일 복사, 최근 7개 유지
- 저장 경로: `backups/study_tracker_YYYYMMDD_HHMMSS.db`
- 수동 백업: `POST /admin/backup` (superadmin 전용)
- 목록 조회: `GET /admin/backups` (superadmin 전용)
- **자동 퇴근**: 매일 00:50에 미퇴근 인원 전원 자동 퇴근 처리 (`auto_checkout_scheduler`)
- **주간 랭킹**: 매주 일요일 09:00에 그 주 월~토 일별 점수(1위 3점·2위 2점·3위 1점) 합산 공지 자동 등록 (`weekly_report_scheduler`)

### 공지사항 시스템 (Notice 모델)
- `GET /api/notices`: 활성 공지 목록 (인증 필요, 클라이언트 로그인 후 조회)
- `GET /admin/notices`: 전체 공지 목록 (admin+)
- `POST /admin/notices`: 공지 등록 (superadmin 전용, title + body)
- `PATCH /admin/notices/{id}/toggle`: 활성/비활성 토글 (superadmin 전용)
- `DELETE /admin/notices/{id}`: 공지 삭제 (superadmin 전용)
- 클라이언트: 로그인 성공 후 `show_notices()` 호출 → 활성 공지 있으면 tkinter 팝업
- 공지에 `group_id` 설정 가능 (NULL=전체, 특정 group_id=해당 그룹만 수신)

### DB 모델 관계
- `Group`: 그룹 (C.C, IT, C.S 등)
- `User`: 계정 정보, role, group_id(FK)
- `Attendance`: 날짜별 출근/퇴근 시각
- `Absence`: 외출 시작/종료 시각 + 사유 (end_at=None이면 외출 중)
- `ActivityLog`: 날짜별 총 활동 시간 (active_seconds 누적)
- `CheatLog`: 치트 감지 로그 (username, date, detected_at, reason)
- `StudyGoal`: 그룹별/전체 하루 목표 시간 (group_id=None이면 전체 기본)
- `Feedback`: 피드백/버그 신고 (username, category, title, body, created_at)
- `Notice`: 공지사항 (title, body, is_active, created_at)

### 인증 흐름
- 모든 `/api/*`, `/admin/*` 엔드포인트는 Bearer JWT 필요
- `/admin/*`: role이 superadmin 또는 group_admin이어야 함
- `/admin/groups`, `/admin/client/upload`, `/admin/backup`, `/admin/notices`: superadmin 전용
- JWT payload: `{sub, role, group_id}`
- 토큰 만료: 30일

## 개발 시 주의사항

### 서버
- `datetime.now()` 사용 (utcnow 아님) — TZ=Asia/Seoul로 서버 시간이 KST
- bcrypt는 **4.0.1** 고정 (5.x는 passlib 호환 오류)
- DB 스키마 변경 시 `database.py`의 `init_db`에 `ALTER TABLE`/`CREATE TABLE IF NOT EXISTS` 구문 추가 → 기존 DB 유지하며 자동 마이그레이션 가능
- **배포 후 반드시 `__pycache__` 삭제** — 남아있으면 이전 .pyc 실행됨

### 클라이언트 EXE 빌드 및 배포
- **기본 방식: GitHub Actions 완전 자동** (권장)
  1. `client/VERSION` + `client/client.py` VERSION 수정
  2. commit & push → Windows runner에서 EXE 자동 빌드 (약 1~2분)
  3. 빌드된 EXE가 GitHub Release에 자동 업로드
  4. 관리자 페이지 → 클라이언트 배포 탭 → "GitHub에서 동기화"
  5. 부원들 다음 실행 시 자동 업데이트 알림
- **수동 빌드** (보조 수단): 로컬 Windows에서 `build.bat` 실행 후 관리자 페이지에서 직접 업로드
- Python **3.11** 권장 (3.12+ PyInstaller/pynput 호환 이슈)
- pynput은 반드시 `--hidden-import` 명시 필요:
  ```
  --hidden-import=pynput.keyboard._win32
  --hidden-import=pynput.mouse._win32
  ```

### GitHub Actions
- **`build-client.yml`**: `client/VERSION` 변경 push → Windows EXE 빌드 → GitHub Release 업로드

### HTML 페이지
- 순수 HTML + Vanilla JS (프레임워크 없음)
- 인증 토큰은 `localStorage`에 저장
- API 호출 시 `Authorization: Bearer <token>` 헤더 필수
- 관리자 체크: `role === 'admin'` 아닌 `['superadmin','group_admin'].includes(role)` 사용
- 5개 페이지: `login.html`, `dashboard.html`, `me.html`, `admin.html`, `feedback.html`
- 디자인: Nunito 폰트, 파스텔 크림(`#fdf6f0`) 배경, 핑크/퍼플 그라디언트 테마

## API 엔드포인트 요약

| Method | Path | 권한 | 설명 |
|--------|------|------|------|
| POST | `/auth/login` | 없음 | 로그인 → JWT 반환 |
| GET | `/client/version` | 없음 | 클라이언트 최신 버전 조회 |
| GET | `/client/download` | 없음 | 클라이언트 EXE 다운로드 |
| POST | `/admin/client/upload` | superadmin | 새 클라이언트 EXE 업로드 (수동) |
| POST | `/admin/client/sync-github` | superadmin | GitHub Release에서 최신 EXE 동기화 |
| POST | `/admin/backup` | superadmin | 수동 DB 백업 |
| GET | `/admin/backups` | superadmin | 백업 파일 목록 조회 |
| GET | `/api/attendance/today` | member+ | 오늘 출퇴근 상태 조회 |
| GET | `/api/attendance/live` | member+ | 현재 출근 중인 유저 목록 |
| POST | `/api/checkin` | member+ | 출근 |
| POST | `/api/checkout` | member+ | 퇴근 |
| POST | `/api/absence/start` | member+ | 외출 시작 (body: reason) |
| POST | `/api/absence/end` | member+ | 복귀 |
| POST | `/api/heartbeat` | member+ | 활동 시간 전송 (body: active_seconds) |
| POST | `/api/cheat-report` | member+ | 치트 감지 신고 (body: reason) |
| POST | `/api/change-password` | member+ | 비밀번호 변경 (body: current_password, new_password) |
| GET | `/api/my-stats` | member+ | 내 통계 조회 (?days=30) — daily[], weekly[], streak |
| GET | `/api/my-absence-stats` | member+ | 내 외출 통계 (?days=30) — 횟수, 총 시간, 외출당 평균 |
| GET | `/api/stats` | member+ | 랭킹 조회 (?target_date&period=daily\|weekly\|monthly) — lifetime_minutes, animal_type 포함 |
| POST | `/api/feedback` | member+ | 피드백 제출 (body: category, title, body) |
| GET | `/api/notices` | member+ | 활성 공지 목록 조회 (클라이언트 로그인 후 팝업용) |
| GET | `/admin/groups` | admin+ | 그룹 목록 |
| POST | `/admin/groups` | superadmin | 그룹 생성 |
| DELETE | `/admin/groups/{id}` | superadmin | 그룹 삭제 |
| GET | `/admin/users` | admin+ | 유저 목록 (group_admin은 자기 그룹만) |
| POST | `/admin/users` | admin+ | 유저 생성 |
| PATCH | `/admin/users/{id}` | admin+ | 유저 수정 |
| DELETE | `/admin/users/{id}` | admin+ | 유저 삭제 |
| GET | `/admin/attendance` | admin+ | 날짜별 출퇴근·외출 기록 |
| GET | `/admin/cheats` | admin+ | 날짜별 치트 감지 로그 |
| GET | `/admin/goals` | admin+ | 목표 시간 목록 |
| POST | `/admin/goals` | admin+ | 목표 시간 설정 (upsert) |
| DELETE | `/admin/goals/{id}` | superadmin | 목표 시간 삭제 |
| GET | `/admin/absence-stats` | admin+ | 기간별 외출 사유 통계 |
| GET | `/admin/activity` | superadmin | 날짜별 활동 기록 조회 (삭제된 유저 제외) |
| PATCH | `/admin/activity/{id}` | superadmin | 활동 기록 수정 |
| POST | `/admin/activity` | superadmin | 활동 기록 직접 추가 |
| GET | `/admin/feedbacks` | admin+ | 피드백 목록 (?category 필터) |
| DELETE | `/admin/feedbacks/{id}` | admin+ | 피드백 삭제 |
| GET | `/admin/notices` | admin+ | 공지 목록 (전체, 비활성 포함) |
| POST | `/admin/notices` | superadmin | 공지 등록 (body: title, body) |
| PATCH | `/admin/notices/{id}/toggle` | superadmin | 공지 활성/비활성 토글 |
| DELETE | `/admin/notices/{id}` | superadmin | 공지 삭제 |
