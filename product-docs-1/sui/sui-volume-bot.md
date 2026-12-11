---
description: 'Sui 체인 시가총액 관리 봇: 일괄 지갑으로 자동 매수·매도, 거래량 생성, 가격 부양.'
---

# Sui 시가총액 관리 봇 튜토리얼

GTokenTool의 Sui 시가총액 봇은 일괄 지갑으로 설정한 간격마다 자동 매수·매도·거래량 생성을 하며 가격 부양, 가격 하락, 거래량 생성 세 모드를 지원합니다. 먼저 지갑을 가져오고 기초·대상 토큰을 고르고 파라미터를 설정한 뒤 시작하면 됩니다.

플랫폼 서비스 요금은 온체인 거래당 **0.02 SUI**, 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. PC 또는 휴대폰.
2. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. 일괄 거래할 지갑 개인키.
4. 일괄 거래에 필요한 토큰.
5. 지갑에 충분한 SUI와 기본 풀 토큰. 수량이 부족하면 거래가 실패합니다.

## 진행 단계

### 1. 시가총액 봇을 열고 지갑 연결

시가총액 봇: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

페이지에 들어가 오른쪽 위 네트워크가 '메인넷'인지 확인하고 '지갑 연결'을 누릅니다. Sui Wallet(Slush) 사용을 권장합니다.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰 쌍 선택

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="토큰 쌍"><figcaption><p>토큰 쌍: 기초 토큰과 대상 토큰</p></figcaption></figure>

**기초 토큰(가치 코인):**&#xAE30;초 토큰 영역을 클릭하고 팝업에서 SUI, USDC, USDT를 선택합니다.

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="기초 토큰 선택"><figcaption><p>기초 토큰: SUI / USDC / USDT</p></figcaption></figure>

**대상 토큰:**&#xB300;상 토큰 영역을 클릭하고 팝업에 전체 Sui 토큰 유형(`0x…::module::SYMBOL` 형식, 예: `0x0eab…369c::echo::ECHO`)을 입력해 검색 후 선택합니다. 온체인 토큰을 검색하려면 먼저 지갑을 연결해야 합니다.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="대상 토큰 선택"><figcaption><p>대상 토큰: 전체 토큰 유형 입력 후 검색</p></figcaption></figure>

### 3. 모드 선택 및 파라미터 설정

* **매수(가격 부양):**&#xBAA9;표 가격이 현재 가격보다 높아야 하며 금액은 지출할 SUI 수량입니다.
* **매도(가격 하락):**&#xBAA9;표 가격이 현재 가격보다 낮아야 하며 금액은 매도할 토큰 수량입니다.
* **거래량 생성:**&#xB9E4;수와 매도를 무작위로 하며 매수/매도 확률, 금액, 최소 임계값을 설정할 수 있습니다.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="매도 모드 파라미터"><figcaption><p>매도(가격 하락) 모드 파라미터</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="거래량 생성 모드 파라미터"><figcaption><p>거래량 생성 모드 파라미터</p></figcaption></figure>

실행 파라미터:

* **실행 간격:**&#xB9E4;수·매도 사이 간격(초).
* **슬리피지:**&#xAC70;래당 허용 가능한 최대 손실, 신규 토큰은 적절히 높이는 것을 권장.
* **DEX 선택:**&#xD574;당 풀 유형을 선택하지 않으면 거래가 실패할 수 있습니다.
* **GAS:**&#xAE30;본 약 0.01 SUI, 빠름 약 0.02 SUI, 사용자 정의 가능.
* **고급 설정:**&#xBA40;티스레드(지갑 간 경쟁으로 일부 실패 가능), 최고 매수 한도, 거래량 생성 라운드 등을 필요에 따라 펼칩니다.

### 4. 봇 지갑 가져오기

오른쪽 '봇 지갑' 탭(또는 '지갑 관리')에서 '지갑 가져오기'를 클릭합니다.

* 기존 지갑 개인키를 가져오거나 새 지갑을 일괄 생성;
* 가져온 뒤 '지갑 새로고침'으로 잔액 갱신, '전체 삭제'로 비우기;
* 체크한 지갑만 거래에 참여합니다.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="봇 지갑"><figcaption><p>봇 지갑: 가져와 체크한 지갑만 거래 참여</p></figcaption></figure>

### 5. 실행 시작

'시가총액 봇' 탭으로 돌아가 지갑을 체크하고 '시작'을 누르면 실행 로그가 실시간 출력되며 중지하려면 '중지'를 누릅니다. 실행할 때마다 실행 기록이 저장됩니다.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="실행 로그"><figcaption><p>실행 로그: 시작 / 중지, 로그, 현재 가격</p></figcaption></figure>

## 결과와 주의사항

* 로그에 성공이 표시되고 Suiscan에서 해당 거래를 찾을 수 있으면 거래가 온체인에 올라간 것입니다.
* 슬리피지, 목표 가격, Gas, 멀티스레드가 성공률에 영향을 주며 신규 토큰은 소액으로 먼저 테스트하는 것을 권장합니다.
* 개인키는 프런트엔드 서명에만 쓰이고 플랫폼은 저장하지 않으며 사용 후 지갑 교체를 권장합니다.
* 서비스 요금은 **0.02 SUI/건**이며 네트워크 Gas는 별도이고 페이지 표시를 기준으로 합니다.
* 다른 브라우저 탭으로 전환, 창 최소화, PC 절전·잠금은 실행을 지연시킬 수 있으며 페이지를 닫으면 이후 거래가 중단됩니다.

## 자주 묻는 질문

### Q: 대상 토큰이 검색되지 않는 이유는 무엇인가요?

**A:** 대상 토큰은 전체 Sui 토큰 유형(`0x…::module::SYMBOL`)을 입력해야 하며 지갑을 먼저 연결해야 온체인 토큰을 검색할 수 있습니다. 유형을 정확히 복사했는지 확인하세요.

### Q: 요금은 얼마인가요?

**A:** 온체인 거래당 **0.02 SUI** 서비스 요금이며 네트워크 Gas는 별도입니다. 페이지 표시를 기준으로 하세요.

### Q: 페이지를 닫으면 계속 실행되나요?

**A:** 아닙니다. 페이지를 닫으면 이후 거래가 중단되며 탭 전환이나 절전도 실행을 지연시킬 수 있습니다.

## GTokenTool 연결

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
