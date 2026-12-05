> 출처: 공식 자료 조사 노트, 기준일 2026-12-05, [보조]는 언론 보도
> (공식 사이트·공식 명세 저장소·회사 보도자료·IR을 우선 조사하고, 공식 자료가 없을 때만 언론·블로그를 [보조]로 표시함)

# AI 쇼핑(에이전틱 커머스) 프로토콜 사실 노트 (조사일 2026-12-05)

표기: **[1차]** = 공식 사이트·공식 저장소·회사 보도자료·IR. **[보조]** = 언론·블로그(공식 자료가 없을 때만, 교차 확인 필요). 별도 표시가 없는 줄은 바로 옆 URL이 근거다.

---

## 1. ACP: Agentic Commerce Protocol

- **한 줄 정의**: 구매자, AI 에이전트, 판매자 사이에서 체크아웃을 진행하고 결제 자격증명을 안전하게 넘기는 개방형 표준. [1차] https://www.agenticcommerce.dev/
- **주도·참여**
  - 저장소 README 기준 "OpenAI와 Stripe가 유지·관리하며 현재 베타". 거버넌스 문서는 두 회사를 "Founding Maintainers"로 적고 "성숙하면 중립 재단 관리"로 갈 경로를 언급한다. [1차] https://github.com/agentic-commerce-protocol/agentic-commerce-protocol
  - MAINTAINERS.md의 리드 메인테이너는 **OpenAI, Stripe, Meta** 세 곳이다. [1차] https://raw.githubusercontent.com/agentic-commerce-protocol/agentic-commerce-protocol/main/MAINTAINERS.md
  - Stripe 문서도 "Stripe, OpenAI, Meta가 만든 개방형 표준"이라고 쓴다. [1차] https://docs.stripe.com/agentic-commerce/protocols/acp
  - 첫 구현 AI 플랫폼은 ChatGPT, 첫 호환 PSP는 Stripe(Shared Payment Token)다. [1차] https://www.agenticcommerce.dev/
  - Microsoft Copilot Checkout(2026-01)도 ACP 기반이라고 Stripe가 밝혔다. [1차] https://stripe.com/us/newsroom/news/microsoft-copilot-and-stripe
- **라이선스**: Apache 2.0. 기여하려면 CLA 서명이 필요하다. 변경은 SEP 절차를 거친다. [1차] GitHub 저장소(위)
- **발표일**: 2025-09-29. Stripe와 OpenAI가 ChatGPT Instant Checkout과 함께 발표했다(미국 전용, 단일 상품 구매로 시작). [1차] https://stripe.com/newsroom/news/stripe-openai-instant-checkout · https://openai.com/index/buy-it-in-chatgpt/
- **버전(날짜형 버전, 저장소 spec/ 폴더)** [1차] GitHub
  | 버전 | 설명(저장소 원문) |
  |---|---|
  | 2025-09-29 | Initial release |
  | 2025-12-12 | Fulfillment enhancements |
  | 2026-01-16 | Capability negotiation |
  | 2026-01-30 | Extensions, discounts, payment handlers |
  | **2026-04-17 (최신 안정판)** | Cart, feed, orders, authentication, and MCP |
  | unreleased | 개발 중 |
- **구성 요소** [1차] https://docs.stripe.com/agentic-commerce/protocols/acp
  - Agentic checkout: 체크아웃 세션 생성·갱신·완료(장바구니, 배송 옵션, 결제)
  - Cart and feed: 상품 카탈로그 탐색과 장바구니(2026-04-17 버전에서 추가)
  - Delegate payment: payment handler로 결제 토큰을 구매자·에이전트·판매자 사이에 전달
  - Delegate authentication: OAuth 2.0으로 에이전트에 권한 위임
  - Orders and webhooks: 주문 확정, 배송, 배달, 환불 이벤트
  - 엔드포인트는 REST 또는 MCP로 공개할 수 있다. [1차] agenticcommerce.dev
- **Shared Payment Token(SPT)**: 구매자가 Stripe 기반 체크아웃에서 결제하면 Stripe가 발급한다. ChatGPT 같은 앱이 카드 정보를 보지 않고 결제를 시작할 수 있다. "특정 판매자와 장바구니 총액으로 범위가 제한된다(scoped to a specific merchant and cart total)." [1차] https://stripe.com/newsroom/news/stripe-openai-instant-checkout
- **동작 흐름(Instant Checkout 기준)**
  1. 판매자가 상품 피드를 AI 플랫폼에 제공한다.
  2. 사용자가 대화 중에 상품을 고르면 에이전트가 판매자 Checkout API로 세션을 만든다.
  3. 에이전트가 수량·배송지·배송 옵션을 갱신한다.
  4. 결제 단계에서 PSP가 위임 결제 토큰(SPT)을 발급한다.
  5. 판매자가 토큰으로 결제를 승인하고 주문을 확정한다(판매자가 merchant of record).
  6. 주문 이후 이벤트는 웹훅으로 전달된다.
  (근거: 위 Stripe 문서와 agenticcommerce.dev 구성을 단계로 정리한 것.)
- **참여 판매자**: 발표 시점에는 미국 Etsy 판매자가 바로 참여했고 "100만 곳 이상의 Shopify 판매자 곧 참여"(Glossier, Vuori, Spanx, SKIMS 예시)로 소개됐다. [1차] Stripe 뉴스룸(위)
- **알려진 문제**: 2026-04-17 checkout 스키마에서 JSON Schema와 OpenAPI가 서로 맞지 않는 필드 6개를 다루는 이슈가 열려 있다는 보도가 있다. [보조] 검색 요약, 이슈 번호는 확인하지 못함
- **공식 링크**: https://www.agenticcommerce.dev/ · https://github.com/agentic-commerce-protocol/agentic-commerce-protocol · https://docs.stripe.com/agentic-commerce/protocols/acp

