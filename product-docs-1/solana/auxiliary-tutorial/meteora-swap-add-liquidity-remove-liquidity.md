---
description: 'Meteora 공식 화면 또는 GTokenTool에서 DLMM / DAMM 유동성을 생성·제거하는 보조 튜토리얼.'
---

# Meteora swap 풀 추가/제거 튜토리얼

Meteora는 Solana의 유동성 인프라(동적 풀, DLMM 등)를 제공합니다. 풀을 만들면 토큰이 Jupiter 등 애그리게이터에 라우팅될 기회가 생깁니다(노출 여부는 Jupiter 규칙과 풀 품질에 따름).

## 준비 사항

1. Solana 지갑과 충분한 대상 토큰, 기준 토큰(SOL/USDC 등).
2. 애그리게이터 등재가 더 쉽도록 하려면 유동성 규모 등 상대 요건을 충족해야 합니다(Jupiter 문서 기준).
3. GTokenTool CreatePool에서 **DLMM** 또는 **DAMM V2**를 바로 선택할 수도 있습니다.

## 진행 단계

### 권장: GTokenTool

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)을 열고 **DLMM** 또는 **DAMM V2**를 선택해 해당 튜토리얼대로 입력합니다. 플랫폼 요금 **0.08 SOL/풀**.

### 공식 화면(보조)

1. Meteora 앱 [https://app.meteora.ag](https://app.meteora.ag)을 엽니다(풀 유형 입구는 공식 내비게이션 기준). Create Pool / 풀 생성을 찾습니다.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Create Pool을 선택하고 프로젝트에 맞는 풀 유형(변동 풀 / 스테이블 풀 등)을 고릅니다. 일부 밈 옵션은 유동성을 영구 잠글 수 있으므로 설명을 꼼꼼히 읽으세요.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Base(본인 토큰)와 Quote(SOL/USDC 등)를 선택하고 초기 수량을 입력해 가격을 정합니다.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. 지갑 확인 후 풀 페이지로 들어가 Deposit / Withdraw / Swap으로 관리할 수 있습니다.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### 풀 제거

공식 풀 페이지에서 **Withdraw**를 선택하거나 GTokenTool [유동성 제거](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)를 사용합니다(DAMM V2 등은 풀 유형을 정확히 선택).

## 자주 묻는 질문

### Q: 유동성 500달러를 반드시 채워야 하나요?

**A:** 구 문서의 'Jupiter에 더 쉽게 오르기' 위한 경험적 기준이며 온체인 필수 풀 생성 조건이 아닙니다. Jupiter 최신 상장/라우팅 요건을 기준으로 하세요.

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
