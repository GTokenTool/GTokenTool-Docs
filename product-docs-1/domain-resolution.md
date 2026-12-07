---
description: GoDaddy에서 도메인을 구매하고 CNAME으로 GTokenTool에 연결합니다.
icon: globe
---

# 도메인 해석 튜토리얼

## GoDaddy에서 도메인 구매

### 1. GoDaddy 열고 계정 만들기

[GoDaddy로 이동](https://kr.godaddy.com/)

![GoDaddy 한국어 홈페이지와 도메인 검색](.gitbook/assets/domain-godaddy-home-ko.png)

GoDaddy 홈페이지（대한민국 - 한국어）. 탐색: 도메인, 웹사이트, 이메일, 호스팅. 검색 자리표시자: “원하는 도메인을 입력하세요.” 버튼: **도메인 검색**. 우측 상단 **로그인**.

### 2. 홈페이지 바닥글 확인（언어·법률 링크）

현재 공개 홈페이지 바닥글은 언어/통화 선택과 법률 링크입니다. **공개 바닥글（및 비로그인 장바구니）에는 결제 수단 로고가 없습니다.** 더 이상 없는 결제 아이콘을 찾지 마세요.

![GoDaddy 홈페이지 바닥글（한국어）](.gitbook/assets/domain-godaddy-footer-ko.png)

홈페이지 바닥글（한국어）: “대한민국 - 한국어”, USD $, 법적사항, 개인정보 취급방침, 쿠키, “내 개인 정보를 판매하지 마십시오.” 결제 수단 로고 없음.

### 3. 원하는 도메인 검색

검색창에 원하는 이름을 입력합니다. 아래 예시는 튜토리얼용 더미 이름입니다.

![GoDaddy 도메인 검색 결과（한국어）](.gitbook/assets/domain-godaddy-search-ko.png)

도메인 이름 검색（한국어）. 탭: 결과, 기록, 즐겨찾기, 프리미엄 도메인. “훌륭한 이름”, **카트에 추가**. 화면 가격은 GoDaddy 현행 요금을 따릅니다.

### 4. 장바구니 열기

도메인을 선택한 뒤 장바구니를 엽니다. 공개 장바구니는 로그인 없이 볼 수 있습니다. **결제 직전에서 멈추세요.**

![GoDaddy 장바구니（영어 UI）](.gitbook/assets/domain-godaddy-cart-en.png)

공개 장바구니 스크린샷은 영어입니다（Your Cart, Ready for Checkout）. 결제 양식/카드 필드는 열지 않았습니다. 장바구니에도 결제 수단 로고가 없습니다.

### 5. GoDaddy에서 결제 완료

준비가 되면 GoDaddy 결제 화면에서 결제하세요. 이 튜토리얼은 카드 입력이나 구매 완료를 다루지 않습니다.

## 도메인을 GTokenTool에 연결

### 1. 내 제품과 DNS는 로그인 필요

[내 제품](https://account.godaddy.com/products?go_redirect=disabled)을 로그인 없이 열면 로그인 페이지로 이동합니다. **내 제품, DNS 편집기, CNAME 추가, 저장은 GoDaddy 계정 없이는 화면을 보여줄 수 없습니다.** 해당 UI를 만들지 않습니다.

![GoDaddy 로그인 벽（내 제품）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（영어）. 로그인 벽 확인용이며 DNS UI는 열지 않았습니다.

본인 계정으로 로그인한 뒤: **My Products** → 도메인 선택 → **DNS** → **Add New Record**.

### 2. CNAME 추가（로그인 후）

DNS 페이지（로그인 필수）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* 레코드 저장.

### 3. GTokenTool 콘솔 — 도메인 설정

GTokenTool 콘솔에서 도메인 설정을 열고 `ido.내도메인`을 입력한 뒤 확인합니다. **이 콘솔 단계도 제품 사이트 로그인/지갑이 필요해 공개 스크린샷이 없습니다.**

### 4. 해석 완료

방금 구매한 도메인은 반영까지 최대 약 1시간이 걸릴 수 있습니다（대개 약 10분）. 반영 후 `ido.내도메인`으로 IDO 사이트에 접속하세요. 1시간이 지나도 안 되면 지원팀에 문의하세요.

### GTokenTool과 연결하기

* **💬 Telegram 커뮤니티**: [공식 그룹 가입](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **📚 문서**: [문서 보기](https://docs.gtokentool.com/ko)
* **💻 오픈소스**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 영상 튜토리얼**: [YouTube 구독](https://www.youtube.com/@GTokenTool)

> ⚠️ 위험 고지
>
> GTokenTool은 사전 통지 없이 어떠한 이유로든 이 안내를 수정·변경·철회할 수 있습니다.
>
> 위 정보는 참고용입니다. GTokenTool은 이 플랫폼의 가상자산·제품·프로모션을 추천하거나 보장하지 않습니다. 가상자산 가격은 크게 변동하며 거래에는 상당한 위험이 따릅니다. **신중히 투자하세요.**
