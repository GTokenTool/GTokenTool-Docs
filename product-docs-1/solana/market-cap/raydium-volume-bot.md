---
description: 'Raydium 입구로 같은 시가총액 관리 도구에 진입하며 기본 DEX는 Raydium AMM.'
---

# Raydium 시가총액 봇 튜토리얼

Raydium 입구는 같은 '시가총액 관리' 도구를 열며 왼쪽 내비게이션이 Raydium, 오른쪽 사이드바가 '이 모듈 · Raydium 전용', 기본 DEX가 Raydium AMM입니다. 페이지 제목은 여전히 '시가총액 관리'이고 네 가지 모드, 지갑 목록, 실행 로그는 Jup 입구와 같습니다. 전체 토큰 쌍, 모드, 요금 설명은 [시가총액 봇 튜토리얼](jup-volume-bot.md)을 참고하세요.

## 영상 시연

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. 대상 토큰 주소와 거래를 실행할 지갑.
3. 가져온 지갑에 플랫폼 서비스 요금, 네트워크·Gas 우선 수수료용 SOL을 준비하고 매수 시 충분한 기초 토큰도 보유.
4. 요금은 Jup 입구와 같습니다. 지갑 거래당 0.001 SOL 플랫폼 서비스 요금, 멤버십 0.0001 SOL이며 네트워크 수수료, Gas 우선 수수료, 거래소 수수료, 슬리피지가 별도입니다.
5. 실행 중에는 페이지를 열어 두어야 합니다.

## 진행 단계

### 1. Raydium 입구에서 시가총액 관리 진입

Raydium 입구 [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)을 엽니다.

왼쪽 내비게이션이 Raydium, 오른쪽 사이드바가 '이 모듈 · Raydium 전용', 'DEX 선택'이 Raydium AMM인지 확인합니다. 오른쪽 위 **Connect**를 누르고 네트워크가 **Solana Mainnet**, 언어가 한국어인지 확인합니다. 이 글의 스크린샷은 모두 지갑 미연결 빈 상태입니다.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Raydium 입구로 시가총액 관리 진입, 기본 DEX Raydium AMM"><figcaption><p>Raydium 입구의 페이지 제목은 여전히 시가총액 관리, 기본 DEX는 Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="토큰 쌍, DEX 선택 기본 Raydium AMM"><figcaption><p>Jup 입구와 같은 토큰 쌍 영역, 기본 DEX만 Raydium AMM</p></figcaption></figure>

페이지에는 RaydiumV2, RaydiumV3 또는 별도 '풀 유형' 컨트롤이 없습니다. Raydium 계열에서 풀을 바꾸려면 'DEX 선택'에서 Raydium AMM, Raydium CPMM, Raydium CLMM을 선택하세요. 전체 11개 목록과 페이지 설명의 'Raydium Auto'와 드롭다운 불일치는 [시가총액 봇 튜토리얼](jup-volume-bot.md)을 참고하세요.

### 2. 토큰 쌍 선택, 지갑 가져오기, 모드 설정

메인 튜토리얼과 같습니다. '토큰 쌍'에서 대상 토큰과 기초 토큰을 고르고 '지갑 목록'에서 '지갑 가져오기'를 누른 뒤 가격 부양, 가격 하락, 거래량 생성, 샌드위치 방지 거래량 중 하나를 선택합니다. '사용 필독' 안내도 동일합니다. 슬리피지를 너무 높이지 말고 매수를 너무 빠르게 하지 말며 기본 풀이 여러 개면 해당 DEX를 선택하세요.

### 3. '시작'을 누르고 페이지 열어 두기

'실행 로그'의 버튼도 '시작', '중지', '로그 비우기', '유동성 풀 조회'이며 오른쪽에 '요금: 0.001 SOL'이 표시됩니다. '시작' 후 페이지를 열어 두고 끝낼 때 '중지'를 누릅니다. 이 글에는 실행 결과 스크린샷이 없고 '유동성 풀 조회'나 '전량 매도'도 누르지 않았습니다.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="실행 로그: 시작, 중지, 요금 0.001 SOL"><figcaption><p>Raydium 입구의 실행 로그는 Jup 입구와 같고 요금은 0.001 SOL</p></figcaption></figure>

## 결과와 주의사항

* 같은 '시가총액 관리' 도구의 Raydium 입구이며 다른 제품이 아닙니다. 기본 DEX는 PumpFun AMM이 아니라 Raydium AMM입니다.
* 페이지에는 RaydiumV2, RaydiumV3 또는 별도 '풀 유형' 컨트롤이 없습니다.
* 지갑 거래당 0.001 SOL 플랫폼 서비스 요금, 멤버십 0.0001 SOL이며 네트워크 수수료, Gas 우선 수수료, 거래소 수수료, 슬리피지가 별도입니다.
* 실행 중에는 페이지를 열어 두어야 하며 모든 거래는 실제 온체인 거래입니다.

## 자주 묻는 질문

### Q: marketManagement 옛 주소는 지금 어디로 가나요?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement`는 Jup 입구 `https://sol.gtokentool.com/zh-CN/market/jupMarket`으로 리다이렉트됩니다. Raydium 입구로 들어가 Raydium AMM을 기본 선택하려면 `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`을 사용하세요.

### Q: Raydium V2나 V3를 선택할 수 있나요?

**A:** 현재 화면에는 RaydiumV2, RaydiumV3 또는 별도 '풀 유형' 컨트롤이 없습니다. 'DEX 선택'에서 Raydium AMM, Raydium CPMM, Raydium CLMM을 직접 선택하세요.

### Q: 요금과 모드가 Jup 튜토리얼과 같은가요?

**A:** 같습니다. 네 가지 모드, 지갑 목록, 실행 로그, 요금이 같은 페이지에 있습니다. 전체 단계는 [Jup 시가총액 봇 튜토리얼](jup-volume-bot.md)을 참고하세요.

## GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
