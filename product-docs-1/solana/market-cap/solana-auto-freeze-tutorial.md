---
description: '사용자 지정 규칙으로 토큰 매수 주문을 모니터링하고 Telegram 알림 또는 자동 동결 실행.'
---

# Solana 자동 동결 튜토리얼

자동 동결은 선택한 Solana 토큰을 모니터링하고 규칙에 맞는 보유 계정을 처리하며 Telegram 알림을 보낸 뒤 직접 확인할 수도 있습니다. 지갑 하나가 전체 토큰 큐를 감시하거나 지갑과 토큰을 순서대로 대응시킬 수 있습니다. 시작 후 페이지를 열어 두세요.

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. 모니터링할 토큰 주소.
3. 동결을 실행할 지갑. '동결 실행 지갑'에서 가져와야 합니다. 개인키를 타인에게 보내거나 채팅·스크린샷에 노출하지 마세요.
4. 추적 지갑에 충분한 SOL과 토큰, 소량 USDC. 페이지 '설명': 현재 Raydium CLMM의 USDC 유동성 풀 추가와 추적을 지원합니다.
5. Telegram 알림을 받으려면 [자동 동결 알림 설정 튜토리얼](set-up-auto-freeze-broadcasts-tutorial.md)대로 그룹 ID를 준비. 이 페이지의 'Telegram 알림'은 기본 꺼짐이며 직접 켜야 합니다.
6. 페이지에 요금 5%가 표시되며 Solana 네트워크 수수료와 우선 수수료는 별도입니다.

## 진행 단계

### 1. 자동 동결 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)을 엽니다.

오른쪽 위 **Connect**를 눌러 지갑을 연결하고 **Solana Mainnet**인지 확인합니다.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="자동 동결 페이지, 오른쪽 위 Connect와 Solana Mainnet"><figcaption><p>자동 동결 페이지 진입, 지갑 연결 및 Solana Mainnet 확인</p></figcaption></figure>

### 2. 모니터링 모드 선택

'모니터링 설정'에서 모드를 선택합니다. 기본은 '일대다 모니터링'이며 지갑 하나만 선택해 모든 선택 토큰을 감시합니다. '다대다 모니터링'은 지갑과 토큰이 대응하며 1번 지갑이 1번 토큰, 순서대로입니다. 모든 토큰이 서명 지갑 하나를 공유하면 '일대다', 토큰마다 독립 지갑이 필요하면 '다대다'를 선택합니다.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="모니터링 설정: 일대다, 자동 동결, 자동 모니터링 등록, 고급 설정"><figcaption><p>기본 '일대다 모니터링'. 자동 동결과 자동 모니터링 등록은 기본 꺼짐</p></figcaption></figure>

### 3. 필요에 따라 '자동 동결'과 '자동 모니터링 등록' 켜기

'자동 동결'은 기본 꺼짐이며 설명: 기본은 TG 봇을 통한 반자동 동결입니다.

'자동 모니터링 등록'은 기본 꺼짐이며 설명: 자동 마켓 메이킹과 함께 쓸 때 필요하며 켜면 토큰 정보를 자동 동기화하고 모니터링을 등록해 수동 실행이 필요 없습니다. 사용 전 토큰 목록을 비우는 것을 권장합니다. 함께 쓰는 자동 마켓 메이킹이 없다면 꺼 두세요.

자동 동결과 Telegram 알림은 독립 스위치이며 하나만 또는 둘 다 켤 수 있습니다.

### 4. 필요에 따라 '고급 설정' 펼치기(선택)

'고급 설정'은 선택이며 기본 접힘입니다. 열면 알림, 발동 조건, 화이트리스트를 설정할 수 있습니다.

**Telegram 알림:**&#xC774; 페이지는 기본 꺼짐입니다. 켜면 '그룹 ID'가 나타나고 자리 표시자는 'Telegram 그룹 ID 입력'입니다. 그룹 ID 획득과 알림 봇 초대는 [자동 동결 알림 설정 튜토리얼](set-up-auto-freeze-broadcasts-tutorial.md)을 참고하세요.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="켠 뒤의 Telegram 알림과 그룹 ID"><figcaption><p>이 페이지는 Telegram 알림 기본 꺼짐, 켠 뒤 '그룹 ID' 입력</p></figcaption></figure>

