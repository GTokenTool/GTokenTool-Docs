---
description: 'SOL과 WSOL을 1:1로 상호 전환. 페이지 표시 기간 한정 무료, 언랩은 전액만 지원.'
---

# WSOL 스왑 튜토리얼

GTokenTool의 **WSOL 스왑** 도구는 네이티브 SOL과 Wrapped SOL(WSOL)을 상호 전환하며 비율은 **1 SOL = 1 WSOL**이고 AMM을 거치지 않아 슬리피지가 없습니다. WSOL로 DeFi, 마켓 메이킹, 일괄 거래에 참여해야 하는 상황에 적합합니다.

페이지 요금은 **기간 한정 무료**(서비스 요금 없음)로 표시됩니다. 처음 SOL을 WSOL로 래핑하면 WSOL 토큰 계정이 자동 생성되어 약 **0.00204 SOL** 렌트가 잠기고 언랩 후 계정을 닫으면 반환됩니다. 메커니즘 제한으로 **WSOL → SOL은 전액 교환만** 가능합니다.

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 래핑 시 충분한 SOL(래핑 수량, 렌트, 네트워크 수수료 포함). 언랩 시 지갑에 WSOL이 있어야 합니다.
3. 네트워크는 **Solana Mainnet** 선택. 시연 스크린샷은 'Connect'로 표시되고 실제 연결이 안 되어 있을 수 있으므로 실제로는 연결하고 메인넷을 선택하세요.

## 진행 단계

### 1. WSOL 스왑을 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)을 엽니다.

기본 방향은 **SOL → WSOL**입니다.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="WSOL 래핑 양식"><figcaption><p>래핑 방향: 위 SOL, 아래 WSOL</p></figcaption></figure>

### 2. 수량 입력 후 래핑 확인

금액을 입력하거나 **25% / 50% / 75% / MAX**를 사용합니다. 환율이 1:1인지 확인하고 연결/확인을 누른 뒤 지갑에서 서명합니다.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="래핑 확인"><figcaption><p>1 SOL = 1 WSOL, 확인 후 서명</p></figcaption></figure>

### 3. 언랩(WSOL → SOL)으로 전환

가운데 '스왑' 화살표를 눌러 WSOL → SOL로 전환합니다. 퍼센트 버튼은 숨겨지고 페이지는 항상 'WSOL을 SOL로 교환할 때는 전액만 가능'이라고 안내합니다.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="WSOL 언랩 방향"><figcaption><p>WSOL → SOL로 전환(전액만)</p></figcaption></figure>

{% hint style="warning" %}
언랩은 전액만 가능합니다. WSOL 일부만 보내고 싶다면 다른 도구에서 먼저 처리하거나 필요한 수량만 래핑하세요.
{% endhint %}

### 4. 언랩 확인

확인 후 서명합니다. 언랩이 성공하고 WSOL 계정이 닫히면 이전에 잠긴 렌트가 반환됩니다.

## 결과와 주의사항

* 지갑의 SOL/WSOL 잔액이 예상대로 변하면 [Solscan](https://solscan.io)에서 확인할 수 있습니다.
* 요금은 페이지의 '기간 한정 무료'를 기준으로 하며 네트워크 수수료는 온체인에서 받습니다.
* 첫 래핑의 약 0.00204 SOL 렌트는 WSOL 계정을 닫을 때(전액 언랩) 반환됩니다.

## 자주 묻는 질문

### Q: 슬리피지가 있나요?

**A:** 없습니다. 1:1 래핑/언랩이며 AMM을 거치지 않습니다.

### Q: 언랩을 일부만 할 수 없는 이유는 무엇인가요?

**A:** WSOL 계정 메커니즘 때문이며 페이지가 전액 교환을 요구합니다.

### Q: 래핑 시 SOL이 조금 줄어드는 이유는 무엇인가요?

**A:** 래핑 수량 외에 처음 WSOL 계정을 만들 때 약 0.00204 SOL 렌트와 네트워크 수수료가 필요합니다.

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
