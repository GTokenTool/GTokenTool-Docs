---
description: 'Sui 체인 원클릭 발행: 지갑 연결, 파라미터 입력, 서명으로 발행.'
---

# Sui 토큰 생성 튜토리얼

GTokenTool의 Sui 발행 도구는 코드가 필요 없습니다. 지갑을 연결하고 이름과 심볼을 입력하고 로고를 업로드한 뒤 한 번 서명하면 토큰이 Sui 체인에 발행됩니다. 이름, 심볼, 소수점은 온체인 메타데이터에 기록되어 발행 후 수정할 수 없으며 총 발행량이 첫 민팅 수량을 결정합니다.

플랫폼 서비스 요금은 **10 SUI/건**, 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 두 지갑이 없을 때는 OKX Web3 지갑도 지원합니다.
3. 지갑에 최소 **11 SUI**: 서비스 요금 10 SUI에 네트워크 Gas를 더한 금액이며 잔액이 부족하면 발행이 실패합니다.
4. 휴대폰 발행은 OKX Web3 지갑을 권장하며 TP 지갑은 로고를 전송할 수 없어 사용하지 마세요.

## 진행 단계

### 1. 토큰 생성 페이지를 열고 지갑 연결

토큰 생성: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

페이지에 들어가 오른쪽 위 네트워크가 **메인넷**인지 확인하고 '지갑 연결'을 눌러 지갑 확장에서 승인합니다. 연결 후 오른쪽 위에 지갑 주소가 표시됩니다.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 기본 정보 입력

'기본 정보' 영역에서 네 가지를 입력합니다.

* **토큰 이름:**&#xCD5C;대 32자, 영문, 숫자, 영문 문장부호만 사용.
* **토큰 심볼:**&#x38;자 이내, 첫 글자는 숫자 불가.
* **토큰 소수점:**&#x39; 권장; 소수점 9면 총량 상한 10,000,000,000.
* **총 발행량:**&#xC815;수만 입력, 전량이 현재 연결된 지갑으로 민팅.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="기본 정보 입력"><figcaption><p>기본 정보: 이름, 심볼, 소수점, 총 발행량</p></figcaption></figure>

### 3. 로고와 소개 업로드(선택)

* **토큰 로고(필수):**&#x50;NG / JPG / GIF / WebP 지원, 이미지 업로드 또는 이미지 링크 붙여 넣기, 정사각형(1000×1000) 권장.
* **토큰 소개(선택):**&#xD504;로젝트 소개, 최대 320자, 로고와 함께 메타데이터에 기록.

### 4. 기능 옵션 선택

'기능 옵션'은 온체인 컨트랙트 기능을 바꾸며 발행 후 추가할 수 없으므로 필요에 따라 선택하세요.

* **블랙리스트 활성화:**&#xBC1C;행 후 '토큰 관리 → 차단'에서 지정 주소를 블랙리스트에 추가할 수 있습니다.
* **사용자 정의 접미사:**&#xC811;미사가 모듈 이름 일부로 컨트랙트에 기록되며 소문자만 사용할 수 있습니다.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="기능 옵션"><figcaption><p>기능 옵션: 블랙리스트, 사용자 정의 접미사</p></figcaption></figure>

### 5. 발행 확인 및 서명

'배포 요금: **10 SUI**'(네트워크 Gas 별도)를 확인하고 '발행'을 눌러 지갑에서 승인하고 요금을 지불합니다.

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="발행 버튼과 요금"><figcaption><p>발행 영역: 배포 요금 10 SUI</p></figcaption></figure>

배포에 성공하면 [Sui 탐색기](https://suiscan.xyz/)에서 거래와 토큰 정보를 확인할 수 있습니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Suiscan의 토큰 페이지</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Suiscan의 토큰 정보</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 거래 해시가 표시되고 Suiscan에서 해당 거래를 찾을 수 있으면 발행 성공입니다.
* 서비스 요금은 **10 SUI/건**이며 네트워크 Gas는 별도이고 잔액이 부족하면 바로 실패합니다.
* 이름, 심볼, 소수점, 기능 옵션은 온체인 컨트랙트에 기록되어 **발행 후 수정하거나 추가할 수 없습니다.** 제출 전에 신중히 확인하세요.
* 초기 총량은 전량 현재 연결 지갑으로 민팅되며 발행 후 '토큰 관리'에서 추가 발행하거나 메타데이터를 수정할 수 있습니다.
* 첫 발행은 소량 파라미터로 시험한 뒤 정상임을 확인하고 정식 발행하는 것을 권장합니다.

## 자주 묻는 질문

### Q: 발행 후 이름, 심볼, 총량을 바꿀 수 있나요?

**A:** 이름, 심볼, 소수점은 수정할 수 없고 초기 총량은 발행 시 결정됩니다. 이후 '토큰 관리 → 토큰 민팅'으로 추가 발행할 수 있지만 추가 발행 권한이 있어야 합니다.

### Q: 로고가 반드시 필요한 이유는 무엇인가요?

**A:** 로고가 메타데이터와 함께 온체인에 기록되고 지갑과 블록 탐색기가 토큰 아이콘을 표시할 때 읽습니다. 비우면 발행이 실패합니다.

### Q: 블랙리스트와 사용자 정의 접미사는 무슨 소용인가요?

**A:** 블랙리스트는 토큰에 차단 기능을 부여하며 발행 후 '토큰 관리 → 차단'에서 조작합니다. 사용자 정의 접미사는 모듈 이름에 기록되어 탐색기에서 식별하기 쉽습니다. 둘 다 발행 후 추가할 수 없습니다.

### Q: 토큰 생성 서비스 요금은 얼마인가요?

**A:** 현재 **10 SUI/건**이며 네트워크 Gas가 별도입니다. 페이지 '배포 요금' 표시를 기준으로 하세요.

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
