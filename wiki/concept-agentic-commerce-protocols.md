---
title: 에이전틱 커머스 프로토콜 — AI 쇼핑의 표준 지도
type: concept
tags: [agentic-commerce, ai-agent, payments, acp, ap2, ucp, x402, mcp, a2a]
sources: [agentic-commerce/]
external:
  - https://www.agenticcommerce.dev/
  - https://ap2-protocol.org/
  - https://ucp.dev/
  - https://investor.visa.com/news/news-details/2026/Visa-Opens-the-Door-to-AI-Driven-Shopping-for-Businesses-Worldwide/default.aspx
  - https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html
  - https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications
  - https://www.sec.gov/Archives/edgar/data/1018724/000101872426000038/amzn-20260930xex991.htm
  - https://www.aboutamazon.com/news/retail/alexa-for-shopping-ai-assistant
created: 2026-12-05
updated: 2026-12-05
---

# 에이전틱 커머스 프로토콜 — AI 쇼핑의 표준 지도

## 정의

에이전틱 커머스(agentic commerce)는 AI 에이전트가 사람 대신 상품을 찾고 결제까지 진행하는 쇼핑 방식입니다. 사람이 화면을 보고 누르던 일을 에이전트가 대신하려면, 사람이 암묵적으로 해 오던 세 가지를 기계가 읽을 수 있는 규약으로 바꿔야 합니다.

| 필요한 것 | 사람이 쇼핑할 때 | 에이전트가 쇼핑할 때 필요한 규약 |
|---|---|---|
| 판매자와의 대화 | 상품 페이지를 읽고 장바구니·배송지를 고름 | 카탈로그·체크아웃 세션을 API로 주고받는 규약 (ACP·UCP) |
| 결제 위임 증명 | 본인이 카드를 직접 입력하고 승인 | "사용자가 이 구매를 허락했다"를 증명하는 토큰·서명 기록 (SPT·AP2 Mandate·Verifiable Intent) |
| 에이전트 신원 | 브라우저 앞의 사람이 곧 구매자 | 요청을 보낸 에이전트가 누구인지, 탐색 중인지 구매 중인지 밝히는 서명 (Visa TAP·Web Bot Auth) |

> 핵심 한 줄: 에이전틱 커머스 표준 경쟁은 "누가 판매자와 대화하고, 누가 위임을 증명하고, 누가 에이전트 신원을 보증하느냐"를 나눠 갖는 싸움입니다.

이 페이지의 사실은 `raw/agentic-commerce/research-notes-2026-12.md`(조사 기준일 2026-12-05)에 근거합니다. 원본 노트는 공식 사이트·명세 저장소·IR을 [1차], 언론·블로그를 [보조]로 구분하며, 이 페이지에서도 [보조]로만 확인된 사실은 "보도 기준"으로 표시합니다.

## 계층 지도

![에이전틱 커머스 프로토콜 계층 지도](assets/diagrams/concept-agentic-commerce-protocols-layers.svg){ loading=lazy }

| 계층 | 맡는 일 | 프로토콜·규격 |
|---|---|---|
| ① 쇼핑·체크아웃 | 탐색·장바구니·체크아웃·주문 이후를 판매자와 주고받음 | ACP, UCP |
| ② 결제 위임 | 사용자의 결제 승인을 증명 가능한 형태로 넘김 | AP2, x402, MPP |
| ③ 신원·토큰 | 에이전트 신원 확인, 카드번호 대신 범위 제한 토큰 | Visa TAP·Intelligent Commerce Connect(ICC), Mastercard Agent Pay |
| ④ 기반 | 에이전트 전송, HTTP 요청 서명 | MCP·A2A, HTTP Message Signatures(RFC 9421)·Web Bot Auth |

### 계층별 자세히

**① 쇼핑·체크아웃** — ACP는 체크아웃과 위임 결제에서 출발해 2026-04-17 버전에서 카트·피드·주문까지 넓혔습니다. UCP는 처음부터 탐색부터 주문 이후까지 전 과정을 다루고, 결제는 payment handler와 AP2로 넘깁니다.

