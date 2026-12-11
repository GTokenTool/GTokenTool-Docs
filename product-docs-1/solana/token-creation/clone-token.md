---
description: '기존 토큰 컨트랙트 주소를 입력하면 정보를 자동으로 읽어 수정 후 새 독립 토큰을 원클릭 생성.'
---

# Solana 토큰 복제 튜토리얼

GTokenTool의 토큰 복제 도구는 기존 Solana 토큰의 파라미터(이름, 심볼, 소수점, 총 공급량, 소개, 로고 등)를 읽어 생성 양식에 자동 입력합니다. 이를 바탕으로 수정한 뒤 새 토큰을 원클릭 생성할 수 있어 코드 작성과 항목별 수동 입력 오류를 줄입니다.

복제된 토큰은 완전히 새롭고 독립적인 토큰이며 컨트랙트 주소가 원본과 다르고 온체인에서 아무런 연관도 없습니다. 같은 유형의 토큰을 빠르게 발행하거나 프로토타입·테스트가 필요한 프로젝트 팀과 개발자에게 적합합니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## 준비 사항

1. PC 또는 휴대폰.
2. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. 플랫폼 서비스 요금은 0.05 SOL입니다. 계정 렌트, 네트워크 수수료 등 잡비를 더하면 지갑에는 0.05 SOL보다 많이, 약 0.15 SOL이 필요할 수 있으며 정확한 금액은 제출 전 페이지 표시를 기준으로 합니다.
4. 복제할 토큰 컨트랙트 주소(유효한 Solana 토큰 주소).
5. 안정적인 네트워크. 실패하면 더 안정적인 네트워크로 바꾸거나 VPN 전역 모드를 켜세요.

## 진행 단계

### 1. 지갑 연결

토큰 복제 페이지 [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)을 엽니다.

페이지 오른쪽 위에서 언어를 전환할 수 있습니다. **Main** 네트워크 노드를 선택하고 지갑 연결을 누른 뒤 지갑에서 확인합니다. 아래 그림은 테스트넷으로 설명하지만 실제 작업은 Main을 선택하세요.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>지갑 연결 및 네트워크 선택</p></figcaption></figure>

### 2. 복제할 토큰 컨트랙트 주소 입력

입력란에 복제할 토큰 컨트랙트 주소를 붙여 넣습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>토큰 주소 입력</p></figcaption></figure>

컨트랙트 주소를 모르면 제3자 시세 플랫폼이나 온체인에서 찾을 수 있습니다. 자주 쓰는 플랫폼의 주소 위치는 다음과 같습니다.

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>AVE 페이지</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Dexscreener 페이지</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>GMGN 페이지</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>PUMP 페이지</p></figcaption></figure>

### 3. 읽어 온 토큰 정보 확인

주소를 입력하면 도구가 원본 토큰 정보를 읽어 양식에 자동 입력합니다. 전체 이름, 심볼, 소수점, 총 공급량, 소개, 로고를 포함합니다. 먼저 읽은 결과를 확인해 복제할 토큰이 맞는지 보세요.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>토큰 정보 확인</p></figcaption></figure>

### 4. 복제 정보와 권한 구성 수정

필요에 따라 정보를 수정합니다. 예를 들어 전체 이름을 바꾸거나 새 로고를 업로드합니다(권장 1000×1000픽셀, png·jpg·gif 지원, 업로드가 안 되면 네트워크 전환). 바꾸지 않을 항목은 그대로 둡니다.

이어서 권한 구성에서 업데이트·동결·추가 발행 권한을 포기할지 결정합니다. 각 권한의 의미는 일반 발행과 같으며 [Solana 원클릭 발행 튜토리얼](token-creation.md)의 '고급 옵션 설정'을 참고하세요.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>토큰 정보 수정</p></figcaption></figure>

### 5. 제출하고 복제 완료

정보가 맞으면 제출합니다. 지갑에 거래 확인이 뜨면 '`Confirm`'을 누릅니다. 완료 후 페이지에 새 토큰 주소가 표시됩니다.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>토큰 컨트랙트 주소 표시</p></figcaption></figure>

## 결과와 주의사항

* 팝업에 새 토큰 주소가 뜨고 '토큰 관리' 페이지에서 찾을 수 있으면 복제가 완료된 것입니다.
* 새 토큰의 컨트랙트 주소는 원본과 다르며 완전히 독립적인 토큰입니다.
* 권한은 포기 후 복구할 수 없으므로 제출 전에 권한 구성을 확인하세요.

## 자주 묻는 질문

### Q: 복제한 토큰의 컨트랙트 주소(CA)가 같은가요?

**A:** 다릅니다. Solana에서 각 토큰의 컨트랙트 주소(Mint Address)는 특정 키 쌍을 기반으로 생성되어 유일합니다. 메타데이터가 완전히 같아도 복제된 새 토큰은완전히 새로운 컨트랙트 주소를 가지며 원본과 온체인 자산 연관이 없는 독립 프로젝트입니다.

### Q: 토큰 복제 비용은 얼마인가요?

**A:** 일반 토큰 생성과 같습니다. 플랫폼 서비스 요금은 0.05 SOL이며 Solana 네트워크 수수료와 계정 렌트도 조금 필요해 지갑에는 0.05 SOL보다 많이 준비해야 합니다. 정확한 금액은 제출 전 페이지 표시를 기준으로 합니다.

### Q: Token-2022 토큰도 복제할 수 있나요?

**A:** 가능합니다. 복제 도구는 주로 SPL 토큰 메타데이터를 복사하며 Token-2022 토큰도 지원합니다.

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
