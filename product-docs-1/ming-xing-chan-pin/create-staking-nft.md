---
description: 'NFT 스테이킹 마이닝 풀 생성. 지정 NFT 컬렉션을 스테이킹하고 초 단위 보상 적립, 락업 기간과 추천 리베이트 지원.'
---

# 스테이킹 NFT 마이닝 생성

스테이킹 NFT 마이닝은 NFT를 풀에 넣고 시간에 따라 보상 토큰이 계속 생산되는 방식입니다. 사용자는 한 번에 여러 NFT를 스테이킹할 수 있고 보상은 초 단위로 누적되어 언제든 수령하며 해제 시 같은 NFT를 돌려받습니다.

생성 흐름은 [스테이킹 마이닝 생성](create-mining.md)과 거의 같으며 스테이킹 대상이 ERC-20에서 NFT 컬렉션으로 바뀐 점만 다릅니다.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 배포 요금·Gas를 낼 네이티브 코인.
2. 받을 **NFT 컨트랙트 주소**. 풀은 이 컬렉션의 NFT만 받으며 스테이킹 전에 사용자가 NFT를 승인해야 합니다.
3. **보상 토큰**: 사용자가 채굴하는 보상으로 생성자 지갑이 지급. '일일 보상 × 일수'만큼 준비하세요.
4. 락업 기간과 추천 리베이트를 설정할지 결정.

## 진행 단계

### 1. 지갑 연결 및 네트워크 선택

[https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56)을 열고 지갑을 연결해 네트워크를 선택합니다.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>스테이킹 NFT 마이닝 파라미터 입력</p></figcaption></figure>

### 2. 마이닝 파라미터 입력

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>NFT 컨트랙트, 보상 토큰, 일일 보상 입력</p></figcaption></figure>

* **시작 시간**: 이 시각부터 이자가 발생합니다.
* **마이닝 기간(일)**: 풀이 운영되는 일수.
* **NFT 컨트랙트 주소**: 이 컬렉션의 NFT만 받습니다.
* **보상 토큰**: 사용자가 채굴하는 보상 토큰 주소.
* **소유자 주소**: 풀 관리자로 프로젝트 자료와 락업 기간을 수정할 수 있으며 기본값은 현재 지갑.
* **일일 보상**: 하루에 지급할 보상 토큰 수량. 소수 지원.

### 3. 선택 제한

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>락업 기간과 주소당 상한 등 선택 제한 설정</p></figcaption></figure>

해당 스위치를 켜면 설정할 수 있습니다.

* **최대 스테이킹 / 최소 스테이킹**: 주소당 스테이킹 수량 제한.
* **추천 리베이트(%)**: 초대자가 하위의 마이닝 수익에서 분배받습니다.
* **락업 기간(일)**: 스테이킹 후 이 기간이 지나야 해제할 수 있으며 0은 락업 없음.

페이지가 총 보상 수량을 실시간 계산하며 제출 전에 보상 토큰 잔액을 확인하세요.

### 4. 요금 확인 후 생성

파라미터를 확인하고 `스테이킹 NFT 생성 확인`을 누른 뒤 지갑에서 보상 토큰 승인, 배포 요금, Gas를 완료합니다. 배포 성공 후 풀이 즉시 [스테이킹 NFT 목록](https://www.gtokentool.com/miningListnft)에 나타납니다.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>요금 확인 후 스테이킹 NFT 생성 확인</p></figcaption></figure>

## 결과와 주의사항

* 사용자는 [스테이킹 NFT 목록](https://www.gtokentool.com/miningListnft)에서 풀을 찾아 들어가 한 번에 여러 NFT를 스테이킹하고 해제·수익 수령을 합니다.
* 풀 페이지에 참여 인원, 총 스테이킹량, 시작·종료 시간, 총 지급량, 락업 기간, 받는 NFT 컬렉션과 보상 토큰이 표시됩니다.
* 소유자는 [풀 관리](https://www.gtokentool.com/mining/info?chainId=56)에서 프로젝트 이름, 소개, SNS 링크, 락업 기간을 수정할 수 있으며 보상, 기간, 한도 등 파라미터는 생성 후 변경할 수 없습니다.
* 스테이킹 기간에는 NFT를 풀이 보관하고 해제 시 같은 tokenId를 돌려줍니다.

## 자주 묻는 질문

### Q: 어떤 NFT를 스테이킹할 수 있나요?

**A:** 풀 배포 시 지정한 컬렉션만 가능합니다. 풀 페이지에 컬렉션 주소가 표시되므로 스테이킹 전에 확인하세요.

### Q: 한 번에 몇 개의 NFT를 스테이킹할 수 있나요?

**A:** 한 번에 여러 개를 선택할 수 있습니다. 페이지 상한은 보유한 해당 컬렉션 NFT 수에 따르며 주소당 최대/최소 스테이킹 설정도 적용됩니다.

### Q: 돌려받는 NFT가 원래 그 NFT인가요?

**A:** 그렇습니다. 스테이킹 기간에는 풀 컨트랙트가 보관하고 해제 시 같은 tokenId를 돌려줍니다.

### Q: 락업 기간 중 해제할 수 있나요?

**A:** 불가능합니다. 락업 기간은 마지막 스테이킹부터 계산되며 만기 후 해제할 수 있습니다. 락업 중에도 이미 생산된 보상은 수령할 수 있습니다.

### Q: 보상 풀이 비면 어떻게 되나요?

**A:** 계속 스테이킹은 가능하지만 새 수익이 생기지 않으며 프로젝트 팀이 보상 토큰을 보충한 뒤 다시 지급됩니다.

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
