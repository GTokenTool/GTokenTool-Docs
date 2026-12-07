---
description: txs와 maxBlockNumber로 GTokenTool Binance 번들 엔드포인트를 호출합니다.
icon: book
---

# Binance 번들 서비스 연동 가이드

GTokenTool은 Solana의 Jito와 비슷한 번들 전송을 제공합니다. 팁을 붙여 여러 트랜잭션을 한 번에 보내고 샌드위치 봇 위험을 줄일 수 있습니다. 해시당 0.001 BNB입니다.

## 준비사항

1. BNB Chain에서 raw 트랜잭션에 서명할 수 있는 지갑
2. 팁(번들 내 거래 1건당 0.001 BNB)과 가스비를 충당할 BNB
3. 수수료 주소: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`

## 요청 파라미터

엔드포인트: https://bundle.gtokentool.com/sendBundleWithoutKey

| 파라미터           | 필수 | 타입        | 참고                                     |
| -------------- | -- | --------- | -------------------------------------- |
| txs            | 예  | \[]string | 서명된 raw tx. 첫 번째가 수수료 전송(건당 0.001 BNB) |
| maxBlockNumber | 예  | uint64    | 최대 100블록 앞                             |

## 단계

1. 팁 트랜잭션을 먼저 서명합니다.
2. 나머지 raw 트랜잭션을 추가합니다(최대 50).
3. maxBlockNumber를 설정합니다.
4. POST로 전송합니다.

API 연동 페이지이며 제품 UI 스크린샷은 없습니다.

## GTokenTool 연결하기

* **Telegram 커뮤니티**: [공식 그룹 참여](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/ko)
* **오픈소스**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독](https://www.youtube.com/@GTokenTool)

> **위험 고지 및 면책**
>
> GTokenTool은 사전 고지 없이, 사유를 불문하고 본 안내를 수정·변경·철회할 권리를 보유합니다.
>
> 위 정보는 참고용입니다. GTokenTool은 본 플랫폼의 가상자산·상품·프로모션에 대해 추천하거나 보증하지 않습니다. 가상자산 가격은 크게 변동할 수 있으며, 거래에는 상당한 위험이 따릅니다. **신중하게 투자하세요.**