## 2. AP2: Agent Payments Protocol

- **한 줄 정의**: 에이전트가 시작하는 결제를 플랫폼과 무관하게 안전하게 처리하는 개방형 프로토콜. A2A와 MCP의 확장으로 쓸 수 있고 결제수단은 가리지 않는다. [1차] https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol
- **주도·참여**: Google이 주도했고 발표 당시 "60곳 이상"이 참여했다. 이름이 나온 곳은 Adyen, American Express, Ant International, Coinbase, Etsy, Forter, Intuit, JCB, Mastercard, PayPal, Revolut, Salesforce, ServiceNow, UnionPay International, Worldpay, Checkout.com, Airwallex, Okta, Shopee, 1Password, **KCP(한국 결제대행사)** 등이다. [1차] 위 Google Cloud 블로그
- **발표일**: 2025-09-16에 발표됐다(ap2-protocol.org 표기). Google Cloud 블로그 게시일은 2025-09-17이다. [1차] https://ap2-protocol.org/ · Google Cloud 블로그
- **최신 버전**: **v0.2**, 2026-04-28. 같은 날 Google은 **AP2를 FIDO Alliance에 기증**했다고 발표했다. v0.2에서 추가된 것은 다음과 같다.
  - 자율 결제("Human Not Present"): 사전 승인된 지시에 따라 실행한다. 예로 한정판 티켓을 판매 개시 순간에 사는 경우를 들었다.
  - **Verifiable Intent**: 사용자가 승인한 에이전트 행동을 위변조할 수 없는 기록으로 남기는 표준. Mastercard와 공동 개발했고 이것도 FIDO에 기증됐다.
  [1차] https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/
  - 표준화는 FIDO의 Agentic Authentication and Payments Technical Working Groups에서 진행한다. [1차] https://ap2-protocol.org/
- **Mandate 종류**: v0.1과 현재 문서의 명칭이 다르다.
  - v0.1(2025-09 발표 블로그): **Intent Mandate**는 사용자 요청과 조건(가격 한도, 시점 등)을 담는다. **Cart Mandate**는 사용자가 승인한 정확한 품목과 가격의 불변 기록이다. 마지막 단계에서 결제수단을 Cart Mandate 내용에 연결한다. [1차] Google Cloud 블로그
  - 현재 ap2-protocol.org: Verifiable Digital Credential 두 종류이고, 각각 Open 단계(제약 조건)와 Closed 단계(확정 승인)가 있다.
    - **Checkout Mandate**: 협상된 품목과 구매 조건. 판매자와 공유한다.
    - **Payment Mandate**: 특정 결제수단에 대한 지불 승인. 자격증명 제공자, 네트워크, 판매자 PSP와 공유한다.
    [1차] https://ap2-protocol.org/
  - 명칭이 언제 바뀌었는지(v0.2부터인지)는 확인하지 못했다(아래 "확인 못 한 것" 참고).
- **A2A·MCP·UCP와의 관계**: A2A의 확장으로 제공되고 UCP의 확장(통합 가이드 있음)으로도 제공된다. 원칙 절에는 MCP 확장도 언급된다. [1차] https://ap2-protocol.org/ · UCP 명세에 "AP2 Mandates" 확장이 있다. [1차] https://ucp.dev/specification/overview/
- **지원 결제수단**
  - 2025-09 발표: 신용·직불카드, 실시간 계좌이체, 스테이블코인·암호화폐. [1차] Google Cloud 블로그
  - 현재 사이트: 초기 버전은 카드 같은 "pull" 방식이다. 로드맵에 전자지갑, "push" 방식(UPI·PIX 같은 실시간 계좌이체), 디지털 화폐가 있다. [1차] ap2-protocol.org
  - 같은 회사 자료 안에서도 "지원"과 "로드맵"으로 표현이 엇갈린다.
- **x402 확장**: Coinbase, Ethereum Foundation, MetaMask 등과 함께 "A2A x402 extension"(github.com/google-a2a/a2a-x402)을 내놓았고 "에이전트 기반 암호화폐 결제용 프로덕션 준비 솔루션"이라고 소개했다. [1차] Google Cloud 블로그
- **라이선스**: Apache-2.0. 저장소 조직은 google-agentic-commerce. [1차] https://github.com/google-agentic-commerce/AP2
- **동작 흐름**
  - 사람이 있을 때: (1) 사용자 요청으로 Intent가 생기고, (2) 에이전트가 장바구니를 제시하고, (3) 사용자가 승인하면서 Cart(Checkout) Mandate에 서명하고, (4) Payment Mandate와 결제수단으로 승인한다.
  - 사람이 없을 때: (1) 사용자가 상세 조건이 담긴 Intent에 미리 서명하고, (2) 조건이 충족되면 에이전트가 Cart Mandate를 만들고, (3) 결제한다.
  - 이 체인이 의도, 장바구니, 결제를 잇는 "부인 방지 감사 기록"이 된다. [1차] Google Cloud 블로그
- **공식 링크**: https://ap2-protocol.org/ · https://github.com/google-agentic-commerce/AP2

## 3. UCP: Universal Commerce Protocol

