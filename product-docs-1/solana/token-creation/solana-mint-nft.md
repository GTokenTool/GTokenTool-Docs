---
description: '화면 순서대로 Solana NFT 생성: 지갑 연결, 이미지 업로드, 정보 입력, 권한 설정, 확인.'
hidden: true
---

# Solana에서 NFT 만드는 방법

이 글은 생성 페이지 순서대로 GTokenTool로 Solana에서 NFT를 만드는 방법을 단계별로 설명합니다. 지갑 연결, NFT 모드 선택, 이미지 업로드, 정보 입력, 권한 설정, 마지막 확인 순서입니다. 각 단계에 화면 스크린샷이 있어 처음 하는 사용자가 대조하며 따라 하기 좋습니다.

여기서 소개하는 기능은 [Solana NFT 생성 튜토리얼](mint-nft.md)과 같으며 그 글에는 영상 시연이 있습니다.

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 플랫폼 서비스 요금은 0.05 SOL입니다. 계정 렌트, 네트워크 수수료 등 잡비를 더하면 지갑에는 0.05 SOL보다 많이 필요할 수 있으며 정확한 금액은 제출 전 페이지 표시를 기준으로 합니다.
3. VPN/가속기를 준비해 네트워크가 원활하도록 하세요.
4. NFT 이미지(Logo로 업로드)와 관련 정보.
5. 휴대폰으로 작업할 때는 Phantom 지갑이나 OKX Web3 지갑을 사용하고 TP 지갑은 사용하지 마세요. TP 지갑은 로고를 업로드할 수 없습니다.

## 진행 단계

### 1. Phantom 지갑 연결

발행 페이지 [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)을 열고 '지갑 연결'을 누른 뒤 네트워크 노드에서 **Main**(메인넷)을 선택합니다. 아래 그림은 테스트넷으로 설명하지만 실제 생성은 Main을 선택하세요.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>지갑 연결 클릭 및 네트워크 선택</p></figcaption></figure>

'지갑 연결'을 누르면 지갑 선택 창이 뜹니다. Phantom을 선택하고 지갑에서 연결을 확인합니다. 지갑에는 0.05 SOL 서비스 요금과 계정 렌트·네트워크 수수료를 낼 충분한 SOL이 있어야 하며 정확한 금액은 제출 전 페이지 표시를 기준으로 합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Phantom 지갑 선택</p></figcaption></figure>

연결에 성공하면 페이지 오른쪽 위에 지갑 주소가 표시됩니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>오른쪽 위 지갑 주소 표시</p></figcaption></figure>

### 2. NFT 모드 선택

'토큰 모드' 드롭다운을 눌러 'NFT'를 선택합니다. 페이지가 NFT 입력 항목으로 전환됩니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>NFT 모드 선택</p></figcaption></figure>

### 3. NFT 이미지 업로드

Logo 영역을 눌러 NFT로 사용할 이미지를 선택합니다. 권장 크기는 1000×1000픽셀이며 png, jpg, gif를 지원합니다. 업로드되지 않으면 네트워크를 바꿔 다시 시도하세요. 성공하면 업로드 영역에 이미지와 파일명이 표시됩니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>NFT 이미지 업로드</p></figcaption></figure>

### 4. NFT 정보 입력

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>NFT 정보 입력</p></figcaption></figure>

**NFT 전체 이름**: NFT 이름, 최대 32자.

**NFT 심볼**: NFT 약칭, 최대 10자.

**NFT 설명**: 이 NFT에 대한 소개.

### 5. 선택 정보 입력

아래 항목은 모두 선택이며 필요 없으면 비워 둡니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>선택 정보 입력</p></figcaption></figure>

**공식 웹사이트**: 프로젝트 공식 웹사이트 링크.

**Telegram**: Telegram 링크.

**Twitter**: Twitter(X) 링크.

**Discord**: Discord 링크.

**태그**: 최대 5개. 태그 내용을 입력하고 '추가'를 누르면 추가되며 맞지 않는 태그는 삭제할 수 있습니다.

### 6. 고급 옵션 설정(선택)

'고급 옵션' 스위치를 켜면 생성 시 다음 권한을 포기할지 결정할 수 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>고급 옵션</p></figcaption></figure>

**업데이트 권한 포기**: 포기 후 NFT 메타데이터(이름, 심볼, 이미지 등)를 수정할 수 없습니다.

**동결 권한 포기**: 포기 후 보유자 지갑의 토큰을 동결할 수 없습니다.

### 7. '확인'을 눌러 생성 완료

모든 정보를 확인하고 '확인'을 누른 뒤 지갑 창에서 결제를 확인합니다. 성공하면 페이지에 '토큰 생성 성공' 창이 뜨고 토큰 컨트랙트 주소가 표시되며 복사할 수 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>생성 성공, 컨트랙트 주소 표시</p></figcaption></figure>

## 결과와 주의사항

* 팝업에 '토큰 생성 성공'과 컨트랙트 주소가 뜨면 NFT가 생성된 것입니다. Solana 블록 탐색기 [https://solscan.io](https://solscan.io)에서 주소를 검색해 확인할 수 있습니다.
* 권한은 포기 후 복구할 수 없으므로 생성 전에 신중히 결정하세요.
* 지갑에 당분간 이미지나 이름이 표시되지 않는 것은 보통 지갑 정보 업데이트 지연이며 먼저 블록 탐색기에서 확인할 수 있습니다.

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
