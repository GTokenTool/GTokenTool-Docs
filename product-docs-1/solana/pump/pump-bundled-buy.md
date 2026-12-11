---
description: '여러 가져온 지갑이 같은 Jito Bundle에서 라우트를 통해 pump.fun 토큰을 함께 매수.'
---

# Pump 원클릭 매수 튜토리얼

'가져온 지갑 일괄 매수'는 여러 지갑이 라우트를 통해 같은 Jito Bundle에서 함께 매수하도록 지원합니다. 페이지 소개: Pump 내부 마켓과 PumpSwap은 최대 약 **10**개 지갑, Raydium은 약 **15**개. 서비스 요금 **0.005 SOL/지갑**(멤버십 0.001 SOL)과 Jito 팁을 **첫 번째 가져온 지갑**이 지불하며 슬리피지는 100% 고정입니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)), 네트워크 **Solana Mainnet**.
2. 매수할 토큰 주소와 매수용 가져온 지갑.
3. 지갑마다 페이지 안내대로 행 매수 금액 × 1.01에 약 0.007 SOL Gas를 더해 준비합니다. 첫 번째 가져온 지갑은 서비스 요금 합계와 Jito 팁도 감당해야 합니다.
4. **요금(페이지 현재 표시 기준)**: 요금 **0.005 SOL** 표시, 뇌물 팁 등급 기본 **0.0001** / 고속 **0.0003** / 초고속 **0.0008** SOL.

## 진행 단계

### 1. 가져온 지갑 일괄 매수 페이지 열기

[https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)을 엽니다.

페이지 제목은 '가져온 지갑 일괄 매수'입니다. **Connect**를 눌러 지갑을 연결합니다.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="가져온 지갑 일괄 매수 미연결 전체 페이지"><figcaption><p>미연결 전체 화면: 매수 토큰, 지갑 목록, 가속 팁</p></figcaption></figure>

### 2. 매수 토큰 입력

'01 매수 토큰'에서 '토큰 주소를 선택하거나 입력하세요'에 따라 토큰을 입력하거나 선택합니다.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="매수 토큰 빈 입력"><figcaption><p>매수할 토큰 주소 선택 또는 입력</p></figcaption></figure>

### 3. (선택) 지정 주소로 매수

'지정 주소로 토큰 매수(선택)'의 안내: 매수한 TOKEN을 지정 주소로 보내며 비우면 해당 계정으로 매수합니다. '현재 지갑' 버튼을 사용할 수 있습니다(페이지 안내 기준).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="지정 주소로 매수 선택"><figcaption><p>수취 주소 선택 입력. 비우면 해당 가져온 계정으로 매수</p></figcaption></figure>

### 4. 지갑 가져오기 및 구매 수량 입력

'02 지갑 목록'에서 '지갑 가져오기'를 누릅니다. 빈 상태 안내: 아직 가져온 지갑이 없으니 '지갑 가져오기'를 눌러 추가하세요. 표 열은 #, 주소, SOL 잔액, 구매 수량, 작업입니다. 합계 영역에 주소 수, SOL 잔액, 매수 총수량이 표시됩니다.

{% hint style="warning" %}
개인키는 로컬 서명에만 사용됩니다. 개인키를 타인에게 보내지 마세요. 가져온 뒤 '지갑 새로고침'으로 잔액을 확인하고 행별 구매 수량을 입력하세요.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="일괄 매수 지갑 목록 빈 상태"><figcaption><p>지갑을 가져온 뒤 행별 구매 수량 입력. 미가져오기 시 목록 비어 있음</p></figcaption></figure>

### 5. 뇌물 팁 설정 후 제출

'03 가속 팁'에서 기본 / 고속 / 초고속 또는 사용자 정의 팁을 선택합니다. 미연결 시 버튼은 **Connect**이고 연결 후 매수 총수량을 확인한 뒤 페이지 버튼으로 제출하고 지갑에서 승인합니다. Bundle이 온체인에 올라가지 않으면 안내대로 서비스 요금과 팁이 발생하지 않습니다(이 튜토리얼은 성공 해시 스크린샷을 싣지 않습니다).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="가속 팁과 요금 0.005 SOL"><figcaption><p>뇌물 팁 등급 선택, 요금 0.005 SOL 표시</p></figcaption></figure>

## 결과와 주의사항

* 모든 매수 주문이 하나의 Jito Bundle로 전송되어 전부 성공 또는 전부 실패입니다.
* 첫 번째 가져온 지갑은 서비스 요금 × 지갑 수, Jito 팁, 수취 주소 입력 시 발생할 수 있는 토큰 계정 렌트를 감당해야 합니다.
* 각 지갑 매수 금액은 달라도 되며 빈 행이 있으면 보통 제출할 수 없습니다.
* 페이지가 토큰이 아직 본드 커브인지 PumpSwap에 도달했는지 자동 판단하며 마이그레이션 중인 토큰은 매수하지 못할 수 있습니다.

## 자주 묻는 질문

### Q: 지갑마다 SOL을 얼마나 준비해야 하나요?

**A:** 페이지 안내: 최소 행 금액 × 1.01에 0.007 SOL Gas를 더합니다. 첫 번째 가져온 지갑은 서비스 요금과 Jito 팁도 지불합니다.

### Q: 모든 지갑 매수 금액이 같아야 하나요?

**A:** 아닙니다. 각 가져온 주소에 독립적인 구매 수량 필드가 있습니다.

### Q: 최대 몇 개 지갑을 지원하나요?

**A:** 소개와 안내: Pump 내부 마켓과 PumpSwap 10개, Raydium 15개. 페이지 현재 설명을 기준으로 하세요.

### Q: bundle이 실패해도 서비스 요금과 팁이 차감되나요?

**A:** 페이지 설명에 따르면 서비스 요금과 팁이 모두 패키징 거래에 포함되어 bundle이 온체인에 올라가지 않으면 차감되지 않습니다. 실제로 올라간 거래만 각자의 네트워크 수수료를 냅니다.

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
