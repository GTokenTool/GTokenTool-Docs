---
description: '시가총액 봇(구버전). 이전 버전의 인터페이스와 절차.'
---

# 시가총액 봇(구버전)

> 시가총액 봇 구버전 튜토리얼입니다. 신버전이 출시되었으니 인터페이스와 기능은 [시가총액 봇](market-cap-robot.md)을 참고하세요.

## 시가총액 봇 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## 지원 체인 및 스왑

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## 구체적인 절차

### 1. 지갑 연결

시가총액 봇: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

시가총액 봇 페이지에 들어가 오른쪽 위에서 지갑(MetaMask)을 연결하고 체인을 선택합니다. 여기서는 BSC 테스트넷으로 설명합니다. 불필요한 손실을 피하려면 지갑의 네트워크가 선택한 체인과 일치해야 합니다.

<mark style="color:purple;">비멤버십 요금: 0.0001 BNB/거래. 체인마다 다르며 실제 표시를 기준으로 합니다.</mark> '`멤버십 혜택 잠금 해제`'를 누르면 멤버십 개설 페이지로 이동합니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>지갑 연결</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>체인 선택</p></figcaption></figure>

### 2. 기본 설정

거래소를 선택하고 토큰 주소를 입력한 뒤 해당 풀 유형을 선택하거나 입력합니다. PancakeSwap V3를 선택하면 풀 수수료 등급도 선택해야 합니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>토큰 정보 설정</p></figcaption></figure>

설정 후 '`풀 조회`'를 눌러 풀 정보가 맞는지 확인합니다. 풀 조회에 실패하면 풀 정보가 잘못되지 않았는지 확인하세요.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>풀 조회</p></figcaption></figure>

### 3. 거래 모드 선택 및 파라미터 설정

네 가지 모드가 있습니다: 가격 부양, 가격 하락, 거래량 생성, 고점 매도·저점 매수.

#### 가격 부양 모드

* **매수 계산 방식:**&#xAE08;액, 수량(양쪽에 같은 값을 입력하면 고정값)
* **시간 간격:**&#xAE30;본 8~15초, 수정 가능
* **슬리피지:**&#xD544;수, 필요에 따라 설정
* **고급 설정:**&#xC120;택
* **지갑 사용 방식:**&#xC21C;차, 무작위
* **목표 가격:**&#xBAA9;표가에 도달하면 프로그램 중지(<mark style="color:purple;">가격 부양 모드의 목표가는 현재가보다 커야 함</mark>)
* **gasLimit / gasPrice / 지갑 동시 거래:**&#xC5EC;러 지갑이 동시에 매수·매도(<mark style="color:purple;">가격 부양 모드는 원클릭 매수만 지원하며 매수 계산 방식은 금액이어야 함</mark>), 실행 횟수 설정 가능(기본 1회)

지갑 동시 거래를 쓰려면 먼저 '`승인`'을 누른 뒤 '`원클릭 매수`'를 누릅니다.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>가격 부양 모드 파라미터</p></figcaption></figure>

#### 가격 하락 모드

* **매도 계산 방식:**&#xBE44;율, 금액, 수량(양쪽에 같은 값을 입력하면 고정값)
* **시간 간격:**&#xAE30;본 8~15초, 수정 가능
* **슬리피지:**&#xD544;수, 필요에 따라 설정
* **고급 설정:**&#xC120;택
* **지갑 사용 방식:**&#xC21C;차, 무작위
* **목표 가격:**&#xBAA9;표가에 도달하면 중지(<mark style="color:purple;">가격 하락 모드의 목표가는 현재가보다 작아야 함</mark>)
* **gasLimit / gasPrice / 지갑 동시 거래:**&#xC5EC;러 지갑이 동시에 매수·매도(<mark style="color:purple;">가격 하락 모드는 원클릭 매도만 지원하며 매도 계산 방식은 수량이나 비율이어야 함</mark>), 실행 횟수 설정 가능(기본 1회)

