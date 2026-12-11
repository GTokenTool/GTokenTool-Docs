---
description: '유료 민팅과 최대 8단계 초대 리베이트가 있는 NFT 판매 컨트랙트 배포. 가격, 지불 코인, 주소당 한도 설정.'
---

# NFT 판매

NFT 판매는 유료 민팅이 있는 컨트랙트를 온체인에 배포합니다. 사용자가 설정한 가격과 지불 코인으로 NFT를 민팅하고 추천인은 단계에 따라 리베이트를 받습니다. 가격, 지불 코인, 최대 수량, 주소당 한도는 생성 시 설정하며 생성 후 콘솔에서 계속 조정할 수 있습니다.

가격과 리베이트 없이 계속 민팅할 수 있는 NFT 컬렉션만 원한다면 [NFT 생성](nft-minting.md)을 사용하세요.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 배포 요금·Gas를 낼 네이티브 코인.
2. 판매 이름, 심볼, 설명.
3. NFT 이미지 한 장. 업로드하거나 `ipfs://` / `https://` 링크를 입력합니다.
4. 민팅 가격, 지불 코인, 최대 민팅 수량, 주소당 상한 계획.
5. 초대 리베이트를 켠다면 최대 8단계 비율을 미리 계획.

## 진행 단계

### 1. 지갑 연결 및 네트워크 선택

[https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56)을 열고 지갑을 연결합니다. 페이지가 현재 네트워크에 NFT 판매 팩토리가 배포되어 있는지 확인합니다.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>NFT 판매 파라미터 입력</p></figcaption></figure>

### 2. 기본 정보 입력

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>판매 이름, NFT 컨트랙트, 지불 코인 입력</p></figcaption></figure>

* **판매 이름**: 예: `G Token Pass`.
* **판매 심볼**: 예: `GTP`.
* **판매 설명**: 민팅 페이지에 표시됩니다.

### 3. 전시 자료 입력

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>커버와 전시 자료 업로드</p></figcaption></figure>

* **NFT 이미지**: 민팅 페이지에 표시되는 이미지. 업로드하거나 링크를 붙여 넣습니다.
* **그룹 링크**: Telegram 그룹 링크. 예: `https://t.me/gtoken`. 참여자에게 표시됩니다.

### 4. 판매 규칙 설정

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>가격, 구매 제한, 시간 설정</p></figcaption></figure>

* **민팅 가격**: 사용자가 NFT 1개를 민팅할 때 지불할 금액.
* **지불 코인**: 해당 체인의 주요 지불 코인을 고르거나 ERC-20 주소를 직접 입력합니다.
* **최대 민팅 수량**: 이번 판매에서 최대 판매 수량.
* **수취 주소**: 사용자가 지불한 자금이 실시간으로 들어갈 주소. 기본값은 현재 지갑.
* **주소당 민팅 상한**: 주소마다 최대 민팅 수량. 비우면 제한 없음.

### 5. 초대 리베이트 설정(선택)

최대 8단계이며 각 단계는 민팅 금액의 비율로 해당 단계 추천인에게 지급됩니다. `단계 추가`를 눌러 계속 추가하고 오른쪽 `✕`로 삭제합니다.

### 6. 요금 확인 후 생성

페이지 하단에 표시됩니다.

* **배포 서비스 요금**: 현재 체인 기준, 페이지 표시를 따름.
* **플랫폼 수수료**: NFT 판매액의 2%.

확인 후 `NFT 판매 생성`을 누르고 지갑에서 요금과 Gas를 지불합니다. 성공하면 페이지에 판매 컨트랙트 주소가 표시됩니다.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>요금 확인 후 판매 생성</p></figcaption></figure>

## 결과와 주의사항

* [내 NFT 판매](https://www.gtokentool.com/nft/sales?chainId=56)에서 본인이 만든 모든 판매 컨트랙트를 볼 수 있고 '콘솔'을 눌러 관리로 들어갑니다.
* 콘솔에서 민팅 가격, 초대 리베이트, 민팅 한도를 수정하고 계속 민팅할 수 있습니다.
* 판매 링크를 사용자에게 보내면 설정한 규칙대로 민팅에 참여합니다.

## 자주 묻는 질문

### Q: NFT 판매와 NFT 생성의 차이는 무엇인가요?

**A:** NFT 생성은 컬렉션만 배포하고, NFT 판매는 가격, 지불 코인, 구매 제한, 초대 리베이트가 있는 판매 컨트랙트를 배포해 공개 판매에 적합합니다.

### Q: 자체 토큰으로 대금을 받을 수 있나요?

**A:** 가능합니다. 지불 코인은 해당 체인의 주요 코인을 지원하며 임의 ERC-20 토큰 주소를 직접 입력할 수도 있습니다.

### Q: 리베이트는 최대 몇 단계인가요?

**A:** 최대 8단계이며 각 단계는 민팅 금액의 비율로 해당 단계 추천인에게 지급됩니다.

### Q: 생성 후 가격과 한도를 바꿀 수 있나요?

**A:** 가능합니다. 민팅 가격, 초대 리베이트, 민팅 한도를 콘솔에서 계속 조정할 수 있습니다.

### Q: 플랫폼 수수료는 어떻게 받나요?

**A:** NFT 판매액의 2%를 사용자가 민팅 결제할 때 정산하며 배포 시에는 배포 서비스 요금을 별도로 받습니다.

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
