---
description: 'Sui 체인 권한 포기: 토큰 관리 페이지에서 추가 발행 또는 동결 권한을 포기.'
---

# Sui 권한 포기 튜토리얼

GTokenTool의 Sui 토큰 관리 페이지에는 '권한 포기' 기능이 내장되어 있습니다. '토큰 관리'를 열고 토큰을 검색하거나 선택한 뒤 '권한 포기' 탭으로 전환해 포기할 권한을 체크하고 제출하면 되며 다른 페이지로 갈 필요가 없습니다. 권한 포기는 되돌릴 수 없는 작업이므로 제출 전에 토큰과 권한 유형을 확인하세요.

이 작업은 **서비스 요금이 없고(요금 0 SUI)** 네트워크 Gas만 지불합니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 네트워크 Gas용 소량 SUI.
3. 현재 지갑이 포기할 권한(추가 발행 / 동결)을 보유해야 합니다.

## 진행 단계

### 1. 토큰 관리를 열고 지갑 연결

토큰 관리: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. Sui Wallet(Slush) 사용을 권장합니다.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰 검색 또는 선택

'토큰 검색'에 토큰 주소를 입력하고 '검색'을 누르거나 '내 토큰'에서 조작할 토큰을 직접 클릭합니다.

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="토큰 검색 또는 선택"><figcaption><p>토큰 검색 또는 '내 토큰'에서 선택</p></figcaption></figure>

### 3. '권한 포기'로 전환하고 권한 체크

페이지 위 '권한 포기' 탭을 클릭하면 현재 토큰 주소와 두 스위치가 표시됩니다.

* **동결 권한 포기**
* **추가 발행 권한 포기**

필요에 따라 체크하고 확인한 뒤 '선택 권한 포기'를 누릅니다. 페이지에 '이 작업은 되돌릴 수 없으니 더 이상 필요하지 않은 권한만 포기하세요'가 표시됩니다.

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="토큰 관리 조작"><figcaption><p>토큰 관리: 해당 탭 조작 영역</p></figcaption></figure>

### 4. 지갑에서 확인

지갑 팝업에서 거래를 확인합니다. 요금은 0 SUI이며 네트워크 Gas만 필요합니다.

## 결과와 주의사항

* 권한 포기는 **되돌릴 수 없는 작업**입니다. 추가 발행 권한을 포기하면 더 이상 발행할 수 없고, 동결 권한을 포기하면 주소를 더 동결·해제할 수 없습니다.
* 해당 권한을 보유한 지갑만 실행할 수 있으며 권한을 이전했다면 조작할 수 없습니다.
* 제출 전에 토큰과 권한 유형을 확인해 잘못 포기하여 이후 운영에 영향을 주지 않도록 하세요.
* 이 작업의 서비스 요금은 0 SUI이며 네트워크 Gas만 필요합니다.

## 자주 묻는 질문

### Q: 권한 포기 입구는 어디인가요?

**A:** '토큰 관리'를 열고 토큰을 선택한 뒤 '권한 포기' 탭을 누르면 되며 별도 페이지로 갈 필요가 없습니다.

### Q: 권한 포기 후 복구할 수 있나요?

**A:** 불가능합니다. 온체인 권한은 포기 후 복구할 수 없으므로 작업 전에 토큰과 권한 유형을 확인하세요.

### Q: 추가 발행 권한과 동결 권한의 차이는 무엇인가요?

**A:** 추가 발행을 포기하면 새 토큰을 더 민팅할 수 없고, 동결을 포기하면 주소를 더 동결·해제할 수 없습니다. 둘은 각각 포기할 수 있습니다.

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
