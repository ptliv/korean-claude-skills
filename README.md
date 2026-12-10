# korean-claude-skills

한국어 사용자를 위한 [Claude Code](https://claude.com/claude-code) 스킬 모음입니다.
Korean-language skills for Claude Code — card news, blog SEO, shorts scripts, small business landing pages, and automation audits.

| 스킬 | 하는 일 |
|---|---|
| `korean-card-news` | 한국어 카드뉴스·캐러셀 원고 + 슬라이드 디자인 지시서 (요청 시 1080x1350 HTML) |
| `korean-blog-seo` | 네이버·티스토리·워드프레스용 SEO 글: 검색 의도 → 제목 → 구조 → 본문 → FAQ·메타 |
| `korean-shorts-script` | 쇼츠·릴스·틱톡 대본, 초 단위 타임라인, 자막 규격, SRT 파일 |
| `small-biz-landing` | 소상공인 원페이지 홈페이지 단일 `index.html` (모바일 우선, 로컬 SEO 포함) |
| `automation-audit` | 반복 업무 자동화 후보 발굴 + 운영 중인 자동화 안전 점검 체크리스트 |

---

## 설치 / Installation

### 방법 1. 플러그인으로 설치 (권장)
Claude Code 안에서:
```
/plugin marketplace add ptliv/korean-claude-skills
/plugin install korean-claude-skills@korean-claude-skills
```

### 방법 2. 스킬 폴더 복사
```bash
git clone https://github.com/ptliv/korean-claude-skills.git
# macOS / Linux
cp -r korean-claude-skills/skills/* ~/.claude/skills/
# Windows (PowerShell)
Copy-Item -Recurse korean-claude-skills\skills\* $HOME\.claude\skills\
```
특정 프로젝트에만 쓰려면 `<프로젝트>/.claude/skills/` 에 복사하세요.
Claude Code를 다시 시작하면 스킬이 자동으로 인식됩니다.

---

## 사용 예시 / Examples

그냥 자연어로 요청하면 해당 스킬이 자동으로 선택됩니다. `/korean-card-news` 처럼 직접 부를 수도 있습니다.

**korean-card-news**
```
"직장인 아침 루틴" 주제로 7장짜리 카드뉴스 만들어줘. 대상은 20대 신입사원.
```
→ 장별 제목·본문·디자인 지시, 요청 시 슬라이드 HTML

**korean-blog-seo**
```
"전세 대출 조건" 키워드로 네이버 블로그 글 써줘
```
→ 키워드 분석표, 제목 후보 5개, H2/H3 구조, 본문, FAQ, 메타 설명, 태그

**korean-shorts-script**
```
반찬 보관 꿀팁으로 30초 쇼츠 대본이랑 SRT 자막 만들어줘
```
→ 3초 훅 대본, 타임라인, 줄당 14자 자막, `.srt` 파일

**small-biz-landing**
```
망원동 작은 꽃집 홈페이지 만들어줘. 영업은 화~일 11시~20시
```
→ 단일 `index.html` (히어로, 상품, 오시는 길, 하단 고정 전화 바, LocalBusiness 구조화 데이터)

**automation-audit**
```
스마트스토어 주문을 매일 엑셀로 정리하고 카톡으로 공유하는데, 뭘 자동화하면 좋을까?
```
→ 우선순위 표, 상위 3개 실행 계획, 운영 안전 체크리스트

### English
Each skill responds in Korean by default. You can ask in English too, e.g. *"Write a 30-second Korean shorts script with SRT subtitles about food storage tips."*

---

## 기여 / Contributing
이슈와 PR 환영합니다. 새 스킬은 `skills/<이름>/SKILL.md` 에 frontmatter(`name`, `description`)를 넣어 추가해 주세요.
Issues and PRs are welcome. Add new skills under `skills/<name>/SKILL.md` with `name` and `description` frontmatter.

## 라이선스 / License
[MIT](LICENSE)

---

## 맞춤 자동화·홈페이지 제작 문의 / Custom work

이 스킬들을 만든 **이지랩스**가 직접 작업해 드립니다.

- 가게·회사 홈페이지, 랜딩페이지 맞춤 제작
- 반복 업무 자동화 설계·구축
- 우리 팀 전용 Claude Code 스킬 제작

👉 **[크몽 이지랩스에서 문의하기](https://kmong.com/gig/876488)**

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/yeongjunjo527-glitch) 스킬 유지·추가 작업을 응원하고 싶다면 [GitHub Sponsors](https://github.com/sponsors/yeongjunjo527-glitch)로 후원할 수 있습니다.

이 저장소가 도움이 되었다면 ⭐ Star 를 눌러 주세요.
If this repo helped you, please consider starring it.