- **한 줄 정의**: "플랫폼, 에이전트, 판매자의 공통 언어". 탐색부터 체크아웃, 주문 이후까지 다루는 에이전틱 커머스용 개방형 표준. [1차] https://ucp.dev/
- **발표**: 2026-01-11, NRF 2026에서 발표. Google 블로그 기준 공동 개발사는 Shopify, Etsy, Wayfair, Target, Walmart이고, 지지사(20곳 이상)는 Adyen, American Express, Best Buy, Flipkart, Macy's, Mastercard, Stripe, Home Depot, Visa, Zalando 등이다. [1차] https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/ · https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/
- **현재 공동 개발사 목록(ucp.dev)**: 분야별로 늘었다.
  - 쇼핑: Google, Shopify, Etsy, Wayfair, Target, Walmart, **Amazon, Microsoft, Meta**, Salesforce, Stripe
  - 숙박: Amadeus, Booking.com, Expedia, Hilton, Marriott, Trip.com
  - 음식: DoorDash, Square, Toast, Uber Eats
  [1차] https://ucp.dev/
- **거버넌스**: 2026-04-24 Amazon, Meta, Microsoft, Salesforce, Stripe가 **UCP Tech Council**에 합류해 위원이 10곳이 됐다. 창립 위원은 Google, Shopify, Etsy, Target, Wayfair다. [1차 보도자료 배포본] https://seekingalpha.com/pr/20487203-amazon-meta-microsoft-salesforce-and-stripe-join-the-universal-commerce-protocol-tech-council
  - 외부 재단으로 이관됐다는 근거는 찾지 못했다. ucp.dev에는 "UCP Authors"와 GitHub 커뮤니티로만 표기돼 있다. [1차] https://github.com/Universal-Commerce-Protocol/ucp
- **라이선스**: Apache 2.0. [1차] ucp.dev
- **버전**: 날짜형(YYYY-MM-DD). 출시 예시 매니페스트는 `2026-01-11`이었고 [1차] Google Developers Blog(위), 현재 명세 예시는 `2026-08-25`를 현재 버전으로 쓴다. [1차] https://ucp.dev/specification/overview/ · GitHub Releases 항목은 비어 있다.
- **범위·구성 요소** [1차] ucp.dev/specification/overview
  - 탐색: 판매자가 `/.well-known/ucp`에 프로필 매니페스트를 게시한다. 플랫폼은 `UCP-Agent` 헤더나 MCP meta로 자기 프로필을 알린다. 프로필이 공개돼 있으면 별도 허가 없이 온보딩할 수 있다.
  - 능력: `dev.ucp.shopping.checkout`, `cart`, `order`(웹훅), 확장 `fulfillment`, `discount`. 공통 능력으로 `dev.ucp.common.identity_linking`(OAuth 2.0)이 있다. 그 밖에 Catalog, Buyer Consent, Loyalty 등이 있다.
  - 결제: payment instrument와 payment handler를 분리한다(예: `com.google.pay`, `dev.shopify.shop_pay`). 확장으로 **AP2 Mandates**, Payment Authentication(3DS), Payment Terms, Split Payments가 있다.
  - 협상: 양측 능력의 교집합을 구하고, 각 능력의 최고 공통 버전을 고르고, 부모 능력이 없는 확장은 제외한다.
  - 인증: API 키, OAuth 2.0, mTLS, **HTTP Message Signatures(RFC 9421)**, Web Bot Auth 상호운용(`Signature-Agent` 헤더).
  - 전송: REST, JSON-RPC, MCP, A2A. [1차] ucp.dev
  - 숙박 예약과 음식 체크아웃은 "draft" 상태다. [1차] ucp.dev
- **AP2와의 관계**: UCP에 AP2가 내장 지원되고 결제는 mandate와 검증 가능한 자격증명으로 보호된다. [1차] ucp.dev. Google은 "UCP는 AP2와 호환되도록 설계됐다"고 밝혔다. [1차] Google 블로그(2026-01-11)
- **ACP와의 관계**: ucp.dev, UCP GitHub, Google 발표문 어디에도 ACP는 언급되지 않는다. 공식 호환 발표는 확인하지 못했다. 실무 연결 고리로는 다음이 있다.
  - Stripe가 두 프로토콜 모두에 참여한다(ACP 메인테이너이자 UCP Tech Council 위원).
  - Visa Intelligent Commerce Connect가 ACP와 UCP를 둘 다 받는다. [1차] https://investor.visa.com/news/news-details/2026/Visa-Opens-the-Door-to-AI-Driven-Shopping-for-Businesses-Worldwide/default.aspx
  - "Stripe Agentic Commerce Suite 하나로 둘 다 지원"한다는 설명은 [보조] 비교 블로그에만 있다.
- **동작 흐름(Google AI Mode 체크아웃 기준)**
  1. 에이전트가 판매자의 `/.well-known/ucp`를 조회한다.
  2. 능력과 버전을 협상한다.
  3. 필요하면 identity linking(OAuth)을 한다.
  4. 체크아웃 세션을 만들고 갱신한다(배송, 할인).
  5. payment handler로 결제한다(Google Pay, 사람이 없는 경우 AP2 mandate).
  6. 주문 웹훅으로 주문 이후 상태를 갱신한다. 판매자가 seller of record다.
  (위 명세와 Google 블로그를 단계로 정리한 것.)
- **공식 링크**: https://ucp.dev/ · https://github.com/Universal-Commerce-Protocol/ucp · https://developers.google.com/merchant/ucp

## 4. 카드 네트워크·결제사 규격

