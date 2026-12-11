---
description: 'pump.fun 본드 커브에서 먼저 매수한 뒤 PumpSwap으로 마이그레이션하고 같은 Jito Bundle에서 새 풀 매수.'
---

# Pump 마이그레이션 및 매수 튜토리얼

'Pump 마이그레이션 및 매수'는 완료된 pump.fun 본드 커브에서 먼저 매수하고 PumpSwap으로 마이그레이션을 촉발한 뒤 같은 Jito Bundle에서 새 풀 매수를 이어갑니다. 내부 마켓과 외부 마켓은 두 개의 지갑 표입니다. 노란 안내에 주소 상한과 결제 주체가 적혀 있습니다. 미연결 시 주요 작업은 **Connect**이고 '모의 거래 결과', '번들 매수' 버튼은 나타나지 않습니다(이 문구는 노란 바와 안내에 나옵니다). 페이지 하단 요금 **0.005 SOL**(단가)이며 안내에는 서비스 요금을 전체 지갑 수 기준으로 첫 외부 지갑이 한 번에 지불한다고 적혀 있습니다. 빈 폼에는 DEX / PumpFun 선택기가 없습니다.

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation)).
2. 본드 커브에 있고 마이그레이션을 앞둔 토큰 컨트랙트 주소.
3. 내부·외부 마켓 매수 지갑과 각 매수 금액. 첫 외부 지갑은 Jito 팁과 서비스 요금을 지불하고 서명해 마이그레이션을 시작할 수 있어야 합니다.
4. **요금과 상한**:
   * 노란 바 원문: 내부 마켓 최대 **12**개 지갑; 외부 상한은 내부 수량에 따라 감소(내부 1–4 / 5–8 / 9–12개일 때 각각 **6 / 4 / 2**개). Jito 팁과 **0.005 SOL/지갑** 서비스 요금을 **첫 외부 지갑**이 지불하며 각 지갑은 매수 금액과 네트워크 수수료를 따로 준비합니다.
   * 안내 원문: 서비스 요금 **0.005 SOL × 전체 지갑 수(내부 + 외부, VIP 0.001)**를 첫 외부 지갑이 마이그레이션 거래에서 한 번에 지불; 페이지 하단 Fee는 단가입니다.
   * 뇌물 팁 등급 **0.0001 / 0.0003 / 0.0008** SOL.

## 진행 단계

### 1. Pump 마이그레이션 및 매수 페이지 열기

[https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)을 엽니다.

페이지 제목은 'Pump 마이그레이션 및 매수'입니다. 미연결 시 **Connect**가 보입니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="마이그레이션 및 매수 미연결 전체 페이지"><figcaption><p>미연결 전체 화면: 매수 토큰, 내부/외부 지갑, 가속 팁, 노란 바 안내. 주요 작업은 Connect</p></figcaption></figure>

### 2. 매수 토큰 입력

'01 매수 토큰'에 토큰 주소를 입력합니다. 이 페이지 빈 폼에는 DEX / PumpFun 선택기가 없습니다(도구는 Pump 대상).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="매수 토큰 빈 입력"><figcaption><p>마이그레이션·매수할 토큰 입력. DEX 드롭다운 없음</p></figcaption></figure>

### 3. 내부 마켓 매수 지갑 구성

'02 내부 마켓 매수 지갑 설정'에서 '지갑 가져오기'를 누르고 구매 수량을 입력합니다. 빈 상태: 아직 가져온 지갑이 없으니 '지갑 가져오기'로 추가하세요. 새로고침, 전체 삭제, 전송, 수거도 사용할 수 있습니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="내부 매수 지갑 빈 표"><figcaption><p>내부 지갑 목록이 비면 가져와 구매 수량 입력. 상한은 노란 바 참고</p></figcaption></figure>

### 4. 외부 마켓 매수 지갑 구성

'03 외부 마켓 매수 지갑 설정'에서도 지갑을 가져와 구매 수량을 입력합니다. 첫 외부 지갑이 서비스 요금과 Jito 팁을 지불하고 서명해 마이그레이션을 시작합니다.

{% hint style="warning" %}
첫 외부 지갑에 SOL이 충분해야 합니다. 개인키는 공식 페이지에서만 가져오고 타인에게 보내지 마세요.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="외부 매수 지갑 빈 표"><figcaption><p>외부 지갑 목록. 첫 외부 지갑이 서비스 요금·팁을 부담하고 마이그레이션 시작</p></figcaption></figure>

### 5. 노란 바 읽고 팁 설정

'04 가속 팁'에서 등급을 선택합니다. 노란 안내 전체를 읽으세요(원문 요점): 내부 매수, 마이그레이션, 외부 매수가 같은 Jito Bundle에 서명되어 이 순서로 실행되고 전체가 함께 온체인에 오르거나 함께 실패; 내부 최대 12; 외부 6/4/2는 내부 수량에 따름; Jito 팁과 0.005 SOL/지갑 서비스 요금은 첫 외부 지갑이 지불; '모의 거래 결과'는 번들 전체 시뮬레이션만 하고 거래를 브로드캐스트하지 않음.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="가속 팁과 노란 안내"><figcaption><p>뇌물 팁 등급과 노란 주소 상한·결제 주체 안내</p></figcaption></figure>

### 6. 연결 후 모의 실행과 번들 매수

미연결 시 폼 주요 작업은 아직 누르지 않은 **Connect**이며 '모의 거래 결과'나 '번들 매수'가 표시되지 않습니다. 안내 '사용 방법': 먼저 '모의 거래 결과'를 눌러 mainnet에서 번들 전체를 시뮬레이션(브로드캐스트 없음)하고 확인 후 '번들 매수'를 누릅니다. 지갑 연결 후에는 화면에 실제 나타나는 버튼대로 작업하고 지갑에서 확인하세요. 하단 요금은 **0.005 SOL**(단가)입니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="미연결 시 Connect와 요금"><figcaption><p>미연결 시 Connect와 요금 0.005 SOL만 보임. 모의·번들 매수 버튼은 연결 후 페이지 표시대로</p></figcaption></figure>

## 결과와 주의사항

* 내부 매수 → 마이그레이션 → 외부 매수가 같은 Bundle에서 전체 성공 또는 전체 실패입니다.
* 주소 상한과 결제 주체는 노란 바를 기준으로 하고 하단 Fee는 단가이며 총액은 안내 공식으로 추정합니다.
* 미연결 시 '모의 거래 결과', '번들 매수' 버튼이 나타나지 않습니다.
* 이 튜토리얼은 서명·제출 결과를 보여 주지 않습니다.

## 자주 묻는 질문

### Q: 내부·외부 마켓에 최대 몇 개 지갑인가요?

**A:** 노란 바: 내부 최대 12; 외부는 내부 1–4 / 5–8 / 9–12일 때 각각 6 / 4 / 2.

### Q: 서비스 요금은 누가 내고 어떻게 계산되나요?

**A:** 노란 바: Jito 팁과 0.005 SOL/지갑 서비스 요금을 첫 외부 지갑이 지불. 안내: 0.005 SOL × 전체 지갑 수(내부+외부, VIP 0.001)를 마이그레이션 거래에서 한 번에 지불; 하단 Fee는 단가.

### Q: '모의 거래 결과'가 안 보이는 이유는 무엇인가요?

**A:** 지갑 미연결 시 폼에는 Connect만 표시됩니다. 모의·번들 매수 문구는 노란 바/안내에 있으며 연결 후 페이지 실제 버튼대로 작업하세요.

### Q: DEX 선택이 있나요?

**A:** 빈 폼에는 DEX / PumpFun 선택기가 없습니다.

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
