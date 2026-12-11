---
description: '지정 토큰의 매수 주문을 모니터링하고 사전 규칙대로 자동 매도.'
---

# Solana 카피셀 봇 튜토리얼

카피셀 봇은 선택한 Solana 토큰의 매수 주문을 모니터링하고 매도 규칙에 따라 매도합니다. 한 지갑이 선택한 모든 토큰을 감시하거나 지갑과 토큰을 순서대로 일대일 대응시킬 수 있습니다. 시작 후에는 페이지를 열어 두세요.

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. 모니터링할 토큰 주소. 현재 '매도 규칙'의 유동성 풀 라우트는 RAYDIUM CLMM(현재 지원), 기초 토큰은 USDC입니다.
3. 매도 실행 지갑. '실행 지갑'에서 가져와야 하며 페이지에 '로컬 세션 · 개인키 비수탁'이 표시됩니다. 개인키를 타인에게 보내거나 채팅·스크린샷에 노출하지 마세요.
4. 실행 지갑에 네트워크·우선 수수료용 SOL, 매도할 토큰, 소량 USDC.
5. 매도 결과를 Telegram으로 보내려면 [카피셀 알림 설정 튜토리얼](set-up-follow-up-selling-broadcasts-tutorial.md)대로 그룹 ID를 준비.
6. 페이지에 매도 수수료 5%가 표시됩니다.

## 진행 단계

### 1. 카피셀 봇 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)을 엽니다.

오른쪽 위 **Connect**를 눌러 지갑을 연결하고 네트워크가 **Solana Mainnet**인지 확인합니다.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="카피셀 봇 페이지, 오른쪽 위 Connect와 Solana Mainnet"><figcaption><p>카피셀 봇 페이지 진입, 지갑 연결 및 Solana Mainnet 확인</p></figcaption></figure>

### 2. 모니터링 모드 선택 및 토큰 추가

'모니터링 토큰'에서 모드를 선택합니다. 기본은 '다대다 모니터링'으로 지갑과 토큰이 대응하며 1번 지갑이 1번 토큰, 순서대로 대응합니다. '일대다 모니터링'은 지갑 하나만 선택해 모든 선택 토큰을 감시합니다.

토큰이 없으면 목록에 '아직 토큰이 없습니다. 토큰 주소를 추가해 첫 모니터링 작업을 만드세요'가 표시됩니다.

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="모니터링 토큰: 일대다·다대다, 목록 비어 있음"><figcaption><p>'일대다' 또는 '다대다' 선택 후 토큰 추가</p></figcaption></figure>

'+ 토큰 추가'를 누르고 '토큰 모니터링 추가' 창에서 '토큰 주소를 입력하세요, 한 줄에 하나'에 따라 입력합니다. 창 하단에 중복 제거 후 주소 수가 표시됩니다. '비우기'로 다시 입력하거나 '확인'으로 추가합니다.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="토큰 모니터링 추가 창"><figcaption><p>토큰 주소를 한 줄에 하나 입력하고 확인 후 추가</p></figcaption></figure>

### 3. 매도 규칙 설정

'매도 규칙'에서 유동성 풀 라우트는 현재 RAYDIUM CLMM('현재 지원' 표시), 기초 토큰은 USDC입니다.

'매수 주문 크기로 필터'와 '전량 매도 후 카피셀'을 필요에 따라 켭니다. '매수 주문 크기로 필터'를 켜면 'USDC 금액 최소'와 '토큰 수량 최소'를 입력할 수 있고 비우면 제한 없음입니다. '전량 매도 후 카피셀'을 켜면 'USDC 임계값'을 입력할 수 있으며 임계값에 도달하면 먼저 전량 매도한 뒤 이후 매수 주문을 계속 따릅니다. 필터를 켜지 않으면 포착한 모든 매수 주문을 모니터링합니다.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="매도 규칙: RAYDIUM CLMM, 기초 토큰 USDC"><figcaption><p>매도 규칙: 유동성 풀 라우트 RAYDIUM CLMM, 기초 토큰 USDC</p></figcaption></figure>

### 4. Telegram 알림 설정(선택)

'알림 및 인프라'는 선택 사항이며 입력하지 않아도 정상 모니터링됩니다. 카피셀 페이지는 기본으로 'Telegram 알림'이 켜져 있습니다. '그룹 ID'에 Telegram 그룹 ID를 입력하며 자리 표시자는 'Telegram 그룹 ID 입력'입니다. 그룹 ID 획득과 알림 봇 초대는 [카피셀 알림 설정 튜토리얼](set-up-follow-up-selling-broadcasts-tutorial.md)을 참고하세요.

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram 알림과 그룹 ID"><figcaption><p>카피셀 페이지는 Telegram 알림 기본 켜짐, '그룹 ID' 입력</p></figcaption></figure>

### 5. 실행 지갑 가져오기

