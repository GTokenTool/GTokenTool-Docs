---
description: 'Sui Cetus 유동성 추가·제거: 기존 풀에서 포지션 증감.'
---

# Sui Cetus 유동성 추가·제거 튜토리얼

이 글은 Cetus의 기존 유동성 풀에서 유동성을 추가하거나 제거하는 방법을 보여 줍니다. 작업 전에 지갑이 올바른 네트워크에 연결되어 있고 Gas를 낼 잔액이 충분한지 확인하세요.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치 및 백업 완료: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑을 메인넷으로 전환하고 Gas용 충분한 SUI.
3. 유동성을 추가할 토큰 또는 이미 풀에 보유한 포지션.

## 진행 단계

### 1. 풀 조회

[https://app.cetus.zone/pools](https://app.cetus.zone/pools)를 엽니다.

{% embed url="https://app.cetus.zone/pools" %}

토큰 주소를 입력하고 '모든 풀'을 누릅니다.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

생성한 풀 정보를 조회할 수 있고 항목을 클릭하면 풀 상세 페이지로 들어갑니다.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. 유동성 추가

보통 기본 슬리피지를 그대로 사용합니다. 추가할 유동성 수량을 선택하고 유동성 추가를 눌러 지갑에서 거래를 확인하면 완료됩니다.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. 유동성 제거

보통 기본 슬리피지를 사용하며 지정 수량(회수할 토큰 수량) 또는 비율로 제거할 수 있습니다.

선택 후 아래 버튼을 눌러 지갑에서 거래를 확인하면 제거가 완료됩니다.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## 결과와 주의사항

* 지갑에서 거래를 확인하면 추가·제거가 즉시 온체인에 기록되며 Cetus 풀 페이지에서 포지션 변화를 볼 수 있습니다.
* 지갑 네트워크가 풀 네트워크와 일치하고 Gas 잔액이 충분해야 합니다.
* 이 흐름은 Cetus 서드파티 플랫폼에서 완료되며 슬리피지, 수수료 등급, 규칙은 Cetus 페이지 안내를 기준으로 합니다.
* 유동성 제거 전 수량과 비율을 확인하고 온체인 거래는 확인 후 취소할 수 없습니다.

## 자주 묻는 질문

### Q: 유동성 추가가 실패하면 어떻게 하나요?

**A:** 잔액 부족, 네트워크 불일치, 슬리피지 너무 낮음이 흔합니다. 잔액 보충, 네트워크 전환, 슬리피지 상향 후 재시도하세요.

### Q: 일부 유동성만 제거할 수 있나요?

**A:** 가능합니다. 지정 수량 또는 비율로 제거할 수 있습니다.

### Q: 받은 토큰 수량이 예상과 다른 이유는 무엇인가요?

**A:** 풀 가격과 슬리피지의 영향이며 실제 입금은 온체인 거래 결과를 기준으로 합니다.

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
