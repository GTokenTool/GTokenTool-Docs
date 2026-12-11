---
description: '현재 지갑의 토큰 계정을 닫아 렌트 회수. 서비스 요금은 회수액의 5%.'
---

# Solana 렌트 회수 튜토리얼

Solana에서는 토큰 계정마다 약 **0.00204 SOL**의 렌트가 잠깁니다. GTokenTool의 **렌트 회수** 도구는 비어 있거나 더 이상 필요 없는 토큰 계정을 스캔해 닫고 렌트를 지갑으로 돌려줍니다. Token-2022를 지원합니다. 페이지는 '현재 지갑'과 '지갑 일괄 가져오기' 두 모드를 제공하며 일괄 사용법은 [렌트 일괄 회수 튜토리얼](rent-bulk-withdrawal.md)을 참고하세요.

서비스 요금은 회수액의 **5%**(계정당 약 **0.0001 SOL**)입니다. 지갑 잔액이 **0.001 SOL**보다 커야 회수할 수 있습니다(네트워크 수수료 지불용).

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 토큰을 받은 적이 있고 비어 있거나 닫을 수 있는 계정이 있는 지갑.
3. 네트워크 수수료를 낼 최소 약 **0.001 SOL** 여유.
4. 네트워크는 **Solana Mainnet** 선택. 시연 스크린샷은 'Connect'로 표시되고 실제 연결이 안 되어 있을 수 있으므로 실제로는 연결하고 메인넷을 선택하세요.

## 진행 단계

### 1. 렌트 회수를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)을 엽니다.

**Solana Mainnet**을 선택하고 'Connect'를 누릅니다. 기본은 '현재 지갑' 탭입니다.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="렌트 회수 현재 지갑"><figcaption><p>계정 닫기-렌트 회수(현재 지갑)</p></figcaption></figure>

### 2. 안전 안내를 읽고 계정 필터링

먼저 '안전 안내, 먼저 한 번 읽어 주세요'를 여세요.

1. 빈 계정 회수는 보통 영향이 없어 해당 렌트를 안심하고 받을 수 있습니다.
2. **비어 있지 않은 계정**을 회수하면 먼저 Token이나 NFT를 소각한 뒤 닫으므로 가치가 없는지 확인하세요.
3. 회수액은 계정을 닫는 것에서 나오며 계정 내 토큰 수와 무관합니다(1개든 10만 개든 렌트는 같음).
4. 예상 금액은 실제와 약간 다를 수 있으며 체결 기준입니다.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="안전 안내"><figcaption><p>안전 안내 팝업</p></figcaption></figure>

'전체 / 비어 있는 계정' 필터로 걸러 '전체 선택' 또는 항목별 체크를 합니다. '빈 계정 회수'를 켜면 빈 계정도 함께 닫습니다.

### 3. 확인 후 회수 서명

'예상 회수'와 닫을 계정 수를 확인하고 페이지 버튼으로 회수를 시작한 뒤 지갑에서 확인합니다. 요금 행에 이번 서비스 요금이 5%라고 표시됩니다.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="토큰 목록과 빈 계정 회수"><figcaption><p>토큰 목록과 '빈 계정 회수' 스위치</p></figcaption></figure>

{% hint style="danger" %}
비어 있지 않은 계정은 소각 후 되돌릴 수 없습니다. 목록에 아직 가치 있는 토큰이나 NFT가 없는지 다시 확인하세요.
{% endhint %}

### 4. 여러 개인키를 일괄 처리할 때

'지갑 일괄 가져오기' 탭으로 전환하면(URL이 `rentRecovery?mode=batch`로 바뀜) 절차는 일괄 튜토리얼을 참고하세요. [일괄 입구](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)로 들어갈 수도 있습니다(같은 페이지의 일괄 모드로 이동).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="지갑 일괄 가져오기 탭"><figcaption><p>같은 페이지의 '지갑 일괄 가져오기' 모드</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 회수 성공이 표시되고 지갑 SOL이 늘면 [Solscan](https://solscan.io)에서 거래를 확인할 수 있습니다.
* 닫은 계정마다 약 **0.00204 SOL**이 반환되며 그중 약 5%가 서비스 요금입니다.
* USDC 등의 규칙은 일괄 모드 페이지 안내를 기준으로 하며 현재 지갑 모드는 목록의 선택 가능 계정을 기준으로 합니다.

## 자주 묻는 질문

### Q: Solana 계정 렌트란 무엇인가요?

**A:** 각 토큰 계정이 유지되려면 일정 SOL이 잠기며 계정을 닫으면 그 렌트를 돌려받습니다.

### Q: 빈 계정과 비어 있지 않은 계정의 차이는 무엇인가요?

**A:** 빈 계정은 잔액이 0이라 닫으면 렌트를 회수합니다. 비어 있지 않은 계정은 잔액을 먼저 소각한 뒤 닫으며 이 과정은 되돌릴 수 없습니다.

### Q: 잔액 부족이 뜨는 이유는 무엇인가요?

**A:** 지갑에 네트워크 수수료를 낼 약 0.001 SOL 이상이 있어야 합니다. 소량 SOL을 입금한 뒤 다시 시도하세요.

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