지갑 동시 거래를 쓰려면 먼저 '`승인`'을 누른 뒤 '`원클릭 매도`'를 누릅니다.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>가격 하락 모드 파라미터</p></figcaption></figure>

#### 거래량 생성 모드

* **매수 확률:**&#xC785;력하면 매도 확률이 자동 계산(매수 40%면 매도 60%)
* **매수 계산 방식:**&#xAE08;액, 수량
* **매도 계산 방식:**&#xBE44;율, 금액, 수량
* **시간 간격:**&#xAE30;본 8~15초, 수정 가능
* **최저 가격:**&#xC2E4;행 중 현재가가 최저가보다 낮으면 중지, 기본 0(선택)
* **최고 가격:**&#xC2E4;행 중 현재가가 최고가보다 높으면 중지, 기본 무한대(선택)
* **슬리피지:**&#xD544;수
* **고급 설정:**&#xC120;택
* **지갑 사용 방식:**&#xC21C;차, 무작위
* **gasLimit / gasPrice / 지갑 동시 거래:**&#xB2E4;중 지갑 동시 매매(<mark style="color:purple;">거래량 생성 모드에서는 지원하지 않음</mark>), 실행 횟수 설정 가능(기본 1회)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>거래량 생성 모드 파라미터</p></figcaption></figure>

#### 고점 매도·저점 매수 모드

* **매수 계산 방식:**&#xAE08;액, 수량
* **매도 계산 방식:**&#xBE44;율, 금액, 수량
* **시간 간격:**&#xAE30;본 8~15초, 수정 가능
* **최저 가격:**&#xC774; 가격 아래에서 매수 시작, 시가총액 관리의 저점 지지용
* **최고 가격:**&#xC774; 가격 위에서 매도 시작, 시가총액 관리의 상한 제한용
* **슬리피지:**&#xD544;수
* **고급 설정:**&#xC120;택
* **지갑 사용 방식:**&#xC21C;차, 무작위
* **gasLimit / gasPrice / 지갑 동시 거래:**&#xB2E4;중 지갑 동시 매매(<mark style="color:purple;">고점 매도·저점 매수 모드에서는 지원하지 않음</mark>), 실행 횟수 설정 가능(기본 1회)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>고점 매도·저점 매수 모드 파라미터</p></figcaption></figure>

### 4. 지갑 가져오기

'`지갑 가져오기`'를 누르고 개인키를 입력한 뒤 '`가져오기`'를 누릅니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>지갑 가져오기</p></figcaption></figure>

성공하면 아래에 지갑 잔액, 기본 풀 토큰 잔액, 토큰 잔액이 표시됩니다. 보이지 않으면 '새로고침'을 눌러 최근 잔액을 가져오세요. <mark style="color:purple;">잔액 부족으로 거래가 실패하지 않도록 거래 전에 한 번 새로고침하는 것을 권장합니다.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>지갑 가져오기 성공</p></figcaption></figure>

### 5. 거래 시작

'`시작`'을 눌러 거래를 시작합니다. 목표 가격을 설정하지 않았거나 지갑 동시 거래를 켜지 않았다면 직접 '`중지`'를 눌러 멈춰야 합니다. 성공하면 거래 해시가 표시되며 해시를 눌러 해당 블록 탐색기에서 상세 거래를 볼 수 있습니다.

#### 가격 부양 모드

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>가격 부양 모드 거래 로그</p></figcaption></figure>

'`새로고침`'을 눌러 매수 성공 여부를 확인합니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>가격 부양 모드 거래 결과</p></figcaption></figure>

#### 가격 하락 모드

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>가격 하락 모드 거래 로그</p></figcaption></figure>

'`새로고침`'으로 매도 성공 여부를 확인합니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>가격 하락 모드 거래 결과</p></figcaption></figure>

#### 거래량 생성 모드

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>거래량 생성 모드 거래 로그</p></figcaption></figure>

'`새로고침`'으로 거래 성공 여부를 확인합니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>거래량 생성 모드 거래 결과</p></figcaption></figure>