'실행 지갑'에서 '지갑 가져오기'를 누릅니다. '지갑 새로고침', '전체 삭제', '전송', '수거'도 사용할 수 있습니다. 표 열은 #, 주소, SOL 잔액, USDC 잔액, 작업입니다. 빈 상태 안내: 아직 가져온 지갑이 없으니 '지갑 가져오기'로 추가하세요. 페이지 설명: '필요에 따라 가져오며 중복 지갑도 가져올 수 있습니다.'

사용 전에 '지갑 새로고침'으로 최신 잔액을 확인하는 것을 권장합니다. 튜토리얼이나 채팅에 개인키를 붙여 넣지 마세요.

일대다 모드에서는 지갑 하나가 모든 선택 토큰을 감시합니다. 다대다 모드에서는 1번 지갑이 1번 토큰에 대응하며 페이지 FAQ는 지갑 체크 수가 선택 토큰 수와 같아야 하고 사용 설명은 체크 수가 선택 토큰 수를 넘을 수 없다고 안내합니다.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="실행 지갑 빈 상태"><figcaption><p>실행 지갑 가져오기. 미가져오기 시 목록 비어 있음</p></figcaption></figure>

### 6. 시작 전 검사 후 '미모니터링 토큰 시작'

'모니터링 시작'에서 '시작 전 검사'를 봅니다. 준비가 안 되면 토큰 '최소 하나 선택', 지갑 대응 '지갑을 가져오세요', 매도 규칙 측 '포착된 매수 주문마다' 등이 표시됩니다. 검사를 통과하면 '미모니터링 토큰 시작'을 누릅니다. 중지가 필요하면 '선택 중지'를 누릅니다.

토큰과 지갑 준비가 끝나지 않으면 '미모니터링 토큰 시작'이 비활성화됩니다.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="시작 전 검사, 미모니터링 토큰 시작, 선택 중지"><figcaption><p>시작 전 검사 후 '미모니터링 토큰 시작' 클릭</p></figcaption></figure>

### 7. 페이지를 열어 두고 실행 로그 확인

시작 후 페이지를 열어 두세요. 이벤트가 없으면 실행 로그에 '아직 이벤트가 없습니다. 모니터링을 시작하면 포착된 매수 주문, 매도 결과, 거래 링크가 여기에 표시됩니다'가 나옵니다. '로그 비우기'로 기록을 지울 수 있습니다. 로그 아래에 '매도 수수료 · 5%'와 '로컬 세션 · 개인키 비수탁'이 표시됩니다.

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="빈 실행 로그, 하단 매도 수수료 5%"><figcaption><p>실행 로그. 하단에 매도 수수료 5%, 로컬 세션·비수탁 표시</p></figcaption></figure>

Telegram 알림을 설정했다면 그룹에도 매도 관련 메시지가 도착합니다. 아래 그림은 메시지 형식 참고용이며 이번 작업 결과가 아닙니다.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram 매도 정보 예시"><figcaption><p>Telegram 알림 형식 예시(이번 작업 결과 아님)</p></figcaption></figure>

## 결과와 주의사항

* 매도는 모두 실제 온체인 거래입니다. 시작 전에 모니터링 모드, 매도 규칙, 임계값, 지갑 대응을 확인하세요.
* 실행 중에는 페이지를 열어 두어야 하며 그렇지 않으면 모니터링이 중단될 수 있습니다.
* 매도 수수료는 5%입니다.
* 일대다와 다대다는 지갑 대응 방식이 다르므로 지갑을 가져오거나 체크하기 전에 현재 모드를 확인하세요.

## 자주 묻는 질문

### Q: 카피셀 봇 요금은 어떻게 되나요?

**A:** 페이지에 5% 서비스 요금(매도 수수료 5%)이 표시됩니다.

### Q: 어떤 지갑을 사용하나요?

**A:** 일대다에서는 지갑 하나가 모든 선택 토큰을 감시하고, 다대다에서는 1번 지갑이 1번 토큰에 대응하며 지갑 체크 수가 선택 토큰 수와 같아야 합니다.

### Q: 자동으로 매도하나요?

**A:** 현재 매도 규칙이 발동하면 봇이 자동 매도합니다. 모두 실제 온체인 거래이므로 시작 전에 발동 조건, 임계값, 지갑 대응을 확인하세요.

### Q: 현재 어떤 풀을 지원하나요?

**A:** 현재 '매도 규칙'의 유동성 풀 라우트는 RAYDIUM CLMM(현재 지원), 기초 토큰은 USDC입니다.

### Q: Telegram 알림은 어떻게 설정하나요?

**A:** [카피셀 알림 설정 튜토리얼](set-up-follow-up-selling-broadcasts-tutorial.md)을 참고하세요. 이 페이지에서 'Telegram 알림'을 켜고 그룹 ID를 입력하면 됩니다.

### Q: 플랫폼이 개인키를 보관하나요?

**A:** 페이지에 '로컬 세션 · 개인키 비수탁'이 표시됩니다. 공식 페이지의 '지갑 가져오기'에서만 작업하고 개인키를 타인에게 보내지 마세요.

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
