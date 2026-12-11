---
hidden: true
---

# 📤 Solana 자동 매도 튜토리얼

## 준비 사항

1. PC 또는 휴대폰.
2. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. 일괄 거래할 지갑 개인키.
4. 일괄 거래에 필요한 토큰.
5. 거래 Gas용 SOL.

## 주의 사항

1. 봇은 `단일 라우트` 모드입니다. SOL 풀이면 SOL로만 거래할 수 있습니다.
2. 봇은 모든 풀 유형을 지원합니다.
3. 막 출시된 프로젝트는 가격이 불안정해 거래 성공을 위해 `슬리피지를 높여야` 하는 경우가 많습니다.
4. 거래 실패의 대부분은 잔액 부족(파라미터 오입력 확인), 거래 만료(노드 느림), 절차 미준수(풀 조회 없이 거래 시작 등), 낮은 마이너 수수료(수수료 상향 가능)입니다.
5. 개인키는 플랫폼에 저장되지 않으며 모든 작업은 프런트엔드에서 실행됩니다. 걱정되면 새 지갑으로 작업하세요.

## Solana 자동 매도 절차

### 1. 지갑 연결

Solana 자동 매도 페이지 [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell)에 들어가 오른쪽 위에서 지갑을 연결하고 Main 네트워크를 선택합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. 일괄 거래할 토큰 입력

토큰 컨트랙트를 입력해 토큰을 검색하고 대상 토큰을 선택합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

그다음 해당 기초 토큰을 선택합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. 거래 풀 ID 확인

토큰 선택 후 화면 맨 아래 로그로 스크롤해 현재 거래 풀 ID와 현재 가격을 확인합니다. `로그 비우기`를 누르면 로그가 지워지며 이후 다시 확인하려면 `풀 조회` 버튼을 누릅니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. 관련 파라미터 설정

**거래 모드:**&#xC0B4; 후 매도, 매도만.

**금액:**&#xB124; 가지 방식.

* 전액: 모든 토큰을 한 번에 매수하며 가격·슬리피지 무시.
* 무작위: 설정한 금액 범위에서 무작위 매수.
* 고정: 고정 SOL 금액으로 매수.
* 무작위 비율: 설정한 비율 범위에서 무작위 매수.

**매도 수량(%):**&#xB9E4;도 금액 비율.

**가격 변동(%):**&#xB9E4;도 시점 가격 설정. <mark style="color:purple;">사후 매도</mark>: 변동이 2%이고 100에서 매수했다면 102에서 매도합니다. <mark style="color:purple;">매도만</mark>: 변동이 2%이고 현재가 100이면 매도 가격은 102이며 모든 지갑이 102에서 매도합니다. <mark style="color:purple;">설정한 매도 시간 내에 이 가격에 도달하지 못하면 매도 시간 도달 시점 가격으로 매도합니다.</mark>

**매도 시간:**&#xB9E4;수 후 매도를 실행할 때까지의 간격(초).

**실행 간격:**&#xC9C0;갑 간 실행 간격(초).

**슬리피지:**&#xAC70;래당 허용 가능한 최대 손실 비용. 막 상장된 토큰은 슬리피지를 높여야 합니다.

**RPC:**&#xAE30;본 노드는 공용이라 느리며 더 빠른 속도가 필요하면 본인 RPC 노드를 입력합니다.

**PUMP 풀 조회 불가:**&#xD48D; 조회가 안 될 때 이 옵션을 켭니다.

**DEX 자동 선택:**&#xD48D;을 알면 DEX를 직접 선택할 수 있고 모르면 이 옵션을 켭니다. <mark style="color:purple;">수동 선택으로 거래가 안 되면 자동 선택으로 바꿔 다시 시도하세요.</mark>

**Gas:**&#xAC70;래 속도를 좌우하며 마이너 수수료가 많을수록 원칙적으로 더 빠릅니다.

* 기본: 500000 gas 추가, 약 0.000175 SOL.
* 빠름: 1000000 gas 추가, 약 0.00035 SOL.
* 기타: 사용자 정의 gas 입력.

{% hint style="warning" %}
노드가 필요한 스레드 요건을 충족하지 못하면 전용 노드를 구매하세요.

'중지'를 눌러도 스레드가 멈추지 않으면 여러 번 눌러 중지하세요. 전량 매도를 선택하면 자동으로 멈춥니다.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. 일괄 지갑 가져오기 및 파라미터 설정

일괄 지갑을 가져오고 잔액을 조회합니다. `지갑 새로고침`으로 잔액을 갱신하고 `삭제`로 지갑을 제거하며 `매도`를 누르면 단일 지갑을 매도합니다. `가격 변동`과 `매도 시간`을 입력합니다. <mark style="color:purple;">위에서 설정했다면 생략할 수 있으며 이때 모든 지갑이 위 설정을 따르고 지갑별로 따로 설정할 수도 있습니다.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. 일괄 거래 시작

거래 로그를 실시간으로 볼 수 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | 토큰 생성, 일괄 에어드롭, 마켓 메이킹 봇 등 Solana 도구 모음**_](https://sol.gtokentool.com)

**안전하고 오픈소스로 Solana 사용자에게 가장 편리한 원스톱 경험을 제공합니다.**



GTokenTool 커뮤니티:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
