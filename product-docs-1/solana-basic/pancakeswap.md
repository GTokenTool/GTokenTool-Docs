---
description: 'PancakeSwap에서 V2 유동성 추가 또는 제거. 지갑 연결, 거래 쌍 선택, 승인, 풀 제거 단계 포함.'
---

# PancakeSwap 유동성 추가 / 제거 튜토리얼

PancakeSwap은 BSC에서 가장 많이 쓰는 DEX입니다. 이 글은 V2 표준 흐름에 따라 토큰과 BNB·USDT 같은 기본 풀 코인으로 거래 쌍을 만들고 유동성을 추가하며, 풀 제거도 같은 유동성 페이지에서 완료합니다.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 BSC 전환.
2. 지갑에 Gas용 소량 BNB와 풀에 넣을 두 토큰.
3. 토큰 컨트랙트 주소. 이름이 같은 가짜 토큰을 고르지 마세요.
4. 초기 가격 계획: V2 풀은 양쪽 예치 수량 비율로 가격이 정해집니다.
5. 이체세, 배당, 주소당 제한이 있는 토큰은 V2에만 풀을 추가하고 V3에는 넣지 마세요.

## 진행 단계

### 1. 지갑 연결

PancakeSwap([https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc))에 접속해 오른쪽 위에서 지갑을 연결합니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>PancakeSwap 열기</p></figcaption></figure>

MetaMask를 선택하고 지갑에서 확인합니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>지갑 선택</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>연결 성공</p></figcaption></figure>

### 2. 유동성 페이지를 열고 V2 선택

메뉴에서 'Earn' → 'Farm / Liquidity'를 찾거나 [유동성 포지션 페이지](https://pancakeswap.finance/liquidity/positions)를 바로 엽니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>유동성으로 이동</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>유동성 포지션 페이지</p></figcaption></figure>

'유동성 추가'를 누릅니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>유동성 추가</p></figcaption></figure>

### 3. 거래 쌍 선택

두 토큰을 선택합니다. 보통 왼쪽에 BNB나 USDT, 오른쪽에 본인 토큰을 넣습니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>거래 쌍 선택</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>본인 토큰 검색</p></figcaption></figure>

거래 쌍을 고른 뒤 반드시 'V2 유동성 추가'를 선택하세요. V3는 표준 코인에만 적합하며 메커니즘이 있는 토큰은 V2에 넣어야 합니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>V2 선택</p></figcaption></figure>

### 4. 수량 입력, 승인, 추가

계획에 따라 양쪽 토큰 수량을 입력합니다. 두 수량의 비율이 초기 가격입니다. 예를 들어 1000 USDT + 토큰 1000개면 상장 가격은 1U입니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>양쪽 수량 입력</p></figcaption></figure>

USDT와 본인 토큰을 차례로 승인합니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>토큰 승인</p></figcaption></figure>

승인 후 '추가'를 누르고 지갑에서 확인합니다. 완료 후 유동성 페이지로 돌아가면 풀 정보가 보입니다.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>추가 완료</p></figcaption></figure>

### 5. 유동성 제거(풀 제거)

유동성 페이지에서 본인 포지션을 찾아 '이 쌍 관리'를 누릅니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>포지션 관리</p></figcaption></figure>

'제거'를 누릅니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>유동성 제거</p></figcaption></figure>

제거 비율을 선택합니다. 50%는 절반, `최대`는 100%입니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>제거 비율 선택</p></figcaption></figure>

승인을 누르고 지갑에서 승인합니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>승인</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

다시 '제거'를 누르고 거래를 단계별로 확인하면 유동성이 빠져나옵니다. 유동성 페이지로 돌아가면 포지션이 사라집니다.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>제거 확인</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>온체인 반영 대기</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>완료</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>포지션 제거 완료</p></figcaption></figure>

## 결과와 주의사항

* 풀 추가에 성공하면 LP 토큰을 받고 지분에 따라 거래 쌍의 수수료를 받습니다.
* 풀 제거는 본인 지분만 가능하며 다른 사람이 넣은 유동성은 인출할 수 없습니다.
* 토큰을 풀 주소로 직접 전송하지 마세요. 풀 추가는 반드시 '유동성 추가'를 사용합니다.
* 풀이 클수록 거래가 원활합니다. PancakeSwap 단일 거래는 보통 풀 준비금의 25%를 넘을 수 없어 풀이 작으면 '유동성 부족'이 자주 발생합니다.
* 이체세, 배당, 콜백이 있는 토큰은 V2에만 풀을 추가하세요. V3에서는 정상 작동하지 않을 수 있습니다.

## 자주 묻는 질문

### Q: 처음 풀을 만들 때 토큰을 얼마나 넣어야 하나요?

**A:** 강제 기준은 없으며 토큰 이코노미와 가격 계획에 따릅니다. 보통 풀이 300U 또는 BNB 1개 이상이면 거래가 더 원활합니다.

### Q: '유동성 부족'은 무슨 뜻인가요?

**A:** 풀이 너무 작아 단일 거래 수량이 풀이 감당할 비율을 넘었다는 뜻입니다. 금액을 줄이거나 풀을 더 키우세요.

### Q: 풀 제거로 다른 사람의 유동성도 빼낼 수 있나요?

**A:** 아닙니다. 본인이 보유한 LP 지분만 인출할 수 있으며 다른 사람의 몫은 영향받지 않습니다.

### Q: 풀 주소로 토큰을 직접 보낼 수 있나요?

**A:** 안 됩니다. 직접 전송은 차익거래 봇에 악용되므로 PancakeSwap에서 '유동성 추가'를 사용해야 합니다.

### Q: V2와 V3 중 어떻게 선택하나요?

**A:** 이체세, 배당 등 메커니즘이 있는 토큰은 V2에만 넣을 수 있고 V3는 현재 표준 코인에만 적합합니다.

## GTokenTool 연결

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/GTokenTool/GTokenTool-Docs)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
