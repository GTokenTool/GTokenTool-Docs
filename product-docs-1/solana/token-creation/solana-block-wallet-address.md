---
description: '토큰 동결 권한으로 단일 또는 여러 보유 계정을 동결·해제.'
---

# Solana 계정 동결 튜토리얼

계정 동결 도구는 동결 권한(Freeze Authority)을 가진 프로젝트 팀이 지정 사용자의 토큰 계정을 잠그도록 합니다. 계정이 동결되면 해당 토큰을 받거나 보낼 수 없어 온체인 '차단'과 같습니다. 이후 언제든 해제할 수 있으며 SPL과 Token-2022 토큰을 지원합니다.

주요 용도: 해킹이나 도난 시 도난 자산을 동결해 추가 이동을 막기, 악성 사용자나 봇의 프로젝트 토큰 조작 제한. 단일 주소 작업과 보유 계정 필터링 후 일괄 실행을 지원합니다.

## 준비 사항

1. 토큰 생성 시 동결 권한을 남겨 두었고 현재 연결된 지갑이 동결 권한 주소여야 합니다. 동결 권한을 포기했다면 이 기능을 사용할 수 없습니다.
2. 동결(또는 해제)할 대상 주소: 보유 지갑 주소 또는 토큰 계정 주소.
3. 수수료와 온체인 네트워크 요금을 낼 충분한 SOL. 페이지 오른쪽 '작업 요약'에 이번 비용이 표시됩니다(그림 기준 단일 동결 0.05 SOL, 일괄 동결 0.0001 SOL/주소, 실제 페이지 표시 기준).

## 진행 단계

### 1. '계정 동결' 페이지로 이동해 지갑 연결

계정 동결 페이지 [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)를 엽니다.

지갑을 연결하고 네트워크 노드에서 **Main**(메인넷)을 선택합니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>지갑 연결 및 네트워크 선택</p></figcaption></figure>

### 2. 작업 방식 선택: 단일 동결 / 해제

페이지 위에 두 가지 방식이 있습니다. '동결 / 해제'는 단일 주소를 처리하고 '일괄 동결 / 해제'는 보유 주소를 필터링한 뒤 일괄 처리합니다(4단계 참고).

단일 작업은 '동결 / 해제'를 누릅니다. 보유 지갑이나 토큰 계정 하나를 동결·해제하며 동결된 계정은 해당 토큰을 받거나 보낼 수 없습니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>단일 동결</p></figcaption></figure>

### 3. 주소 입력 후 '동결' 또는 '해제' 실행

먼저 '토큰 주소'에 토큰 주소를 입력합니다. 로드되면 오른쪽 '작업 요약'에 동결 권한 주소와 현재 지갑의 권한 보유 여부가 표시됩니다('현재 지갑에 권한 있음'일 때만 계속 가능).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>토큰 주소 입력</p></figcaption></figure>

이어서 '작업 주소'에서 차례로 설정합니다.

1. **주소 유형**: '보유 지갑 주소' 또는 '토큰 계정 주소' 선택.
2. **주소**: 작업할 주소 입력.
3. **실행 동작**: '동결' 또는 '해제' 선택.

입력 후 오른쪽 작업 요약에 토큰 심볼, 대상 주소 보유량, 동결 상태가 표시됩니다. 확인 후 오른쪽 버튼을 누르고 지갑에서 거래를 승인합니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>주소 유형 선택, 주소 입력, 실행 동작 선택</p></figcaption></figure>

### 4. 일괄 동결 / 해제

여러 주소를 한 번에 처리하려면 '일괄 동결 / 해제'를 누릅니다. 먼저 보유 주소를 필터링한 뒤 선택한 계정에 동결·해제를 일괄 실행합니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>일괄 동결</p></figcaption></figure>

**① 토큰 주소 입력**: 단일 작업과 같이 먼저 토큰 주소를 입력합니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>토큰 주소 입력</p></figcaption></figure>

**② 주소 유형과 실행 동작 선택**: 주소 유형은 '보유 지갑 주소' 또는 '보유 계정 주소', 실행 동작은 '동결' 또는 '해제'.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>주소 유형과 실행 동작 선택</p></figcaption></figure>

**③ 필터 조건 설정(선택)**: '보유 가치'(SOL 이상)와 '토큰 잔액'(이상)을 입력할 수 있습니다. 보유 가치는 현재 가격으로 토큰 수량을 환산하며 두 항목을 모두 입력하면 어느 하나를 충족하는 주소가 유지됩니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>보유 가치, 토큰 잔액 선택 입력</p></figcaption></figure>

**④ 화이트리스트 입력(선택)**: 한 줄에 지갑 주소 하나. 화이트리스트 주소는 동결되지 않습니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>화이트리스트(제외 항목)</p></figcaption></figure>

**⑤ 동결 목록 생성**: '보유 지갑 주소 조회'를 누르면 조건에 맞는 주소가 '블랙리스트'에 들어가고 주소 수가 표시됩니다. 목록을 하나씩 확인한 뒤 일괄 작업을 제출하고 지갑에서 거래를 승인합니다.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>보유 지갑 주소 조회, 동결 목록 생성</p></figcaption></figure>

## 결과와 주의사항

* 작업 후 단일 작업에서 해당 주소를 다시 입력해 오른쪽 '동결 상태'로 결과를 확인할 수 있습니다.
* 동결은 동결된 계정에만 영향을 주며 토큰 전체 유통에는 영향을 주지 않습니다.
* 일괄 동결 전에 블랙리스트와 화이트리스트를 신중히 확인해 정상 사용자를 잘못 동결하지 마세요. 잘못 동결된 계정은 '해제'로 복구할 수 있습니다.

## 자주 묻는 질문

### Q: 차단(동결) 기능이란 무엇인가요?

**A:** 계정이 해당 토큰을 받거나 보내는 것을 일시적으로 제한하는 것입니다. 동결된 계정은 해제 전까지 토큰을 받거나 보내거나 거래할 수 없습니다.

### Q: 누가 계정을 동결할 수 있나요?

**A:** 해당 토큰의 Freeze(동결) 권한을 보유한 지갑만 동결 작업을 실행할 수 있습니다.

### Q: 동결된 계정도 토큰을 받을 수 있나요?

**A:** 아닙니다. 동결 후에는 해당 토큰을 받거나 보낼 수 없습니다.

### Q: 동결 후 어떻게 해제하나요?

**A:** Freeze 권한을 가진 지갑이 언제든 이 기능 페이지에서 실행 동작을 '해제'로 선택해 해제할 수 있습니다.

### Q: 동결이 토큰의 정상 유통에 영향을 주나요?

**A:** 동결된 계정에만 영향을 주며 토큰 전체 유통에는 영향이 없습니다.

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
