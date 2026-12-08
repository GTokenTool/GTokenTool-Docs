---
description: 'Solana 일괄 전송: 한 번 서명으로 여러 주소에 SOL 또는 SPL 토큰을 보냅니다.'
icon: list
---

# Solana 일괄 전송 튜토리얼

GTokenTool 일괄 전송 도구는 **하나의 지갑**에서 여러 주소로 SOL 또는 SPL 토큰을 보냅니다. 토큰을 입력하고 수신 주소·수량을 붙여넣거나 업로드한 뒤 확인 후 배치로 서명하세요. 에어드롭, 리워드 배포, 다지갑 자금 이동에 적합합니다.

플랫폼 수수료는 **거래당 0.004 SOL**입니다. SOL은 거래당 최대 **19**개 주소, SPL은 최대 **8**개입니다. 주소가 많으면 여러 거래로 나뉘며 여러 번 서명해야 합니다.

## 동영상 튜토리얼

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## 준비 사항

1. Solana 지갑 ([Phantom 지갑 설치 가이드](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 보낼 SOL 또는 SPL 토큰과 수신 주소 목록.
3. 지갑에 SOL을 충분히 남겨 두세요. 서비스 수수료·네트워크 수수료 외에, 새 주소로 SOL을 보내면 약 **0.001 SOL** 렌트가 필요합니다.
4. 네트워크는 **Mainnet(Main)** 을 선택하세요. 데모 스크린샷은 「Connect」만 보일 수 있습니다. 실제로는 지갑을 연결하고 메인넷을 사용하세요.

## 진행 단계

### 1. 일괄 전송 열고 지갑 연결

페이지 열기: [https://sol.gtokentool.com/ko/batchTool/batchTransfer](https://sol.gtokentool.com/ko/batchTool/batchTransfer)

오른쪽 위에서 **Solana Mainnet**을 고른 뒤 「Connect」를 클릭하세요. 연결되면 확인 영역에 잔액 등이 보입니다.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="일괄 전송 폼(자산 전송 / 받는 사람 / 확인)"><figcaption><p>일괄 전송 폼(자산 전송 / 받는 사람 / 확인)</p></figcaption></figure>

### 2. 보낼 자산 선택

「자산 전송」에 토큰 Mint 주소를 입력하세요. **비우면 SOL을 전송합니다**. 입력 후 잔액이 표시됩니다. SPL Token-2022 수수료 토큰도 지원합니다.

새 주소가 처음 SOL을 받으면 약 **0.001 SOL** 렌트가 필요합니다. 새 주소로 SOL을 보낼 때는 **0.002 SOL**보다 크게 보내는 것이 좋습니다.

### 3. 수신 주소와 수량 입력

「받는 사람」 편집기에 한 줄씩 입력하세요:

```
주소,수량
```

주소만 붙여 넣은 뒤 「금액 자동 입력」로 수량을 채울 수도 있습니다.

* **파일 업로드**: 주소 또는 `주소,수량` 목록 가져오기
* **지우기**: 편집기 비우기
* **+ 무작위 주소**: 예시용 무작위 주소 생성(실제 전송 전 진짜 주소로 교체)

중복이 제거되며 「총 지갑 수」가 표시됩니다. 오른쪽 「확인」에 필요 합계·잔액·주소 수가 요약됩니다.

### 4. 수량 자동 입력(선택)

「금액 자동 입력」를 클릭한 뒤 선택:

* **모두 같은 금액**: 모든 주소에 동일 수량
* **범위 내 무작위**: 최소/최대 사이에서 주소마다 무작위 수량

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="자동 입력: 동일 금액"><figcaption><p>자동 입력: 동일 금액</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="자동 입력: 범위 랜덤"><figcaption><p>자동 입력: 범위 랜덤</p></figcaption></figure>

### 5. 확인 후 전송

오른쪽 요약을 확인한 뒤 「Connect」 옆 전송 버튼을 누르세요(연결 후에는 트랜잭션 전송). 지갑에서 배치마다 승인합니다.

* SOL: 거래당 최대 19개 주소
* SPL: 거래당 최대 8개 주소

한도를 넘으면 여러 번 서명해야 합니다. 완료 후 결과가 표시됩니다.

{% hint style="info" %}
개인키와 서명은 브라우저(프론트엔드)에서만 처리되며 플랫폼은 개인키를 저장하지 않습니다. 불안하면 소액의 새 지갑을 사용하세요.
{% endhint %}

## 결과 및 주의사항

* 페이지에 성공이 뜨고 [Solscan](https://solscan.io)에서 tx 해시 또는 수신 주소로 확인되면 해당 배치가 온체인입니다.
* 수수료·한도는 페이지 하단 안내를 따릅니다(현재 0.004 SOL/거래, SOL 19, SPL 8).
* 새 SOL 수신 주소는 렌트가 발생합니다. 금액이 너무 작으면 이후 전송이 어려울 수 있습니다.

## 자주 묻는 질문

### Q: 주소마다 다른 수량을 보낼 수 있나요?

**A:** 가능합니다. `주소,수량`으로 입력하거나 「범위 내 무작위」를 사용하세요.

### Q: 수신 주소는 어떻게 가져오나요?

**A:** 직접 붙여 넣거나 파일을 업로드하세요. 주소만 있는 목록과 `주소,수량` 모두 지원합니다.

### Q: 주소와 잔액이 맞는데 실패하는 이유는?

**A:** 노드·네트워크 흔들림인 경우가 많습니다. RPC를 바꾸고 새로고침 후 재시도하세요. 서비스 수수료·네트워크 수수료용 SOL도 확인하세요.

## GTokenTool 연결

* **Telegram**: [공식 그룹 참여](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **Docs**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **GitHub**: [GitHub 저장소](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [YouTube 구독](https://www.youtube.com/@GTokenTool)

> **위험 고지 및 면책**
>
> GTokenTool은 사전 고지 없이 본 고지를 수정·변경·취소할 수 있습니다.
>
> 본 정보는 참고용입니다. GTokenTool은 플랫폼의 가상자산·상품·프로모션을 추천하거나 보장하지 않습니다. 가격 변동성이 크며 큰 위험이 따릅니다. **신중히 투자하세요.**
