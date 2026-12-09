---
name: small-biz-landing
description: 카페·미용실·학원·병원·공방 등 소상공인용 한국어 원페이지 랜딩페이지를 빌드 도구 없이 단일 index.html로 빠르게 만든다. 모바일 우선, 전화·지도·예약 버튼, 영업시간, 가격표, 후기, SEO 메타·로컬 구조화 데이터를 포함한다. "가게 홈페이지 만들어줘", "랜딩페이지 빨리", "소상공인 홈페이지", "small business landing page" 요청에 사용한다.
---

# 소상공인 랜딩페이지 빠른 제작

## 1. 정보 수집 (모르면 `[ ]` 자리표시자로 남기고 진행)
- 상호, 업종, 한 줄 소개
- 주소, 전화, 영업시간, 휴무일
- 대표 메뉴/서비스 3~6개와 가격
- 예약·주문 링크 (네이버 예약, 카카오톡 채널 등 사장님이 실제로 쓰는 것)
- 사진 (없으면 회색 박스 + 권장 촬영 컷 설명)
- 브랜드 색 1개 (없으면 업종에 맞게 제안)

## 2. 섹션 순서 (모바일 한 화면 = 한 섹션)
1. **히어로**: 상호 + 한 줄 가치 + 주 버튼(전화 또는 예약) 1개
2. **대표 메뉴/서비스**: 카드 3~6개, 가격 명시
3. **왜 우리 가게인가**: 차별점 3개 (구체적 사실로)
4. **후기**: 실제 후기만. 없으면 섹션 생략 (가짜 후기 작성 금지)
5. **오시는 길**: 주소, 지도 링크(네이버/카카오 지도 URL), 주차 안내
6. **영업시간 · 문의**: 표 + 전화 버튼
7. **하단 고정 바 (모바일)**: 전화 / 길찾기 / 예약

## 3. 기술 규격
- 단일 `index.html`, 외부 의존은 폰트(Pretendard CDN) 정도로 최소화. JS는 필요할 때만.
- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- 본문 16px 이상, 버튼 높이 48px 이상, `word-break: keep-all`.
- 전화 버튼은 `<a href="tel:...">`, 지도는 새 탭 링크.
- 이미지 `loading="lazy"`, `width/height` 명시, alt는 한국어로 구체적으로.
- SEO: `<title>상호 | 지역 업종</title>`, meta description 80~120자, Open Graph(og:title, og:description, og:image).
- 로컬 SEO: `application/ld+json` 으로 `LocalBusiness`(또는 `Restaurant`, `BeautySalon` 등 하위 타입) — name, address, telephone, openingHoursSpecification, geo(알면).
- 접근성: 색 대비 4.5:1 이상, 버튼에 명확한 텍스트.

## 4. 배포 안내 (무료 옵션)
- GitHub Pages, Netlify Drop, Cloudflare Pages 중 하나로 `index.html` 업로드.
- 도메인 연결은 사장님 명의로 구매하도록 안내.
- 배포 후 네이버 서치어드바이저·구글 서치 콘솔에 사이트 등록 방법을 3줄로 안내.

## 5. 넘기기 전 점검
- [ ] 모바일(375px)에서 가로 스크롤 없음
- [ ] 첫 화면에 전화/예약 버튼이 보임
- [ ] 가격·영업시간이 사장님 확인을 거친 값임 (`[ ]` 자리표시자 목록을 따로 보고)
- [ ] 개인정보를 받는 폼이 있으면 개인정보 수집·이용 동의 문구 포함