### Visa Intelligent Commerce / Trusted Agent Protocol(TAP)
- **TAP**: 2025-10-14 발표(Visa IR 기준. 지역 뉴스룸에는 10-17로 표기). HTTP Message Signature 표준 기반이고 Web Bot Auth에 맞춰 설계됐으며 웹 이외의 프로토콜로도 확장할 수 있다. Cloudflare와 공동 개발했다. [1차] https://investor.visa.com/news/news-details/2025/Visa-Introduces-Trusted-Agent-Protocol-An-Ecosystem-Led-Framework-for-AI-Commerce/default.aspx · https://www.cloudflare.com/press/press-releases/2025/cloudflare-collaborates-with-leading-payments-companies-to-secure-and-enable-agentic-commerce/
  - 에이전트가 Signature-Input 헤더의 태그로 "탐색 중"인지 "구매 중"인지 표시한다. [1차] https://blog.cloudflare.com/secure-agentic-commerce/
- **Intelligent Commerce Connect**: 2026-04-08 발표. 네트워크, 프로토콜, 토큰 볼트 어느 것에도 묶이지 않는 진입로다. Visa Acceptance Platform 통합 하나로 결제 개시, 토큰화, 지출 통제, 인증을 처리한다. 지원 프로토콜은 **TAP, MPP, ACP, UCP**이고 Visa 외 카드도 받는다. 파일럿 참여사는 Aldar, AWS, Diddo, Highnote, Mesh, Payabli, Sumvin. [1차] https://investor.visa.com/news/news-details/2026/Visa-Opens-the-Door-to-AI-Driven-Shopping-for-Businesses-Worldwide/default.aspx
- 2026-10: BILL·Billtrust와 B2B 송장 결제 파일럿을 시작했다. BILL Payment Agent를 TAP와 Agentic Directory에 등록해 CAPTCHA 같은 봇 차단을 대체한다. [1차] https://usa.visa.com/about-visa/newsroom/press-releases.releaseId.22856.html
- 2026-11: Agentic Ready 프로그램을 가맹점 수납 생태계로 확대했다(Checkout.com, Airwallex, Spreedly, Fiserv). 정정본이 2026-11-18에 나왔다. [1차] https://usa.visa.com/about-visa/newsroom/press-releases.releaseId.22991.html

### Mastercard Agent Pay
- **Agentic token**: 토큰화된 자격증명으로 에이전트가 카드번호 없이 결제한다. 지출 한도, 가맹점 업종, 시간 범위로 제한할 수 있고 소비자가 취소할 수 있다. Mastercard도 "토큰은 자격증명 노출을 줄일 뿐 사기를 없애지는 못한다"고 적었다. [1차] https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay/insights/agentic-tokenization-explained.html
- **Verifiable Intent**: Google과 공동 개발했고 AP2·UCP에 맞춰 설계됐다. 사용자가 무엇을 승인했는지 암호학적 기록으로 남기고 선택적 공개를 지원한다. 명세와 참조 구현은 오픈소스로 공개됐다. [1차] https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html · FIDO 기증은 Google 블로그(2026-04-28) 근거.
- Agent Pay 출시는 2025-04이다. [보조]
- **Agent Pay for Machines(AP4M)**: 2026-06 출시. 30곳 이상이 얼리 어답터로 참여했다(Adyen, Stripe, Coinbase 등). [1차] https://www.mastercard.com/global/en/news-and-trends/press/2026/june/mastercard-launches-agent-pay-for-machines.html (본문 403, 검색 결과 요약으로만 확인)
- 2026-03 중남미·카리브에서 실거래를 완료했다. [1차] https://www.mastercard.com/news/latin-america/en/newsroom/press-releases/pr-en/2026/march/mastercard-advances-agentic-payments-in-latin-america-and-the-caribbean-with-live-transactions-completed-across-the-region/
- [보조]로만 확인된 것:
  - 2026-06-02 유럽 전 발급사 네트워크 활성화
  - 2026-09-09 Agent Connect 발표
  - 2026-10-01 Know Your Agent 신뢰 서비스
  - Shopify가 Shop Pay에 Agent Pay를 통합
- Web Bot Auth를 Agent Pay의 에이전트 인증 계층으로 채택했다. [1차] Cloudflare 보도자료(위)

### x402 (Coinbase에서 Linux Foundation으로 이관)
- HTTP 위에서 결제하는 개방형 표준으로 카드부터 스테이블코인까지 지원한다. Coinbase가 기여했다. **2026-07-14 Linux Foundation 산하 x402 Foundation이 정식 출범**했다. [1차] https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications
  - Premier 회원: Adyen, AWS, American Express, Circle, Cloudflare, Coinbase, Fiserv, Google, Mastercard, Shopify, Stripe, Visa 등
  - General 회원에 **KakaoPay**와 **Hecto Financial**(둘 다 한국 회사)이 있다.
- V2에서 결제 데이터를 PAYMENT-REQUIRED, PAYMENT-RESPONSE, PAYMENT-SIGNATURE 헤더로 옮겼다. [보조] https://dev.to/brudy_dev24/agentic-commerce-protocols-in-november-2026-a-verified-map-of-acp-ap2-ucp-x402-mcp-a2a-and-45nn

### MPP: Machine Payments Protocol (Stripe + Tempo)
- 2026-03-18 Tempo 메인넷과 함께 오픈소스로 공개됐다. 에이전트와 서비스 사이의 자율 결제 표준이고 특정 결제 레일에 묶이지 않는다. Visa가 카드 결제를 확장했고 Lightspark가 Lightning을 붙였다. [1차] https://stripe.com/blog/machine-payments-protocol (지역 경로 stripe.com/ae/blog/machine-payments-protocol로 확인) · [보조] https://fortune.com/2026/03/18/stripe-tempo-paradigm-mpp-ai-payments-protocol/

