---
description: '시가총액 관리 페이지에서 토큰 쌍과 DEX를 선택하고 지갑을 가져와 가격 부양·하락·거래량 생성·샌드위치 방지 거래량을 일괄 실행.'
---

# 시가총액 봇 튜토리얼

시가총액 관리는 거래 지시를 미리 설정해 선택한 DEX에서 자동으로 일괄 주문합니다. 문서의 샌드위치 방지 거래량, 멀티스레드 매도 튜토리얼과 Raydium 입구도 같은 '시가총액 관리' 페이지를 열며 기본 DEX나 설명하는 모드만 다릅니다.

이 글은 '시가총액' 입구에서 들어가며 기본 DEX는 PumpFun AMM이고 '가격 부양'을 전체 예시로 사용합니다. 샌드위치 방지 거래량, 매도·멀티스레드, Raydium 입구 설명은 글 끝 링크를 참고하세요.

## 영상 시연

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. 대상 토큰 주소. 기초 토큰(가치 코인)은 페이지를 열면 기본 SOL입니다.
3. 거래를 실행할 지갑. '지갑 목록'에서 '지갑 가져오기'로 추가합니다. 개인키를 타인에게 보내거나 채팅·스크린샷에 노출하지 마세요.
4. 가져온 지갑에 플랫폼 서비스 요금, 네트워크 수수료, Gas 우선 수수료용 SOL을 준비하고 매수 시 충분한 기초 토큰도 보유.
5. 요금: 시가총액 관리는 지갑 거래당 0.001 SOL 플랫폼 서비스 요금, 멤버십 0.0001 SOL이며 거래마다 Solana 네트워크 수수료, Gas 우선 수수료, 거래소 수수료, 슬리피지가 별도입니다. 지갑 연결은 멤버십 확인과 잔액 표시용이며 실제 거래는 가져온 지갑이 서명합니다.
6. 실행 중에는 페이지를 열어 두어야 합니다. 탭을 닫으면 서버가 대신 주문하지 않습니다.

## 진행 단계

### 1. 시가총액 관리 페이지를 열고 네트워크 확인

페이지 [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)을 엽니다.

왼쪽 내비게이션은 '시가총액', 오른쪽 사이드바는 '이 모듈 · 시가총액 관리'입니다. 페이지 제목은 '시가총액 관리'이고 기본 DEX는 PumpFun AMM입니다. 옛 주소 `https://sol.gtokentool.com/zh-CN/market/marketManagement`는 이 페이지로 리다이렉트됩니다.

오른쪽 위 **Connect**를 눌러 지갑을 연결하고 네트워크가 **Solana Mainnet**, 언어가 한국어인지 확인합니다. 이 글의 스크린샷은 모두 지갑 미연결 빈 상태입니다.

페이지 상단에 '시가총액 관리', '실행 이력' 두 탭과 '전체 화면'이 있고 그 아래 '데이터 리포트'(‘현재 데이터 40초마다 자동 새로고침’ 표시)와 '잔액 검증'이 있습니다.

<figure><img src="../../.gitbook/assets/jup-enter.png" alt="시가총액 관리 페이지, 왼쪽 시가총액, 기본 DEX PumpFun AMM"><figcaption><p>'시가총액' 입구로 진입, 지갑 연결 및 Solana Mainnet 확인</p></figcaption></figure>

### 2. 토큰 쌍과 DEX 선택

'토큰 쌍'(01)에서 '대상 토큰 선택'을 눌러 대상 토큰을 입력합니다. '기초 토큰(가치 코인)'은 기본 SOL(그림 주소 So11...1112)입니다. 누르면 '기초 토큰 선택' 창이 나오고 목록은 SOL / Wrapped SOL, USDC / USD Coin, USDT, USD1, ANTFUN입니다.

<figure><img src="../../.gitbook/assets/d2-jup-token.png" alt="토큰 쌍: 대상 토큰 선택, 기초 토큰 SOL, DEX PumpFun AMM"><figcaption><p>대상·기초 토큰 선택. '시가총액' 입구의 기본 DEX는 PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d3-jup-base.png" alt="기초 토큰 선택 창"><figcaption><p>기초 토큰 선택: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

'DEX 선택'은 '시가총액' 입구에서 기본 PumpFun AMM입니다. 드롭다운은 총 11개이며 순서는 Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe입니다. 메뉴에 Letsbonk/LetsBonk나 Raydium Auto, RaydiumV2, RaydiumV3 옵션은 없고 페이지에 별도 '풀 유형' 컨트롤도 없습니다.

페이지 설명에는 Raydium Auto가 AMM v4 / CPMM / CLMM에서 자동 선택한다고 하지만 드롭다운에는 'Raydium Auto' 항목이 없습니다. FAQ: 한 번에 여러 토큰을 실행할 때는 같은 풀 유형을 사용해야 합니다.

토큰 쌍 아래 '사용 필독': 매수 슬리피지를 너무 높이지 말고 너무 빠르게 매수하지 마세요. 샌드위치 봇 공격 위험이 있습니다. 기본 풀이 여러 개면 해당 DEX를 선택하세요. 설정이나 풀 선택 부적절로 인한 경제적 손실은 플랫폼이 책임지지 않습니다. 페이지 안내를 기준으로 하세요.

<figure><img src="../../.gitbook/assets/d9-jup-dex.png" alt="DEX 선택 드롭다운 전반부"><figcaption><p>DEX 선택 전반부: Raydium AMM, CPMM, CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d9b-jup-dex.png" alt="DEX 선택 드롭다운 후반부"><figcaption><p>DEX 선택 후반부: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. 지갑 가져오기

