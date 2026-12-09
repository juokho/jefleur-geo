쥬플레르 GEO 정적 안내 페이지 (2026-12-09)

Cloudflare Workers/Pages의 GitHub 연결에서 index.html, robots.txt, sitemap.xml을 자동 배포합니다.
- 정적 HTML에 제품명, 기준 가격(69,000원), 제품 설명, 공식 판매처 URL을 텍스트로 공개합니다.
- JSON-LD는 Organization, WebPage, FAQPage로 구성합니다.
- 이 페이지는 직접 결제를 제공하지 않고 네이버 스마트스토어로 연결하는 정보 안내 페이지입니다.
- 따라서 Google 판매자 목록(Merchant listings) 대상이 아니며 Product+Offer 쇼핑 마크업은 사용하지 않습니다.
- 실제 판매가, 재고, 수량, 소재, 배송비는 판매처에서 확인해야 합니다.
- robots.txt는 Googlebot, OAI-SearchBot, PerplexityBot을 허용합니다.
- GPTBot은 학습 관련 크롤러이며 OAI-SearchBot과 별개입니다.
- 배포 주소: https://jefleur-geo.juok-ho.workers.dev/
- 상품정보를 수정할 때 HTML 본문과 JSON-LD 내용을 함께 점검하세요.
- Search Console에서 실시간 URL 테스트 후 색인 생성 요청할 수 있으나 색인/검색 노출은 보장되지 않습니다.
- 2026-12-09: Google Merchant listings 오류(이미지 등 상품 마크업 요건, 정보 제공 페이지의 자격 불일치 가능성)를 피하기 위해 정보 안내 페이지용 구조화 데이터로 변경했습니다.
