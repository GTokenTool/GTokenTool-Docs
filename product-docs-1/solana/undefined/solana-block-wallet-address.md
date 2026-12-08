---
description: 토큰 프리즈 권한으로 단일 또는 다수 보유 계정을 동결/해제합니다.
icon: lock
---

# Solana 계정 프리즈

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 계정 프리즈" — id: kfcU6ELNU5JYpNXFoZUV, path: /solana/undefined/solana-block-wallet-address

***

### description: 토큰 프리즈 권한으로 단일 또는 다수 보유 계정을 동결/해제합니다.

## Solana 계정 프리즈

계정 프리즈 도구는 Freeze Authority를 가진 프로젝트가 지정 사용자의 토큰 계정을 잠글 수 있게 합니다. 동결되면 해당 토큰의 입출금이 불가합니다(온체인 차단 목록). 이후 해제도 가능합니다. SPL과 Token-2022를 지원합니다.

전형 용도: 해킹 후 도난 자산 이동 차단, 악성 사용자/봇 제한. 단일 주소 또는 보유 필터 후 일괄 실행.

### 준비물

1. 생성 시 프리즈 권한을 유지했고, 연결 지갑이 그 권한 주소일 것. 권한을 포기했다면 사용할 수 없습니다.
2. 동결(또는 해제) 대상: 보유 지갑 주소 또는 토큰 계정 주소.
3. 수수료·네트워크 비용용 SOL. 「작업 요약」에 이번 요금이 표시됩니다(스크린샷 기준 단일 0.05 SOL, 일괄 주소당 0.0001 SOL — 페이지 표시 우선).

### 단계

#### 1. 계정 프리즈 페이지를 열고 지갑 연결

[계정 프리즈](https://sol.gtokentool.com/ko/Token/management/actions/freeze)를 열고 지갑을 연결한 뒤 네트워크에서 **Main**을 선택합니다.

<figure><img src="../../.gitbook/assets/ko-20ipbQz1IYOochBznIhR-image.png" alt=""><figcaption><p>지갑 연결 및 네트워크 선택</p></figcaption></figure>

#### 2. 단일 동결/해제 선택

상단에 「동결/해제」(단일)와 「일괄 동결/해제」(4단계)가 있습니다. 단일이면 「동결/해제」를 클릭합니다.

<figure><img src="../../.gitbook/assets/ko-freeze-02-form.png" alt=""><figcaption><p>단일 동결</p></figcaption></figure>

#### 3. 주소 입력 후 동결 또는 해제

먼저 「토큰 주소」를 입력합니다. 로드 후 작업 요약에 프리즈 권한 주소와 현재 지갑이 권한을 갖는지 표시됩니다.

<figure><img src="../../.gitbook/assets/ko-QFrgSjWDuzIxyDSaAG89-image.png" alt=""><figcaption><p>토큰 주소 입력</p></figcaption></figure>

「작업 주소」에서:

1. **주소 유형**: 보유 지갑 주소 / 토큰 계정 주소
2. **주소**: 대상 붙여넣기
3. **실행 동작**: 동결 / 해제

요약에서 티커·잔액·동결 상태를 확인한 뒤 우측 버튼 → 지갑 승인.

<figure><img src="../../.gitbook/assets/ko-ecrv6e7CJCmd9py0O7CE-image.png" alt=""><figcaption><p>유형·주소·동작 선택</p></figcaption></figure>

#### 4. 일괄 동결/해제

여러 주소면 「일괄 동결/해제」. 보유 주소를 필터한 뒤 일괄 실행합니다.

<figure><img src="../../.gitbook/assets/ko-EcZnL4kHUvZwTxJBZRdA-image.png" alt=""><figcaption><p>일괄 동결</p></figcaption></figure>

**① 토큰 주소**: 단일과 동일.

<figure><img src="../../.gitbook/assets/ko-eD7NTHFZlBhnT6iaLr63-image.png" alt=""><figcaption><p>토큰 주소 입력</p></figcaption></figure>

**② 주소 유형과 동작**

<figure><img src="../../.gitbook/assets/ko-XgExOExIQpXPk8adjdbg-image.png" alt=""><figcaption><p>유형과 동작</p></figcaption></figure>

**③ 필터(선택)**: 보유 가치(≥ SOL), 토큰 잔액(≥ 수량). 둘 다 넣으면 하나라도 충족하면 남깁니다.

**④ 화이트리스트(선택)**: 한 줄에 지갑 하나. 목록은 동결하지 않습니다.

**⑤ 동결 목록 생성**: 「보유 지갑 주소 조회」. 조건에 맞는 주소가 「블랙리스트」에 들어가고 건수가 표시됩니다. 확인 후 일괄 제출·지갑 승인.

<figure><img src="../../.gitbook/assets/ko-Rg8GKlznrQHO7J88Xwlv-image.png" alt=""><figcaption><p>조회 및 블랙리스트 확인</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ko-fQJXNVC9xcL02nMGXUWh-image.png" alt=""><figcaption><p>일괄 확인 후 제출</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ko-JRj91oIk85MFNPMKgUvq-image.png" alt=""><figcaption><p>일괄 결과</p></figcaption></figure>

### 결과와 주의사항

* 확인 후 [Solscan](https://solscan.io)에서 동결 상태를 볼 수 있습니다.
* Freeze Authority가 연결 지갑에 없으면 실패합니다.
* 동결은 해당 mint의 그 토큰 계정만이며 SOL·다른 토큰은 잠그지 않습니다.

### FAQ

#### Q: 차단(동결)이란?

**A:** 해당 토큰 입출금을 잠시 막습니다. 해제 전까지 전송·거래 불가입니다.

#### Q: 누가 동결할 수 있나요?

**A:** 해당 토큰의 Freeze Authority를 가진 지갑만 가능합니다.

#### Q: 동결 계정은 받을 수 있나요?

**A:** 아니요. 입출금 모두 불가입니다.

#### Q: 어떻게 해제하나요?

**A:** Freeze 권한 지갑이 본 페이지에서 「해제」를 선택하면 됩니다.

#### Q: 전체 유동성에 영향이 있나요?

**A:** 동결된 계정만 영향받습니다.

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
