---
description: 'Sui 일괄 전송: 한 지갑에서 여러 주소로 SUI 또는 토큰 분배.'
---

# Sui 일괄 전송 튜토리얼

GTokenTool 일괄 분배 도구는 **일대다, 다대일, 다대다, 중계 전송** 네 모드를 포함합니다. 이 글은 가장 많이 쓰는 '일대다'로 한 지갑에서 여러 주소로 SUI나 토큰을 전송하는 방법을 설명합니다. 주소 붙여 넣기나 Excel / CSV / TXT 명단 업로드를 지원하며 금액을 통일하거나 구간 무작위로 보낼 수 있습니다.

플랫폼 서비스 요금은 **2 SUI/건**(페이지 표시 기준), 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 전송 금액 외 서비스 요금과 네트워크 Gas를 낼 충분한 SUI.
3. 수취 주소 목록(한 줄에 하나, 금액 포함 가능).

## 진행 단계

### 1. 일괄 전송 페이지 열기

일괄 전송: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. 오른쪽 '이 모듈'에서 네 모드를 전환할 수 있으며 현재는 '일대다'입니다.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 전송할 토큰 선택

'에어드롭 대상'에서 토큰을 클릭해 SUI 또는 특정 토큰을 선택하며 오른쪽에 토큰 유형, 소수점, 지갑 잔액이 표시됩니다.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="에어드롭 토큰 선택"><figcaption><p>에어드롭 대상: 토큰 선택 및 잔액 확인</p></figcaption></figure>

### 3. 수취 주소 입력

'수취 주소'에 행별로 주소와 금액(`주소,금액`)을 입력하거나 다음을 사용합니다.

* **파일 업로드**: Excel / CSV / TXT(주소·금액 두 열) 가져오기;
* **직접 붙여 넣기**: 한 줄에 하나 또는 쉼표/공백 구분;
* 주소만 입력했다면 오른쪽 '통일 금액'으로 한 번에 보충.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="수취 주소 입력"><figcaption><p>수취 주소: 파일 업로드 또는 행별 주소·금액 입력</p></figcaption></figure>

### 4. 금액 설정

'금액'에서 '통일 금액' 또는 '구간 무작위'를 선택하고 금액을 입력한 뒤 'N개 전체에 적용'을 누릅니다.

* **통일 금액**: 모든 주소에 같은 수량;
* **구간 무작위**: 최소/최대 사이에서 주소마다 무작위 생성.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="금액 설정"><figcaption><p>금액: 통일 또는 구간 무작위 후 전체 적용</p></figcaption></figure>

### 5. 전송 및 지갑 확인

수취 주소와 금액(수량이 왼쪽 주소와 행별로 대응해야 함)을 확인하고 전송 버튼을 눌러 지갑에서 거래를 확인합니다.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="요금과 전송"><figcaption><p>요금 영역: 총액·서비스 요금 확인 후 전송</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 성공이 표시되고 Suiscan에서 해당 거래를 찾을 수 있으면 배치가 전송된 것입니다.
* 서비스 요금은 **2 SUI/건**(페이지 표시 기준)이며 네트워크 Gas는 별도입니다.
* 주소와 금액은 행별로 대응해야 하며 수량이 다르면 검증에 실패합니다.
* Excel / CSV / TXT 명단 업로드와 직접 붙여 넣기를 지원하며 제출 전 페이지에서 주소를 확인하세요.
* 주소가 많으면 배치로 처리되며 지갑에서 배치마다 확인해야 합니다.

## 자주 묻는 질문

### Q: 주소마다 다른 금액을 보낼 수 있나요?

**A:** 가능합니다. '주소,금액'으로 행별 입력하거나 '구간 무작위'로 다른 금액을 일괄 생성합니다.

### Q: 어떤 명단 형식을 지원하나요?

**A:** 직접 붙여 넣기, Excel, CSV, TXT를 지원하며 표에는 주소와 금액 두 열이 필요하고 페이지에서 템플릿을 내려받을 수 있습니다.

### Q: 나머지 세 모드는 어디에 있나요?

**A:** 페이지 오른쪽 '이 모듈'에서 '다대일, 다대다 전송, 중계 전송'으로 전환할 수 있습니다.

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