### PayPal
- 2025-11-25 Perplexity에서 "Instant Buy"를 시작했다(미국, 판매자가 merchant of record, PayPal 구매자 보호 적용). [1차] https://newsroom.paypal-corp.com/2025-11-PayPal-Launches-Agentic-Shopping-with-Perplexity
- AP2 발표 참여사(위)이고, Copilot Checkout 결제 파트너다(아래 현황표).

---

## 5. 비교표

| | ACP | AP2 | UCP | Visa TAP / Intelligent Commerce | Mastercard Agent Pay | x402 |
|---|---|---|---|---|---|---|
| 맡는 계층 | 체크아웃 + 위임 결제(2026-04부터 카트·피드·주문 포함) | 결제 승인·위임 증명(mandate) | 탐색~카트~체크아웃~주문 이후 전 과정, 결제는 handler·AP2로 위임 | 에이전트 신원 확인(TAP) + 가맹점 수납 진입로 | 카드 네트워크 토큰 + 의도 증명 | HTTP 레벨 결제(주로 스테이블코인, API 과금) |
| 주도 | OpenAI·Stripe(+Meta 메인테이너) | Google → FIDO Alliance(2026-04) | Google·Shopify 등, Tech Council 10곳 | Visa(+Cloudflare) | Mastercard | Coinbase → Linux Foundation(2026-07) |
| 개방성 | Apache 2.0, CLA, 창립사 공동 거버넌스 | Apache 2.0, FIDO WG에서 표준화 | Apache 2.0, Tech Council | "개방형 프레임워크"(Visa 표현), 표준 기구 소속은 확인 못 함 | 등록된 에이전트만 사용(토큰 발급), VI 명세는 오픈소스 | LF 중립 거버넌스 |
| 결제 위임 방식 | Shared Payment Token(판매자·금액 범위 제한), payment handler | Checkout·Payment Mandate(VDC, Open/Closed 단계) | payment handler(Google Pay, Shop Pay 등) + AP2 Mandates 확장 | 에이전틱 네트워크 토큰 + 지출 통제 | Agentic token(한도·업종·기간 범위) + Verifiable Intent | HTTP 402 응답 → 서명된 결제 페이로드 |
| 신원 확인 방식 | OAuth 2.0 위임 인증(2026-04-17) | 검증 가능한 자격증명 서명 | API 키, OAuth, mTLS, RFC 9421 서명, Web Bot Auth | HTTP Message Signature(Web Bot Auth), Agentic Directory | 에이전트 등록 + Web Bot Auth | 지갑 서명 |

근거: 각 절의 URL.

---

## 6. 2026-06 이후 변화 목록

| 날짜 | 내용 | 출처 |
|---|---|---|
| 2026-06 | Mastercard Agent Pay for Machines 출시 | [1차, 검색 요약] mastercard.com/global/en/news-and-trends/press/2026/june/mastercard-launches-agent-pay-for-machines.html |
| 2026-07-14 | x402 Foundation 정식 출범(LF). KakaoPay·Hecto Financial 회원 | [1차] linuxfoundation.org(위) |
| 2026-08-04 | 미 제9순회항소법원이 Amazon v. Perplexity 가처분을 취소. 사용자가 지시한 접근은 사용자의 접근으로 판단 | [보조] https://ailawsuittracker.com/cases/amazon-com-services-llc-v-perplexity-ai-inc-3-25-cv-09514/ |
| 2026-08-25 | UCP 명세 예시의 현재 버전 표기 `2026-08-25`(정식 릴리스 날짜인지는 확인 못 함) | [1차] ucp.dev/specification/overview |
| 2026-09-10 | 위 사건 전원합의체 재심리 기각 | [보조] 같은 출처 |
| 2026-10 | Visa·BILL·Billtrust B2B 에이전트 결제 파일럿(TAP 등록 에이전트) | [1차] usa.visa.com releaseId.22856 |
| 2026-10-29 | Amazon 3분기 실적: "Alexa for Shopping" 지난 12개월 사용자 4억 명 이상, 상호작용 전년 대비 570% 증가 | [1차] https://www.sec.gov/Archives/edgar/data/1018724/000101872426000038/amzn-20260930xex991.htm |
| 2026-11-04 | Google UCP 체크아웃 캐나다 출시(lululemon, Shoppers Drug Mart, Simons, 일부 Shopify 판매자) | [1차] https://blog.google/intl/en-ca/products/explore-get-answers/a-new-way-to-shop-introducing-a-more-intuitive-agentic-shopping-experience-for-consumers-and-retailers-in-canada/ |
| 2026-11-13 | Amazon Alexa for Shopping 13개국 정식 출시, UAE·터키 베타 | [1차] https://www.aboutamazon.com/news/retail/alexa-for-shopping-ai-assistant |
| 2026-11-18 | Visa Agentic Ready를 수납 생태계로 확대(정정본) | [1차] usa.visa.com releaseId.22991 |
| 2026-11-30 | 미 지방법원이 Amazon의 CFAA 청구를 Comet iOS 앱 부분만 유지하고 데스크톱 청구는 기각. Perplexity는 iOS 에이전트 기능을 일시 중단 | [보조] https://techjacksolutions.com/ai-brief/amazon-perplexity-cfaa-ios-comet-ruling-proceeds/ · https://www.eweek.com/news/amazon-perplexity-comet-ios-cfaa-ruling/ |

