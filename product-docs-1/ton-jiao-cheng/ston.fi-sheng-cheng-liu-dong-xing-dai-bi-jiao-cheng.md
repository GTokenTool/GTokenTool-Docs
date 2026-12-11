---
description: 'STON.fi에서 TON 토큰 유동성을 추가하고 LP Token을 생성하는 전체 단계.'
---

# STON.fi 유동성 토큰 생성 튜토리얼

STON.fi는 TON의 주요 AMM DEX 중 하나로 TON과 임의 Jetton으로 풀을 만들고 유동성을 추가·제거할 수 있습니다. 유동성을 추가하면 풀 지분을 나타내는 LP Token을 받고 거래 수수료는 LP Token 가치에 반영됩니다.

이 튜토리얼은 '지갑 연결 → 토큰 선택 → 수량 입력 → 확인' 순서로 STON.fi에서 유동성을 추가하고 LP Token을 만드는 전체 흐름을 설명합니다.

## 준비 사항

1. TON 지갑: Tonkeeper([설치 튜토리얼](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask, MyTonWallet.
2. Gas용 메인넷 TON, 최소 5~10 TON 권장.
3. 유동성을 제공할 토큰 쌍, 양쪽 가치가 대략 같게.
4. 토큰 컨트랙트 주소와 수량 확인. 풀 생성과 Gas에 보통 약 1.7 TON이 추가로 들며 지갑에 최소 2.7 TON이 있어야 거래를 시작할 수 있습니다.
5. 보안 안내: 공식 채널에서 지갑을 설치하고 소액으로 먼저 테스트한 뒤 대액을 다루며 니모닉은 오프라인 저장하세요.

## 진행 단계

### 1. 지갑 연결

STON.fi 공식 웹사이트 [https://app.ston.fi/pools](https://app.ston.fi/pools)를 열고 오른쪽 위 `Connect Wallet`을 눌러 지갑을 연결합니다.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

지갑 목록이 뜨면 Tonkeeper를 선택하고 지갑 확장 팝업에서 연결을 확인합니다.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. 유동성 생성

페이지의 `Add liquidity`를 누르고 풀에 넣을 토큰을 선택합니다.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

토큰 컨트랙트 주소를 입력하고 추가할 토큰 수량을 정합니다.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. 거래 확인

이상이 없으면 `Confirm`을 누르고 지갑 팝업에서 확인합니다.

## 결과와 주의사항

* 지갑 확인 후 풀 페이지에서 해당 LP Token을 볼 수 있으면 유동성 추가 성공입니다.
* 풀 생성과 Gas에 보통 약 1.7 TON이 추가로 들며 지갑에 최소 2.7 TON이 있어야 거래를 시작할 수 있습니다.
* LP Token 가치는 풀 자산 비율에 따라 변하며 AMM 풀의 정상 현상으로 비영구적 손실 요인이 포함됩니다. 수수료 수익은 LP Token 가치 상승으로 반영되며 STON.fi는 따로 표시하지 않습니다.
* STON.fi에서 직접 작업하지 않으려면 GTokenTool TON 사이트의 유동성 도구(플랫폼 서비스 요금 2 TON/회, 온체인 Gas 별도)를 사용할 수 있습니다: [유동성 생성](https://ton.gtokentool.com/fluidity/create) · [유동성 추가](https://ton.gtokentool.com/fluidity/add) · [유동성 제거](https://ton.gtokentool.com/fluidity/remove) · [유동성 소각](https://ton.gtokentool.com/fluidity/burn)

## 자주 묻는 질문

### Q: STON에서 토큰 프로필 이미지가 없으면 어떻게 하나요?

**A:** STON에 신청하고 풀에 1만 U 이상 유동성이 있어야 기본 목록에 들어가 이미지를 받을 수 있습니다. 신청 링크: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: 유동성 생성 시 잔액 부족이 뜨는 이유는 무엇인가요?

**A:** STON에서 풀 생성과 Gas에 약 1.7 TON이 추가로 들며 지갑에 최소 2.7 TON이 있어야 거래를 시작할 수 있습니다.

### Q: STON에서 거래에 수수료가 있나요?

**A:** 거래마다 0.3%가 들며 0.2%는 풀 규모 확대와 유동성 제공자에게, 0.1%는 STON.fi 프로토콜에 지급됩니다.

### Q: LP Token 가치가 변하는 이유는 무엇인가요?

**A:** AMM 풀의 정상 현상이며 풀 자산 비율에 따라 가치가 변하고 비영구적 손실 요인이 포함됩니다.

### Q: 유동성 추가 후 수익이 보이지 않는 이유는 무엇인가요?

**A:** 수익은 LP Token 자체 가치 상승으로 반영되며 STON.fi는 수수료 수익을 따로 표시하지 않습니다.

### Q: 최소 유동성 추가량은 얼마인가요?

**A:** 이론상 최소 제한은 없지만 Gas 비중이 너무 높으면 비경제적이므로 최소 10 TON 이상 가치를 권장합니다.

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
