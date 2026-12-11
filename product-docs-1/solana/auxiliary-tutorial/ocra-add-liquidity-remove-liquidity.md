---
description: 'Orca 공식 또는 GTokenTool에서 유동성을 생성·제거하는 보조 설명.'
---

# Orca 유동성 생성/제거(풀 추가) 튜토리얼

Orca는 Solana의 주요 DEX 중 하나입니다. Orca 공식 UI에서 풀을 추가하거나 GTokenTool [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)에서 **Orca**를 선택할 수 있습니다.

## 준비 사항

1. Solana 지갑. 플랫폼 요금(GTokenTool **0.08 SOL/풀**)과 Orca 측 계정/네트워크 수수료를 예약.
2. 대상 토큰과 기준 토큰 잔액. 스테이블 풀/집중 유동성 파라미터 의미를 이해.

## 진행 단계

### 권장: GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)을 엽니다.
2. **Orca**를 선택합니다.
3. 페이지에 따라 초기 가격과 예치 수량을 입력 → 서명. 자세한 내용은 [Orca 풀 생성 튜토리얼](../liquidity-management/orca-create-stable-liquidity.md)을 참고하세요.

### 공식 화면(보조)

1. [https://www.orca.so](https://www.orca.so)의 유동성/풀 입구(구 문서에는 `orca.so/create-pool`이 흔함)를 열고 지갑을 연결합니다. 토큰 정보를 입력합니다.

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. 토큰 쌍과 풀 유형을 선택하고 수량이나 가격 구간을 입력합니다.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. 거래를 확인하고 포지션 정보를 저장합니다. 유동성 / Portfolio에서 볼 수 있습니다.

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. 제거 시 포지션 페이지에서 유동성을 줄이거나 포지션을 닫으며 지갑 확인을 기준으로 합니다.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## 자주 묻는 질문

### Q: Raydium 풀과 함께 쓸 수 있나요?

**A:** 아닙니다. DEX마다 포지션이 통용되지 않으며 제거 시 올바른 플랫폼을 선택해야 합니다.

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
