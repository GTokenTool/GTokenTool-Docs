---
description: 'Solana 일괄 수거: 여러 지갑의 SOL 또는 토큰을 하나의 수취 주소로 모으기.'
---

# Solana 일괄 수거 튜토리얼

GTokenTool의 일괄 수거 도구는 **여러 지갑**의 SOL 또는 SPL 토큰을 **같은 수취 주소**로 보냅니다. 수거할 지갑을 가져온 뒤 '전액 전송 / 수거 수량 / 잔액 유지' 방식을 선택해 일괄 실행하면 개별 이체 수고를 줄일 수 있습니다.

플랫폼 서비스 요금은 **0.0005 SOL/주소**(실제 수거 주소 기준)입니다. 페이지 설명에 따르면 거래당 약 **8**개 SOL 지갑 또는 약 **5**개 토큰 지갑을 묶을 수 있으며 구체적인 값은 제출 전 페이지 안내를 기준으로 합니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)). 페이지 연결과 결과 확인에 사용합니다.
2. 수거할 지갑 개인키(또는 '로컬 지갑 도우미'에 저장된 지갑)와 최종 수취 주소.
3. 각 발신 지갑에 네트워크 수수료를 낼 소량 SOL. 서비스 요금은 수거 주소 기준으로 받습니다.
4. 네트워크는 **Mainnet(Main)** 선택. 시연 스크린샷은 'Connect'로 표시될 수 있으므로 실제로는 연결하고 메인넷을 선택하세요.
5. 개인키를 가져오기 전에 금액이 작은 수거 전용 지갑을 권장합니다. 개인키는 프런트엔드 서명에만 쓰이고 서버에 업로드되지 않지만 기기·환경 보안은 직접 관리하세요.

## 진행 단계

### 1. 일괄 수거 페이지 열기

페이지 [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)을 엽니다.

오른쪽 위에서 **Solana Mainnet**을 선택하고 필요하면 'Connect'로 지갑을 연결합니다.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="일괄 수거 페이지 상단"><figcaption><p>일괄 수거: 수취 설정과 지갑 목록</p></figcaption></figure>

### 2. 수취 주소와 수거 토큰 입력

* **수취 주소**: 수거 후 자산이 들어갈 주소. 반드시 확인하세요.
* **토큰 Mint**: 수거할 토큰 주소. **비우면 SOL 수거**. Token-2022(수수료형 토큰 포함) 지원, 설명은 페이지 안내 기준.

### 3. 수거할 지갑 가져오기

지갑 목록에서 '지갑 가져오기'를 누릅니다. 선택:

* **로컬 지갑 도우미**: 본 기기에 저장된 지갑 사용
* **수동 가져오기**: 개인키 붙여 넣기 또는 업로드(한 줄에 하나)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="지갑 가져오기 메뉴"><figcaption><p>지갑 가져오기 입구</p></figcaption></figure>

처음 수동 가져오기 시 페이지가 보안 설명을 띄웁니다. 개인키는 로컬 서명에만 쓰이고 플랫폼에 저장되지 않으며, Web3 환경에는 여전히 위험이 있으니 전용 소액 지갑을 쓰고 공식 사이트인지 확인하라고 안내합니다.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="가져오기 보안 안내"><figcaption><p>가져오기 전 보안 안내</p></figcaption></figure>

가져오기 팝업에서 개인키를 붙여 넣거나 파일을 업로드하고, 로컬 지갑 도우미에 함께 저장할지 선택한 뒤 확인합니다.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="지갑 수동 가져오기 팝업"><figcaption><p>지갑 수동 가져오기</p></figcaption></figure>

가져오면 목록에 주소, SOL 잔액 등이 표시됩니다. '새로고침'으로 잔액을 갱신하고 삭제로 필요 없는 지갑을 제거할 수 있습니다.

### 4. 수거 방식 선택

'수거 방식 선택'에서 하나를 고릅니다(충돌 설정을 동시에 하지 마세요).

* **전액 전송 / 전액 수거**: 해당 토큰(또는 SOL)의 사용 가능 잔액을 최대한 전송
* **수거 수량**: 지갑마다 고정 수량 전송
* **잔액 유지**: 지갑마다 지정 수량을 남기고 나머지 전송

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="수거 방식 전액 전송"><figcaption><p>수거 방식: 전액 전송</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="수거 방식 지정 수량 또는 잔액 유지"><figcaption><p>수거 방식: 수거 수량 / 잔액 유지(요금 0.0005 SOL/주소)</p></figcaption></figure>

### 5. 지갑 체크 후 수거 실행

참여할 지갑을 체크하고 '수거'를 누릅니다. 시스템이 수취 주소를 다시 확인하게 합니다. **온체인은 되돌릴 수 없으니 신중히 확인하세요.** 확인 후 실행 완료를 기다리고 새로고침으로 수취 주소에 잔액이 도착했는지 확인할 수 있습니다.

{% hint style="warning" %}
수취 주소가 맞는지 확인한 뒤 실행하세요. 개인키는 프런트엔드 서명에만 쓰입니다. 보안이 걱정되면 새 지갑으로 소액 시험 후 일괄 작업하세요.
{% endhint %}

## 결과와 주의사항

* 목록 잔액이 줄고 수취 주소 잔액이 늘며 Solscan에서 해당 거래를 찾을 수 있으면 수거가 성공한 것입니다.
* 요금은 **0.0005 SOL/주소**이며 패키징 규모는 건당 약 8개 SOL 지갑 또는 5개 토큰 지갑으로 페이지 기준입니다.
* 발신 지갑 SOL이 네트워크 수수료를 감당하지 못하면 해당 주소가 실패할 수 있으며 SOL을 보충한 뒤 실패 항목을 재시도할 수 있습니다.

## 자주 묻는 질문

### Q: 일부 주소 수거가 실패하는 이유는 무엇인가요?

**A:** 해당 지갑 SOL이 네트워크 수수료를 낼 만큼 충분하지 않거나 당시 네트워크 혼잡이 흔한 원인입니다. 실패 주소에 소량 SOL을 보충하고 새로고침 후 다시 시도하세요.

### Q: 개인키가 플랫폼에 저장되나요?

**A:** 아닙니다. 서명은 프런트엔드에서 완료되고 플랫폼은 개인키를 저장하지 않습니다. 그래도 전용 소액 지갑을 쓰고 URL이 공식 사이트인지 확인하세요.

### Q: Token-2022도 수거할 수 있나요?

**A:** 가능합니다. 페이지는 Token-2022(수수료 토큰 포함)를 지원하며 구체적인 호환 설명은 폼 옆 안내를 기준으로 합니다.

## GTokenTool 연결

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