**발동 조건:**&#xAE30;본은 전체 발동입니다. '매수 주문 크기로 필터'는 기본 꺼짐이며 켜면 'SOL 매수 수량 ≥'과 'TOKEN 매수 수량 ≥'가 나타나고 자리 표시자는 '이 조건을 설정하지 않으려면 비워 두세요'입니다. 여기에는 USDC 필드가 없습니다.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="매수 주문 크기로 필터: SOL 매수 수량과 TOKEN 매수 수량"><figcaption><p>'매수 주문 크기로 필터'를 켜면 SOL 또는 TOKEN 매수 수량으로 조건 설정</p></figcaption></figure>

**동결 화이트리스트:**&#xCD94;가한 화이트리스트 주소는 동결되지 않습니다. 켜고 '한 줄에 지갑 주소 하나'로 입력합니다.

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="동결 화이트리스트, 한 줄에 지갑 주소 하나"><figcaption><p>동결 화이트리스트: 한 줄에 지갑 주소 하나</p></figcaption></figure>

**DEX 선택 / 유동성 풀 라우트:**&#xAE30;본값 PumpFun Swap, 드롭다운 옵션은 현재 Raydium CLMM과 PumpFun Swap입니다. 페이지 '설명'에는 '현재 Raydium CLMM의 USDC 유동성 풀 추가와 추적을 지원하며 추적 지갑에 충분한 SOL과 토큰, 소량 USDC가 있어야 합니다', '토큰을 보충하려면 먼저 추적을 끄세요. 끄기에 실패하면 웹페이지를 새로고침하세요'라고 적혀 있습니다. 드롭다운에는 PumpFun Swap이 있지만 설명에는 현재 Raydium CLMM만 적혀 있으므로 실제 모니터링할 풀에 맞춰 DEX를 선택하고 '설명'도 함께 확인하세요.

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX 선택 드롭다운: Raydium CLMM과 PumpFun Swap"><figcaption><p>DEX 선택은 Raydium CLMM과 PumpFun Swap, 기본 PumpFun Swap</p></figcaption></figure>

### 5. 토큰 큐에 토큰 추가

'토큰 큐'는 '토큰 추가', '선택 삭제', '선택 실행', '선택 중지'를 제공합니다. 표 열은 토큰 주소, 매수 포착, 상태입니다. 큐가 비면 '큐에 아직 토큰이 없습니다. 먼저 추가하거나 일괄 가져오세요. 토큰 주소를 한 줄에 하나 입력하세요'가 표시됩니다.

'토큰 추가' 또는 '+ 토큰 추가'를 누르면 카피셀 페이지와 같은 '토큰 모니터링 추가' 창이 뜹니다. 토큰 주소를 한 줄에 하나 입력하고 하단에 중복 제거 후 주소 수가 표시되며 '비우기' 또는 '확인'을 선택합니다.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="토큰 모니터링 추가 창"><figcaption><p>토큰 큐에 토큰 추가, 한 줄에 주소 하나</p></figcaption></figure>

토큰을 보충하려면 먼저 추적을 끄세요. 끄기에 실패하면 웹페이지를 새로고침하세요.

### 6. 동결 실행 지갑 가져오기

'동결 실행 지갑'에서 '지갑 가져오기'를 누릅니다. '지갑 새로고침', '전체 삭제', '전송', '수거'도 사용할 수 있습니다. 표 열은 #, 주소, SOL 잔액, 기초 토큰, 작업입니다. 빈 상태: 아직 가져온 지갑이 없으니 '지갑 가져오기'로 추가하세요. 페이지 설명: '필요에 따라 가져오며 중복 지갑도 가져올 수 있습니다.'

