# 📊 디시전메이커 어드민 (admin.decisionmaker.kr)

사장님(한승규님) 전용 설문게임 분석 리포트. **GitHub Pages**(무료)로 `decisionmaker.kr` 아래 서브도메인에 서비스한다.

- **주소**: https://admin.decisionmaker.kr
- **저장소**: https://github.com/wildwildguy84-cloud/decisionmaker-admin (public)
- **로그인**: Supabase 이메일 로그인(매직링크) → `wildwildguy84@gmail.com` 만 통과
- **데이터**: Supabase `public.game_events` 를 브라우저에서 직접 조회 (`anon` 키 + 로그인 토큰)
- **잠금**: RLS 정책이 JWT 의 email 이 사장님 이메일일 때만 SELECT 허용 → 다른 계정은 0행
- **검색**: `<meta name="robots" content="noindex,nofollow,noarchive">`
- **비밀 키 없음**: `supabase-private.json` 의 서비스 키는 이 사이트에 절대 넣지 않는다.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 사이트 전체 (CSS·JS 인라인, 외부 CDN 없음, 단일 파일) |
| `CNAME` | `admin.decisionmaker.kr` — GitHub Pages 커스텀 도메인 |
| `supabase-owner-rls.sql` | Supabase SQL Editor 에서 실행한 RLS 정책 사본 |

## 로그인 흐름 (2026-12-04 현재 Supabase 무료 플랜 동작)

1. `wildwildguy84@gmail.com` 이 미리 채워진 이메일 칸 → **로그인 링크 보내기**
   (`POST /auth/v1/otp` `{email, create_user:true}`)
2. Gmail 로 온 **Supabase 메일의 `Sign in` 버튼**을 누르면
   `https://admin.decisionmaker.kr#access_token=…` 로 돌아오고, 페이지가 해시의 토큰을 읽어 자동 로그인
3. 세션은 `localStorage`(`dm_admin_session_v1`)에 저장, 만료 시 `refresh_token` 으로 자동 갱신, **로그아웃** 버튼 있음
4. 다른 이메일로 로그인하면 `접근 권한이 없는 계정입니다.` (세션 즉시 폐기 + RLS 로 데이터 0행)

> ⚠️ **6자리 인증코드는 지금 메일로 오지 않는다.**
> Supabase 무료 플랜은 커스텀 SMTP 없이는 이메일 템플릿을 수정할 수 없고
> (`Authentication → Emails` 에 "Set up custom SMTP to edit templates … Pro plan or Send Email hook" 안내),
> 기본 템플릿에는 `{{ .ConfirmationURL }}` 링크만 들어 있다. 그래서 링크 로그인을 기본으로 두고,
> 코드 입력칸은 `▸ 인증코드 6자리가 함께 왔다면` 접이식으로 남겨 두었다 (`POST /auth/v1/verify` `{type:'email', email, token}`).
> 나중에 커스텀 SMTP(예: Brevo·Resend 무료 티어)를 연결해 템플릿에 `{{ .Token }}` 을 넣으면 코드 로그인이 그대로 살아난다.

## Supabase 설정 (2026-12-04 완료)

1. **RLS** — `supabase-owner-rls.sql` 실행:
   ```sql
   DROP POLICY IF EXISTS "Allow owner select" ON public.game_events;
   CREATE POLICY "Allow owner select" ON public.game_events
     FOR SELECT TO authenticated
     USING (lower(coalesce(auth.jwt() ->> 'email', '')) = 'wildwildguy84@gmail.com');
   ```
   기존 `Allow anon insert` 는 그대로 → 게임의 기록 수집은 계속 동작.
2. **Providers → Email**: Enabled, Confirm email: ON
3. **URL Configuration**
   - Site URL: `https://admin.decisionmaker.kr`
   - Redirect URLs: `https://admin.decisionmaker.kr`, `https://admin.decisionmaker.kr/**`,
     `https://wildwildguy84-cloud.github.io/decisionmaker-admin/`, `…/decisionmaker-admin/**`

## 배포 / 수정 방법

```bash
# 1) 로컬에서 고치고 검증
python3 handoffs/🔐-supabase-otp-잠금-및-admin-decisionmaker/tests/render_check.py
# 2) GitHub 웹에서 교체
#    https://github.com/wildwildguy84-cloud/decisionmaker-admin/upload/main → index.html 업로드 → Commit
#    (또는 git clone 후 push — 1~2분 뒤 Pages 자동 반영)
```
- Pages: `Settings → Pages → Deploy from a branch → main / (root)` · Custom domain `admin.decisionmaker.kr` · **Enforce HTTPS 체크됨**
- DNS(호스팅케이알): `admin` → GitHub Pages A 레코드 `185.199.108.153 / .109.153 / .110.153 / .111.153` (또는 CNAME `wildwildguy84-cloud.github.io`)
- 반영 확인: `curl -s https://admin.decisionmaker.kr/ | sha256sum` ↔ `sha256sum decisionmaker-admin/index.html`

## 화면

- 탭: `전체` / `🔮 나의 전생은?` / `🧭 커리어 나침반` + **새 `game_id` 자동 탭**
- KPI: 총 참여(세션), 완료율, 공유율, 재시도율 + 참여→완료→공유→재시도 퍼널
- 🏆 최다 답변 질문 & 항목 TOP 5 · 🎯 결과 분포 도넛 · 📈 일별 14일 · 🕒 시간대별(0–23시) · 🧩 질문별 선택 분포
- 빈 상태 안내, 60초 이상 지난 뒤 탭 복귀 시 자동 새로고침

## 데이터 정의 (미니앱 `survey-archive` 와 동일)

- `총 참여` = 고유 `session_id` 수
- `완료율` = `result` 이벤트가 있는 세션 / 전체 세션
- `공유율·재시도율` = `(share|retry)` 이벤트가 있는 세션 / 완료 세션
- `결과 분포` = `result` 이벤트의 `result_key` 비율 (`past-life` 영문 키 → 한국어 이름 매핑, `career-compass` 는 직업명 그대로)
- 질문 통계는 `game_id + question_id` 로 묶어 두 게임의 같은 번호 질문이 섞이지 않음
- 최신 5,000건까지 (1,000건씩 5페이지)

## 검증

- `handoffs/🔐-supabase-otp-잠금-및-admin-decisionmaker/tests/render_check.py` — QuickJS+DOM 스텁으로 실제 페이지 JS 실행, 44개 항목 통과
- 라이브: 매직링크 → `admin.decisionmaker.kr` 자동 로그인, 사장님 토큰으로 `game_events` 조회 성공 / anon 토큰은 0행
