---
description: '가져온 지갑으로 pump.fun 토큰에 지속적으로 소액 매수 주문. 금액 구간, 순서, 간격 직접 제어.'
---

# Pump 소량 거래량 생성 튜토리얼

'소량 거래량 생성'은 가져온 지갑으로 선택한 토큰에 반복적으로 소액 매수 주문을 넣습니다. 건당 매수 금액 구간, 실행 간격, 지갑 순서, 거래량 생성 라운드 제한 여부를 설정할 수 있습니다. Pump 첫 페이지 노출 여부는 플랫폼 규칙이 결정하며 도구는 노출 결과를 보장하지 않습니다. 실행 중에는 페이지를 열어 두세요.

## 영상 튜토리얼

{% embed url="https://youtu.be/0AH0olcxezI" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)), 네트워크 **Solana Mainnet**.
2. 선택한 거래 플랫폼에서 아직 거래 가능한 토큰 주소(페이지 기본 플랫폼은 **Pump**이며 드롭다운에 Raydium, PumpSwap, BonkFun 등 옵션도 있음).
3. 거래량 생성용 가져온 지갑. 각 지갑에 매수 금액, 네트워크 수수료를 준비하고 건당 서비스 요금을 지불합니다.
4. **요금(페이지 현재 표시 기준)**: **0.001 SOL/건**, 해당 매수와 함께 차감되며 실행 지갑이 지불.

## 진행 단계

### 1. 소량 거래량 생성 페이지 열기

[https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)을 엽니다.

페이지 제목은 '소량 거래량 생성'입니다. **Connect**를 눌러 지갑을 연결합니다.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="소량 거래량 생성 미연결 전체 페이지"><figcaption><p>미연결 전체 화면: 거래량 대상 토큰, 지갑 목록, 설정, 빈 실행 로그</p></figcaption></figure>

### 2. 대상 토큰과 거래 플랫폼 선택

'01 대상 토큰'에서 '토큰 주소를 선택하거나 입력하세요'에 따라 토큰을 입력하고 거래 플랫폼(그림 기준 **Pump**)을 확인합니다. 드롭다운 옵션에는 Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca 등이 있습니다. 토큰이 본드 커브에서 벗어났다면 페이지가 진행되지 않을 수 있으므로 실제 플랫폼으로 바꿔야 합니다.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="대상 토큰 빈 입력과 플랫폼"><figcaption><p>거래량 대상 토큰 주소 입력, 거래 플랫폼 확인(예: Pump)</p></figcaption></figure>

### 3. 거래량 생성 지갑 가져오기

'02 지갑 목록'에서 '지갑 가져오기'를 누릅니다. 빈 상태 안내: 아직 가져온 지갑이 없으니 '지갑 가져오기'로 추가하세요. 표 열은 #, 주소, SOL 잔액, 거래량 생성 횟수, 작업입니다. 합계에 주소 수, SOL 잔액, GTOKENTOOL 잔액이 표시됩니다.

{% hint style="warning" %}
채팅에 개인키를 붙여 넣지 마세요. 가져온 뒤 새로고침으로 잔액을 확인하며 잔액이 건당 금액과 예약 요금보다 적으면 해당 지갑은 건너뛸 수 있습니다.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="소량 거래량 생성 지갑 목록 빈 상태"><figcaption><p>거래량 생성용 지갑 가져오기. 미가져오기 시 목록 비어 있음</p></figcaption></figure>

### 4. 거래량 생성 파라미터 설정

'03 설정'에서 구성합니다(작업 시작 전 유지).

* **건당 매수 금액**: 구간 설정 가능(페이지 기본 예시 약 0.01~0.02), 양쪽이 같으면 고정 금액. '무작위' 스위치 있음.
* **실행 간격(초)**
* **지갑 실행 순서**: '순서' 또는 '무작위'
* **마이너 수수료(Gas) 추가**: '기본' 또는 '빠름' 등
* **거래량 생성 라운드**: 끄면 수동 중지까지 계속, 켜면 라운드 수 설정 후 자동 종료.

미연결 시 버튼은 **Connect**이고 연결 후 지갑을 체크한 뒤 페이지 버튼으로 시작합니다. 요금은 **0.001 SOL/건**으로 표시됩니다. 파라미터를 바꾸려면 먼저 중지한 뒤 다시 시작하세요.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="설정과 요금"><figcaption><p>건당 매수 금액, 실행 간격, 지갑 순서, Gas, 라운드 설정. 요금 0.001 SOL/건</p></figcaption></figure>

### 5. 실행 로그 확인

'실행 로그'는 실행 전 0입니다. 빈 표 안내: 실행마다 지갑, 시간, 거래 해시가 여기에 나타납니다. 이 튜토리얼은 빈 로그만 보여 주고 실제 해시는 캡처하지 않습니다.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="빈 실행 로그"><figcaption><p>시작 전 실행 로그는 비어 있음. 시작 후 건별 시간, 지갑, 해시 표시</p></figcaption></figure>

## 결과와 주의사항

* 건마다 실제 온체인 체결이며 페이지를 닫거나 새로고침하면 루프가 중단됩니다.
* 페이지 안내: 약 0.01 SOL 이상 주문이 Pump 첫 페이지에 노출될 가능성이 높지만 노출을 보장하지 않습니다.
* 한 건이 실패하면 보통 그 건만 영향을 받고 루프는 간격 후 계속됩니다. 잔액 부족 지갑은 건너뛸 수 있습니다.
* 이 지갑들은 본인이 자금을 넣은 것이며 온체인에서 한 그룹으로 분석될 수 있습니다.

## 자주 묻는 질문

### Q: 소량 거래량 생성으로 Pump 첫 페이지 노출을 보장하나요?

**A:** 아닙니다. 첫 페이지 정렬은 Pump가 제어합니다. 반복 소액 매수는 공개 체결 활발도만 높이며 결과를 보장하지 않습니다.

### Q: 한 건의 실제 비용은 얼마인가요?

**A:** 건당 0.001 SOL 서비스 요금에 네트워크·우선 수수료가 더해집니다. 매수에 쓴 SOL은 해당 지갑의 토큰으로 바뀌고 실제로 소모되는 것은 수수료와 슬리피지입니다.

### Q: 지갑 잔액이 부족하면 어떻게 되나요?

**A:** 페이지 안내: 건당 금액 + 예약 요금보다 적으면 해당 지갑을 건너뛰고 다음으로 넘어가며 라운드 전체가 중단되지는 않습니다.

### Q: 개인키가 업로드되나요?

**A:** 페이지 설명에 따르면 가져온 지갑은 브라우저 로컬에서 디코딩·서명하며 서명된 거래만 온체인에 올라갑니다. 직접 백업하고 개인키를 타인에게 보내지 마세요.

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
