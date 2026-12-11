---
description: '고정 단가로 신규 발행. 전송 즉시 민팅을 지원하거나 Binance AI 전용 지갑만 참여 허용.'
---

# 신규 발행 생성(룬 / 인스크립션)

신규 발행(룬, 인스크립션으로도 불림)은 '전송 즉시 민팅' 방식의 발행입니다. 사용자가 컨트랙트 주소로 네이티브 코인을 보내면 컨트랙트가 '단가 × 수량'만큼 토큰을 즉시 사용자 주소로 보내며 승인도, 두 번째 거래도 필요 없습니다.

GTokenTool의 신규 발행 도구는 이 과정을 하나의 양식으로 만들었습니다. 토큰 주소, 단가, 1인당 수량, 수취 주소를 입력하면 배포됩니다. **일반 신규 발행**과 **Binance AI 전용** 두 참여 방식을 지원하며 총 민팅 수량과 주소당 상한을 선택적으로 설정할 수 있습니다.

두 참여 방식: **일반 신규 발행**은 모든 지갑이 참여할 수 있고, **Binance AI 전용**은 Binance Agent ID를 보유한 지갑만 받으며 웹페이지는 Binance AI에 복사할 명령만 제공합니다. 현재 BNB Chain 메인넷과 테스트넷만 지원합니다.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 배포 요금·Gas를 낼 소량의 네이티브 코인.
2. 발행에 사용할 ERC-20 토큰과 충분한 수량을 보유한 생성자 지갑:
   * 신규 발행은 사용자가 민팅한 수량만큼 토큰을 지급하므로 생성자가 배포할 컨트랙트에 먼저 토큰을 승인해야 합니다.
   * '총 민팅 수량 × 1인당 수량'만큼 준비하는 것을 권장하며 총량을 설정하지 않으면 실제 판매량을 커버할 만큼 준비하세요.
3. 토큰 거래가 꺼져 있어야 합니다. 그렇지 않으면 사용자가 신규 발행 토큰을 풀에 넣고 차익거래한 뒤 다시 참여할 수 있습니다.
4. 토큰 소유권을 잃으면 컨트랙트가 정상적으로 지급하지 못할 수 있습니다.

## 진행 단계

### 1. 지갑 연결 및 네트워크 선택

[https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56)을 열고 오른쪽 위에서 지갑을 연결합니다. 페이지 상단의 네트워크가 이번 배포에 사용할 체인이며 전환하면 서비스 요금과 사용 가능 기능도 바뀝니다.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>신규 발행 파라미터 입력</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Binance AI 전용 선택</p></figcaption></figure>

### 2. 신규 발행 파라미터 입력

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>토큰 주소, 단가, 1인당 수량, 수취 주소 입력</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>일반 신규 발행 또는 Binance AI 전용</p></figcaption></figure>

BNB Chain 기준으로 입력합니다.

* **토큰 주소(BNB 기준)**: 발행할 ERC-20 토큰 컨트랙트 주소. 입력하면 이름, 심볼, 소수점을 자동으로 읽습니다.
* **단가**: 사용자가 1건을 민팅할 때 지불할 BNB.
* **1인당 수량**: 1건에 대응하는 토큰 수량. 토큰 소수점으로 환산하며 소수점이 18이면 `10000`은 1건에 1만 개입니다.
* **수취 주소**: 사용자가 민팅할 때 지불한 BNB가 실시간으로 들어갈 주소.

### 3. 고급 설정(선택)

'고급: 총 민팅 수량과 주소당 상한 설정'을 열면 제한할 수 있습니다.

* **총 민팅 수량(건)**: 전체 민팅 가능 건수.
* **주소당 민팅 상한(건)**: 한 주소가 민팅할 수 있는 최대 건수로 한 주소가 전부 가져가는 것을 방지합니다.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>총량과 주소당 상한 설정</p></figcaption></figure>

### 4. 요금 확인 후 생성

페이지 하단에 표시됩니다.

* **배포 서비스 요금**: 현재 체인 기준, 페이지 표시를 따름.
* **플랫폼 수수료**: 신규 발행 판매액의 2%.
* **준비해야 할 토큰 수량**: 현재 총량과 1인당 수량으로 계산.

확인 후 `생성 확인`을 누르고 지갑에서 배포 요금과 Gas를 지불합니다. 배포 성공 후 신규 발행은 즉시 민팅을 받습니다.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>배포 요금 확인 후 제출, 지갑에서 승인</p></figcaption></figure>

## 결과와 주의사항

* 신규 발행마다 상세 페이지가 있어 링크를 사용자에게 바로 공유할 수 있습니다.
* [내 신규 발행](https://www.gtokentool.com/createInscription/list?chainId=56)에서 판매 진행 상황을 보고 언제든 `민팅 중지` 또는 `민팅 시작`을 할 수 있습니다. 중지 후 새 민팅은 받지 않으며 이미 발행된 토큰은 영향받지 않습니다.
* 모든 프로젝트는 [신규 발행 목록](https://www.gtokentool.com/fwlist)에 나타나며 사용자가 토큰 주소로 검색할 수 있습니다.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>'내 신규 발행'에서 민팅 상태 관리</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>신규 발행 목록</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>사용자가 보는 신규 발행 상세 페이지</p></figcaption></figure>

## 자주 묻는 질문

### Q: 신규 발행, 룬, 인스크립션은 같은 것인가요?

**A:** 이 플랫폼에서는 고정 단가, 전송 즉시 민팅이라는 같은 유형의 제품입니다. 페이지는 '신규 발행'으로 통일해 부르며 기존 사용자는 '룬'이나 '인스크립션'이라고도 합니다.

### Q: 사용자가 지불한 돈이 플랫폼을 거치나요?

**A:** 아닙니다. 민팅 시 지불한 네이티브 코인은 입력한 수취 주소로 실시간 들어가며 플랫폼은 판매액의 2% 수수료만 받습니다.

### Q: 생성 후 단가, 1인당 수량, 총량을 바꿀 수 있나요?

**A:** 불가능합니다. 이 파라미터는 컨트랙트에 기록되며 생성 후에는 민팅 시작/중지만 가능합니다. 파라미터를 바꾸려면 신규 발행을 다시 만들어야 합니다.

### Q: 토큰 거래를 반드시 꺼야 하는 이유는 무엇인가요?

**A:** 신규 발행 컨트랙트가 고정 단가로 토큰을 발행합니다. 토큰이 이미 풀에서 거래되면 사용자가 풀에서 사서 참여하거나 발행받은 토큰을 풀에 즉시 매도해 차익을 얻을 수 있어 발행 가격이 의미를 잃습니다.

### Q: 일반 신규 발행과 Binance AI 전용의 차이는 무엇인가요?

**A:** 일반은 어떤 지갑이든 직접 전송해 참여할 수 있고, Binance AI 전용은 컨트랙트가 Binance Agent ID를 보유한 지갑만 받으며 웹페이지는 Binance AI에 복사할 명령만 제공하고 직접 민팅 버튼을 표시하지 않습니다.

### Q: 생성 실패의 흔한 원인은 무엇인가요?

**A:** 배포 요금을 낼 네이티브 코인 부족, 토큰 잔액이나 승인 부족, 토큰이 아직 거래 가능, 입력한 주소가 ERC-20 컨트랙트가 아닌 경우가 흔합니다. 페이지가 제출 전에 이유를 나열합니다.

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
