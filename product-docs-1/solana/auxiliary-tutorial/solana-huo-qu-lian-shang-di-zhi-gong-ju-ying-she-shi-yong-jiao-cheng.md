---
description: 'Solana의 주요 온체인 주소 유형을 이해하고 브라우저/도구로 mint, ATA, 풀, 거래 서명을 대조.'
hidden: true
---

# Solana 온체인 주소 도구 매핑 사용 튜토리얼

Solana에서 토큰 발행, 풀 추가, 락업을 하다 보면 여러 '주소'를 만납니다. 지갑 주소, 토큰 mint, 연결 토큰 계정(ATA), 유동성 풀, Market ID, 거래 서명 등입니다. 매핑 관계를 이해하면 잘못된 계정으로 보내거나 풀을 잘못 찾는 문제를 줄일 수 있습니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## 준비 사항

1. 브라우저에서 [Solscan](https://solscan.io) 또는 [Solana Explorer](https://explorer.solana.com) 열기.
2. 대조할 문자열 준비(GTokenTool 성공 팝업이나 지갑 활동에서 복사).
3. 네트워크는 **Mainnet** 선택.

## 진행 단계

### 1. 주요 주소 유형 구분

| 유형 | 무엇인가 | 일반적 용도 |
| ------------------ | ---------------- | ------------------------------------ |
| 지갑 주소 | 사용자 계정 | 수취, DApp 연결 |
| Mint | 토큰 '컨트랙트' 식별자 | 발행 결과, 풀 추가 시 토큰 선택 |
| ATA | 특정 지갑 아래 특정 mint의 토큰 계정 | 보유, 렌트 회수 |
| 풀 / AMM ID | 유동성 풀 계정 | 거래, 풀 제거, 소각 |
| OpenBook Market ID | 오더북 마켓(여전히 나타날 수 있음) | 구버전 공식 AMM; GTokenTool AMM V4 풀 생성 시 보통 자동 생성 |
| 거래 서명(signature) | 한 거래의 ID | 브라우저에서 상세 조회 |

### 2. 블록 탐색기에 붙여 조회

주소나 서명을 Solscan 검색란에 붙입니다.

* Mint 페이지에서 공급량, 권한, 보유자를 볼 수 있습니다.
* 거래 페이지에서 명령 목록과 내부 계정(새로 만든 마켓이나 풀 계정을 자주 찾을 수 있음)을 볼 수 있습니다.
* 계정 페이지에서 token 잔액과 owner를 볼 수 있습니다.

### 3. GTokenTool 페이지와 대조

* 발행 성공 → **mint** 저장.
* CreatePool 성공 → **풀 주소 / LP** 저장(거래 상세에 Market 계정이 나오면 함께 저장해도 됨).
* 락업 → 락 관리와 거래 상세에서 락 계정 확인.
* 렌트 회수, 이전 등 도구는 **ATA / 토큰 계정**을 다루며 mint 자체가 아닙니다.

### 4. 로컬 지갑 도우미(선택)

[로컬 지갑 도우미](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant)를 쓰면 신뢰할 수 있는 기기에만 암호화 개인키를 저장해 여러 도구에서 호출하기 편리하며 직접 백업은 여전히 필요합니다.

## 결과와 주의사항

* Solana 주소는 Base58이며 길이가 대개 32~44자 수준입니다. **한 글자만 바꿔도 '유효해 보이는' 주소가 될 수 있지만 자산은 되찾을 수 없으므로** 이체 전에 반드시 전체를 확인하세요. 자세한 내용은 [주소 사용 주의사항](../solana-basic-knowledge/precautions-for-using-solana-addresses.md)을 참고하세요.
* '풀 주소'로 토큰을 마음대로 보내 충전하지 마세요. 풀 추가는 반드시 공식/도구의 풀 추가 명령을 사용합니다.

## 자주 묻는 질문

### Q: 영상의 입구와 지금이 다른 이유는 무엇인가요?

**A:** 제품 개편으로 일부 도구가 통합되었습니다(예: 풀 생성이 CreatePool로 통합). 현재 URL과 이 페이지의 표를 기준으로 하고 영상은 개념 참고로만 사용하세요.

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
