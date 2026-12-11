---
description: 'Sui Cetus 유동성 풀 생성 및 초기 유동성 주입(CLMM).'
---

# Sui Cetus 풀 생성 및 유동성 추가 튜토리얼

Cetus는 Sui 생태계의 큰 DEX로 Uniswap V3와 유사한 CLMM(집중 유동성 마켓 메이커)을 핵심 프로토콜로 사용합니다. 이 글은 Cetus에서 유동성 풀을 만들고 초기 유동성을 주입하는 전체 흐름을 보여 줍니다.

참고: Cetus는 AMM 풀을 만들 수 없고 CLMM 풀만 만들 수 있습니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치 및 백업 완료: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 Gas용 충분한 SUI.
3. 토큰 쌍을 이룰 두 토큰과 초기 유동성을 주입할 충분한 잔액.

<figure><img src="../.gitbook/assets/image (443).png" alt=""><figcaption></figcaption></figure>

## 진행 단계

### 1. 지갑 연결

Cetus 공식 웹사이트 [https://app.cetus.zone/](https://app.cetus.zone/)를 열고 오른쪽 위 '지갑 연결'을 누릅니다.

<figure><img src="../.gitbook/assets/image (448).png" alt=""><figcaption></figcaption></figure>

사용하는 지갑 앱을 선택합니다.

<figure><img src="../.gitbook/assets/Snipaste_2026-12-09_18-45-39.png" alt=""><figcaption></figcaption></figure>

연결 후 오른쪽 위에 지갑 주소가 표시됩니다. 왼쪽 위 **Earn** → **Pools**를 누르거나 [https://app.cetus.zone/pools](https://app.cetus.zone/pools)를 엽니다.

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/image (449).png" alt=""><figcaption></figcaption></figure>

### 2. 풀 생성 페이지로 이동

<figure><img src="../.gitbook/assets/image (450).png" alt=""><figcaption></figcaption></figure>

### 3. 토큰 쌍 선택

<figure><img src="../.gitbook/assets/image (452).png" alt=""><figcaption></figcaption></figure>

토큰 쌍 편집: 바꿀 토큰을 클릭해 다른 토큰을 선택하고 주소를 입력해 찾을 수 있습니다. 예시는 SUI와 GToken(자체 발행 토큰)입니다.

<figure><img src="../.gitbook/assets/image (453).png" alt=""><figcaption></figcaption></figure>

선택 후 continue를 눌러 다음으로 진행합니다.

<figure><img src="../.gitbook/assets/image (456).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (457).png" alt=""><figcaption></figcaption></figure>

### 4. 예치 수량 선택 및 토큰 주입

예치 수량을 지정하면 생성 완료 시 해당 토큰이 풀에 들어갑니다.

<figure><img src="../.gitbook/assets/image (458).png" alt=""><figcaption></figcaption></figure>

생성을 클릭합니다.

<figure><img src="../.gitbook/assets/image (459).png" alt=""><figcaption></figcaption></figure>

방금 설정한 풀 정보를 확인하고 이상이 없으면 버튼을 클릭합니다.

<figure><img src="../.gitbook/assets/image (461).png" alt=""><figcaption></figcaption></figure>

지갑 거래 확인이 뜹니다.

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

거래를 확인하면 풀 생성과 유동성 추가가 완료됩니다.

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. 새 풀 조회

첫 단계 페이지로 돌아가 토큰 주소를 입력하고 '모든 풀'을 누릅니다. Cetus 프런트엔드는 보통 새 풀 표시까지 약 3분이 걸립니다.

<figure><img src="../.gitbook/assets/image (465).png" alt=""><figcaption></figcaption></figure>

## 결과와 주의사항

* 풀이 Cetus에 표시되고 지갑에 LP 포지션이 생기면 생성 성공입니다.
* Cetus는 CLMM 풀만 만들 수 있으며 초기 가격과 구간 설정이 유동성 배치를 결정합니다.
* 네트워크와 지갑이 일치하고 Gas가 충분해야 하며 Cetus 측 수수료와 규칙은 Cetus 페이지 안내를 기준으로 합니다.
* 제출 전 토큰 쌍, 가격, 수량을 확인하세요.

## 자주 묻는 질문

### Q: AMM 풀을 만들 수 있나요?

**A:** Cetus는 CLMM 풀만 생성할 수 있습니다.

### Q: 풀이 바로 보이지 않는 이유는 무엇인가요?

**A:** Cetus 프런트엔드 캐시 때문에 보통 약 3분 후 표시됩니다.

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
