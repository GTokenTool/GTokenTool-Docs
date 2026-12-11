---
description: 'Solana에서 SPL / Token-2022 또는 LP를 지정 시점까지 잠금. 생성 수수료 0.02 SOL, 만기 수령 0.0001 SOL.'
---

# 락 생성 튜토리얼

GTokenTool의 **락 생성** 도구는 지정 수량의 SPL 또는 Token-2022 토큰(LP 포함)을 전용 락업 계정으로 옮겨 설정한 해제 시점까지 보관합니다. 잠금 기간에는 미리 수령할 수 없으며 **시간 잠금**으로 가격 보호를 제공하지는 않습니다.

플랫폼 서비스 요금: **생성 0.02 SOL/건**(페이지: `요금: 0.02 SOL`), 네트워크 수수료와 락업 계정 렌트 별도. 만기 후 **락 관리**에서 수령할 때 **0.0001 SOL** + 네트워크 수수료를 다시 받습니다.

{% hint style="info" %}
문서 트리에는 현재 '락 생성 튜토리얼' 한 페이지뿐입니다. 이 글은 **락 생성**과 **락 관리** 두 단계를 모두 설명하며 락 관리 입구는 https://sol.gtokentool.com/zh-CN/locks/managementLock 입니다.
{% endhint %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), 네트워크 **Solana Mainnet**.
2. 지갑에 잠글 토큰이나 LP, **0.02 SOL** + 렌트 + 네트워크 수수료.
3. 락 이름(온체인 메타데이터에 기록)과 **미래의** 해제 날짜·시간(브라우저 로컬 시간 표시).
4. 다음을 받아들일 수 있는지 확인: 만기 전 **취소·단축·조기 수령 불가**, 해제는 **일시에 전액** 개방되며 매일 분할 지급이 아님.

## 진행 단계

### A. 락 생성

### 1. 락 생성 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)을 엽니다.

오른쪽 위 한국어와 **Solana Mainnet**을 확인하고 'Connect'를 누릅니다.

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="락 생성 빈 양식"><figcaption><p>락 생성(미연결 / 요금: 0.02 SOL)</p></figcaption></figure>

### 2. 토큰 또는 LP 선택

'토큰 또는 LP'에서 목록에서 선택하거나 민트 주소를 직접 붙여 넣습니다. 사용 가능 잔액을 확인한 뒤 수량을 입력합니다.

### 3. 락 이름, 잠금 수량, 해제 날짜 입력

* **락 이름**: 이후 락 관리와 온체인 기록에서 식별하기 쉽게.
* **잠금 수량**: 토큰 개수로 입력하며 **25% / 50% / 75% / 100%** 단축키 사용 가능, 잔액을 넘지 않게.
* **해제 날짜**: 미래 날짜·시간 선택, 만기 전에는 수령 불가.

{% hint style="warning" %}
로컬 시간대 기준 해제 시간을 신중히 확인하세요. 잠금은 단축·취소할 수 없으므로 작업 전에 수량과 자산 유형(토큰 vs LP)을 다시 확인하세요.
{% endhint %}

### 4. 서명 및 배포

요금 행 **요금: 0.02 SOL**을 확인하고 제출한 뒤 지갑에서 서비스 요금, 네트워크 수수료, 렌트를 지불합니다. 토큰/LP가 락업 계정으로 들어가며 거래 서명을 저장하세요.

### B. 락 관리(만기 수령)

### 5. 락 관리를 열고 **같은** 생성 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)을 엽니다.

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="락 관리 빈 목록"><figcaption><p>락 관리(지갑 연결 필요 / 요금: 무료)</p></figcaption></figure>

다른 지갑으로는 같은 기록을 볼 수 없습니다. 조회와 필터링은 **무료**이며 상태는 보통 잠금 중 / 수령 가능 / 수령 완료입니다.

### 6. 대상 락 찾기

토큰이나 LP 주소로 검색하고 토큰 락, LP 락, 상태로 필터링합니다. 잠금 수량과 해제 날짜를 확인하며 '수령 가능'일 때만 수령할 수 있습니다. 만기라고 자동으로 지갑에 돌아가지 않습니다.

### 7. 만기 후 수령

수령을 누르고 지갑에서 확인합니다. 수령 전송에 **0.0001 SOL** + 네트워크 수수료가 들며 자산은 해당 락의 수취 지갑으로 돌아갑니다. 새 거래 서명을 저장하고 목록을 새로고침해 상태가 수령 완료로 바뀌는지 확인합니다.

## 결과와 주의사항

* 잠글 수 있는 것: 지갑의 모든 SPL / Token-2022, **LP 포함**(LP를 잠그면 만기 전 풀 제거 불가를 증명).
* 해제 규칙: 절벽식 일시 해제이며 선형 베스팅이 아닙니다.
* 거래 실패 시 생성 서비스 요금을 받지 않습니다(페이지와 온체인 결과 기준).
* 영구히 풀 제거를 포기하는 것이 목적이라면 [유동성 소각](../liquidity-management/burn-liquidity.md)을 사용하세요.

## 자주 묻는 질문

### Q: 만기 전에 찾을 수 있나요?

**A:** 불가능합니다. 잠금을 취소하거나 단축할 수도 없습니다.

### Q: 해제가 분할 지급되나요?

**A:** 아닙니다. 만기 후 전액이 한 번에 개방됩니다.

### Q: LP도 잠글 수 있나요?

**A:** 가능합니다. LP를 일반 SPL 절차로 잠급니다.

### Q: 요금은 얼마인가요?

**A:** 생성 **0.02 SOL** + 렌트와 네트워크 수수료, 수령 **0.0001 SOL** + 네트워크 수수료입니다.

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
