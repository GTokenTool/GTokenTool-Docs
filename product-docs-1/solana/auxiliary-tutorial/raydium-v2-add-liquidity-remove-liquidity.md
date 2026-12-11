---
description: 'Raydium 구버전(V2 / AMM) 공식 화면에서 유동성 생성·제거 보조 설명. GTokenTool CreatePool 우선 권장.'
---

# Raydium V2 유동성 생성·제거 튜토리얼

이 글은 **Raydium 공식 구버전 유동성 화면**(흔히 V2 / 표준 AMM, OpenBook 마켓 의존)에서 풀 추가와 제거의 대략적인 절차를 설명합니다. 주로 GTokenTool을 쓴다면 플랫폼 풀 생성 페이지를 바로 쓰는 것을 권장하며 요금과 단계는 현재 화면 기준입니다.

## 준비 사항

1. Phantom 등 Solana 지갑, 메인넷.
2. 대상 토큰은 보통 **동결 권한을 포기**해야 합니다(그렇지 않으면 공식 풀 생성이 `freeze authority enabled` 오류를 낼 수 있음). [토큰 관리](https://sol.gtokentool.com/zh-CN/Token/management)에서 처리할 수 있습니다.
3. 공식 구버전 V2 경로를 쓰면 보통 **OpenBook Market ID**가 먼저 필요합니다. GTokenTool에서는 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)에서 **AMM V4**를 선택하는 것을 우선 권장하며(절차가 마켓을 자동 생성) '마켓 ID 생성/조회' 문서 페이지를 따로 관리할 필요가 없습니다.
4. 공식 풀 생성비, 마켓 렌트, 네트워크 수수료를 예약하세요(Raydium/OpenBook 구성에 따라 달라지며 각 페이지 표시 기준).

## 진행 단계

### 권장: GTokenTool 원스톱 풀 생성

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)을 열고 **AMM V4**(또는 CPMM 등)를 선택해 [유동성 관리](../liquidity-management/)의 해당 튜토리얼대로 작업합니다. 플랫폼 서비스 요금은 **0.08 SOL/풀**입니다.

### 공식 V2 화면 풀 추가(보조)

1. Market ID를 준비한 뒤 Raydium 유동성 페이지를 엽니다(공식 도메인과 입구는 바뀔 수 있으므로 [raydium.io](https://raydium.io) 현재 내비게이션 기준, 구 문서에는 `v2.raydium.io/pools`가 흔함). Market ID를 저장하지 않았다면 Solana 탐색기에서 생성 해시를 검색해 거래 상세에서 찾을 수도 있습니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. 지갑 연결 → 풀 생성 → OpenBook 마켓 ID 입력.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. 양쪽 수량과 시작 시간 설정 → 초기화 확인. 보통 지갑에서 **여러 건**을 승인해야 하며 하나라도 빠지면 실패합니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. AMM / 풀 ID 저장. 출시 시간이 되지 않았으면 화면에 포지션이 보이지 않을 수 있습니다.

### 공식 화면 유동성 제거

1. Raydium 'Liquidity / Portfolio'에서 본인 포지션을 찾습니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. 제거를 선택하고 LP 수량이나 비율(MAX는 전액) 입력 → 지갑 확인.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

GTokenTool [유동성 제거](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)(서비스 요금 **0.005 SOL**)를 쓸 수도 있습니다.

## 결과와 주의사항

* 공식 UI가 가끔 멈추는 것은 흔한 일입니다. 오래 응답이 없으면 새로고침, 노드 교체, GTokenTool 사용을 고려하세요.
* Solana에서 '풀 잠금'의 일반적 방법은 중앙화 락업 플랫폼이 아니라 [LP 소각](../liquidity-management/burn-liquidity.md)이나 [락 생성](../lock/create-lock.md)입니다.

## 자주 묻는 질문

### Q: base token freeze authority enabled가 뜨면 어떻게 하나요?

**A:** 먼저 동결 권한을 포기한 뒤 풀을 다시 만드세요.

### Q: base lot size is zero가 뜨면 어떻게 하나요?

**A:** 기준 측 잔액이 부족하거나 수량이 너무 적습니다. 기준 토큰 수량을 높이세요.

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
