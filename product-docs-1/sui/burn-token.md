---
description: 'Sui 체인 토큰 소각: 토큰 관리 페이지에서 보유 토큰을 소각.'
---

# Sui 토큰 소각 튜토리얼

GTokenTool의 Sui 토큰 관리 페이지에는 소각 기능이 내장되어 있습니다. '토큰 관리'를 열고 토큰을 검색하거나 선택한 뒤 '토큰 소각' 탭으로 전환하면 지갑의 토큰 지분을 소각할 수 있어 다른 페이지로 갈 필요가 없습니다. 소각은 총 공급량을 영구히 줄이며 전 과정이 온체인에 기록됩니다.

플랫폼 서비스 요금은 **1 SUI/건**, 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 최소 **2 SUI**: 서비스 요금 1 SUI에 네트워크 Gas를 더한 금액.
3. 소각할 토큰이 현재 연결된 지갑에 있어야 합니다.

## 진행 단계

### 1. 토큰 관리를 열고 지갑 연결

토큰 관리: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. Sui Wallet(Slush) 사용을 권장합니다.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰 검색 또는 선택

'토큰 검색'에 토큰 주소를 입력하고 '검색'을 누르거나 '내 토큰'에서 소각할 토큰을 직접 클릭합니다.

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="토큰 검색 또는 선택"><figcaption><p>토큰 검색 또는 '내 토큰'에서 선택</p></figcaption></figure>

### 3. '토큰 소각'으로 전환하고 수량 입력

페이지 위 '토큰 소각' 탭을 클릭하고 '금액'에 소각할 토큰 수량을 입력합니다.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="토큰 관리 조작"><figcaption><p>토큰 관리: 해당 탭 조작 영역</p></figcaption></figure>

### 4. '소각'을 누르고 지갑에서 확인

수량을 확인한 뒤 '소각'을 눌러 지갑 팝업에서 거래를 확인합니다. 페이지에 요금 1 SUI가 표시됩니다.

### 5. 결과 확인

거래가 성공하면 페이지에 거래 해시가 표시되며 해시를 눌러 Suiscan에서 소각 결과를 볼 수 있습니다.

## 결과와 주의사항

* 페이지에 거래 해시가 표시되고 Suiscan에서 조회되면 소각 성공입니다.
* 소각은 **총 공급량을 영구히 줄이며 취소할 수 없으므로** 토큰과 수량을 확인한 뒤 서명하세요.
* 해당 토큰의 권한(TreasuryCap)을 보유해야 소각할 수 있으며 현재 지갑이 보유한 지분만 소각할 수 있습니다.
* 서비스 요금은 **1 SUI/건**이며 네트워크 Gas는 별도입니다.

## 자주 묻는 질문

### Q: 소각 입구는 어디인가요?

**A:** '토큰 관리'를 열고 토큰을 검색·선택한 뒤 페이지 위 '토큰 소각' 탭을 누르면 됩니다.

### Q: 소각을 취소할 수 있나요?

**A:** 불가능합니다. 소각은 공급량을 영구히 줄이며 거래 확인 후 복구할 수 없으므로 수량을 신중히 확인하세요.

### Q: 권한이 없다고 뜨는 이유는 무엇인가요?

**A:** 소각에는 해당 토큰의 TreasuryCap(추가 발행/소각 권한)이 필요합니다. 권한을 다른 주소로 이전했거나 포기했다면 진행할 수 없습니다.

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
