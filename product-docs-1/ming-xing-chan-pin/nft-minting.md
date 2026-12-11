---
description: 'ERC-721 NFT 컬렉션 배포. 이름, 심볼, 설명, 수량, 커버 설정, 생성 후 계속 민팅 가능.'
---

# NFT 생성

NFT 생성은 온체인에 ERC-721 컬렉션을 배포하는 것입니다. 컬렉션 생성 후 임의 주소로 계속 민팅할 수 있으며 이름, 심볼, 설명, 커버는 이후 콘솔에서 수정할 수 있습니다.

이 페이지는 컬렉션 생성만 담당하며 유료 판매와 초대 리베이트는 없습니다. 유료 민팅을 원하면 [NFT 판매](nft-sale.md)를 참고하세요.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 배포 요금·Gas를 낼 네이티브 코인.
2. NFT 이름, 심볼, 설명.
3. 커버 이미지 한 장. 이미지를 업로드하거나 `ipfs://` 또는 `https://` 링크를 직접 입력할 수 있습니다.
4. 발행 수량 상한 계획. 페이지는 최대 7000개까지 지원합니다.

## 진행 단계

### 1. 지갑 연결 및 네트워크 선택

[https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56)을 열고 지갑을 연결합니다. 현재 네트워크에 NFT 컬렉션 팩토리가 배포되어 있어야 하며 페이지가 지원 여부를 바로 알려 줍니다.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>NFT 컬렉션 정보 입력</p></figcaption></figure>

### 2. 컬렉션 정보 입력

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>이름, 심볼, 수량, 소유권 주소, 커버 입력</p></figcaption></figure>

* **NFT 이름**: 컬렉션 이름. 예: `G Token Pass`.
* **NFT 심볼**: 컬렉션 기호. 예: `GTP`.
* **NFT 설명**: 컨트랙트에 기록되며 비워 둘 수 있습니다.
* **NFT 수량**: 컬렉션 최대 발행 수량. 7000을 넘을 수 없습니다.
* **소유권 주소**: 기본값은 현재 지갑이며 다른 주소로 바꿀 수 있습니다.
* **Logo Url**: 커버 이미지를 업로드하거나 이미지 링크를 붙여 넣습니다.

페이지가 배포 후의 컨트랙트 주소를 미리 계산하므로 생성 전에 확인할 수 있습니다.

### 3. 생성

배포 비용을 확인하고 `NFT 생성`을 누른 뒤 지갑에서 비용과 Gas를 지불합니다. 성공하면 페이지에 NFT 컨트랙트 주소가 표시됩니다.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>배포 비용 확인 후 'NFT 생성' 클릭</p></figcaption></figure>

## 결과와 주의사항

* [내 NFT](https://www.gtokentool.com/nft/mine?chainId=56)에서 본인이 만든 모든 컬렉션을 볼 수 있고 '콘솔'을 눌러 관리로 들어갑니다.
* 콘솔에서 이름, 커버를 수정하고 임의 주소로 계속 민팅할 수 있습니다.
* 가격, 구매 제한, 추천 리베이트가 필요하면 [NFT 판매](nft-sale.md)로 판매 컨트랙트를 별도 배포하세요.

## 자주 묻는 질문

### Q: NFT 생성과 NFT 판매의 차이는 무엇인가요?

**A:** NFT 생성은 컬렉션만 배포하고 이후 필요에 따라 민팅합니다. NFT 판매는 가격, 지불 코인, 구매 제한, 초대 리베이트가 있는 판매 컨트랙트를 배포해 공개 판매에 적합합니다.

### Q: 한 컬렉션에서 최대 몇 개까지 발행할 수 있나요?

**A:** 페이지 제한은 최대 7000개입니다.

### Q: 어떤 이미지 형식을 지원하나요?

**A:** 일반적인 JPG, PNG, GIF, SVG 등을 지원하며 `ipfs://` 또는 `https://` 링크를 직접 입력할 수도 있습니다.

### Q: 생성 후 이름과 커버를 바꿀 수 있나요?

**A:** 가능합니다. 컬렉션 생성 후 이름, 심볼, 설명, 커버를 콘솔에서 수정할 수 있습니다.

### Q: 생성한 NFT는 어느 체인에 있나요?

**A:** 현재 선택한 네트워크입니다. 네트워크를 바꾸면 다른 체인의 컨트랙트가 생성됩니다.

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