'지갑 목록'(06)의 버튼은 '지갑 가져오기', '지갑 새로고침', '전체 삭제', '전량 매도', '전송', '수거'입니다. 표 열은 #, 주소, SOL 잔액, 작업, 매수, 매도입니다. 빈 상태: 아직 가져온 지갑이 없으니 '지갑 가져오기'로 추가하세요. 하단에 가져온 지갑 수와 체크한 지갑 수가 표시됩니다.

'전량 매도'는 선택 지갑의 대상 토큰을 매도합니다. 이 글은 버튼 용도만 설명하고 실행하지 않았습니다. 사용 전 '지갑 새로고침'으로 최신 잔액을 확인하는 것을 권장합니다. 튜토리얼이나 채팅에 개인키를 붙여 넣지 마세요.

<figure><img src="../../.gitbook/assets/d4-jup-wallets.png" alt="지갑 목록 빈 상태"><figcaption><p>'지갑 가져오기'로 추가. 미가져오기 시 목록 비어 있음</p></figcaption></figure>

### 4. 네 가지 모드 확인 후 '가격 부양' 예시로 설정

'모드'(02)는 가격 부양, 가격 하락, 거래량 생성, 샌드위치 방지 거래량 네 가지입니다. Raydium 입구도 같습니다.

* **가격 부양:**&#xAE30;본 금액 '고정' 0.01 SOL, '전액', '무작위', '무작위 비율' 선택 가능. 실행 간격(초) 기본 0~1, 슬리피지(%) 기본 10, GAS 기본 '기본' 값 500000('빠름' 아님). 고급 설정 기본 꺼짐: 멀티스레드, 다중 코인 동시, 최고 매수 한도, 거래량 생성 라운드, 즉시 매수·매도. '목표 가격' 필드는 없습니다.
* **가격 하락:**&#xAE30;본 금액 '고정' 1000(그림에 SOL 접미사 없음). 실행 간격, 슬리피지, GAS는 가격 부양과 같습니다. 고급 설정 기본 꺼짐: 멀티스레드, 다중 코인 동시, 거래량 생성 라운드. 자세한 단계는 [시가총액 멀티스레드 매도 튜토리얼](market-cap-multi-threaded-rapid-market-dumping.md)을 참고하세요.
* **거래량 생성:**&#xB9E4;수 확률(%) 기본 50, 매도 확률(%) 기본 50, 매수 금액(SOL) 기본 0.01~0.02, 매도 금액 비율(%) 기본 40~60, 매도 토큰 최소 임계값 기본 1. 실행 파라미터는 위와 같습니다. 고급 설정 기본 꺼짐: 멀티스레드, 다중 코인 동시, 거래량 생성 라운드.
* **샌드위치 방지 거래량:**&#xAE08;액 옵션은 가격 부양과 같고 기본 '고정' 0.01 SOL. 고급 설정 기본 꺼짐: 멀티스레드, 다중 코인 동시, 토큰을 수수료로, 플래시 론, 거래량 생성 라운드. 자세한 내용은 [시가총액 샌드위치 방지 거래량 튜토리얼](pump.fun-market-cap-anti-pinch-brush-amount.md)을 참고하세요.

고급 설정 설명: '선택 기능은 모두 여기에 모여 있고 기본 접힘이며 필요 없으면 건드리지 마세요.'

이 글은 '가격 부양' 예시로 모드가 가격 부양인지 확인하고 금액, 실행 간격, 슬리피지, GAS를 확인한 뒤 필요에 따라 고급 설정을 엽니다.

<figure><img src="../../.gitbook/assets/d5-jup-pump.png" alt="가격 부양 모드 기본 금액, 실행 파라미터, 고급 설정"><figcaption><p>'가격 부양' 예시: 기본 고정 0.01 SOL, 실행 간격 0~1초, 슬리피지 10%, GAS 기본 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d6-jup-dump.png" alt="가격 하락 모드 기본 파라미터"><figcaption><p>가격 하락 모드 개요. 전체 단계는 멀티스레드 매도 튜토리얼 참고</p></figcaption></figure>

### 5. 실행 및 로그 확인

페이지 하단의 '실행 로그'에서 '시작'을 누르고 지갑에서 확인합니다. 실행 중에는 페이지를 열어 두고 끝낼 때 '중지'를 누릅니다. 로그에 지갑, 시간, 거래 해시가 표시되며 요금은 0.001 SOL/지갑 거래입니다.

## 결과와 주의사항

* 모든 주문은 실제 온체인 거래이며 시가총액 관리는 계정 위험을 보장하지 않습니다.
* 슬리피지를 너무 높이거나 너무 빠르게 매수하면 샌드위치 공격을 받을 수 있습니다.
* 여러 토큰을 동시에 실행할 때는 같은 풀 유형이어야 합니다.
* 실행 중 페이지를 닫으면 주문이 중단됩니다.

## 자주 묻는 질문

### Q: 요금은 얼마인가요?

**A:** 지갑 거래당 0.001 SOL 플랫폼 서비스 요금, 멤버십 0.0001 SOL이며 네트워크 수수료, Gas 우선 수수료, 거래소 수수료, 슬리피지가 별도입니다.

### Q: 어떤 DEX를 지원하나요?

**A:** DEX 선택은 Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe 11개입니다.

### Q: 여러 토큰을 한 번에 실행할 수 있나요?

**A:** 가능하지만 같은 풀 유형을 사용해야 합니다.

### Q: 페이지를 닫아도 계속 실행되나요?

**A:** 아닙니다. 실행 중에는 페이지를 열어 두어야 하며 탭을 닫으면 주문이 중단됩니다.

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
