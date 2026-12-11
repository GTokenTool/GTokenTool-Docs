---
description: 'Sui 체인 차단 및 해제: 토큰 관리 페이지에서 계정을 동결·해제.'
---

# Sui 차단 및 해제 튜토리얼

GTokenTool의 Sui 토큰 관리 페이지에는 동결과 해제 기능이 내장되어 있습니다. '토큰 관리'를 열고 토큰을 검색하거나 선택한 뒤 '계정 동결 / 계정 해제' 탭으로 전환하면 주소를 블랙리스트에 추가하거나 제거하고 전체 차단/전체 해제도 할 수 있어 다른 페이지로 갈 필요가 없습니다.

전제는 토큰 발행 시 블랙리스트 기능을 켰고 관리 지갑이 해당 동결 권한을 보유하는 것입니다. 플랫폼 서비스 요금은 **1 SUI/건**, 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 최소 **2 SUI**: 서비스 요금 1 SUI에 네트워크 Gas를 더한 금액.
3. 토큰 발행 시 '블랙리스트' 기능을 켰고 현재 지갑이 동결 권한을 보유해야 합니다.

## 진행 단계

### 1. 토큰 관리를 열고 지갑 연결

토큰 관리: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. Sui Wallet(Slush) 사용을 권장합니다.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰 검색 또는 선택

'토큰 검색'에 토큰 주소를 입력하고 '검색'을 누르거나 '내 토큰'에서 조작할 토큰을 직접 클릭합니다.

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="토큰 검색 또는 선택"><figcaption><p>토큰 검색 또는 '내 토큰'에서 선택</p></figcaption></figure>

### 3. 계정 동결(주소 차단)

'계정 동결' 탭을 클릭하고 '주소'에 차단할 주소를 입력합니다.

* **차단**: 해당 주소를 블랙리스트에 추가
* **전체 차단**: 해당 토큰의 모든 이체를 한 번에 제한, 긴급 손절에 적합
* **전체 차단 해제**: 전체 이체 복구

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="토큰 관리 조작"><figcaption><p>토큰 관리: 해당 탭 조작 영역</p></figcaption></figure>

주소를 확인하고 해당 버튼을 눌러 지갑 팝업에서 거래를 확인합니다(요금 1 SUI).

### 4. 계정 해제(차단 해제)

'계정 해제' 탭을 클릭하고 차단을 해제할 주소를 입력한 뒤 '차단 해제'를 누르고 지갑에서 확인합니다.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="토큰 관리 조작"><figcaption><p>토큰 관리: 해당 탭 조작 영역</p></figcaption></figure>

### 5. 결과 확인

작업이 성공하면 페이지에 거래 해시가 표시되며 해시를 눌러 Suiscan에서 거래 결과를 볼 수 있습니다.

## 결과와 주의사항

* 성공 시 거래 해시가 표시되고 Suiscan에서 해당 거래를 찾을 수 있습니다.
* 차단된 주소는 해당 토큰을 받거나 보낼 수 없으며 해제하면 정상으로 돌아옵니다.
* 발행 시 블랙리스트를 켰고 관리 지갑이 동결 권한을 보유한 토큰만 실행할 수 있습니다.
* 서비스 요금은 **1 SUI/건**(페이지 표시 기준)이며 네트워크 Gas는 별도이고 전체 차단과 일반 차단은 각각 요금이 부과됩니다.

## 자주 묻는 질문

### Q: 차단 입구는 어디인가요?

**A:** '토큰 관리'를 열고 토큰을 선택한 뒤 '계정 동결' 또는 '계정 해제' 탭을 누르면 되며 별도 페이지로 갈 필요가 없습니다.

### Q: 차단할 수 없다고 뜨는 이유는 무엇인가요?

**A:** 토큰 발행 시 '블랙리스트' 기능을 켰어야 하고 현재 지갑이 동결 권한을 보유해야 하며 둘 중 하나라도 빠지면 안 됩니다.

### Q: 차단 후 복구할 수 있나요?

**A:** 가능합니다. '계정 해제'로 전환해 해당 주소를 입력하고 한 번 제출하면 됩니다.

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