**② 결제 위임** — AP2는 사용자가 서명한 Mandate 체인으로 "무엇을 승인했는지"를 남깁니다. x402는 HTTP 402 응답에 서명된 결제 페이로드로 답하는 HTTP 레벨 결제이고, MPP는 에이전트와 서비스 사이의 자율 결제 표준입니다.

**③ 신원·토큰** — Visa TAP는 HTTP Message Signature로 에이전트를 식별하고, ICC는 TAP·MPP·ACP·UCP를 한 통합으로 받는 가맹점 진입로입니다. Mastercard Agent Pay는 한도·업종·기간으로 제한되는 Agentic token과 Verifiable Intent를 제공합니다.

**④ 기반** — ACP·UCP 엔드포인트는 MCP로도 공개할 수 있고, AP2는 A2A·MCP의 확장으로 쓰입니다. 에이전트 신원은 Visa TAP, Mastercard Agent Pay, UCP 명세가 모두 RFC 9421과 Web Bot Auth로 수렴하고 있습니다.

그림 아래 문구처럼 UCP는 AP2 Mandates를 확장으로 내장하지만, ACP와 UCP의 공식 호환 발표는 없습니다. 두 진영을 잇는 실무 고리는 Stripe가 양쪽에 모두 참여한다는 점과 Visa ICC가 둘을 동시에 받는다는 점뿐입니다.

## 프로토콜별 카드

| 프로토콜 | 주도·참여 | 최신 버전·날짜 | 구성 요소 | 라이선스·거버넌스 |
|---|---|---|---|---|
| **ACP** (Agentic Commerce Protocol) | OpenAI·Stripe 창립, 리드 메인테이너 OpenAI·Stripe·Meta. 첫 구현 ChatGPT, 첫 PSP Stripe | 날짜형 버전. 최신 안정판 2026-04-17 (Cart, feed, orders, authentication, and MCP). 발표 2025-09-29 | Agentic checkout, Cart and feed, Delegate payment(SPT), Delegate authentication(OAuth 2.0), Orders and webhooks | Apache 2.0, CLA 필요, SEP 절차. "성숙하면 중립 재단 관리" 경로 언급 |
| **UCP** (Universal Commerce Protocol) | Google·Shopify·Etsy·Wayfair·Target·Walmart 공동 개발(2026-01-11 NRF 발표). ucp.dev 공동 개발사에 Amazon·Microsoft·Meta 포함 | 날짜형 버전. 출시 `2026-01-11`, 현재 명세 예시 `2026-08-25`(정식 릴리스 여부 미확인) | `/.well-known/ucp` 매니페스트, checkout·cart·order 능력, identity linking(OAuth 2.0), payment handler, AP2 Mandates 확장, 능력 협상 | Apache 2.0. UCP Tech Council 10곳(2026-04-24 확대). 외부 재단 이관 근거 없음 |
| **AP2** (Agent Payments Protocol) | Google 주도, 발표 당시 60곳 이상(Mastercard, PayPal, Adyen, Coinbase, KCP 등) | v0.2, 2026-04-28. 발표 2025-09-16(블로그 게시 2025-09-17) | Checkout Mandate·Payment Mandate(Open/Closed 단계), Human Not Present 자율 결제, Verifiable Intent | Apache-2.0. 2026-04-28 FIDO Alliance에 기증, FIDO 작업반에서 표준화 |
| **x402** | Coinbase가 기여 | 2026-07-14 x402 Foundation 정식 출범 | HTTP 402 응답 → 서명된 결제 페이로드. V2 헤더 이동은 보도 기준 | Linux Foundation 산하 중립 거버넌스. Premier 회원 Google·Visa·Mastercard·Stripe 등 |
| **MPP** (Machine Payments Protocol) | Stripe + Tempo. Visa가 카드 결제 확장, Lightspark가 Lightning 연결 | 2026-03-18 오픈소스 공개 | 에이전트↔서비스 자율 결제, 결제 레일 비종속 | 오픈소스 (거버넌스 기구 소속은 노트에 없음) |
| **Visa TAP · ICC** | Visa, TAP는 Cloudflare 공동 개발 | TAP 2025-10-14(Visa IR 기준), ICC 2026-04-08 | TAP: HTTP Message Signature 기반, 탐색/구매 태그. ICC: 결제 개시·토큰화·지출 통제·인증 | "개방형 프레임워크"(Visa 표현), 표준 기구 소속 미확인 |
| **Mastercard Agent Pay** | Mastercard. Verifiable Intent는 Google과 공동 개발 | Agent Pay for Machines 2026-06 출시. Agent Pay 출시 2025-04는 보도 기준 | Agentic token(한도·업종·기간, 소비자 취소 가능), Verifiable Intent, Web Bot Auth 인증 | 등록된 에이전트만 토큰 발급. Verifiable Intent 명세는 오픈소스, FIDO 기증 |