#### 고점 매도·저점 매수 모드

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>고점 매도·저점 매수 모드 거래 로그</p></figcaption></figure>

'`새로고침`'으로 거래 성공 여부를 확인합니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>고점 매도·저점 매수 모드 거래 결과</p></figcaption></figure>

### 6. 기타 기능

#### 지갑 생성

'`지갑 생성`'을 누르고 수량을 입력한 뒤 '`확인`'을 누릅니다. <mark style="color:purple;">주의: 지갑 생성은 기존 지갑을 덮어쓰고 복구할 수 없습니다. 기존 지갑 개인키를 반드시 보관하세요.</mark><mark style="color:purple;background-color:purple;">무료.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>지갑 생성</p></figcaption></figure>

성공 후 '`개인키 내보내기`'를 누릅니다. <mark style="color:purple;">필요 없는 손실을 피하려면 지갑 정보가 온전히 내려받아졌는지 반드시 확인하세요.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>개인키 내보내기</p></figcaption></figure>

#### 전송

해당 토큰 옆의 `전송` 버튼을 누르면 연결 지갑의 토큰을 각 지갑으로 보낼 수 있습니다. <mark style="color:purple;">전송 1회당 0.02 BNB이며 연결 지갑이 지불하고 멤버십은 절반입니다.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>일괄 전송</p></figcaption></figure>

성공하면 완료 알림이 뜨며 '`새로고침`'으로 전송 상황을 확인할 수 있습니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>일괄 전송 성공</p></figcaption></figure>

#### 단일 지갑 매도

해당 지갑 뒤의 `매도` 버튼을 누르면 그 지갑의 모든 토큰을 따로 매도할 수 있습니다. <mark style="color:purple;">요금은 가격 하락 모드와 같으며</mark> <mark style="color:purple;background-color:purple;">멤버십은 무료입니다.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>단일 지갑 매도</p></figcaption></figure>

#### 원클릭 전량 매도

'`원클릭 전량 매도`'를 누르면 모든 지갑의 토큰을 매도할 수 있습니다. <mark style="color:purple;">요금은 가격 하락 모드와 같으며</mark> <mark style="color:purple;background-color:purple;">멤버십은 무료입니다.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>원클릭 전량 매도</p></figcaption></figure>

#### 수거

해당 토큰 옆의 수거 버튼을 누르면 모든 지갑의 토큰을 지정 지갑으로 모을 수 있습니다. <mark style="color:purple;background-color:purple;">무료.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>일괄 수거</p></figcaption></figure>

## 자주 묻는 질문

### Q: 일괄 매수·매도 지갑이 샌드위치나 봇으로 인식되나요?

**A:** 아닙니다. 샌드위치와 봇은 블록 선점 원리를 이용해 쉽게 판별되지만, 시가총액 관리 시스템의 모든 매매는 정상 거래이므로 봇으로 인식되지 않습니다.

### Q: 플랫폼이 개인키를 가져가나요?

**A:** 절대 아닙니다. 개인키는 플랫폼에 저장되지 않으며 모든 조작은 프런트엔드에서 실행됩니다. 안심하고 사용하세요.

### Q: 최대 몇 개 지갑을 가져올 수 있나요?

**A:** 안정적이고 원활한 조작을 위해 한 번에 가져오는 지갑 수는 100개 미만을 권장합니다.

### Q: 체인별 전송 수수료(멤버십 절반)는 어떻게 되나요?

**A:** 체인마다 다르며 페이지 표시를 기준으로 합니다.

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 BSAE
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### Q: 체인별 비멤버십 요금은 어떻게 되나요?

**A:** 체인마다 다르며 페이지 표시를 기준으로 합니다.

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 BSAE
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### Q: 흔한 오류에는 무엇이 있나요?

* Gas는 있지만 기본 풀 토큰 부족

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* 기본 풀 토큰은 충분하지만 Gas 부족

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Gas와 기본 풀 토큰 모두 부족

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