참고로 2026-06 직전의 큰 변화는 다음과 같다.
- 2026-03-18 MPP 공개
- 2026-03-24 OpenAI Instant Checkout 축소
- 2026-04-08 Visa ICC
- 2026-04-17 ACP 최신판
- 2026-04-24 UCP Tech Council 확대
- 2026-04-28 AP2 v0.2와 FIDO 기증
- 2026-05-13 Amazon Alexa for Shopping
- 2026-05-20 Google Universal Cart 발표

**ACP 버전**: 2026-06 이후 새 안정판은 확인하지 못했다(저장소 최신 안정판은 2026-04-17, 개발 중 버전은 unreleased).

**한국 결제사**
- KakaoPay와 Hecto Financial이 x402 Foundation 회원이다. [1차] LF 보도자료
- KCP가 AP2 발표 참여사다. [1차] Google Cloud 블로그
- 네이버페이와 토스가 ACP, AP2, UCP 중 어디에 참여했는지는 공식 자료로 확인하지 못했다.

---

## 7. 현황(2026-12): 쇼핑 에이전트 서비스 비교

"누가 제일 잘하나"는 판정하지 않는다. 공식 수치, 출시 범위, 국가만 나란히 놓는다.

### Amazon
- **Rufus → Alexa for Shopping**: 2026-05-13 Rufus와 Alexa+를 합쳐 이름을 바꿨다. Amazon 앱·웹·Echo Show에서 쓸 수 있고, 로그인한 고객이면 무료다(Prime이나 Echo가 없어도 된다). [1차] https://www.aboutamazon.com/news/retail/alexa-for-shopping-ai-assistant
- **국가**: 2026-11-13 업데이트 기준 정식 13개국(미국, 영국, 독일, 프랑스, 이탈리아, 스페인, 캐나다, 일본, 인도, 브라질, 멕시코, 오스트리아, 호주), 베타 2개국(UAE, 터키). 한국은 없다. [1차] 같은 글
- **기능** [1차] 같은 글 · https://www.aboutamazon.com/news/retail/how-to-use-amazon-shopping-ai-assistant
  - **Buy for Me**: Amazon에서 팔지 않는 상품을 다른 브랜드 사이트에서 대신 구매한다. 고객의 Amazon 기본 주소와 카드를 쓴다.
  - Shop Direct: 다른 쇼핑몰 상품을 함께 보여 준다.
  - Auto Buy: 목표 가격에 도달하면 자동으로 산다.
  - Scheduled Actions: 정기·예약 구매.
  - 가격 이력: 최대 1년.
  - Buy for Me 대상 상품은 출시 때 6만 5천 개에서 50만 개 이상으로 늘었다고 Amazon이 밝혔다(발표 날짜 미상). [1차, 검색 요약] aboutamazon how-to 글
