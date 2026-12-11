---
description: 'Web3 지갑이란 무엇이며 중앙화 거래소 계정과 무엇이 다른지, 니모닉 백업의 중요성.'
---

# Web3 지갑이란?

GTokenTool 같은 온체인 도구를 쓰려면 첫 단계로 보통 **Web3(비수탁) 지갑**을 준비합니다.

## 핵심 설명

### Web3 지갑이란?

암호화 자산과 NFT를 보관·전송·수령하고 탈중앙화 애플리케이션(DApp)에 연결하는 도구입니다. 자산은 어떤 회사의 '계정 잔액'에 있는 것이 아니라 온체인에서 본인 키로 통제됩니다.

### 중앙화 계정과의 차이

* **중앙화 거래소 계정**: 자산을 플랫폼이 수탁하고 이메일/비밀번호로 로그인하며 출금은 플랫폼 규칙의 제한을 받습니다.
* **비수탁 지갑**(예: Phantom): 개인키/니모닉을 본인이 보관하고 지갑 소프트웨어는 로컬 서명만 하며 플랫폼(GTokenTool 포함)이 임의로 코인을 옮길 수 없습니다.

### 반드시 알아야 할 위험

* 니모닉이나 개인키 유출 = 자산을 옮겨갈 수 있음.
* 분실하고 백업이 없으면 = 되찾을 수 없음.
* 피싱 사이트가 '지갑 동기화', '검증'으로 위장해 니모닉 내보내기를 유도합니다.

## 조작 권장 사항

1. 공식 웹사이트에서만 지갑 설치([Phantom 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 니모닉은 오프라인 백업하고 스크린샷을 클라우드에 올리거나 타인에게 보내지 마세요.
3. GTokenTool 연결 시 도메인이 `sol.gtokentool.com`인지 확인하세요.

## 자주 묻는 질문

### Q: GTokenTool이 제 코인을 보관하나요?

**A:** 도구 거래는 지갑에서 서명을 확인해야 하며 플랫폼은 개인키를 수탁하지 않습니다. 자세한 내용은 [지갑 보안](wallet-security.md)을 참고하세요.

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
