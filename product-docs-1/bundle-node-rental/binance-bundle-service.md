---
description: >-
  GTokenTool Binance/BSC 번들 API 연동—Solana Jito와 유사한 팁 기반 안티 MEV 번들, 해시당 0.001
  BNB.
icon: book
---

# Binance 번들 서비스 연동 가이드

GTokenTool은 Solana의 Jito와 유사한 서비스를 제공합니다. 팁만 추가하면 트랜잭션을 번들링하고 샌드위치 봇 차단에 도움이 됩니다. 해시당 비용은 0.001 BNB뿐입니다. 아래는 구체적인 사용 튜토리얼입니다.

## 요청 파라미터

요청 본문을 단순화했습니다. 번들 거래를 보내려면 파라미터 두 개만 있으면 되며, 매우 간단하고 빠릅니다.

`txs`에는 최대 50개의 거래 메타데이터를 포함할 수 있습니다.

`maxBlockNumber`는 현재 블록 이후 최대 100개 블록까지 설정할 수 있으며, 현재 블록보다 작으면 안 됩니다.

요청 주소: https://bundle.gtokentool.com/sendBundleWithoutKey

| 파라미터           | 필수 | 형식        | 예시                        | 비고                                                                                                                   |
| -------------- | -- | --------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| txs            | 예  | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | 서명된 raw tx 메타데이터 참고: 첫 번째 raw tx는 당사 주소로 송금해야 합니다. 거래당 0.001 BNB. 수수료 주소: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | 예  | uint64    | 39177941                  | 이 bundle이 유효한 최대 블록 번호                                                                                               |

### 요청 예시 <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

위 엔드포인트로 `Content-Type: application/json` 과 함께 이 JSON을 전송하세요.

### 응답 예시 <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**정상**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**오류**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.자주 묻는 질문: `nonce too low` 표시

원인: 하나의 주소에서 여러 바인딩 서비스를 함께 사용할 때(예: 승인+매수) 각각 다른 nonce가 필요합니다.

### 🤝 GTokenTool 연결하기 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram 커뮤니티**: [공식 그룹 참여](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **📚 공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **💻 오픈소스**: [GitHub 저장소](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 동영상 튜토리얼**: [YouTube 구독](https://www.youtube.com/@GTokenTool)

> ⚠️ 위험 고지 및 면책 조항
>
> GTokenTool은 사전 통지 없이 어떠한 이유로든 본 공지를 언제든 단독 재량으로 수정·변경·취소할 권리를 보유합니다.
>
> 위 정보는 참고용입니다. GTokenTool은 본 플랫폼의 어떠한 가상자산·제품·프로모션도 추천하거나 보장하지 않습니다. 가상자산 가격은 크게 변동하며 투자·거래에는 큰 위험이 따릅니다. **신중하게 투자하세요.**