- **공식 수치(IR·공식 발표만)**
  - Rufus는 2025년에 3억 명 이상의 고객을 도왔다. [1차] aboutamazon(위)
  - 2026년 3분기 실적 보도자료(2026-10-29): Alexa for Shopping 지난 12개월 사용 고객 4억 명 이상, 상호작용 전년 대비 570% 증가, 신규 기능 100개 이상. [1차] SEC 8-K Ex.99.1(위)
  - 실적 발표 콜 발언으로 보도된 것:
    - "Alexa for Shopping을 쓰는 미국 고객은 주문당 50% 더 쓴다"
    - "수평형(타사) 에이전트와도 협력하겠지만 Alexa for Shopping이 Amazon 쇼핑의 주 에이전트가 될 것"
    - 근거는 [보조] 실적 콜 녹취 요약(https://finance.yahoo.com/quote/AMZN/earnings/AMZN-Q3-2026-earnings_call-720308.html)이고 원문 녹취는 확인하지 못했다.
  - 매출 기여 금액(달러)은 2026년 공식 자료에서 찾지 못했다.
- **프로토콜 입장**
  - 2026-04-24 UCP Tech Council에 합류했다. [1차 보도자료 배포본] seekingalpha PR(위). ucp.dev에도 공동 개발사로 올라 있다.
  - ACP 참여 근거는 찾지 못했다.
  - Alexa for Shopping 공식 글에는 외부 에이전트 프로토콜 언급이 없다.
- **외부 에이전트 차단**
  - robots.txt로 Claude, Perplexity, Google Project Mariner(2025-07~08), ChatGPT-User와 OAI-SearchBot(2025-11)을 차단했고, 2026-09 기준 약 100개 user-agent를 차단하고 있다. [보조] https://www.modernretail.co/technology/amazon-quietly-blocks-more-of-openais-chatgpt-web-crawlers-from-accessing-its-site/ · https://fourweekmba.com/ai-amazon-now-bars-99-crawlers-and-ai-agents-up-from-3-in-2024/
  - **Amazon v. Perplexity(Comet)**:
    - 2026-03-10 1심 가처분 인용 [보조] https://www.cnbc.com/2026/03/10/amazon-wins-court-order-to-block-perplexitys-ai-shopping-agent.html
    - 2026-08-04 항소심이 가처분 취소
    - 2026-11-30 1심이 iOS 관련 CFAA 청구만 유지(위 변화 목록 참고)
    - 아직 책임 판단은 나오지 않았고 재판 날짜도 없다.

### OpenAI (ChatGPT)
- 2025-09-29 Instant Checkout을 출시했다(ACP 기반, 미국, 단일 상품). Etsy가 즉시 참여했고 Shopify는 "곧 참여"로 발표됐다. [1차] Stripe·OpenAI(위)
- **2026-03-24 축소**: 쇼핑을 상품 탐색 중심으로 개편했다. OpenAI는 "Instant Checkout 초기 버전은 충분한 유연성을 주지 못했다"고 밝혔고, 판매자가 자기 체크아웃을 쓰게 했다. OpenAI 대변인은 "Instant Checkout은 Apps로 이동한다"고 했다. [보조] https://www.cnbc.com/2026/03/24/openai-revamps-shopping-experience-in-chatgpt-after-instant-checkout.html (OpenAI 원문 공지는 찾지 못함)
  - Walmart는 같은 날 ChatGPT 앱(계정 연동, 멤버십, Walmart 결제)을 출시했다.
  - Target, Sephora, Nordstrom이 새 탐색 경험을 지원한다.
  - Instacart와 Target은 전용 앱을 냈다.
  - Shopify 판매자는 앱 내 브라우저로 결제한다.
  - 근거는 모두 [보조] CNBC(위).
- Forrester가 "2026-02 기준 실제 가동 중인 Shopify 판매자는 약 30곳"이라고 집계했다는 보도가 있다. [보조] 검색 요약, Forrester 원문은 확인하지 못함

### Google (AI Mode / Gemini)
- 2026-01-11 UCP 기반 체크아웃을 예고했다(미국, Google Pay, PayPal은 추후). Business Agent와 Direct Offers도 함께 발표했다. [1차] blog.google(2026-01-11)
- 첫 가동 판매자는 Etsy와 Wayfair이고 Shopify, Target, Walmart는 "곧"으로 발표됐다. [1차, 검색 요약] blog.google 2026년 게시물
- 2026-05-20 Universal Cart(여러 판매자에 걸친 장바구니), YouTube 광고 즉시 구매, Affirm·Klarna BNPL을 발표했고 호텔·음식 배달 확장을 예고했다. 캐나다·호주 다음에 영국으로 간다고 밝혔다. [1차] https://blog.google/products-and-platforms/products/shopping/shopping-updates-google-marketing-live/
- 2026-11-04 캐나다에 출시했다. 판매자가 Merchant Center에서 직접 켜는 기능은 "내년"부터다. [1차] blog.google 캐나다(위)
- Merchant Center의 UCP integration hub는 미국에서 점진적으로 배포 중이고 호주·캐나다는 내년이다. [1차] https://support.google.com/merchants/answer/16992327
- 2026-09에 "수십만 브랜드가 체크아웃 가능"이라고 했다는 보도가 있다. [보조] 원문은 확인하지 못함

### Perplexity
- 2025-11-25 PayPal과 함께 "Instant Buy"를 시작했다(미국, PayPal 판매자, 판매자가 merchant of record). [1차] PayPal 뉴스룸(위)
- Comet 브라우저 에이전트는 Amazon 소송 진행 중이고 iOS 에이전트 기능은 일시 중단됐다. [보조] eWeek(위)
- 2026년 이용 수치는 공식 자료에서 찾지 못했다.

### Microsoft (Copilot)
- 2026-01-08 NRF에서 Copilot Checkout을 발표했다(미국, Copilot.com). 파트너는 PayPal, Shopify, Stripe이고 판매자가 merchant of record다. Shopify 판매자는 옵트아웃 기간 뒤 자동으로 등록되고, PayPal·Stripe 판매자는 신청해야 한다. [보조] https://www.geekwire.com/2026/microsoft-launches-copilot-checkout-joining-the-ai-shopping-race-against-amazon-google-and-openai/
- ACP 기반이다. [1차] Stripe 뉴스룸 https://stripe.com/us/newsroom/news/microsoft-copilot-and-stripe
- Microsoft 광고·판매자 자료에는 UCP 지원 예정 문구가 있다. [1차, 검색 요약] https://about.ads.microsoft.com/en/solutions/technology/agentic-commerce
- 2026-04 UCP Tech Council에 합류했다.
- 출시 이후 국가 확대와 수치는 확인하지 못했다.

### 서비스 비교표

| | Amazon (Alexa for Shopping) | OpenAI (ChatGPT) | Google (AI Mode·Gemini) | Perplexity | Microsoft (Copilot) |
|---|---|---|---|---|---|
| 대화형 결제 출시 | Rufus 2024 → 2026-05-13 통합 | 2025-09-29 Instant Checkout → 2026-03-24 축소, Apps로 이동 | UCP 체크아웃 2026-01 예고 → 순차 출시 | 2025-11-25 Instant Buy(PayPal) | 2026-01-08 Copilot Checkout |
| 결제 위치 | Amazon 내부 + Buy for Me(타사 사이트를 Amazon이 대신 결제) | 탐색 후 판매자 사이트·앱(Walmart 등은 앱 안에서 결제) | Google 화면 안에서 결제(Google Pay), 판매자는 seller of record | 채팅 안에서 결제(PayPal) | 채팅 안에서 결제(PayPal·Stripe·Shopify) |
| 기반 프로토콜 | 자체. UCP Tech Council 위원 | ACP | UCP(+AP2) | PayPal 자체 연동(공개 프로토콜 명시 없음) | ACP(+UCP 지원 예정 문구) |
| 국가 | 정식 13개국 + 베타 2개국 | 미국(Instant Checkout 기준) | 미국, 캐나다(2026-11). 호주·영국 예정 | 미국 | 미국 |
| 공식 수치 | 12개월 사용자 4억 명 이상, 상호작용 +570%(2026-10-29 IR). Rufus 2025년 3억 명 이상 | 공식 수치 없음(Shopify 약 30곳은 보조 출처) | 공식 수치 없음 | 공식 수치 없음 | 공식 수치 없음 |
| 외부 에이전트 정책 | robots.txt로 약 100개 에이전트 차단, Perplexity 소송 | 해당 없음 | 해당 없음 | Amazon에 피소 | 해당 없음 |

---

## 8. 공통 기술 쟁점(공식 자료 근거만)

- **결제 위임 증명**
  - AP2는 문제를 세 가지로 정의한다: Authorization(사용자가 특정 구매 권한을 줬다는 증명), Authenticity(요청이 사용자의 진짜 의도를 반영한다는 확인), Accountability(사기·오류 거래의 책임 결정). 이 셋을 서명된 mandate 체인으로 해결하려 한다. [1차] Google Cloud AP2 블로그
  - Mastercard의 Verifiable Intent도 "무엇을 승인했는지"를 암호학적 기록으로 남긴다. [1차] mastercard.com VI 글
  - ACP는 범위가 제한된 토큰(SPT)과 OAuth 위임으로 처리한다. [1차] Stripe
- **에이전트 신원 확인**
  - 세 진영이 HTTP Message Signatures(RFC 9421)와 Web Bot Auth로 수렴하고 있다: Visa TAP, Mastercard Agent Pay, Amex(Cloudflare 보도자료), UCP 명세(RFC 9421과 `Signature-Agent`). [1차]
  - Visa는 TAP와 Agentic Directory 등록으로 CAPTCHA 같은 봇 차단을 대체할 수 있다고 밝혔다. [1차] Visa BILL 보도자료
- **책임 소재(분쟁·환불)**
  - ACP, UCP, Copilot, Google 모두 "판매자가 merchant(seller) of record"라고 명시한다. [1차] 각 문서
  - ACP와 UCP 명세에는 환불·주문 웹훅이 있다.
  - 카드 네트워크의 차지백 규칙을 에이전트 거래용으로 바꿨다는 공식 문서는 찾지 못했다.
  - Amazon v. Perplexity 항소심은 "사용자가 지시한 에이전트 접근"의 법적 주체 문제를 다뤘다. [보조]
- **프롬프트 인젝션·사기**
  - Mastercard는 "토큰은 사기를 없애지 못한다"고 명시했다. [1차]
  - 프로토콜 명세 차원의 프롬프트 인젝션 대응(예: mandate가 인젝션된 지시를 막는 방식)을 다룬 공식 문서는 이번 조사에서 확인하지 못했다.

---

## 9. 확인 못 한 것 / 출처끼리 엇갈리는 것

1. **AP2 mandate 명칭**: 2025-09 발표는 Intent·Cart(+결제 연결), 현재 ap2-protocol.org는 Checkout·Payment Mandate(Open/Closed 단계)다. v0.2에서 바뀐 것으로 보이지만 변경 시점의 1차 근거(CHANGELOG)는 읽지 못했다.
2. **AP2 결제수단**: 발표 블로그는 카드, 실시간 계좌이체, 스테이블코인을 "지원"한다고 썼다. 현재 사이트는 초기에는 카드 중심이고 나머지는 "로드맵"이라고 쓴다.
3. **ACP의 Meta 역할**: MAINTAINERS.md와 Stripe 문서는 Meta를 포함한다. Stripe 뉴스룸(2025-09)과 README는 OpenAI·Stripe만 적는다. Meta가 언제 합류했는지는 확인하지 못했다.
4. **ChatGPT Instant Checkout 상태**: CNBC는 "축소, Apps로 이동"이라고 보도했다. 보조 출처에는 "OpenAI 도움말에는 아직 일부 상품에 Instant Checkout이 표시될 수 있다고 나온다"는 말이 있다. OpenAI 1차 공지는 찾지 못했다.
5. **UCP 최신 버전**: 명세 예시는 `2026-08-25`, 출시 때는 `2026-01-11`. GitHub Releases는 비어 있어서 정식 릴리스 목록은 확인하지 못했다.
6. **UCP 공동 개발사**: Google 발표(2026-01)는 Walmart를 공동 개발사로 적지만, Tech Council 창립 위원 목록(Google, Shopify, Etsy, Target, Wayfair)에는 Walmart가 없다.
7. **UCP와 ACP의 공식 호환 발표**: 없다. Stripe 겸업과 Visa ICC 동시 지원만 확인된다.
8. **Mastercard 세부 일정**(유럽 활성화 06-02, Agent Connect 09-09, KYA 10-01, Shop Pay 통합): 보조 출처만 있다. mastercard.com 보도자료 본문은 403으로 읽지 못했다.
9. **TAP 발표일**: Visa IR은 2025-10-14, 지역 뉴스룸은 10-17. Cloudflare 날짜도 10-14와 10-24로 보도가 엇갈린다.
10. **Amazon 실적 콜 발언**(주문당 +50%, 주 에이전트 발언)은 녹취 요약으로만 확인했다. 상호작용 증가율도 보조 요약 한 곳은 50%라고 적었다(IR 보도자료는 570%).
11. **한국**: 네이버페이와 토스의 프로토콜 참여, 국내 규제(전자금융거래법 등) 대응은 확인하지 못했다. 카카오페이(x402), Hecto Financial(x402), KCP(AP2)만 1차로 확인했다.
12. **규제**: EU·미국 규제 기관의 에이전틱 결제 전용 규정은 이번 조사에서 1차 자료를 찾지 못했다. 법적 쟁점은 Amazon v. Perplexity 소송이 대표 사례다.
13. **Google "수십만 브랜드" 체크아웃 수치**와 **Perplexity가 2026년 가장 활발한 에이전틱 체크아웃이라는 주장**: 보조 출처뿐이고 검증하지 못했다.