## 결제 위임 흐름

![에이전트 결제 위임 흐름](assets/diagrams/concept-agentic-commerce-protocols-payment-flow.svg){ loading=lazy }

### 단계별 자세히

**1) 사용자 의도** — 사용자가 대화 중 상품을 고르거나, AP2 방식이라면 가격 한도·시점 같은 조건을 담은 Intent를 승인합니다.

**2) 에이전트가 판매자 조회** — ACP에서는 판매자가 AI 플랫폼에 상품 피드를 제공합니다. UCP에서는 에이전트가 판매자의 `/.well-known/ucp` 매니페스트를 읽고 양쪽 능력의 교집합과 최고 공통 버전을 협상합니다.

**3) 판매자 체크아웃 세션** — 에이전트가 판매자 Checkout API로 세션을 만들고 수량·배송지·배송 옵션·할인을 갱신합니다. 2~3 구간에서 에이전트는 HTTP Message Signatures로 신원을 밝히며, Visa TAP는 Signature-Input 헤더의 태그로 "탐색 중"과 "구매 중"을 구분합니다.

**4) 위임 증명 발급** — 여기서 진영이 갈립니다.

| 방식 | 무엇을 넘기나 | 범위 제한 |
|---|---|---|
| ACP · Shared Payment Token(SPT) | PSP(Stripe)가 발급한 토큰. ChatGPT 같은 앱은 카드 정보를 보지 않음 | 특정 판매자와 장바구니 총액으로 제한 |
| AP2 · Mandate | 사용자가 서명한 Checkout Mandate(판매자와 공유)와 Payment Mandate(자격증명 제공자·네트워크·판매자 PSP와 공유) | Open 단계(제약 조건) → Closed 단계(확정 승인) |

**5) 결제 네트워크·PSP 승인** — 토큰이나 Mandate로 결제를 승인합니다. 카드 네트워크 쪽에서는 Mastercard Agentic token처럼 카드번호 대신 범위가 제한된 토큰을 씁니다.

**6) 판매자 = merchant of record** — 판매자가 주문을 확정하고, 배송·배달·환불 같은 이후 이벤트는 웹훅으로 전달됩니다.

AP2의 사람 없는 결제(Human Not Present)는 2025-09 발표 당시 명칭으로 설명하면(현재 문서는 Checkout·Payment Mandate의 Open→Closed 단계로 부름), 1단계에서 상세 조건이 담긴 Intent에 미리 서명해 두고, 조건이 충족되면 에이전트가 Cart Mandate를 만들어 결제하는 흐름입니다. 의도·장바구니·결제를 잇는 이 체인이 "부인 방지 감사 기록"이 됩니다.

## 공통 쟁점

| 쟁점 | 공식 자료가 말하는 것 | 비어 있는 부분 |
|---|---|---|
| merchant of record·분쟁 책임 | ACP·UCP·Copilot·Google 모두 "판매자가 merchant(seller) of record"라고 명시. ACP·UCP 명세에 환불·주문 웹훅 있음 | 카드 네트워크 차지백 규칙을 에이전트 거래용으로 바꾼 공식 문서는 찾지 못함 |
| 위임 증명 | AP2는 Authorization·Authenticity·Accountability 세 문제를 서명된 Mandate 체인으로 해결. Mastercard Verifiable Intent도 승인 내용을 암호학적 기록으로 남김. ACP는 범위 제한 토큰과 OAuth 위임 | AP2 Mandate 명칭이 언제 바뀌었는지 1차 근거 없음 |
| 봇 신원 | Visa TAP, Mastercard Agent Pay, Amex, UCP 명세가 RFC 9421·Web Bot Auth로 수렴. Visa는 TAP 등록으로 CAPTCHA 같은 봇 차단을 대체할 수 있다고 밝힘 | 표준 기구 차원의 단일 등록부는 노트에 없음 |
| 프롬프트 인젝션·사기 | Mastercard: "토큰은 자격증명 노출을 줄일 뿐 사기를 없애지는 못한다" | 프로토콜 명세 차원의 프롬프트 인젝션 대응(Mandate가 인젝션된 지시를 막는 방식)을 다룬 공식 문서는 이번 조사에서 확인하지 못함 |

