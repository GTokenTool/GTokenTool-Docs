---
description: 출금 권한 지갑으로 Token-2022 전송 수수료가 각 계정에 보류된 금액을 본인 계정으로 출금합니다.
icon: lock
---

# SPL Token-2022 수수료 출금

전송세 확장이 있는 Token-2022는 매 전송 수수료가 바로 입금되지 않고 각 토큰 계정에 보류됩니다. 수수료 출금 도구는 보류 잔액을 스캔해 출금 권한 지갑의 토큰 계정으로 옮깁니다.

전송세 확장이 있는 Token-2022만 지원합니다. 표준 SPL·구형 토큰·수수료 확장 없는 Token-2022는 주소 로드 시 미지원으로 표시됩니다. 수수료 토큰 생성은 [Solana SPL Token-2022 수수료 토큰 생성](token-2022-creation.md)을 보세요.

## 준비물

다음을 확인하세요.

* **연결된 지갑이 해당 토큰의 현재 withdraw withheld authority일 것.** 권한을 포기했거나 없으면 보류 수수료를 해제할 수 없습니다.
* **지갑에 최소 0.052 SOL.** 스캔 전 네트워크/우선 수수료가 필요하고, 서비스 수수료 0.05 SOL은 마지막 출금 트랜잭션에 붙습니다.

## 단계

### 1. 토큰 선택

「수수료 출금」을 열고 Token-2022를 고르거나 주소를 붙여넣습니다. 페이지가 온체인 mint를 읽어 전송세 설정을 확인합니다.

<figure><img src="../../.gitbook/assets/ko-CtkYqXvUMELN6FS2xcMF-image.png" alt=""><figcaption><p>Token-2022 입력</p></figcaption></figure>

### 2. 출금 권한 지갑 연결

출금 권한을 가진 지갑을 연결합니다. 표시된 출금 권한 주소와 연결 주소가 같아야 합니다.

<figure><img src="../../.gitbook/assets/ko-pheDzVoKILiXuNNUXUg2-image.png" alt=""><figcaption><p>출금 권한과 연결 지갑 일치</p></figcaption></figure>

### 3. 스캔 후 출금

스캔을 시작하고 출금을 확인합니다. 해당 mint의 모든 토큰 계정(풀 금고·프로그램 계정 포함) 보류 잔액을 스캔하고, 보류량 > 0인 계정만 트랜잭션에 넣으며 히트 수를 표시합니다.

<figure><img src="../../.gitbook/assets/ko-cRr1L5r5IhN2Q82csMTK-image.png" alt=""><figcaption><p>스캔 및 출금</p></figcaption></figure>

* 트랜잭션당 최대 30계정. 모든 tx는 동일 blockhash를 쓰며, 한 번 서명 후 순차 전송·확인합니다.
* 보류 수수료는 본인 ATA로 들어갑니다. 계정이 없으면 첫 tx에서 생성(렌트 약 0.00204 SOL, 이후 닫으면 반환 가능).
* 마지막에 최종 트랜잭션 링크가 표시됩니다.

## 결과 해석

* 출금은 신규 민트나 총공급 변경이 아닙니다. 수수료는 전송 시 이미 차감됐고, 출금은 보류분을 본인 계정으로 옮길 뿐입니다.
* 실제 금액은 「거래량 × 세율」과 다를 수 있습니다.
* 「출금할 수수료 없음」은 세 적용 후 전송이 없거나 이미 출금한 경우가 많습니다.
* 다른 지갑으로 바로 출금할 수 없습니다. 권한 지갑이 서명하므로 본인 토큰 계정만 대상입니다.

## GTokenTool 연결 <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스**: [GitHub 저장소](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독](https://www.youtube.com/@GTokenTool)

> **위험 고지 및 면책**
>
> GTokenTool은 사유를 불문하고 사전 통지 없이 본 고지를 변경·수정·취소할 권리를 보유합니다.
>
> 위 정보는 참고용입니다. GTokenTool은 본 플랫폼의 가상자산·제품·프로모션에 대해 추천하거나 보장하지 않습니다. 가상자산 가격은 크게 변동하며 거래에는 상당한 위험이 따릅니다. **신중히 투자하세요.**
