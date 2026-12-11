---
description: '하나의 주소에서 여러 수신자에게 NFT를 전송. CSV 가져오기 지원, 단일 거래로 여러 전송을 처리해 Gas를 최대 90% 절약.'
---

# NFT 일괄 전송

**GTokenTool**의 **NFT 일괄 전송 도구**는 NFT 대량 전송의 번거로운 작업을 해결하는 효율적인 온체인 분배 도구입니다. **다중 주소 원클릭 가져오기, 자동 일괄 실행, 전송 상태 실시간 추적**을 지원합니다. Gas와 작업 시간을 크게 절약하고 자산이 정확히 도착하도록 보장합니다. 에어드롭 마케팅과 커뮤니티 인센티브가 필요한 **NFT 프로젝트 팀, 디지털 아티스트, 커뮤니티 운영자**에게 특히 적합하며 사용자 참여와 브랜드 홍보 효율을 높이는 고성능 도구입니다.

## 준비 사항

* 지갑을 연결하고 네트워크를 확인하며 Gas를 낼 네이티브 코인을 준비합니다.
* NFT 컨트랙트 주소를 준비합니다.
* 수신 주소와 tokenId를 한 줄에 하나씩 정리합니다.
* 현재 지갑이 해당 NFT를 보유하고 있는지 확인합니다.

## 진행 단계

### 1. 지갑 연결 및 NFT 컨트랙트 입력

[NFT 일괄 전송](https://gtokentool.com/sendernft?chainId=56)을 열고 지갑을 연결한 뒤 보낼 ERC-721 컨트랙트 주소를 입력합니다.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>NFT 컨트랙트 주소 입력</p></figcaption></figure>

### 2. 승인 및 수신 주소 입력

먼저 해당 NFT 컨트랙트의 전송 권한을 일괄 도구 컨트랙트에 승인하고(한 번만), '수신 주소,TokenID' 형식으로 행별 입력하며 한 배치 최대 200건입니다.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>수신 주소와 TokenID 입력</p></figcaption></figure>

### 3. 확인 후 전송

서비스 요금을 확인하고 전송을 눌러 지갑에서 거래를 승인합니다.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>확인 후 전송</p></figcaption></figure>

## 결과와 주의사항

* NFT 일괄 전송은 플랫폼 요금이 없고 Gas만 지불합니다.
* 각 tokenId는 한 번만 전송할 수 있으며 주소와 tokenId 수량이 대응해야 합니다.
* 전송 전에 소액으로 시험해 컨트랙트와 tokenId가 맞는지 확인하세요.

## 자주 묻는 질문

### Q: 수수료는 어떻게 계산되나요?

**A:** 무료로 사용하며 Gas만 지불합니다.

### Q: 잘못 보낸 것을 취소할 수 있나요?

**A:** 온체인 거래는 취소할 수 없으므로 확인 후 전송하세요.

### Q: 전송에 실패하면 반환되나요?

**A:** 실패한 NFT는 원래 지갑으로 자동 반환됩니다.

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/GTokenTool/GTokenTool-Docs)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