일대다 모드에서는 모든 선택 토큰이 서명 지갑 하나를 공유합니다. 다대다 모드에서는 1번 지갑이 1번 토큰에 대응하고 지갑 체크 수가 선택 토큰 수를 넘을 수 없으며 토큰을 해제하면 초과된 지갑이 자동으로 체크 해제됩니다.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="동결 실행 지갑 빈 상태"><figcaption><p>동결 실행 지갑 가져오기. 미가져오기 시 목록 비어 있음</p></figcaption></figure>

### 7. '선택 실행'을 누르고 페이지 열어 두기

모니터링할 토큰과 해당 지갑을 체크하고 규칙을 확인한 뒤 '선택 실행'을 누릅니다. 중지는 '선택 중지'입니다. 실행 중에는 페이지를 열어 두세요.

실행 로그는 이벤트가 없으면 시작 후 포착된 매수 주문과 결과를 볼 수 있다고 안내합니다. '로그 비우기'로 기록을 지울 수 있으며 로그 아래에 '요금: 5%'가 표시됩니다.

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="토큰 큐와 실행 로그, 요금 5%"><figcaption><p>토큰 큐에서 '선택 실행', 실행 로그에서 결과 확인. 하단 요금 5%</p></figcaption></figure>

Telegram 알림을 켰다면 그룹에도 알림이 도착합니다. 아래 그림은 메시지 형식 참고용이며 이번 작업 결과가 아닙니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 자동 동결 알림 예시"><figcaption><p>Telegram 알림 형식 예시(이번 작업 결과 아님)</p></figcaption></figure>

## 결과와 주의사항

* 실행 중에는 페이지를 열어 두어야 하며 그렇지 않으면 모니터링이 중단될 수 있습니다.
* 자동 동결과 Telegram 알림은 독립적이며 하나만 또는 둘 다 켤 수 있습니다.
* 페이지에 요금 5%가 표시되며 Solana 네트워크 수수료와 우선 수수료는 별도입니다.
* 'DEX 선택'에는 PumpFun Swap과 Raydium CLMM이 있지만 '설명'에는 현재 Raydium CLMM의 USDC 유동성 풀만 적혀 있습니다. 두 곳을 함께 읽고 모니터링할 풀에 맞춰 선택하며 '설명'의 자금 준비 안내를 무시하지 마세요.
* 토큰을 보충하려면 먼저 추적을 끄고 끄기에 실패하면 웹페이지를 새로고침하세요.

## 자주 묻는 질문

### Q: 자동 동결 요금은 어떻게 되나요?

**A:** 페이지에 5% 서비스 요금이 표시되며 Solana 네트워크 수수료와 우선 수수료는 별도입니다.

### Q: 어떤 풀을 지원하나요?

**A:** 'DEX 선택 / 유동성 풀 라우트' 드롭다운은 Raydium CLMM과 PumpFun Swap, 기본값 PumpFun Swap입니다. 페이지 '설명'에는 현재 Raydium CLMM의 USDC 유동성 풀 추가·추적을 지원한다고 별도로 적혀 있으므로 두 곳을 함께 확인하세요.

### Q: Telegram 알림은 어떻게 설정하나요?

**A:** [자동 동결 알림 설정 튜토리얼](set-up-auto-freeze-broadcasts-tutorial.md)을 참고하세요. 이 페이지에서 '고급 설정'을 열고 'Telegram 알림'을 켜고 그룹 ID를 입력합니다. 자동 동결과 Telegram 알림은 독립 스위치입니다.

### Q: 일대다와 다대다의 차이는 무엇인가요?

**A:** 일대다에서는 서명 지갑 하나가 모든 선택 토큰을 감시하고, 다대다에서는 1번 지갑이 1번 토큰에 대응하며 지갑 체크 수가 선택 토큰 수를 넘을 수 없습니다.

### Q: 다대다 모드에서 토큰보다 많은 지갑을 체크할 수 있나요?

**A:** 불가능합니다. 지갑 체크가 선택 토큰 수를 따라가며 토큰을 해제하면 초과된 지갑이 자동으로 체크 해제됩니다.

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
