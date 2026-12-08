---
description: Solana에서 NFT 생성 단계 — 지갑 연결, 이미지 업로드, 정보 입력, 권한 설정, 확정.
icon: hexagon-vertical-nft
---

# Solana에서 NFT 만드는 방법

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana에서 NFT 만드는 방법" — id: oG3uG9asoM4ASwPZjwi7, path: /solana/undefined/solana-mint-nft

***

### description: Solana에서 NFT 생성 단계 — 지갑 연결, 이미지 업로드, 정보 입력, 권한 설정, 확정.

## Solana에서 NFT 만드는 방법

GTokenTool 생성 페이지 순서대로 지갑 연결 → NFT 모드 → 이미지 → 정보 → 권한 → 확정까지 안내합니다. 단계마다 UI 스크린샷이 있어 처음 사용하기 좋습니다.

기능은 [Solana NFT 생성 가이드](mint-nft.md)와 같고, 그쪽에는 영상도 있습니다.

### 준비물

1. Solana 지갑(Phantom 권장).
2. 서비스 수수료 0.05 SOL(렌트·네트워크비 포함 시 그 이상. 제출 전 표시 우선).
3. 안정적인 VPN/가속기.
4. NFT 이미지(Logo로 업로드)와 메타데이터.
5. 모바일은 Phantom 또는 OKX Web3. TP는 Logo 업로드 불가.

### 단계

#### 1. Phantom 연결

[https://sol.gtokentool.com/ko/Token/createToken](https://sol.gtokentool.com/ko/Token/createToken)을 열고 「지갑 연결」, 네트워크는 **Main**. 스크린샷은 테스트넷일 수 있으니 실제는 Main.

<figure><img src="../../.gitbook/assets/01-connect.png" alt=""><figcaption><p>연결 및 네트워크 선택</p></figcaption></figure>

「지갑 연결」 후 **Phantom**을 고르고 승인합니다.

<figure><img src="../../.gitbook/assets/ko-gKjmpbHvI8fbjJsWkc1p-Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Phantom 선택</p></figcaption></figure>

연결되면 우측 상단에 지갑 주소가 표시됩니다.

<figure><img src="../../.gitbook/assets/ko-dytbdseDabQevKWQbAhv-Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>우측 상단 지갑 주소</p></figcaption></figure>

#### 2. NFT 모드 선택

「토큰 모드」에서 **NFT**를 선택합니다.

<figure><img src="../../.gitbook/assets/ko-zAlpw7rDpKRSm0iQdYdz-Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>NFT 모드</p></figcaption></figure>

#### 3. NFT 이미지 업로드

Logo 영역을 클릭해 이미지를 선택합니다. 권장 1000×1000, png/jpg/gif.

<figure><img src="../../.gitbook/assets/ko-wrMmMClitzUZ1pAs0Kh7-Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>NFT 이미지 업로드</p></figcaption></figure>

#### 4. NFT 정보 입력

<figure><img src="../../.gitbook/assets/ko-y69TkTOGYnVhd6lrv95M-Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>NFT 정보</p></figcaption></figure>

**NFT 이름**(최대 32) / **NFT 티커**(최대 10) / **NFT 설명**.

#### 5. 선택 항목

<figure><img src="../../.gitbook/assets/ko-vxx2lmk7SbG7gLA4c937-Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>선택 항목</p></figcaption></figure>

웹사이트 / Telegram / Twitter / Discord / 태그(최대 5).

#### 6. 고급 옵션(선택)

<figure><img src="../../.gitbook/assets/ko-dWrgCZsTwhsugUuSLrbl-Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>고급 옵션</p></figcaption></figure>

**업데이트 권한 포기** / **프리즈 권한 포기**.

#### 7. 「확정」으로 생성

확인 후 「확정」→ 지갑 승인. 성공 시 컨트랙트 주소가 표시됩니다.

<figure><img src="../../.gitbook/assets/ko-4yzBgpgyzv6qlZgq9Ele-Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>생성 성공 및 주소</p></figcaption></figure>

### 결과와 주의사항

* 성공 팝업과 주소 표시가 완료 신호입니다. [Solscan](https://solscan.io)에서 확인하세요.
* 포기한 권한은 복구할 수 없습니다.
* 지갑 표시가 늦으면 익스플로러를 먼저 확인하세요.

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
