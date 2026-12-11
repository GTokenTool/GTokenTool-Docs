---
description: '토큰을 지정한 지갑 주소로 직접 매수. 토큰이 자금 지갑에 먼저 들어가지 않음.'
---

# 지정 매수 튜토리얼

지정 매수는 입력한 지갑 주소로 토큰을 직접 매수하며 한 줄에 하나씩 입력하고 토큰이 자금 지갑에 먼저 들어가지 않습니다. SOL, USDC, USDT로 결제할 수 있고 거래 장소를 직접 선택합니다. 매수당 0.001 SOL 서비스 요금이 해당 매수 거래에 포함됩니다. 목록의 주소를 각각 한 번 시도한 뒤 자동으로 멈춥니다.

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. 매수할 토큰 주소와 토큰을 받을 지갑 주소(한 줄에 하나).
3. 자금 지갑. 이 페이지는 '자금 지갑'의 '개인키'로 가져오며 '로컬 가져오기' 버튼은 없습니다. 개인키를 타인에게 보내거나 채팅·스크린샷에 노출하지 마세요. 이 글은 입력된 개인키 필드를 보여 주지 않습니다.
4. 자금 지갑에 충분한 결제 토큰(기본 SOL, USDC/USDT로 변경 가능)과 0.001 SOL 서비스 요금, 네트워크 수수료, 수취 주소에 토큰 계정이 없을 때 생성 렌트용 SOL.
5. 옛 주소 `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress`는 현재 입구로 리다이렉트됩니다.

## 진행 단계

### 1. 지정 매수 페이지를 열고 네트워크 확인

페이지 [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)을 엽니다.

오른쪽 위 **Connect**를 눌러 지갑을 연결하고 네트워크가 **Solana Mainnet**, 언어가 한국어인지 확인합니다. 이 글의 스크린샷은 모두 지갑 미연결 빈 상태입니다.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="지정 매수 페이지, 오른쪽 위 Connect와 Solana Mainnet"><figcaption><p>지정 매수 페이지 진입, 지갑 연결 및 Solana Mainnet 확인</p></figcaption></figure>

### 2. '매수 토큰' 입력, 결제 토큰과 DEX 선택

'01 매수 토큰'의 '매수 토큰' 필드에 토큰 주소를 입력합니다. 자리 표시자는 '토큰 주소를 입력하세요'입니다.

결제 토큰: SOL 네이티브(기본), USDC 스테이블코인, USDT 스테이블코인.

'DEX 선택'은 기본 Raydium CLMM입니다. 드롭다운은 총 10개이며 순서는 Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump 공식, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca입니다. 페이지 설명에 Pump.fun, Boop.fun으로 적혀 있을 수 있으므로 단계에서는 메뉴 라벨을 기준으로 합니다. DEX를 고르면 '현재 거래 경로'에 결제 토큰에서 '대상 토큰'까지 경로와 장소 배지가 표시됩니다.

페이지 설명: 슬리피지는 10%(1000bps)로 고정입니다. 이 페이지에는 변경 가능한 슬리피지 입력란이 없습니다.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="결제 토큰과 DEX 선택, 드롭다운 전반부"><figcaption><p>결제 토큰 기본 SOL, DEX 기본 Raydium CLMM. 전반부: Raydium AMM/CPMM/CLMM, Bonk, Pump 공식</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="DEX 선택 드롭다운 후반부"><figcaption><p>후반부: PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca</p></figcaption></figure>

### 3. 자금 지갑 가져오기

'02 자금 지갑'의 필드명은 '개인키'이며 빈 상태에는 '아직 가져오지 않음' 배지가 표시되고 입력란 자리 표시자는 'Base58 형식 개인키 입력'입니다. 오른쪽 '지갑 읽기'는 가져오기 전에는 사용할 수 없습니다. 가져오면 지갑 주소, SOL 잔액, TOKEN 잔액을 확인할 수 있습니다.

공식 페이지에서만 개인키를 입력하고 타인에게 보내지 마세요. 이 글의 스크린샷은 미가져오기 상태이며 입력된 개인키를 보여 주지 않습니다.