마지막 행이 이 분야의 가장 큰 공백입니다. Mandate와 토큰은 "사용자가 승인한 범위"를 증명할 뿐이라서, 에이전트가 조작된 지시를 받아 그 범위 안에서 잘못 고르는 경우에 대한 명세는 공식 자료에서 보이지 않습니다.

## 현황 (2026-12 기준)

### 플랫폼별 비교

| 플랫폼 | 쓰는 프로토콜 | 대리 구매 범위 | 서비스 국가 | 공식 수치 | 근거 날짜 |
|---|---|---|---|---|---|
| **Amazon** (Alexa for Shopping) | 자체. UCP Tech Council 위원, ACP 참여 근거 없음 | Amazon 내부 + Buy for Me(타사 사이트 상품을 Amazon이 대신 구매) | 정식 13개국 + 베타 2개국(한국 없음) | 지난 12개월 사용 고객 4억 명 이상, 상호작용 전년 대비 570% 증가 | 2026-10-29 IR, 2026-11-13 국가 갱신 |
| **OpenAI** (ChatGPT) | ACP | 2026-03 개편 이후 탐색 중심, 판매자 사이트·앱에서 결제(보도 기준) | 미국(Instant Checkout 기준) | 공식 수치 없음 | 2025-09-29 출시, 2026-03-24 축소(보도 기준) |
| **Google** (AI Mode·Gemini) | UCP(+AP2) | Google 화면 안에서 결제(Google Pay), 판매자가 seller of record | 미국, 캐나다 (호주·영국 예정) | 공식 수치 없음 | 2026-01-11 예고, 2026-11-04 캐나다 출시 |
| **Microsoft** (Copilot Checkout) | ACP(+UCP 지원 예정 문구) | 채팅 안에서 결제(PayPal·Stripe·Shopify), 판매자가 merchant of record(보도 기준) | 미국(보도 기준) | 공식 수치 없음 | 2026-01-08 발표(보도 기준) |
| **Perplexity** | PayPal 자체 연동(공개 프로토콜 명시 없음) | 채팅 안에서 결제(Instant Buy), 판매자가 merchant of record | 미국 | 공식 수치 없음 | 2025-11-25 출시 |

공식 이용 수치를 낸 곳은 Amazon뿐이고, 그 규모(12개월 4억 명 이상)가 비교 대상 중 가장 큽니다. "아마존이 제일 잘한다"는 평가가 나오는 근거는 이 수치와 13개국이라는 서비스 범위입니다. 다만 나머지 네 곳은 수치를 공개하지 않았을 뿐이므로, 같은 기준으로 순위를 매길 수는 없습니다.

### Amazon — 자사몰 중심의 폐쇄 전략

