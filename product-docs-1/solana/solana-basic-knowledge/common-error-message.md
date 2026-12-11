---
description: 'Solana / GTokenTool 사용 중 흔한 Program Error 메시지와 대응 방향.'
---

# Solana 온체인 흔한 오류 정리

온체인 오류는 보통 특정 명령이 실패한 데서 비롯됩니다. 지갑이나 페이지의 `Instruction #N Failed`는 N번째 명령이 실패했다는 뜻입니다. 아래에 자주 보는 유형의 의미를 정리합니다.

## 준비 사항

1. 전체 오류 원문(Instruction 번호 포함) 복사.
2. [Solscan](https://solscan.io)에서 거래 서명을 열어 로그 확인.
3. 네트워크가 Mainnet이고 지갑 잔액이 충분한지 확인.

## 흔한 오류

### Account is frozen

**의미:** 토큰 계정이 동결되었습니다. 동결 권한을 포기하지 않았다면 동결 권한 보유자가 ATA를 동결해 이체나 거래가 불가능해질 수 있습니다.

**대응:** 발행자라면 잘못 동결했는지 확인하고, 상대 계정이 동결되면 체결할 수 없습니다. 발행 후 DEX 상장이 필요하면 보통 동결 권한을 포기해야 합니다.

### Instruction #N Failed - InvalidInput / null

**의미:** N번째 명령의 파라미터가 잘못되었거나 입력이 비어 있습니다.

**대응:** 토큰 주소, 수량, 풀 유형, 슬리피지, 출시 시간 등을 확인하고 페이지를 새로고침한 뒤 재시도하세요. 테스트넷 주소를 메인넷에 제출하지 마세요.

### insufficient funds

**의미:** 잔액 부족(SOL 또는 특정 SPL).

**대응:** SOL(서비스 요금 + 렌트 + 우선 수수료) 또는 해당 토큰 수량을 보충한 뒤 제출하세요.

### 기타 점검 순서

1. 공식 RPC로 바꾸거나 잠시 후 재시도(혼잡 시 타임아웃이 잦음).
2. 사이트 캐시 삭제([캐시 삭제 튜토리얼](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. 풀 유형을 올바르게 선택했는지 확인(DEX를 잘못 고르면 포지션 없음 안내).
4. Telegram 그룹에 질문할 때 **거래 서명**과 스크린샷을 첨부.

## 자주 묻는 질문

### Q: 오류의 #3, #5에 고정된 의미가 있나요?

**A:** 번호는 명령 순서만 나타내며 구체적인 원인은 해당 명령의 프로그램 로그를 봐야 합니다. 숫자만으로 판단할 수 없습니다.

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
