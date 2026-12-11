---
description: '시가총액 관리 페이지의 DEX 선택에서 Bonk 사용. 현재 별도 Letsbonk 화면은 없음.'
hidden: true
---

# Letsbonk 토큰 Jup 시가총액 튜토리얼

거래할 토큰이 Bonk 장소에 있다면 같은 '시가총액 관리' 페이지에서 'DEX 선택'에 'Bonk'를 선택하면 됩니다. 현재 드롭다운에는 Letsbonk/LetsBonk라는 이름이나 별도 Letsbonk 화면이 없습니다.

전체 단계(토큰 쌍 선택, 지갑 가져오기, 네 가지 모드, 요금, 실행 로그)는 [Jup 시가총액 봇 튜토리얼](jup-volume-bot.md)을 참고하세요. 이 글은 Bonk를 선택하는 방법만 설명합니다.

## 영상 시연

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. 대상 토큰 주소와 거래를 실행할 지갑. 해당 토큰의 기본 풀이 Bonk인지 확인하세요.
3. 요금은 시가총액 관리의 다른 옵션과 같습니다. 지갑 거래당 0.001 SOL 플랫폼 서비스 요금, 멤버십 0.0001 SOL이며 네트워크 수수료, Gas 우선 수수료, 거래소 수수료, 슬리피지가 별도입니다.
4. 실행 중에는 페이지를 열어 두어야 합니다.

## 진행 단계

### 1. 시가총액 관리 페이지 열기

[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)을 엽니다. 왼쪽 내비게이션은 '시가총액', 기본 DEX는 PumpFun AMM입니다. [Raydium 입구](raydium-volume-bot.md)로 들어갈 수도 있습니다. 오른쪽 위 **Connect**를 누르고 **Solana Mainnet**인지 확인합니다. 이 글의 스크린샷은 모두 지갑 미연결 빈 상태입니다.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="시가총액 관리 페이지, 기본 DEX PumpFun AMM"><figcaption><p>시가총액 관리 페이지 진입. 별도 Letsbonk 화면이 아님</p></figcaption></figure>

### 2. 'DEX 선택'에서 'Bonk' 선택

'토큰 쌍'에서 'DEX 선택'을 엽니다. 드롭다운은 총 11개이며 'Bonk'가 있고 Letsbonk/LetsBonk는 없습니다. 전체 목록: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

'Bonk'를 선택한 뒤 대상·기초 토큰을 고르고 '지갑 목록'에서 '지갑 가져오기'를 누른 다음 가격 부양, 가격 하락, 거래량 생성 또는 샌드위치 방지 거래량을 설정합니다. 이 단계는 메인 튜토리얼과 같으므로 여기서 반복하지 않습니다.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX 선택 드롭다운에 Bonk 표시"><figcaption><p>DEX 선택에서 'Bonk' 선택. 메뉴에 Letsbonk라는 이름은 없음</p></figcaption></figure>

### 3. 시가총액 관리의 일반 단계로 시작

파라미터를 확인한 뒤 '실행 로그'에서 '시작'을 누르고 페이지를 열어 둡니다. 가격 부양 예시는 [Jup 시가총액 봇 튜토리얼](jup-volume-bot.md), 샌드위치 방지 거래량은 [시가총액 샌드위치 방지 거래량 튜토리얼](pump.fun-market-cap-anti-pinch-brush-amount.md), 가격 하락과 멀티스레드는 [시가총액 멀티스레드 매도 튜토리얼](market-cap-multi-threaded-rapid-market-dumping.md)을 참고하세요.

## 결과와 주의사항

* Bonk는 같은 페이지 'DEX 선택'의 한 옵션이며 별도 Letsbonk 제품이나 다른 화면이 아닙니다.
* 지갑 거래당 0.001 SOL 플랫폼 서비스 요금, 멤버십 0.0001 SOL이며 네트워크 수수료, Gas 우선 수수료, 거래소 수수료, 슬리피지가 별도입니다.
* 토큰에 기본 풀이 여러 개면 해당 DEX를 선택하세요. 장소를 잘못 고르면 거래가 실패하거나 손실이 발생할 수 있습니다.
* 실행 중에는 페이지를 열어 두어야 하며 모든 거래는 실제 온체인 거래입니다.

## 자주 묻는 질문

### Q: 현재 Letsbonk라는 DEX가 있나요?

**A:** 'DEX 선택' 드롭다운의 이름은 'Bonk'이며 Letsbonk/LetsBonk는 없습니다. 메뉴 라벨대로 선택하세요.

### Q: Bonk를 선택하면 모드와 요금이 달라지나요?

**A:** 별도 파라미터가 없습니다. 네 가지 모드, 지갑 목록, 실행 로그, 요금이 다른 DEX 옵션과 같습니다. [Jup 시가총액 봇 튜토리얼](jup-volume-bot.md)을 참고하세요.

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
