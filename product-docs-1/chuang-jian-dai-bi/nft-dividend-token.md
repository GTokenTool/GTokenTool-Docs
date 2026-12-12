---
description: "NFT 배당 + LP 배당 토큰: 거래세를 NFT 보유자와 LP에게 동시 분배, BSC 배포 요금 0.05 BNB."
---

# NFT 배당 + LP 배당 토큰

NFT 배당 + LP 배당 토큰은 매수·매도 수수료를 두 그룹에 동시에 분배합니다. 지정한 NFT 컬렉션을 보유한 주소와 풀에 유동성을 추가한 LP입니다. 이미 NFT 커뮤니티가 있고 NFT와 토큰을 연동하려는 프로젝트에 적합합니다.

## 동영상 튜토리얼

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

NFT 컨트랙트는 플랫폼이 발행한 소각 불가 컬렉션만 사용할 수 있으며, 다른 ERC-721을 사용하면 카드 스캔이 누락되거나 배당이 지급되지 않을 수 있습니다.

## 준비 사항

1. EVM 지갑: MetaMask 또는 대상 네트워크를 지원하는 브라우저 지갑. 설치 방법은 [MetaMask 설치 튜토리얼](../fu-zhu-xin-xi/metamask-installation.md)을 참고하세요.
2. 요금: BSC에서 NFT 배당 + LP 배당 토큰의 플랫폼 배포 요금은 **0.05 BNB**이며 다른 네트워크는 생성 페이지 표시를 기준으로 합니다. 온체인 Gas는 별도입니다.
3. 토큰 정보: 이름, 심볼, 소수점(기본 18), 총 발행량. 소수점과 총량은 온체인에 기록되면 변경할 수 없습니다.
4. NFT 컨트랙트 주소: 플랫폼이 발행한 소각 불가 NFT 컬렉션만 지원합니다.
5. 배당 설정: NFT 1장당 1회 배당(배당 코인 기준, 기본 0.005), 최소 풀 추가 금액, 거래소/라우터, 기본 풀 코인, 배당 코인.

## 진행 단계

### 1. 네트워크 선택 및 지갑 연결

발행 페이지 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)을 열고 상단 네트워크 메뉴에서 네트워크를 선택합니다. 오른쪽 위의 '지갑 연결'을 누르고 **Injected**(MetaMask 같은 브라우저 확장 지갑)를 선택합니다.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>상단 네트워크 메뉴에서 네트워크 선택</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>지갑 연결 시 Injected 선택</p></figcaption></figure>

### 2. NFT 배당 + LP 배당 선택 및 기본 정보 입력

'토큰 유형 선택'에서 **NFT 배당 + LP 배당**을 누르고 토큰 이름, 심볼, 소수점, 총 발행량, 마케팅 지갑 주소를 입력합니다.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>NFT 배당 + LP 배당 선택 및 기본 정보 입력</p></figcaption></figure>

### 3. NFT, 거래 쌍, 배당 설정 입력

차례로 입력합니다.

* **NFT 컨트랙트 주소**: 플랫폼이 발행한 소각 불가 NFT 컬렉션만 지원합니다.
* **NFT 1장당 1회 배당**: 배당 코인 기준이며 기본 0.005. 매매나 일반 이체 시 배당 라우트 잔액을 확인해 자동 지급합니다.
* **최소 풀 추가 금액**: 거래 쌍 코인이 실제로 Pair에 전입되는 수량으로 입력하며, 이 금액 미만의 풀 추가 거래는 롤백됩니다.
* **거래소/라우터, 기본 풀 코인, 배당 코인**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>NFT 컨트랙트, 배당 금액, 거래 쌍 입력</p></figcaption></figure>

### 4. 요금 확인 후 배포

'이번 플랫폼 배포 서비스 요금'이 **0.05 BNB**인지 확인합니다. 지갑 네트워크 수수료는 별도입니다. '토큰 생성'을 누르고 지갑에서 네트워크, 플랫폼 요금, Gas를 확인해 거래를 승인한 뒤 온체인 반영을 기다립니다.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>플랫폼 요금 확인 후 '토큰 생성' 클릭</p></figcaption></figure>

### 5. 배포 완료 후

페이지에 컨트랙트 주소와 '토큰 관리' 입구가 표시됩니다. 토큰이 매매되려면 풀 생성 도구에서 유동성을 추가해야 하며, 거래량이 생겨야 NFT와 LP 배당이 발생합니다.

## 결과와 주의사항

* NFT 컨트랙트는 반드시 플랫폼이 발행한 소각 불가 컬렉션이어야 하며, 그렇지 않으면 스캔이 누락되거나 배당이 지급되지 않을 수 있습니다.
* NFT 배당과 LP 배당은 동시에 지급되며 두 비율은 수수료 설정에서 구성합니다.
* 배당은 매매 수수료에서 나오며 거래량이 적으면 배당도 적습니다.
* 기본은 DEX 매매에만 세금이 부과되며, 이체 수수료를 켜면 지갑 간 이체에도 부과됩니다.

## 자주 묻는 질문

### Q: 자체 NFT 컨트랙트를 쓸 수 있나요?

**A:** 권장하지 않습니다. 플랫폼이 발행한 소각 불가 NFT 컬렉션만 지원하며, 다른 ERC-721을 쓰면 카드 스캔 누락이나 배당 미지급이 발생할 수 있습니다.

### Q: NFT 배당은 어떻게 지급되나요?

**A:** 매매나 일반 이체 시 배당 라우트 잔액을 확인하고 NFT 1장당 설정 금액을 NFT 보유자에게 자동 지급합니다.

### Q: NFT와 LP의 배당 비율을 조정할 수 있나요?

**A:** '매수·매도 수수료 설정'에서 NFT 배당과 LP 배당 비율을 각각 구성합니다.

### Q: 발행하면 바로 거래할 수 있나요?

**A:** 아닙니다. 먼저 풀 생성 도구에서 유동성을 추가해야 매매할 수 있습니다.

## GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**

