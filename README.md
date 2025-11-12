# 실시간 Q&A 플랫폼

Slido와 같은 실시간 Q&A 웹서비스입니다. 행사나 수업에서 참가자들이 실시간으로 질문하고 투표할 수 있습니다.

## 🎯 주요 기능

### 발표자 (Host)
- ✅ 세션 생성 및 관리
- ✅ QR 코드를 통한 세션 공유
- ✅ 질문 실시간 모니터링
- ✅ 질문 고정/숨김/답변완료 표시
- ✅ 질문 필터링 (전체/답변대기/답변완료/숨김)

### 참가자 (Participant)
- ✅ 세션 코드 또는 QR 코드로 입장
- ✅ 익명 또는 이름으로 질문 작성
- ✅ 다른 질문에 좋아요
- ✅ 질문 실시간 업데이트 확인

## 🛠️ 기술 스택

- **프론트엔드**: React 19, TypeScript, Vite
- **UI**: Tailwind CSS, shadcn/ui
- **라우팅**: React Router v7
- **백엔드/DB**: Supabase (PostgreSQL, Realtime)
- **상태관리**: React Hooks

## 📦 설치 및 실행

### 필수 요구사항
- Node.js 18 이상
- npm 또는 yarn
- Supabase 계정

### 1. 저장소 클론
```bash
git clone <repository-url>
cd realtime-qna
```

### 2. 의존성 설치
```bash
npm install
```

### 3. 환경 변수 설정
`.env.local` 파일을 생성하고 다음 내용을 입력하세요:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_APP_NAME=실시간 Q&A
```

**Supabase 설정 방법:**
1. [Supabase](https://supabase.com) 계정 생성
2. 새 프로젝트 생성
3. Settings → API에서 URL과 Anon Key 복사
4. Database → SQL Editor에서 다음 스키마 실행:

```sql
-- sessions 테이블
CREATE TABLE sessions (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  code varchar(8) UNIQUE NOT NULL,
  title varchar(200) NOT NULL,
  description text,
  host_id uuid NOT NULL,
  created_at timestamp DEFAULT now(),
  is_active boolean DEFAULT true
);

-- questions 테이블
CREATE TABLE questions (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  session_id uuid REFERENCES sessions(id) ON DELETE CASCADE,
  author_name varchar(100),
  content text NOT NULL,
  likes_count integer DEFAULT 0,
  is_hidden boolean DEFAULT false,
  is_pinned boolean DEFAULT false,
  is_answered boolean DEFAULT false,
  created_at timestamp DEFAULT now()
);

-- question_likes 테이블
CREATE TABLE question_likes (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  question_id uuid REFERENCES questions(id) ON DELETE CASCADE,
  user_identifier varchar(100) NOT NULL,
  created_at timestamp DEFAULT now(),
  UNIQUE(question_id, user_identifier)
);

-- RLS 정책 활성화
ALTER TABLE sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE question_likes ENABLE ROW LEVEL SECURITY;

-- 모든 사용자가 읽을 수 있도록
CREATE POLICY "Enable read access for all sessions"
ON sessions FOR SELECT TO public USING (true);

CREATE POLICY "Enable read access for all users"
ON questions FOR SELECT TO public USING (true);

CREATE POLICY "Anyone can read likes"
ON question_likes FOR SELECT TO public USING (true);

-- 쓰기 권한
CREATE POLICY "Hosts can insert sessions"
ON sessions FOR INSERT TO public WITH CHECK (true);

CREATE POLICY "Anyone can insert questions"
ON questions FOR INSERT TO public WITH CHECK (true);

CREATE POLICY "Anyone can update questions"
ON questions FOR UPDATE TO public USING (true);

CREATE POLICY "Anyone can insert likes"
ON question_likes FOR INSERT TO public WITH CHECK (true);

CREATE POLICY "Users can delete own likes"
ON question_likes FOR DELETE TO public USING (true);

-- Realtime 활성화
ALTER TABLE sessions REPLICA IDENTITY FULL;
ALTER TABLE questions REPLICA IDENTITY FULL;
ALTER TABLE question_likes REPLICA IDENTITY FULL;
```

5. Database → Replication에서 테이블 활성화 (선택사항)

### 4. 개발 서버 실행
```bash
npm run dev
```

브라우저에서 http://localhost:5173 접속

### 5. 프로덕션 빌드
```bash
npm run build
npm run preview
```

## 📁 프로젝트 구조

```
realtime-qna/
├── src/
│   ├── components/          # 재사용 가능한 컴포넌트
│   │   ├── ui/             # shadcn/ui 컴포넌트
│   │   ├── Layout.tsx      # 레이아웃 컴포넌트
│   │   ├── QRCodeDisplay.tsx
│   │   └── QuestionCard.tsx
│   ├── pages/              # 페이지 컴포넌트
│   │   ├── HomePage.tsx
│   │   ├── CreateSessionPage.tsx
│   │   ├── SessionPage.tsx
│   │   └── HostPage.tsx
│   ├── lib/                # 유틸리티 및 API
│   │   ├── supabase.ts     # Supabase 클라이언트
│   │   └── api/
│   │       ├── sessions.ts
│   │       └── questions.ts
│   ├── hooks/              # Custom Hooks
│   │   ├── useRealtimeQuestions.ts
│   │   └── useRealtimeQuestionsHost.ts
│   ├── types/              # TypeScript 타입 정의
│   │   ├── database.ts
│   │   └── index.ts
│   ├── App.tsx
│   └── main.tsx
├── public/
├── .env.example
├── package.json
└── README.md
```

## 🚀 배포

### Vercel 배포
1. Vercel 계정 생성 및 프로젝트 연결
2. 환경 변수 설정:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
3. 배포 명령어: `npm run build`

### Netlify 배포
1. Netlify 계정 생성 및 프로젝트 연결
2. Build command: `npm run build`
3. Publish directory: `dist`
4. 환경 변수 설정

## 🎨 사용 방법

### 발표자 (세션 생성)
1. 홈페이지에서 "새 세션 만들기" 클릭
2. 세션 제목과 설명 입력
3. 생성된 QR 코드 또는 세션 코드 공유
4. 호스트 대시보드에서 질문 관리

### 참가자 (세션 참가)
1. 홈페이지에서 세션 코드 입력 또는 QR 코드 스캔
2. 질문 작성 (익명 또는 이름 입력)
3. 다른 질문에 좋아요
4. 실시간으로 질문 업데이트 확인

## 🔐 보안

- RLS (Row Level Security) 정책 적용
- 익명 사용자 식별자 사용 (localStorage)
- XSS 방지 (React 기본 보안)

## 🐛 알려진 이슈

- Supabase Realtime이 비활성화된 경우, 5초 폴링으로 자동 대체
- Chrome 확장 프로그램 경고는 무시 가능

## 📝 라이센스

MIT License

## 👥 기여

이슈와 PR은 언제나 환영합니다!

## 📧 문의

프로젝트에 대한 문의사항이 있으시면 이슈를 생성해주세요.
