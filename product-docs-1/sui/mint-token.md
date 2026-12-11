---
description: 'Sui 체인 토큰 민팅: 토큰 관리 페이지에서 발행한 토큰을 추가 발행.'
---

# Sui 토큰 민팅 튜토리얼

GTokenTool의 Sui 토큰 관리 페이지에는 민팅 기능이 내장되어 있습니다. '토큰 관리'를 열고 토큰을 검색하거나 선택한 뒤 '토큰 민팅' 탭으로 전환하면 추가 발행할 수 있어 다른 페이지로 갈 필요가 없습니다. 여러 주소에 한 번에 발행할 수 있어 보상 분배와 유동성 보충에 적합합니다.

플랫폼 서비스 요금은 **1 SUI/건**(페이지 표시 기준), 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 최소 **2 SUI**: 서비스 요금 1 SUI에 네트워크 Gas를 더한 금액.
3. 현재 지갑이 해당 토큰의 추가 발행 권한(TreasuryCap)을 보유해야 합니다.

## 진행 단계

### 1. 토큰 관리를 열고 지갑 연결

토큰 관리: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. Sui Wallet(Slush) 사용을 권장합니다.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰 검색 또는 선택

'토큰 검색'에 토큰 주소를 입력하고 '검색'을 누르거나 '내 토큰'에서 조작할 토큰을 직접 클릭합니다.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="토큰 검색 또는 선택"><figcaption><p>토큰 검색 또는 '내 토큰'에서 선택</p></figcaption></figure>

### 3. '토큰 민팅'으로 전환하고 주소와 수량 입력

토큰을 선택한 뒤 페이지 위 '토큰 민팅' 탭을 클릭합니다. 편집 영역에 '주소,수량'을 행별로 입력하거나 '파일 업로드'로 가져올 수 있으며 '수량 자동 추가'로 일괄 보충할 수도 있습니다.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="토큰 관리 조작"><figcaption><p>토큰 관리: 해당 탭 조작 영역</p></figcaption></figure>

### 4. '민팅'을 누르고 지갑에서 확인

주소와 수량(토큰 소수점 주의)을 확인하고 민팅 버튼을 눌러 지갑 팝업에서 거래를 확인하고 요금을 지불합니다.

### 5. 결과 확인

거래가 성공하면 페이지에 거래 해시가 표시되며 해시를 눌러 Suiscan에서 거래와 추가 발행 결과를 볼 수 있습니다.

## 결과와 주의사항

* 페이지에 거래 해시가 표시되고 Suiscan에서 해당 거래를 찾을 수 있으면 추가 발행 성공입니다.
* 추가 발행 권한(TreasuryCap)을 가진 지갑만 민팅할 수 있으며 권한을 포기하거나 이전하면 조작할 수 없습니다.
* 발행 수량은 토큰 소수점으로 환산되므로 입력 전 소수점을 확인해 과다·과소 발행을 피하세요.
* 서비스 요금은 페이지 표시 기준(현재 1 SUI/건)이며 네트워크 Gas는 별도입니다.

## 자주 묻는 질문

### Q: 민팅 입구는 어디인가요?

**A:** '토큰 관리'를 열고 토큰을 검색·선택한 뒤 페이지 위 '토큰 민팅' 탭을 누르면 되며 별도 페이지로 갈 필요가 없습니다.

### Q: 여러 주소에 한 번에 추가 발행할 수 있나요?

**A:** 가능합니다. '주소,수량'을 행별로 입력하고 한 줄에 주소 하나를 넣어 한 번 서명으로 완료합니다.

### Q: 민팅 버튼이 비활성인 이유는 무엇인가요?

**A:** 토큰을 선택하지 않았거나 지갑이 연결되지 않았거나 현재 지갑에 해당 토큰의 추가 발행 권한이 없기 때문인 경우가 흔합니다.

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
