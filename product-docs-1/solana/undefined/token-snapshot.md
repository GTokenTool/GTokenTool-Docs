---
description: 지갑 연결 없이 Solana 토큰 보유 주소와 잔액을 무료로 내보냅니다. 보유 순위·최소 보유량으로 필터링할 수 있습니다.
icon: camera
---

# Solana 토큰 스냅샷

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 토큰 스냅샷" — id: cW6DI2TbAJesosRwP65L, path: /solana/undefined/token-snapshot

***

### description: 지갑 연결 없이 Solana 토큰 보유 주소와 잔액을 무료로 내보냅니다. 보유 순위·최소 보유량으로 필터링할 수 있습니다.

## Solana 토큰 스냅샷

GTokenTool 토큰 스냅샷은 특정 시점의 보유 분포를 읽고, 설정한 조건으로 주소를 걸러 xlsx로 내보냅니다. 무료이며 지갑 연결이 필요 없습니다.

에어드롭 배포, 투표권·보상 명단 작성, 보유 집중도 확인과 고래 파악에 쓰입니다.

### 영상 튜토리얼

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

### 준비물

1. 스냅샷할 토큰 컨트랙트(Mint Address).
2. 지갑 연결·수수료 모두 필요 없습니다.

### 단계

#### 1. 스냅샷 페이지를 열고 메인넷 선택

[토큰 스냅샷](https://sol.gtokentool.com/ko/Token/Snapshot)을 열고 네트워크에서 **Main**(메인넷)을 선택합니다. 지갑 연결은 필요 없습니다.

<figure><img src="../../.gitbook/assets/ko-Snapshot-02-form.png" alt=""><figcaption><p>스냅샷 페이지 열고 메인넷 선택</p></figcaption></figure>

#### 2. 토큰 주소 입력

「토큰 주소」에 Mint를 붙여넣습니다. 인식되면 이름과 아이콘이 나오니 대상이 맞는지 확인하세요.

<figure><img src="../../.gitbook/assets/ko-LdF2CQ0eqYYBK9oBeSYh-image.png" alt=""><figcaption><p>토큰 주소 입력 및 정보 표시</p></figcaption></figure>

#### 3. 필터를 설정하고 「지금 스냅샷」

「스냅샷 데이터 필터」에서 범위를 정합니다.

* **보유 순위**: TOP100 / TOP500 / TOP1000 / TOP2000 등, 또는 「수량」에 건수 입력.
* **최소 토큰 보유량**: 선택. 지정 이상만 남깁니다.

설정 후 「지금 스냅샷」을 클릭합니다.

#### 4. 결과 확인 및 다운로드

완료 후 페이지에서 결과를 보고 xlsx(기본명 wallets.xlsx)를 다운로드합니다.

<figure><img src="../../.gitbook/assets/ko-xtwyz9rtZzfqcOYkNUWm-image.png" alt=""><figcaption><p>스냅샷 정보 다운로드</p></figcaption></figure>

### 결과와 주의사항

* 다운로드 성공과 xlsx 확보가 완료 신호입니다.
* 데이터는 생성 시점 블록/시각 기준입니다. 이후 보유 변동은 반영되지 않으니 최신이 필요하면 다시 실행하세요.

### FAQ

#### Q: 어떤 토큰을 지원하나요?

**A:** SPL 표준 토큰(표준·Token-2022·보유 배당 토큰 포함)을 지원합니다.

#### Q: 어떤 주소를 걸러낼 수 있나요?

**A:** Top 100–10000 보유 주소, 또는 최소 보유량을 지정할 수 있습니다.

#### Q: 결과를 내보낼 수 있나요?

**A:** 네. xlsx로 에어드롭·분석에 활용합니다.

#### Q: 데이터는 정확한가요?

**A:** 특정 블록 높이/시점의 스냅샷입니다. 이후 보유는 바뀔 수 있습니다.

#### Q: 유료인가요?

**A:** 무료입니다.

### GTokenTool 연결 <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스**: [GitHub 저장소](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독](https://www.youtube.com/@GTokenTool)

> **위험 고지 및 면책**
>
> GTokenTool은 사유를 불문하고 사전 통지 없이 본 고지를 변경·수정·취소할 권리를 보유합니다.
>
> 위 정보는 참고용입니다. GTokenTool은 본 플랫폼의 가상자산·제품·프로모션에 대해 추천하거나 보장하지 않습니다. 가상자산 가격은 크게 변동하며 거래에는 상당한 위험이 따릅니다. **신중히 투자하세요.**

\</cursor\_untrusted\_data\_1337>
