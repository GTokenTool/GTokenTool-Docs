---
description: 'Raydium 표준/CPMM 등 공식 화면에서 풀 추가·제거 보조 설명, GTokenTool CreatePool과 대조.'
---

# Raydium V3 유동성 추가·제거 튜토리얼

커뮤니티 문서에서 'Raydium V3'는 보통 **OpenBook을 직접 만들 필요가 없고 수수료가 더 낮은 표준 풀(CPMM 등)** 경로를 뜻합니다. 구체적인 버튼 문구는 Raydium 공식 UI를 기준으로 하며, GTokenTool에서는 CreatePool의 **CPMM**(및 CLMM 등) 옵션에 해당합니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/AEkgk44asBI" %}

## 준비 사항

1. Solana 지갑. Raydium 요구에 따라 토큰의 동결/민팅 권한을 처리하세요(보통 동결 권한 포기 필요).
2. 풀 생성비(공식 CPMM 보통 약 **0.2 SOL** 규모)와 네트워크 수수료. GTokenTool은 플랫폼 **0.08 SOL/풀**을 별도로 받습니다.
3. 참고: 일부 제3자 스나이핑/대시보드 도구는 CPMM/CLMM 지원이 불완전합니다.

## 진행 단계

### 권장: GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)을 엽니다.
2. **CPMM**(표준 상수 곱) 또는 **CLMM**을 선택합니다.
3. 토큰 쌍과 수량/가격을 입력 → 서명. 자세한 내용은 [Raydium CPMM 튜토리얼](../liquidity-management/raydium-cpmm-create-liquidity.md), [CLMM 튜토리얼](../liquidity-management/raydium-clmm-create-liquidity.md)을 참고하세요.

### 공식 화면 풀 추가(보조)

1. [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/)(또는 공식 내비게이션의 유동성 입구)를 열고 지갑을 연결합니다. 오른쪽 위 설정에서 언어를 바꿀 수 있습니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. 생성 → 표준 AMM / CPMM을 선택합니다(집중 유동성은 CLMM을 선택하며 조작이 더 복잡합니다).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. 토큰 수량, 기준 수량, 출시 시간, 초기 가격을 입력 → 초기화 후 지갑 확인.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

출시 시간에 대해 Raydium은 보통 UTC와 로컬 시간대 대조를 제공합니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. 성공 안내의 풀 정보를 저장합니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### 유동성 제거

* 공식: Portfolio / 내 포지션에서 표준 풀을 찾아 비율대로 제거합니다.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* 또는 GTokenTool [유동성 제거](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)를 사용합니다.

미래 출시 시간을 설정했다면 출시 전에는 포지션이 보이지 않을 수 있습니다.

## 자주 묻는 질문

### Q: V3/CPMM이 구버전 V2보다 나은 점은 무엇인가요?

**A:** 보통 Market ID를 직접 만들 필요가 없고 풀 생성 비용이 낮으며 Token-2022 지원이 더 쉽습니다. 단점은 일부 구 도구 체인이 아직 적응하지 못했을 수 있습니다.

### Q: 동결 권한을 닫지 않았으면 어떻게 하나요?

**A:** [토큰 관리](https://sol.gtokentool.com/zh-CN/Token/management)에서 동결을 포기한 뒤 다시 시도하세요. 그래도 실패하면 캐시를 지우거나 네트워크를 바꿔 재시도하세요.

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
