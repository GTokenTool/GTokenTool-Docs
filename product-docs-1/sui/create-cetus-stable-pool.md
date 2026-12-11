---
description: 'Sui Cetus 유동성 풀 생성: 토큰 쌍, 초기 가격, 풀 추가 수량 선택.'
---

# Sui Cetus 스테이블 풀 생성 튜토리얼

GTokenTool의 유동성 생성 도구로 Cetus에서 토큰 유동성 풀을 만들 수 있습니다. 지갑을 연결하고 기초·기준 토큰을 고른 뒤 초기 가격과 풀 추가 수량을 입력하고 확인하면 지갑 서명으로 풀 생성과 유동성 주입이 완료됩니다.

플랫폼 서비스 요금은 **1 SUI/건**이며 Cetus 공식 풀 생성비와 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 **두 토큰**(기초·기준)과 충분한 SUI.
3. 지갑에 두 토큰 잔액이 모두 충분해야 하며 하나라도 부족하면 추가에 실패합니다.

## 진행 단계

### 1. 유동성 생성을 열고 지갑 연결

유동성 생성: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. Sui Wallet(Slush) 사용을 권장합니다.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 기초 토큰과 기준 토큰 선택

* **기초 토큰**: 발행했거나 풀에 넣을 토큰(지갑 연결 후 지갑 토큰에서 선택);
* **기준 토큰**: 기준 토큰 드롭다운에서 SUI, USDC, USDT 선택.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="토큰 쌍 선택"><figcaption><p>토큰 쌍: 기초 토큰과 기준 토큰</p></figcaption></figure>

### 3. 초기 가격 설정

'출시 가격'은 기초 토큰 1개가 기준 토큰 몇 개인지를 뜻합니다. 예를 들어 `0.001`이면 기초 토큰 1개 가격이 기준 토큰 0.001입니다.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="초기 가격 설정"><figcaption><p>출시 가격: 기초 토큰 1개에 대응하는 기준 토큰 수량</p></figcaption></figure>

### 4. 풀 추가 수량 입력

기준 토큰 수량을 입력하면 초기 가격에 따라 기초 토큰 수량이 자동 계산되며 20% / 50% / 80% / 100% 단축 비율을 사용할 수도 있습니다.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="풀 추가 수량 입력"><figcaption><p>풀 추가 수량: 기준 토큰 입력 시 기초 토큰 자동 계산</p></figcaption></figure>

### 5. '생성'을 누르고 서명

토큰 쌍, 초기 가격, 수량, 페이지의 '요금 1 SUI'를 확인하고 생성 버튼을 눌러 지갑에서 거래를 확인하고 풀 생성비를 지불합니다.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="생성과 요금"><figcaption><p>요금 1 SUI 확인 후 버튼을 눌러 지갑 서명</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 거래 해시가 표시되고 Suiscan / Cetus에서 풀을 찾을 수 있으면 풀 생성 성공입니다.
* 초기 가격이 풀의 출시 가격을 결정하므로 제출 전 확인하세요. 풀 생성 후 가격은 풀 거래가 결정합니다.
* 두 토큰 잔액이 모두 충분해야 하며 하나라도 부족하면 실패합니다.
* 플랫폼 서비스 요금은 **1 SUI/건**이며 Cetus 공식 풀 생성비와 네트워크 Gas는 별도이고 페이지 안내를 기준으로 합니다.

## 자주 묻는 질문

### Q: 어떤 풀을 만드나요?

**A:** 이 도구는 Cetus에 유동성 풀을 만들며 페이지에 현재 요금과 지원 토큰 쌍이 표시됩니다.

### Q: 초기 가격은 어떻게 입력하나요?

**A:** 기초 토큰 1개가 기준 토큰 몇 개인지 입력합니다. 예를 들어 기초 토큰 1개 가격이 0.01 USDT면 0.01을 입력합니다.

### Q: 풀 생성이 실패하면 어떻게 하나요?

**A:** 두 토큰 잔액 부족, 초기 가격 이상, 네트워크 혼잡이 흔합니다. 잔액을 보충하고 파라미터를 확인한 뒤 재시도하세요.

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
