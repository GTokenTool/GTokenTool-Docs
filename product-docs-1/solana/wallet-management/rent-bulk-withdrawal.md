---
description: '렌트 회수 페이지의 지갑 일괄 가져오기 모드에서 계정을 일괄 닫고 렌트 회수. 서비스 요금 5%.'
---

# Solana 렌트 일괄 회수 튜토리얼

일괄 렌트 회수는 '현재 지갑' 렌트 회수와 **같은 도구**의 다른 탭입니다. 일괄 입구를 열면 다음으로 이동합니다.

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery`도 위 주소로 리다이렉트됩니다.)

이 모드에서는 여러 지갑 개인키를 가져와 한 번에 스캔하고 유휴 계정을 닫습니다. 서비스 요금은 여전히 회수액의 **5%**입니다. 페이지 안내: 주소마다 약 **0.00001 GAS**가 필요하고 잔액이 **0.001 SOL**보다 커야 회수 가능; **대납 지갑 사용 권장**, 대납 지갑이 GAS를 지불. **USDC는 회수되지 않습니다.**

## 영상 튜토리얼

{% embed url="https://youtu.be/gRyFP1W362k" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)). 연결과 (선택) Gas 대납에 사용.
2. 회수할 지갑 개인키 목록(한 줄에 하나) 또는 업로드 파일.
3. 대납 지갑 또는 각 회수 지갑에 충분한 SOL(대납 권장).
4. 네트워크는 **Solana Mainnet** 선택. 시연 스크린샷은 실제 연결이 안 되어 있을 수 있으므로 실제로는 메인넷을 선택하세요.

## 진행 단계

### 1. 일괄 모드 열기

[https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)을 엽니다.

'지갑 일괄 가져오기' 탭인지 확인합니다. 제목은 여전히 '계정 닫기-렌트 회수'이고 부제는 유휴 계정을 일괄 닫아 렌트를 회수한다는 내용입니다.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="렌트 일괄 회수 양식"><figcaption><p>지갑 일괄 가져오기: 서비스 요금, 지갑 가져오기, 모든 계정 닫기</p></figcaption></figure>

[렌트 회수](rent-withdrawal.md) 페이지에서 탭을 전환해 들어갈 수도 있습니다.

### 2. 지갑 가져오기

'지갑 가져오기'를 누르고 '로컬 지갑 도우미' 또는 '지갑 수동 가져오기'를 선택합니다. 수동 가져오기 시 행별로 개인키를 붙여 넣거나 파일을 업로드하며 시스템이 중복을 제거하고 '로컬 지갑 도우미에 함께 저장'을 체크할 수 있습니다.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="일괄 가져오기 팝업"><figcaption><p>지갑 가져오기 팝업(한 줄에 개인키 하나)</p></figcaption></figure>

{% hint style="warning" %}
개인키는 로컬에서만 서명됩니다. 개인키가 관련된 기능을 쓴 뒤에는 지갑을 교체하는 것을 권장하며 번거롭다고 보안을 소홀히 하지 마세요.
{% endhint %}

가져온 뒤 지갑 주소, 전체 계정, 빈 계정, 수령 가능 SOL, 상태, 잔액 등을 볼 수 있습니다. '지갑 새로고침'으로 다시 스캔할 수 있습니다.

### 3. 닫을 범위 선택

기본은 빈 계정 처리입니다. '모든 계정 닫기'를 켜면 스캔한 모든 계정을 닫으며 **비어 있지 않은 계정은 안의 토큰을 먼저 소각**합니다. 가치가 없는지 확인한 뒤 켜세요.

### 4. Gas 대납과 수취 주소(권장)

'Gas 대납(권장)'을 켜고 잔액이 충분한 지갑으로 각 주소에 필요한 GAS를 지불합니다.

'수취 주소'로 회수한 SOL을 지정 주소에 보낼 수 있으며 비우면 해당 계정으로 돌아갑니다. '현재 지갑'을 선택할 수도 있습니다.

### 5. 회수 확인

집계(전체 계정 수, 수령 가능 SOL, 선택 수 등)를 확인하고 '회수'를 눌러 서명을 완료합니다. 완료 후 '지갑 새로고침'으로 상태를 확인합니다.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="일괄 지갑 목록"><figcaption><p>지갑 목록: 주소, 계정 수, 수령 가능 SOL, 상태</p></figcaption></figure>

{% hint style="danger" %}
1. 비어 있지 않은 계정을 닫으면 토큰/NFT가 소각되어 되돌릴 수 없습니다.
2. 회수액은 계정 내 토큰 수와 무관하고 닫힌 계정에서 반환되는 렌트에만 관련됩니다.
3. 예상과 실제가 약간 다를 수 있습니다.
4. 주소마다 약 0.00001 GAS가 필요하고 잔액이 0.001 SOL보다 커야 하며 대납을 권장합니다.
5. USDC는 회수되지 않습니다.
{% endhint %}

## 결과와 주의사항

* 상태가 갱신되고 SOL이 입금되면(원 주소 또는 지정 수취 주소) [Solscan](https://solscan.io)에서 확인할 수 있습니다.
* 서비스 요금 5%, 구체적인 값은 페이지 '요금' 행을 기준으로 합니다.
* '현재 지갑' 모드와 같은 계정 닫기 로직을 공유하며 여러 개인키 일괄 처리를 지원합니다.

## 자주 묻는 질문

### Q: 렌트를 한 주소로 모을 수 있나요?

**A:** 가능합니다. '수취 주소'를 입력하면 되고 비우면 각 계정으로 돌아갑니다.

### Q: 가져온 지갑에 SOL이 없어도 회수할 수 있나요?

**A:** Gas 대납을 켜고 대납 지갑이 네트워크 수수료를 지불하면 가능합니다. 대납 지갑 잔액이 충분해야 합니다.

### Q: '현재 지갑' 렌트 회수와 무엇이 다른가요?

**A:** 같은 페이지의 두 탭입니다. 현재 지갑은 연결된 지갑을 처리하고 일괄 모드는 여러 개인키를 한 번에 처리합니다.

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
