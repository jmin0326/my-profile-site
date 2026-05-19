# Researcher Web Resume — ROADMAP

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 프로젝트명 | Researcher Web Resume |
| 목적 | 연구자의 학술 활동, 경력, 연구 성과를 소개하는 정적 웹 이력서 |
| 기술스택 | HTML5, CSS3, JavaScript (Vanilla), TailwindCSS |
| 배포 방식 | 정적 파일 (GitHub Pages / Netlify 등) |

---

## 파일 구조

```
researcher-resume/
├── index.html          # 메인 HTML 파일
├── style.css           # TailwindCSS 커스터마이징 및 추가 스타일
├── script.js           # 인터랙션 로직 (다크모드, 스크롤 등)
└── assets/
    └── profile.jpg     # 프로필 사진
```

---

## 이력서 섹션 구성

### 1. Hero / Profile
- 이름 (Name)
- 직위: `PhD Candidate` / `Researcher` / `Research Engineer`
- 소속 기관 (Institution / Lab)
- 한 줄 소개 (tagline)
- 프로필 사진

### 2. About
> 간단한 자기소개 (2~3문장)

예시:
> I am a researcher specializing in computational chemistry and machine learning. My work focuses on applying AI-driven methods to accelerate molecular discovery. I am passionate about bridging the gap between data science and experimental chemistry.

### 3. Research Interests
- 주요 연구 분야 키워드 (태그 형태로 표시)
  - Computational Chemistry
  - Machine Learning for Science
  - Molecular Simulation
  - Drug Discovery
  - Materials Informatics

### 4. Education
| 기간 | 학위 | 전공 | 학교 |
|------|------|------|------|
| 2023 – 현재 | Ph.D. (수료 중) | Chemistry / AI | OO University |
| 2019 – 2023 | B.S. | Chemistry | OO University |

### 5. Publications
1. **Title of Paper One**, Author A, **Author B**, et al., *Journal Name*, 2024. [[link]](#)
2. **Title of Paper Two**, **Author B**, Author C, *Conference Name*, 2023. [[link]](#)
3. **Title of Paper Three**, Author D, **Author B**, *Preprint (arXiv)*, 2022. [[link]](#)

### 6. Skills
**Programming**
- Python, JavaScript, HTML/CSS

**Tools & Frameworks**
- PyTorch, RDKit, Jupyter, Git

**Languages**
- 한국어 (Native), English (Professional)

### 7. Contact
| 채널 | 링크 |
|------|------|
| Email | researcher@example.com |
| GitHub | github.com/username |
| Google Scholar | scholar.google.com/... |
| LinkedIn | linkedin.com/in/username |

---

## 구현 단계 (Milestone)

### Phase 1 — Setup
- [ ] 프로젝트 폴더 생성 (`researcher-resume/`)
- [ ] `index.html` 기본 구조 작성 (HTML5 boilerplate)
- [ ] TailwindCSS CDN 연결

```html
<!-- index.html head 섹션에 추가 -->
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="style.css">
<script defer src="script.js"></script>
```

### Phase 2 — Layout
- [ ] 반응형 Navigation Bar (모바일 햄버거 메뉴 포함)
- [ ] Hero 섹션 (프로필 사진 + 이름 + 직위)
- [ ] 섹션 간 부드러운 스크롤 (`scroll-behavior: smooth`)

### Phase 3 — Sections
- [ ] About 섹션
- [ ] Research Interests 섹션 (태그/뱃지 UI)
- [ ] Education 섹션 (타임라인 형태)
- [ ] Publications 섹션 (카드 또는 목록 형태)

### Phase 4 — Skills & Contact
- [ ] Skills 섹션 (Progress bar 또는 뱃지)
- [ ] Contact 섹션 (아이콘 + 링크)
- [ ] Footer (저작권 표시)

### Phase 5 — Polish
- [ ] 다크모드 토글 (TailwindCSS `dark:` prefix 활용)
- [ ] 스크롤 애니메이션 (Intersection Observer API)
- [ ] 반응형 레이아웃 최종 검토 (모바일 / 태블릿 / 데스크탑)
- [ ] 메타태그 및 SEO 설정 (`og:title`, `og:description` 등)
- [ ] 배포 (GitHub Pages 또는 Netlify)

---

## TailwindCSS 주요 활용 패턴

```html
<!-- 반응형 그리드 예시 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">

<!-- 다크모드 토글 예시 -->
<div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">

<!-- 카드 컴포넌트 예시 -->
<div class="rounded-2xl shadow-md p-6 hover:shadow-xl transition-shadow">
```

---

## 참고 자료

- [TailwindCSS 공식 문서](https://tailwindcss.com/docs)
- [Google Fonts](https://fonts.google.com) — 폰트 선택
- [Font Awesome](https://fontawesome.com) — 아이콘 (CDN 연결)
- [GitHub Pages 배포 가이드](https://pages.github.com)
