---
description: 'Solana에서 NFT 생성: NFT 모드 선택, 이미지 업로드, 이름과 설명 입력, 권한 설정.'
---

# Solana NFT 생성 튜토리얼

GTokenTool의 NFT 생성 기능은 Solana에서 NFT(대체 불가능 토큰)를 민팅합니다. 이미지를 업로드하고 이름, 심볼, 설명을 입력한 뒤 확인하면 온체인에서 유일한 디지털 컬렉터블이 생성됩니다. Metaplex 공식 표준을 따르며 프로토콜 세부 사항을 알거나 코드를 작성할 필요가 없습니다.

디지털 아티스트의 작품 발행, 프로젝트 팀의 NFT 티켓·멤버십 카드 제작, 일반 사용자의 온체인 기념품 민팅에 적합합니다. 화면을 단계별로 스크린샷과 함께 보려면 [Solana에서 NFT 만드는 방법](solana-mint-nft.md)을 참고하세요.

## 영상 튜토리얼

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 플랫폼 서비스 요금은 0.05 SOL입니다. 계정 렌트, 네트워크 수수료 등 잡비를 더하면 지갑에는 0.05 SOL보다 많이, 약 0.07 SOL이 필요할 수 있으며 정확한 금액은 제출 전 페이지 표시를 기준으로 합니다.
3. VPN/가속기를 준비해 네트워크가 원활하도록 하세요.
4. NFT 이미지(Logo로 업로드)와 관련 정보.
5. 휴대폰으로 작업할 때는 Phantom 지갑이나 OKX Web3 지갑을 사용하고 TP 지갑은 사용하지 마세요. TP 지갑은 로고를 업로드할 수 없습니다.

## 진행 단계

### 1. Phantom 지갑 연결

발행 페이지 [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)을 엽니다.

'지갑 연결'을 누르고 지갑에서 연결을 확인한 뒤 네트워크 노드에서 **Main**(메인넷)을 선택합니다. 아래 그림은 테스트넷으로 설명하지만 실제 생성은 Main을 선택하세요.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>지갑 연결 및 메인넷 선택</p></figcaption></figure>

### 2. NFT 모드 선택, NFT 정보 입력

'토큰 모드'에서 'NFT'를 선택하면 페이지가 NFT 입력 항목으로 전환됩니다. NFT 이미지를 업로드한 뒤 다음 정보를 입력합니다.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>NFT 모드 선택</p></figcaption></figure>

**NFT 전체 이름**: NFT 이름, 최대 32자.

**NFT 심볼**: NFT 약칭, 최대 10자.

**NFT 설명**: 이 NFT에 대한 소개.

### 3. 연락처 추가(선택)

프로젝트 SNS 링크를 표시하려면 '`연락처 추가`' 스위치를 켜고 필요한 항목을 입력합니다.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>연락처 추가</p></figcaption></figure>

**공식 웹사이트**: 프로젝트 공식 웹사이트 링크.

**Telegram**: Telegram 링크.

**Twitter**: Twitter(X) 링크.

**Discord**: Discord 링크.

### 4. 고급 옵션 설정(선택)

고급 옵션을 켜면 생성 시 다음 권한을 포기할지 결정할 수 있습니다.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>권한 설정</p></figcaption></figure>

* **업데이트 권한 포기**: 포기 후 NFT 메타데이터(이름, 심볼, 이미지 등)를 수정할 수 없습니다.
* **동결 권한 포기**: 포기 후 보유자 지갑의 토큰을 동결할 수 없습니다.
* **추가 발행 권한 포기**: 포기 후 더 많은 공급량을 민팅할 수 없습니다.

### 5. 'Confirm'을 눌러 NFT 생성

모든 정보를 확인하고 '`Confirm`' 버튼을 누릅니다. 지갑에 거래 확인이 뜨면 지갑에서 '`Confirm`'을 눌러 요금을 지불하면 생성이 완료됩니다.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

### 6. NFT 정보 확인

생성에 성공하면 페이지에 NFT 컨트랙트 주소가 표시되며 복사할 수 있습니다.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>컨트랙트 주소 표시</p></figcaption></figure>

이후 '`토큰 관리`'에 들어가 NFT 목록에서 방금 만든 NFT를 찾아 관리할 수 있고, 페이지 위 검색란에 컨트랙트 주소를 입력해 바로 찾을 수도 있습니다. Solana 블록 탐색기 [https://solscan.io](https://solscan.io)에서 주소를 검색해 정보를 확인할 수도 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>블록 탐색기 토큰 정보 표시</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 컨트랙트 주소가 표시되고 '토큰 관리'의 NFT 목록이나 Solscan에서 찾을 수 있으면 생성이 완료된 것입니다.
* 권한은 포기 후 복구할 수 없으므로 생성 전에 신중히 결정하세요.

## 자주 묻는 질문

### Q: Solana에서 NFT를 만들려면 컨트랙트 소스 공개가 필요한가요?

**A:** 필요 없습니다. Solana의 토큰은 공식 배포 컨트랙트로 생성되는 계정이며 모든 SPL 토큰이 같은 컨트랙트를 사용합니다.

### Q: 생성 후 지갑에 알 수 없는 토큰으로 표시되거나 이미지가 안 보이는 이유는 무엇인가요?

**A:** Phantom 지갑 정보가 늦게 반영되어 로고와 이름 표시까지 시간이 걸릴 수 있습니다. 먼저 Solana 탐색기에서 컨트랙트 주소를 검색해 확인하세요.

### Q: 이미지 업로드에 요금이 있나요?

**A:** 없습니다. 플랫폼이 IPFS 저장소를 사용하며 업로드는 무료입니다.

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