| 항목 | 내용 | 출처 등급 |
|---|---|---|
| 개편 | 2026-05-13 Rufus와 Alexa+를 합쳐 Alexa for Shopping으로 개편. Amazon 앱·웹·Echo Show, 로그인 고객 무료(Prime·Echo 불필요) | [1차] aboutamazon |
| 국가 | 2026-11-13 기준 정식 13개국(미국, 영국, 독일, 프랑스, 이탈리아, 스페인, 캐나다, 일본, 인도, 브라질, 멕시코, 오스트리아, 호주), 베타 UAE·터키. 한국 없음 | [1차] aboutamazon |
| Buy for Me | Amazon에서 팔지 않는 상품을 다른 브랜드 사이트에서 대신 구매. 고객의 Amazon 기본 주소와 카드 사용. 대상 상품 6만 5천 개 → 50만 개 이상(발표 날짜 미상) | [1차] aboutamazon |
| Auto Buy 등 | Auto Buy(목표 가격 도달 시 자동 구매), Scheduled Actions(정기·예약 구매), Shop Direct, 가격 이력 최대 1년 | [1차] aboutamazon |
| 공식 수치 | Rufus 2025년 3억 명 이상. 2026년 3분기 실적(2026-10-29): 지난 12개월 사용 고객 4억 명 이상, 상호작용 전년 대비 570% 증가, 신규 기능 100개 이상 | [1차] SEC 8-K Ex.99.1 |
| 실적 콜 발언 | "미국 고객은 주문당 50% 더 쓴다", "Alexa for Shopping이 Amazon 쇼핑의 주 에이전트가 될 것" — 녹취 요약 보도 기준, 원문 미확인 | [보조] |
| 프로토콜 | 2026-04-24 UCP Tech Council 합류, ucp.dev 공동 개발사. Alexa for Shopping 공식 글에는 외부 에이전트 프로토콜 언급 없음 | [1차] |
| 외부 에이전트 차단 | robots.txt로 Claude·Perplexity·Project Mariner(2025-07~08), ChatGPT-User·OAI-SearchBot(2025-11) 차단, 2026-09 기준 약 100개 user-agent 차단 — 보도 기준 | [보조] |

Amazon v. Perplexity(Comet 브라우저 에이전트) 소송 경과는 전부 보도 기준입니다.

| 날짜 | 경과 (보도 기준) |
|---|---|
| 2026-03-10 | 1심 가처분 인용 |
| 2026-08-04 | 제9순회항소법원이 가처분 취소. 사용자가 지시한 접근은 사용자의 접근으로 판단 |
| 2026-09-10 | 전원합의체 재심리 기각 |
| 2026-11-30 | 1심이 CFAA 청구를 Comet iOS 앱 부분만 유지, 데스크톱 청구 기각. Perplexity는 iOS 에이전트 기능 일시 중단 |

책임 판단과 재판 날짜는 아직 없습니다. 정리하면 Amazon은 자사몰 안에서 자기 에이전트를 키우고(4억 명 이상), Buy for Me로 타사 사이트까지 자기 에이전트가 대신 사러 나가면서, 외부 에이전트가 자기 사이트에 들어오는 것은 robots.txt와 소송으로 막는 폐쇄 전략을 씁니다. 동시에 UCP Tech Council에는 들어가 있어 개방 표준 테이블에도 자리를 확보해 두었습니다.

### 다른 플랫폼 요점

| 플랫폼 | 요점 |
|---|---|
| OpenAI | 2025-09-29 ACP 기반 Instant Checkout 출시(미국, 단일 상품, Etsy 즉시 참여). 2026-03-24 쇼핑을 탐색 중심으로 개편하고 판매자 자체 체크아웃으로 전환, 대변인은 "Instant Checkout은 Apps로 이동"이라고 밝혔다는 보도(CNBC). OpenAI 원문 공지는 찾지 못함. Walmart는 같은 날 ChatGPT 앱 출시(보도 기준) |
| Google | 2026-05-20 Universal Cart(여러 판매자 장바구니), Affirm·Klarna BNPL 발표. Merchant Center UCP integration hub는 미국 점진 배포, 호주·캐나다는 내년 |
| Microsoft | Copilot Checkout은 ACP 기반([1차] Stripe). 파트너·옵트아웃 방식은 보도 기준(GeekWire). 2026-04 UCP Tech Council 합류 |
| Perplexity | PayPal Instant Buy([1차] PayPal). Comet은 Amazon 소송 중. 2026년 이용 수치는 공식 자료 없음 |

### 한국

| 회사 | 참여 | 근거 |
|---|---|---|
| KCP | AP2 발표 참여사 | [1차] Google Cloud 블로그 |
| KakaoPay | x402 Foundation General 회원 | [1차] Linux Foundation 보도자료 |
| Hecto Financial | x402 Foundation General 회원 | [1차] Linux Foundation 보도자료 |
| 네이버페이·토스 | ACP·AP2·UCP 참여 여부 확인 안 됨 | 공식 자료 없음 |

