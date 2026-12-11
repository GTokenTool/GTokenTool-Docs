---
description: '한 지갑으로 매도하고 여러 지갑으로 같은 Jito Bundle에서 매수.'
---

# Pump 매도 및 번들 매수 튜토리얼

'매도 후 재매수'는 한 지갑으로 토큰을 매도하고 여러 다른 지갑으로 같은 Jito Bundle에서 매수하며 매도와 매수가 같은 블록에서 완료됩니다. 각 매수 지갑은 자신의 자금과 수량을 사용합니다. 페이지 요금은 **0.005 SOL**로 표시되고 폼 요금 설명: 서비스 요금은 체크한 매수 지갑당 **0.005 SOL**(멤버십 0.001 SOL)이며 **매도 지갑**이 한 번에 지불; 뇌물 팁은 라운드당 한 번만 받고 매도 지갑이 지불. 빈 폼에는 DEX 드롭다운이 없습니다.

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation)).
2. 토큰 컨트랙트 주소, 해당 토큰을 보유한 매도 지갑 하나, SOL이 있는 매수 지갑 하나 이상.
3. 매도 지갑에 서비스 요금 총액, 이번 라운드 뇌물 팁, 네트워크 수수료를 남깁니다.
4. **요금**: 하단 '요금 0.005 SOL'. 폼 원문: 서비스 요금은 체크한 매수 지갑당 0.005 SOL(멤버십 0.001)이며 총액을 매도 지갑이 한 번에 지불; 뇌물 팁은 라운드당 한 번, 매도 지갑이 지불하며 체크한 매수 지갑 수와 무관; 네트워크 수수료는 거래마다 별도 차감. 안내: 서비스 요금 0.005 SOL × 매수 주소 수(VIP 0.001), 매도 지갑이 한 번에 지불. 뇌물 팁 등급 **0.0001 / 0.0003 / 0.0008** SOL.

## 진행 단계

### 1. 매도 후 재매수 페이지 열기

[https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)을 엽니다.

페이지 제목은 '매도 후 재매수'입니다. 미연결 시 주요 작업은 **Connect**입니다. 빈 폼에는 DEX 선택기가 없습니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="매도 후 재매수 미연결 전체 페이지"><figcaption><p>미연결 전체 화면: 토큰 주소, 매도 지갑, 매수 지갑, 가속 팁. 주요 작업은 Connect</p></figcaption></figure>

### 2. 토큰 주소 입력

'01 토큰 주소'에서 '토큰 주소를 선택하거나 입력하세요'에 따라 입력합니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="토큰 주소 빈 입력"><figcaption><p>매도 후 재매수할 토큰 주소 입력</p></figcaption></figure>

### 3. 선택: 지정 주소로 매수

필요하면 '지정 주소로 토큰 매수(선택)'를 켜거나 입력합니다. 비우면 페이지 기본 로직대로 각 매수 지갑으로 매수합니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="지정 주소로 매수 선택"><figcaption><p>선택 사항 '지정 주소로 토큰 매수(선택)'</p></figcaption></figure>

### 4. 매도 지갑 구성

'매도 지갑 설정'에 매도 지갑 '개인키'와 '매도 수량 / TOKEN'(MAX 사용 가능)을 입력합니다. 빈 상태에서는 지갑 주소와 잔액이 비어 있습니다.

{% hint style="warning" %}
공식 페이지에서만 개인키를 입력하세요. 매도 지갑은 이번 라운드 서비스 요금과 뇌물 팁도 지불하므로 SOL을 충분히 남기세요.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="매도 지갑 빈 표"><figcaption><p>매도 지갑 개인키와 매도 수량. 미입력 시 잔액 비어 있음</p></figcaption></figure>

### 5. 매수 지갑 가져오기

'02 매수 지갑 설정'에서 '지갑 가져오기'를 누릅니다. '지갑 새로고침', '전체 삭제', '전송', '수거'도 사용할 수 있습니다. 빈 상태 안내: 아직 가져온 지갑이 없으니 '지갑 가져오기'로 추가하세요. 표에 체크, 주소, SOL 잔액, 구매 수량 등이 있습니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="매수 지갑 빈 목록"><figcaption><p>매수 지갑 목록이 비면 '지갑 가져오기'로 추가하고 구매 수량 입력</p></figcaption></figure>

### 6. 요금과 가속 팁 확인

폼 요금 설명(원문):

* 서비스 요금: 체크한 매수 지갑당 0.005 SOL(멤버십 0.001), 총액을 매도 지갑이 한 번에 지불.
* 뇌물 팁: 라운드당 한 번, 매도 지갑이 지불하며 체크한 매수 지갑 수와 무관.
* 네트워크 수수료: 거래마다 별도 차감, 거래를 보낸 지갑이 부담.

'03 가속 팁'에서 등급을 선택하거나 사용자 정의합니다. 미연결 시 주요 작업은 **Connect**이고 하단 요금은 **0.005 SOL**입니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="요금 설명과 가속 팁"><figcaption><p>서비스 요금·뇌물 팁 설명 확인 후 가속 팁 선택. 미연결 시 Connect, 요금 0.005 SOL</p></figcaption></figure>

## 결과와 주의사항

* 매도와 매수가 같은 Jito Bundle로 제출되어 전체 성공 또는 실패입니다.
* 서비스 요금은 **체크한 매수 지갑** 기준이며 매도 지갑이 지불합니다. 매도 지갑 SOL을 충분히 준비하세요.
* 빈 폼에는 DEX 드롭다운이 없습니다.
* 이 튜토리얼은 서명·제출 결과를 보여 주지 않습니다.

## 자주 묻는 질문

### Q: 서비스 요금은 누구 기준이며 누가 내나요?

**A:** 체크한 매수 지갑당 0.005 SOL(멤버십 0.001)이며 매도 지갑이 한 번에 지불합니다. 뇌물 팁은 라운드당 한 번 매도 지갑이 지불합니다. 안내: 0.005 SOL × 매수 주소 수(VIP 0.001), 매도 지갑이 한 번에 지불.

### Q: 빈 폼에 DEX 드롭다운이 있나요?

**A:** 없습니다.

### Q: '지정 주소로 토큰 매수'는 필수인가요?

**A:** 아닙니다. 선택 사항으로 표시되어 있습니다.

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
