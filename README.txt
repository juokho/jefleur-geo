쥬플레르 GEO 정적 웹페이지 V2 (2026-12-09)

Cloudflare Pages에 index.html 과 robots.txt 파일을 함께 업로드하세요.
- 별도 DB나 서버 없이 정적 HTML로 본문 및 JSON-LD 제공
- Googlebot, OAI-SearchBot, PerplexityBot 등 검색 크롤러가 robots.txt상 접근 가능
- GPTBot은 모델 학습 관련 크롤러이며 검색용 OAI-SearchBot과 별개입니다. 이 파일의 기본 User-agent:* 규칙으로 허용됩니다. 학습 수집을 원치 않는 경우 별도로 GPTBot Disallow:/를 추가할 수 있습니다.
- Google-Extended는 Google 검색 크롤러 접근을 설정하는 항목이 아니라 AI 학습/사용 제어 토큰입니다.
- 제품 판매가/구성이 바뀌면 index.html 의 본문과 JSON-LD 정보를 둘 다 갱신하고 날짜를 갱신하세요.
- 배포 주소를 받은 후 canonical URL 및 sitemap.xml에 실제 주소를 추가할 수 있습니다.
- 상품 페이지와 블로그 원문은 외부 접근 제한이 있어 손수건 소재/수량/재고, 리뷰 데이터는 확인하지 못했습니다.
- 상품 스키마 삽입 및 크롤러 허용은 검색 수집이나 AI 추천을 보장하지 않습니다.