Amazon Alexa for Shopping의 서비스 국가에도 한국은 없습니다. 국내 규제(전자금융거래법 등) 대응도 이번 조사에서 확인하지 못했습니다.

## 확인 못 한 것·엇갈리는 내용

| 항목 | 엇갈림·공백 |
|---|---|
| AP2 Mandate 명칭 | 2025-09 발표는 Intent·Cart, 현재 사이트는 Checkout·Payment Mandate. 변경 시점의 1차 근거 미확인 |
| AP2 결제수단 | 발표 블로그는 카드·실시간 계좌이체·스테이블코인 "지원", 현재 사이트는 카드 외 "로드맵" |
| ACP의 Meta 역할 | MAINTAINERS.md·Stripe 문서는 Meta 포함, 2025-09 뉴스룸·README는 OpenAI·Stripe만 표기 |
| ChatGPT Instant Checkout 상태 | CNBC는 "축소, Apps로 이동", 보조 출처는 일부 상품에 여전히 표시될 수 있다고 전함. OpenAI 1차 공지 없음 |
| UCP 최신 버전 | 명세 예시 `2026-08-25`, 출시 `2026-01-11`. GitHub Releases 비어 있음 |
| UCP 공동 개발사 | Google 발표는 Walmart 포함, Tech Council 창립 위원 목록에는 Walmart 없음 |
| UCP↔ACP 호환 | 공식 발표 없음. Stripe 겸업과 Visa ICC 동시 지원만 확인 |
| Mastercard 세부 일정 | 유럽 활성화·Agent Connect·Know Your Agent·Shop Pay 통합은 보조 출처만 |
| TAP 발표일 | Visa IR 2025-10-14, 지역 뉴스룸 10-17, Cloudflare 날짜도 보도마다 다름 |
| Amazon 실적 콜 발언 | 주문당 +50%·주 에이전트 발언은 녹취 요약뿐. 상호작용 증가율을 50%로 적은 보조 요약도 있음(IR은 570%) |
| 한국·규제 | 네이버페이·토스 참여, EU·미국 에이전틱 결제 전용 규정은 1차 자료 없음 |
| 미검증 수치 | Google "수십만 브랜드 체크아웃", "Perplexity가 가장 활발한 에이전틱 체크아웃" 주장은 보조 출처뿐 |

## 같은 인사이트 패턴 — "위임 경계는 부탁이 아니라 구조로 강제한다"

| 페이지 | 위임하는 쪽 → 받는 쪽 | 부탁으로 두면 생기는 일 | 구조로 강제하는 방법 |
|---|---|---|---|
| **에이전틱 커머스 (이 페이지)** | 사용자 → 쇼핑 에이전트 | 에이전트가 승인 범위를 넘어 결제해도 증명·반박할 근거가 없음 | 판매자·금액 범위 토큰(SPT), 서명된 Mandate 체인, Agentic token 한도 |
| [[concept-advisor-worker]] | Advisor → Worker | 긴 세션에서 검증자가 직접 고치기 시작 | 지시문 대신 도구 권한으로 역할 경계 강제 |
| [[concept-claude-hooks]] | 사람 → 코딩 에이전트 | 프롬프트 금지 규칙이 지켜지지 않음 | PreToolUse 훅으로 위험 명령 차단 |
| [[concept-multi-agent-pattern]] | 메인 에이전트 → 서브에이전트 | 세부 구현 노이즈가 메인 컨텍스트 오염 | 결과만 반환하는 컨텍스트 방화벽 |

→ 공통 원리: 위임받은 주체가 사람이 아니면 "알아서 범위 안에서 하겠지"라는 가정이 깨집니다. 결제든 코드 수정이든, 범위를 기계가 검증할 수 있는 형태(토큰·서명·권한·훅)로 고정해야 사고 뒤에 책임을 가릴 수 있습니다.

## 같은 인사이트 패턴 — "표준이 여럿이면 협상과 관용이 호환을 만든다"