모든 비용은 자금 지갑이 지불합니다. 매수당 0.001 SOL 서비스 요금, 네트워크 수수료, 수취 주소에 토큰 계정이 없을 때의 렌트.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="자금 지갑: 개인키, 아직 가져오지 않음, 지갑 읽기"><figcaption><p>자금 지갑은 '개인키'로 가져오기. 미가져오기 시 '아직 가져오지 않음', '지갑 읽기' 비활성</p></figcaption></figure>

### 4. 토큰을 받을 지갑 주소 입력

'03 매수 파라미터'의 '토큰을 매수할 지갑 주소'에 수취 주소를 입력합니다. 자리 표시자는 '한 줄에 지갑 주소 하나'입니다. 아래에 '한 줄에 지갑 주소 하나 · 중복 제거 후 주소 수'가 표시되며 빈 상태는 0입니다.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="토큰을 매수할 지갑 주소, 빈 상태"><figcaption><p>한 줄에 수취 주소 하나 입력, 중복 제거 후 주소 수 표시</p></figcaption></figure>

### 5. 매수 금액 설정

기본적으로 '매수 금액 · 무작위'는 꺼져 있고 단일 '매수 금액'은 0.00001 SOL(고정)입니다. 실제 필요에 맞게 수정하고 정말 이 정도만 살 것이 아니라면 페이지 기본값을 그대로 쓰지 마세요.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="기본 고정 매수 금액 0.00001 SOL"><figcaption><p>기본 '매수 금액 · 무작위' 꺼짐, '매수 금액' 0.00001 SOL</p></figcaption></figure>

무작위 금액이 필요하면 '매수 금액 · 무작위'를 켜고 '최소'와 '최대'를 입력합니다. 페이지 설명: 무작위 금액은 한 번만 추출해 이번 라운드 모든 주소가 같은 값을 사용하며 정확한 수량이 필요하면 고정 금액을 쓰세요.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="매수 금액 · 무작위를 켠 뒤 최소·최대"><figcaption><p>'매수 금액 · 무작위'를 켜면 최소·최대 입력</p></figcaption></figure>

### 6. '시작'을 누르고 실행 로그 확인

'04 실행 파라미터'에서 유휴 시 버튼은 '시작'이고 오른쪽에 '요금 0.001 SOL'이 표시됩니다. '실행 로그' 열은 #, 시간, 지갑 주소, HASH입니다. 빈 상태 안내: '실행할 때마다 지갑, 시간, 거래 해시가 여기에 표시됩니다.'

'시작' 후 주소를 순서대로 하나씩 매수하며 마지막 주소까지 가면 자동으로 멈춥니다. 페이지 설명대로 중간에 중지할 수도 있습니다. 한 행이 실패하면 로그에 기록되고 다음 주소로 넘어갑니다. 작업이 끝날 때까지 페이지를 열어 두세요. 이 글에는 실행 결과 스크린샷이 없습니다.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="실행 파라미터: 시작, 요금 0.001 SOL, 빈 실행 로그"><figcaption><p>'시작' 클릭. 요금 0.001 SOL, 실행 로그는 빈 상태 안내 표시</p></figcaption></figure>

## 결과와 주의사항

* 토큰은 나열한 수취 주소로 직접 매수되며 자금 지갑에 먼저 들어갔다가 나가지 않습니다.
* 매수당 0.001 SOL 서비스 요금이 해당 매수 거래에 포함되며 Solana 네트워크 수수료도 있습니다. 수취 주소에 토큰 계정이 없으면 생성 렌트도 자금 지갑이 지불합니다.
* 슬리피지는 10%(1000bps) 고정이며 이 페이지에서 바꿀 수 없습니다.
* 자금 지갑 개인키를 타인에게 보내거나 스크린샷에 노출하지 마세요.
* 작업 중에는 페이지를 열어 두어야 하며 모든 거래는 실제 온체인 거래입니다.

## 자주 묻는 질문

### Q: 지정 매수 요금은 어떻게 되나요?

**A:** 매수당 0.001 SOL 서비스 요금이 해당 매수 거래에 포함됩니다. Solana 네트워크 수수료도 있으며 수취 주소에 토큰 계정이 없으면 생성 렌트를 자금 지갑이 지불합니다.

### Q: 어떤 토큰으로 결제할 수 있고 어떤 DEX를 지원하나요?

**A:** 결제 토큰은 SOL, USDC, USDT이며 DEX는 Raydium AMM/CPMM/CLMM, Bonk, Pump 공식, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca입니다.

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
