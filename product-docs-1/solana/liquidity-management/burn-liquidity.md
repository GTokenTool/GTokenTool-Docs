---
description: 'Raydium / PumpSwap / Meteora 등 풀의 LP 또는 포지션 NFT를 소각해 풀 제거 권리를 영구 포기. 서비스 요금 0.01 SOL.'
---

# Solana 유동성 풀 소각 튜토리얼

GTokenTool의 **유동성 소각** 도구는 지원 풀에서 LP 토큰이나 포지션 NFT를 소각해 해당 유동성 권리를 영구 제거합니다. 풀 준비금은 거래를 위해 풀에 남지만 소각된 지분은 이후 인출할 수 없습니다.

플랫폼 서비스 요금은 **0.01 SOL**(페이지: `요금 0.01 SOL`)입니다. Solana 네트워크 수수료는 별도입니다.

지원 풀: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))과 소각할 LP/포지션 보유.
2. **0.01 SOL** 서비스 요금 + 네트워크 수수료.
3. 풀 추가 시 사용한 **풀 유형**과 **기준 코인**(SOL / USDT / USDC)을 알아야 합니다.
4. 정말로 풀 제거 권리를 영구 포기하는지 확인하세요. 작업은 되돌릴 수 없습니다.

## 진행 단계

### 1. 유동성 소각 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)을 엽니다.

한국어와 **Solana Mainnet**을 확인하고 'Connect'를 누릅니다.

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="유동성 소각 빈 양식"><figcaption><p>유동성 소각(미연결 / 요금 0.01 SOL)</p></figcaption></figure>

### 2. 토큰 입력, 기준 코인과 풀 유형 선택

* **토큰 컨트랙트** 입력(LP나 풀 주소도 입력 가능, 페이지가 자동 인식).
* 기준 코인 선택: **SOL / USDT / USDC**.
* 풀 유형 선택: **V4 / CP / CL / PS / D2**(풀 추가 시와 일치해야 함).

### 3. 포지션 상세 확인

일치하면 풀 ID, LP 관련 정보, 본인 잔액이 표시됩니다. 포지션이 없다고 나오면 유형과 기준 코인을 잘못 선택했는지 확인하세요.

### 4. 소각 수량 설정 후 확인

* AMM V4 / CPMM / PumpSwap: 잔액을 넘지 않는 LP 수량 입력 또는 **25% / 50% / 75% / 100%** 단축키.
* CLMM / DAMM V2: 포지션이 NFT라 **전체 포지션** 소각이며 부분 수량 입력란이 없습니다.

요금 **0.01 SOL**을 확인하고 제출한 뒤 지갑에서 서명합니다.

{% hint style="danger" %}
소각은 되돌릴 수 없습니다. LP가 소각되거나 포지션 NFT가 소각 주소로 보내지면 해당 유동성을 다시 찾을 수 없고 수수료 수익도 더 이상 받지 못합니다.
{% endhint %}

## 결과와 주의사항

* 소각 ≠ 풀 제거: 준비금은 풀에 남고 시장 가격 곡선은 그대로이며 사라지는 것은 본인의 LP 권리입니다.
* 토큰만 돌려받고 싶다면 [유동성 제거](remove-liquidity.md)를 사용하고 소각하지 마세요.

## 자주 묻는 질문

### Q: 소각과 제거의 차이는 무엇인가요?

**A:** 제거는 SOL/토큰을 비율대로 지갑에 돌려주고, 소각은 LP 권리를 소멸시켜 원금을 돌려주지 않으며 유동성 '인출 불가'를 증명하는 데 사용합니다.

### Q: 일부만 소각할 수 있나요?

**A:** 대체 가능 LP 풀은 가능하고 CLMM / DAMM V2는 전체 포지션만 가능합니다.

### Q: 요금은 얼마인가요?

**A:** 회당 **0.01 SOL** 서비스 요금 + 네트워크 수수료입니다.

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
