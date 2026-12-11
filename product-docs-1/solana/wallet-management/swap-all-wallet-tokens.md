---
description: '지갑에서 선택한 토큰을 원클릭으로 SOL로 매도. 서비스 요금은 체결로 받은 SOL의 1%.'
---

# Solana 원클릭 전량 매도 튜토리얼

GTokenTool의 **원클릭 전량 매도** 도구는 지갑 보유 자산을 스캔하고 체크한 토큰을 SOL로 매도합니다. **지갑**(현재 연결)과 **개인키** 두 소스를 지원하며 '자동 선택 ≥ $'로 달러 가치 기준 일괄 선택할 수 있습니다.

플랫폼 서비스 요금: 거래별로 받은 SOL의 **1%**를 거래와 함께 차감하며 **스왑 실패 시 요금 없음**. 네이티브 SOL은 원래 지갑에 남고 SPL과 Token-2022를 지원합니다. 전량 매도는 빈 토큰 계정을 자동으로 닫지 않으며(계정당 약 0.00204 SOL 렌트) 별도 [렌트 회수](rent-withdrawal.md)가 필요합니다.

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) 또는 전량 매도할 지갑 개인키.
2. 네트워크 수수료와 서비스 요금을 낼 충분한 SOL.
3. 매도할 토큰에 유동성이 있는지 확인. 유동성이 없으면 스왑이 실패할 수 있습니다.
4. 네트워크는 **Solana Mainnet** 선택. 시연 스크린샷은 'Connect'로 표시되고 실제 연결이 안 되어 있을 수 있으므로 실제로는 연결하고 메인넷을 선택하세요.

## 진행 단계

### 1. 원클릭 전량 매도를 열고 소스 선택

페이지 [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)을 엽니다.

기본 '지갑' 모드: 현재 지갑을 연결한 뒤 '목록 새로고침'을 누릅니다.

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="원클릭 전량 매도 지갑 모드"><figcaption><p>소스 지갑: 지갑 / 개인키 두 모드</p></figcaption></figure>

'개인키' 모드를 쓰면 안내에 따라 개인키를 가져옵니다(신뢰할 수 없는 환경에서 작업하지 마세요).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="원클릭 전량 매도 개인키 모드"><figcaption><p>개인키 모드: 개인키 가져온 뒤 목록 새로고침</p></figcaption></figure>

### 2. 매도할 토큰 체크

목록에 토큰 심볼, 주소, 가치, 잔액이 표시됩니다. 직접 체크하거나 '자동 선택 ≥ $'를 설정하고 '선택'을 누릅니다(시연 값은 보통 1, 필요에 따라 변경). 페이지에 선택 토큰 수, 선택 가치, 지갑 총가치 등이 집계됩니다.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="토큰 목록과 자동 선택"><figcaption><p>토큰 목록, 자동 선택 임계값, 집계</p></figcaption></figure>

{% hint style="warning" %}
전량 매도는 실제 매도이며 슬리피지와 체결 실패 가능성이 있습니다. 목록이 맞는지 확인한 뒤 제출하고 큰 금액은 소액으로 먼저 시험하세요.
{% endhint %}

### 3. 확인 후 서명

요금 행(**요금: 1%**)을 확인하고 거래를 시작해 지갑에서 승인합니다. 실패한 스왑은 플랫폼 서비스 요금을 받지 않지만 네트워크 수수료는 발생할 수 있습니다.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="확인과 요금 행"><figcaption><p>집계와 요금 행: Connect 후 서명 제출</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 성공이 표시되고 SOL 잔액이 늘면 [Solscan](https://solscan.io)에서 확인할 수 있습니다.
* 서비스 요금은 체결로 받은 SOL의 1%입니다.
* 빈 계정은 자동으로 닫히지 않으므로 필요하면 렌트 회수를 사용하세요.

## 자주 묻는 질문

### Q: 모든 토큰을 강제로 매도하나요?

**A:** 아닙니다. 체크한 토큰만 매도하며 가치 임계값으로 일괄 선택할 수 있습니다.

### Q: SOL을 왜 남겨야 하나요?

**A:** 네트워크 수수료와 1% 서비스 요금을 내야 합니다. 잔액이 너무 적으면 제출하지 못할 수 있습니다.

### Q: 목록이 비어 있으면 어떻게 하나요?

**A:** '목록 새로고침'을 누릅니다. 그래도 비면 보유 자산이 없거나 노드 지연 또는 토큰이 일시적으로 거래 불가일 수 있습니다.

### Q: 거래가 실패하면 서비스 요금이 차감되나요?

**A:** 스왑 실패 시 플랫폼 서비스 요금은 없지만 온체인 Gas는 발생할 수 있습니다.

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
