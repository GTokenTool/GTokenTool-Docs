---
description: 'Token-2022 기반 보유자 배당 토큰 생성. 설정 요율로 이체 수수료를 받아 보유자에게 비율대로 분배.'
hidden: true
---

# Solana 보유자 배당 토큰 생성 튜토리얼

보유자 배당 토큰은 Token-2022 표준을 기반으로 합니다. 생성 시 이체 수수료율을 설정하면 이후 모든 이체에서 받은 수수료를 시스템이 비율대로 보유자에게 자동 분배해 '거래가 곧 배당'이 되는 구조입니다. 전 과정을 시각적 화면에서 완료하며 스마트 컨트랙트를 작성할 필요가 없습니다.

수수료를 받아 직접 인출하기만 원하면 [Solana SPL Token-2022 수수료 토큰 생성 튜토리얼](token-2022-creation.md)을 참고하세요.

## 영상 튜토리얼

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## 준비 사항

1. PC 또는 휴대폰.
2. Solana 지갑(Phantom 등)([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. 플랫폼 서비스 요금은 0.05 SOL입니다. 계정 렌트, 네트워크 수수료 등 잡비를 더하면 지갑에는 0.05 SOL보다 많이 필요할 수 있으며 정확한 금액은 제출 전 페이지 표시를 기준으로 합니다.
4. VPN/가속기를 준비해 Solana 메인넷 연결 시 네트워크가 안정적이도록 하세요.

## 진행 단계

### 1. Phantom 지갑 연결

발행 페이지 [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)을 엽니다.

'지갑 연결'을 누르고 지갑에서 연결을 확인한 뒤 네트워크 노드에서 **Main**(메인넷)을 선택합니다. 아래 그림은 테스트넷으로 설명하지만 실제 생성은 Main을 선택하세요.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>지갑 연결 및 네트워크 선택</p></figcaption></figure>

### 2. 토큰 모드 선택, 토큰 정보와 수수료 설정 입력

먼저 '토큰 모드'에서 '보유자 배당'을 선택하고 토큰 기본 정보를 입력합니다.

{% hint style="warning" %}
'보유자 배당'을 선택하면 페이지가 '이 토큰은 Raydium V3 거래소만 지원하며 다른 DApp은 모두 지원하지 않으니 신중히 사용하세요'라고 안내합니다.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>토큰 기본 정보 입력</p></figcaption></figure>

**토큰 이름**: 토큰 이름(예: GTOKEN). 영문, 한글 또는 혼용, 최대 32자.

**토큰 심볼**: 토큰 기호(예: G). 영문, 한글 또는 혼용, 최대 10자.

**토큰 소수점**: 소수 자릿수, 기본 9. 소수점이 총 공급량 상한을 결정합니다.

**총 공급량**: 토큰 발행 총량. 소수점 9면 100억, 소수점 8이면 1000억을 넘을 수 없습니다.

**소개(선택)**: 토큰 소개.

**Logo**: 토큰 프로필 이미지로 지갑 등에 표시되며 2M 이하.

이어서 수수료 관련 설정을 입력합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>이체 요율 설정</p></figcaption></figure>

**이체 요율**: 거래나 이체마다 받는 수수료 비율(백분율).

**최고 수수료**: 건당 이체·거래에서 받는 수수료 상한.

**권한 지갑 주소**: 이 토큰의 모든 권한을 제어하는 주소. 기본값은 현재 연결된 지갑 주소.

### 3. 연락처 추가(선택)

프로젝트 SNS 링크를 표시하려면 '`연락처 추가`' 스위치를 켜고 필요한 항목을 입력합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>연락처 추가</p></figcaption></figure>

**공식 웹사이트**: 프로젝트 공식 웹사이트 링크.

**Telegram**: Telegram 링크.

**Twitter**: Twitter(X) 링크.

**Discord**: Discord 링크.

### 4. 고급 설정(선택)

{% hint style="warning" %}
아래 고급 기능을 이해하지 못한다면 입력하거나 수정하지 말고 기본값을 유지하세요.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>고급 설정</p></figcaption></figure>

**권한 위임**: 토큰 권한을 다른 주소에 위임하면 그 주소가 임의 수량의 토큰을 소각하거나 이체할 수 있습니다.

**이자율 %(0.00 - 100)**: 토큰에 이율을 설정해 채권 같은 실물 자산을 모방하며 보유 기간에 이자를 받습니다. 먼저 거래 요율을 설정해야 합니다.

**이체 불가(소울바운드 토큰)**: 기본 꺼짐. 켜면 토큰을 다른 주소로 양도할 수 없으며 주로 업적 증명 같은 프로젝트에 사용합니다.

### 5. 고급 옵션: 배니티 컨트랙트와 권한 설정(선택)

**배니티 컨트랙트**: 토큰 컨트랙트 주소 형태를 직접 정하고 싶다면 배니티 컨트랙트 기능으로 주소를 생성한 뒤 그 주소로 토큰을 만들 수 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>배니티 컨트랙트 생성</p></figcaption></figure>

**권한 설정**: 생성 시 다음 권한을 포기할지 결정합니다.

* **업데이트 권한 포기**: 포기 후 토큰 메타데이터(이름, 심볼, 로고 등)를 수정할 수 없습니다.
* **동결 권한 포기**: 포기 후 보유자 지갑의 토큰을 동결할 수 없습니다.
* **추가 발행 권한 포기**: 포기 후 새 토큰을 민팅할 수 없어 총 공급량이 고정됩니다. 추가 발행 포기는 보통 투자자에게 더 안심을 줍니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>권한 설정</p></figcaption></figure>

### 6. 'Confirm'을 눌러 토큰 생성

모든 정보를 확인하고 '`Confirm`' 버튼을 누릅니다. 지갑에 거래 확인이 뜨면 지갑에서 '`Confirm`'을 눌러 요금을 지불하면 생성이 완료됩니다.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

### 7. 토큰 확인

생성에 성공하면 페이지가 먼저 '인출 지갑 주소' 창을 띄운 뒤 토큰 주소를 표시합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>인출 지갑 개인키 표시</p></figcaption></figure>

{% hint style="danger" %}
'인출 지갑 주소' 창에는 인출 지갑의 개인키가 표시되며 한 번만 나타납니다. 복사해 안전하게 보관하고 누구에게도 보내지 마세요. 저장한 뒤 '확인'을 눌러 창을 닫습니다.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>토큰 컨트랙트 주소 표시</p></figcaption></figure>

이후 '`토큰 관리`'에 들어가 배당 토큰 목록에서 방금 만든 토큰을 찾아 관리할 수 있고, 페이지 위 검색란에 토큰 주소를 입력해 바로 찾을 수도 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>토큰 목록</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>토큰 조회 결과</p></figcaption></figure>

Solana 블록 탐색기 [https://solscan.io](https://solscan.io)에서 토큰 주소를 검색해 정보를 확인할 수도 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>블록 탐색기 토큰 정보 표시</p></figcaption></figure>

## 결과와 주의사항

* 팝업에 토큰 주소가 뜨고 '토큰 관리'의 배당 토큰 목록이나 Solscan에서 해당 토큰을 찾을 수 있으면 생성이 완료된 것입니다.
* 인출 지갑의 개인키는 한 번만 표시되므로 팝업을 닫기 전에 저장하세요.
* 보유자 배당 토큰은 Raydium V3 거래소만 지원하며 다른 DApp은 모두 지원하지 않습니다.
* 업데이트·동결·추가 발행 권한은 포기 후 복구할 수 없으므로 생성 전에 신중히 결정하세요.
* 이해되지 않는 부분은 공식 Telegram 그룹 [https://t.me/gtokentool](https://t.me/gtokentool)에 문의하세요.

## 자주 묻는 질문

### Q: Solana 토큰 발행에 컨트랙트 소스 공개가 필요한가요?

**A:** 필요 없습니다. Solana의 토큰은 공식 배포 컨트랙트로 생성되는 계정이며 모든 SPL 토큰이 같은 컨트랙트를 사용합니다.

### Q: 발행 후 지갑에 알 수 없는 토큰으로 표시되거나 로고가 안 보이는 이유는 무엇인가요?

**A:** Phantom 지갑 정보가 늦게 반영되어 로고와 이름 표시까지 시간이 걸릴 수 있습니다. 먼저 Solana 탐색기에서 토큰 주소를 검색해 확인하세요.

### Q: 로고 업로드에 요금이 있나요?

**A:** 없습니다. 플랫폼이 IPFS 저장소를 사용하며 업로드는 무료입니다.

## GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
