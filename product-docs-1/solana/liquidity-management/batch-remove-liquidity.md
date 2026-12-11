---
description: '지갑의 PumpSwap LP 포지션 일괄 제거. 선택 포지션당 서비스 요금 0.001 SOL.'
---

# Solana 유동성 일괄 제거 튜토리얼

GTokenTool의 **유동성 일괄 제거** 도구는 현재 지갑의 **PumpSwap** LP 포지션을 스캔하고 다중 선택해 원클릭 인출합니다. 이미 잠긴 부분은 일괄 제거 대상이 아니며 만기 후 락 관리에서 처리해야 합니다.

플랫폼 서비스 요금은 **선택 포지션당 0.001 SOL**(페이지 요약: `서비스 요금 0.001 SOL × N`)입니다. 네트워크 수수료는 별도입니다.

## 준비 사항

1. PumpSwap LP를 보유한 지갑([Phantom 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), **Solana Mainnet**.
2. 포지션 수에 따라 `0.001 SOL × 수량` + 네트워크 수수료를 준비합니다.
3. PumpSwap이 아닌 단일 풀만 제거하려면 [유동성 제거](remove-liquidity.md)를 사용하세요.

## 진행 단계

### 1. 일괄 제거 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)을 엽니다.

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="유동성 일괄 제거 빈 화면"><figcaption><p>유동성 일괄 제거(포지션 0 / 서비스 요금 0.001 SOL × 0)</p></figcaption></figure>

### 2. 포지션 개요와 목록 확인

연결 후 LP 잔액이 0보다 큰 PumpSwap 포지션이 나열되고 제거 가능 / 부분 잠금 / 전체 잠금으로 구분됩니다. 잠긴 LP는 일괄 제거에 포함되지 않습니다.

### 3. 제거할 포지션 체크

포지션마다 독립적으로 체크합니다. 일괄 페이지는 선택 포지션의 **전부**를 인출하며 일부만 인출할 수 없습니다. 부분 인출은 단일 풀 제거 페이지를 사용하세요.

### 4. 요약 확인 후 서명

'선택됨', '서비스 요금 0.001 SOL × N'을 확인하고 작업을 눌러 지갑에서 확인합니다. 보통 풀마다 독립 거래라 지갑이 연속 서명을 요구할 수 있습니다.

## 결과와 주의사항

* 인출한 SOL과 토큰이 현재 지갑으로 돌아옵니다.
* 잠긴 LP는 만기 후 [락 관리](https://sol.gtokentool.com/zh-CN/locks/managementLock)에서 수령·처리해야 합니다.

## 자주 묻는 질문

### Q: 일부 포지션만 선택할 수 있나요?

**A:** 가능합니다. 체크박스로 다중 선택합니다.

### Q: 왜 거래가 여러 개인가요?

**A:** 풀마다 개별 온체인 거래이며 페이지가 건별로 전송합니다.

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