| 페이지 | 경쟁·변화하는 규약 | 호환 장치 |
|---|---|---|
| **에이전틱 커머스 (이 페이지)** | ACP와 UCP 병립, 날짜형 버전 | UCP 능력 협상(교집합 + 최고 공통 버전, 부모 없는 확장 제외), Visa ICC의 다중 프로토콜 수용 |
| [[concept-api-backward-compatibility]] | 서버 응답 필드 추가 | Tolerant Reader — 모르는 필드는 무시 |
| [[concept-api-versioning]] | 호환 불가 변경 | 버전 분리는 마지막 카드 |
| [[concept-multi-agent-pattern]] | 모델별 지침 파일(CLAUDE.md 등) | 모델 불가지론 공용 표준 AGENTS.md |

## 빠른 진단 — 에이전트 쇼핑 연동을 검토할 때

| 질문 | 확인할 곳 |
|---|---|
| 우리 판매 채널은 어느 AI 플랫폼에 노출되나 | 위 플랫폼별 비교표의 "쓰는 프로토콜" 열 |
| ACP·UCP 둘 다 대응해야 하나 | 공식 호환 없음. 둘을 함께 받는 진입로(Visa ICC 등) 여부 확인 |
| 결제 위임 증명은 무엇으로 남나 | SPT(범위 제한 토큰) 또는 AP2 Mandate(서명 기록) |
| 분쟁·환불 책임은 누구인가 | 모든 공식 문서가 판매자 = merchant of record. 에이전트 거래용 차지백 규칙은 미확인 |
| 외부 에이전트를 막을지 받을지 | Amazon식 robots.txt 차단 vs Visa TAP 등록 에이전트 수용 |
| 한국에서 쓸 수 있나 | 2026-12 기준 주요 서비스 국가에 한국 없음. 국내 결제사는 KCP(AP2)·KakaoPay·Hecto Financial(x402)만 확인 |

## 원본 출처

- raw: `raw/agentic-commerce/research-notes-2026-12.md` (조사 노트, 기준일 2026-12-05)
- raw: `raw/agentic-commerce/README.md` (자료 구성·조사 기준)
- 공식: [ACP](https://www.agenticcommerce.dev/) · [ACP GitHub](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) · [Stripe ACP 문서](https://docs.stripe.com/agentic-commerce/protocols/acp)
- 공식: [AP2](https://ap2-protocol.org/) · [AP2 FIDO 기증 (Google)](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/)
- 공식: [UCP](https://ucp.dev/) · [UCP 명세 개요](https://ucp.dev/specification/overview/)
- 공식: [Visa Intelligent Commerce Connect](https://investor.visa.com/news/news-details/2026/Visa-Opens-the-Door-to-AI-Driven-Shopping-for-Businesses-Worldwide/default.aspx) · [Visa TAP](https://investor.visa.com/news/news-details/2025/Visa-Introduces-Trusted-Agent-Protocol-An-Ecosystem-Led-Framework-for-AI-Commerce/default.aspx)
- 공식: [Mastercard Verifiable Intent](https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html) · [Agentic tokenization](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay/insights/agentic-tokenization-explained.html)
- 공식: [x402 Foundation 출범 (Linux Foundation)](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications)
- 공식: [Amazon 2026년 3분기 실적 (SEC 8-K Ex.99.1)](https://www.sec.gov/Archives/edgar/data/1018724/000101872426000038/amzn-20260930xex991.htm) · [Alexa for Shopping](https://www.aboutamazon.com/news/retail/alexa-for-shopping-ai-assistant)

## 관련 페이지

- [[concept-advisor-worker]] — 위임 경계를 도구 권한으로 강제하는 같은 원리
- [[concept-claude-hooks]] — 부탁 대신 시스템 강제
- [[concept-multi-agent-pattern]] — 에이전트 간 위임과 모델 불가지론 표준(AGENTS.md)
- [[concept-api-backward-compatibility]] — 표준 병립 시 관용적 읽기로 호환 유지
- [[concept-api-versioning]] — 호환 불가 변경을 다루는 마지막 카드
- [[concept-harness-engineering]] — 에이전트를 구조로 통제한다는 상위 원칙
