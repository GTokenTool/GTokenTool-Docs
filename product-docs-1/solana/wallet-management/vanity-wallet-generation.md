---
description: '로컬에서 지정 접두사·접미사가 붙은 Solana 배니티 지갑 주소 생성. 서비스 요금 없음.'
---

# Solana 배니티 지갑 생성 튜토리얼

GTokenTool의 **배니티 주소 생성** 도구는 로컬에서 충돌 탐색으로 지정 접두사 및/또는 접미사가 붙은 Solana 주소를 생성합니다. 대소문자 구분과 스레드 수를 설정할 수 있어 브랜드 수취 주소나 식별이 쉬운 표시 주소에 적합합니다.

플랫폼 서비스 요금은 **없음**입니다. 문자 집합은 Base58(총 58자)이며 `0`, `O`, `I`, `l`은 **포함되지 않습니다**.

## 영상 튜토리얼

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## 준비 사항

1. PC(데스크톱 브라우저 권장; 스레드 수가 높을수록 연산 자원을 많이 사용).
2. 선택: 나중에 생성된 개인키를 가져올 Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. 이 도구는 **지갑 연결 불필요**. 네트워크는 **Solana Mainnet** 선택.
4. 접두사/접미사는 짧게 유지하는 것을 권장하며 자릿수가 길수록 시간이 기하급수적으로 늘어납니다.

## 진행 단계

### 1. 배니티 생성 페이지 열기

페이지 [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)을 엽니다.

오른쪽 위가 한국어와 **Solana Mainnet**인지 확인합니다.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="배니티 주소 생성 페이지"><figcaption><p>배니티 주소 생성(Base58, 58자)</p></figcaption></figure>

### 2. 접두사, 접미사, 옵션 입력

* **배니티 접두사** / **배니티 접미사**: 필요에 따라 입력. 하나만 또는 둘 다 입력 가능(둘 다 입력하면 접두사와 접미사가 모두 일치해야 함).
* **대소문자 구분 여부**: 기본 '아니요'; 정확한 대소문자가 필요하면 '예'로 전환.
* **스레드 수**: 1 / 4 / 8 / 16 선택, 기본 1. 기기 성능이 허락하면 높여 충돌 탐색을 빠르게 할 수 있습니다.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="접두사와 접미사"><figcaption><p>배니티 접두사와 접미사 입력</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="대소문자 구분 켜기"><figcaption><p>'대소문자 구분 여부'를 '예'로 설정</p></figcaption></figure>

{% hint style="warning" %}
Base58 금지 문자 `0`, `O`, `I`, `l`을 사용하지 마세요. 사용자 정의 자릿수가 너무 길면 오랫동안 찾지 못할 수 있습니다.
{% endhint %}

### 3. 생성 및 개인키 저장

'생성'을 누르면 페이지에 생성 수, 속도, 난이도, 예상 시간이 표시됩니다. 일치하면 **즉시 개인키를 저장**한 뒤 Phantom 등 지갑으로 가져옵니다. 중단하려면 '중지'를 누릅니다.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="생성과 중지"><figcaption><p>스레드 수와 '생성 / 중지'</p></figcaption></figure>

{% hint style="danger" %}
개인키는 자산 통제권과 같습니다. 오프라인으로 백업하고 스크린샷을 메신저로 보내지 마세요. 잃으면 되찾을 수 없습니다. 배니티 주소는 눈에 띄므로 더 엄격히 보관해야 합니다.
{% endhint %}

## 결과와 주의사항

* 일치 후 목표 주소와 개인키가 나타나면 생성이 성공한 것입니다.
* 서비스 요금은 없으며 지갑으로 가져온 뒤 온체인 작업에는 SOL이 필요합니다.
* 기반 보안은 일반 지갑과 같지만 배니티 주소는 피싱·사회공학 표적이 되기 쉽습니다.

## 자주 묻는 질문

### Q: 배니티 지갑은 일반 지갑과 안전성이 같은가요?

**A:** 암호 알고리즘은 같습니다. 배니티 주소는 눈에 띄므로 개인키를 더 엄격히 보관하세요.

### Q: 요금이 있나요?

**A:** GTokenTool 로컬 생성은 서비스 요금을 받지 않습니다. '즉시 배니티 생성' 같은 대행 사기에 주의하세요.

### Q: 임의 문자를 지정할 수 있나요?

**A:** 아닙니다. Base58을 따라야 하며 `0`, `O`, `I`, `l`은 사용할 수 없습니다.

### Q: 개인키를 잃으면 되찾을 수 있나요?

**A:** 불가능합니다. 개인키를 보관하는 중앙화 서비스가 없어 잃으면 영구히 잃습니다.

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
