---
description: 'STON.fi 풀에서 유동성 인출, LP 지분대로 두 자산 상환.'
---

# TON 유동성 제거 튜토리얼

유동성 제거 도구는 STON.fi 풀에서 유동성을 인출합니다. 지갑의 LP 포지션을 선택하고 인출 비율을 설정하면 확인 후 풀이 LP 지분대로 기초·기준 토큰을 돌려줍니다. 단일 지갑 작업과 여러 지갑 가져오기 일괄 인출을 지원합니다.

플랫폼 서비스 요금은 **2 TON/지갑 작업**, 온체인 Gas 별도입니다.

## 준비 사항

1. LP를 보유한 지갑 또는 가져올 개인키/니모닉.
2. 인출할 풀과 LP 수량 확인. LP는 토큰 목록이나 STON.fi에서 볼 수 있습니다.
3. 플랫폼 서비스 요금 2 TON/지갑 작업, 온체인 Gas 별도.
4. 인출은 온체인 실행 시점 풀 상태로 두 자산을 반환하므로 실제 수량은 미리보기와 약간 다를 수 있습니다.

## 진행 단계

### 1. 유동성 제거 페이지 열기

페이지 [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)을 엽니다.

페이지 위에서 모드를 선택합니다.

* **지갑 작업**: 연결 지갑 사용, 단계마다 한 번 서명;
* **개인키 작업**: 개인키/니모닉 가져오기, 로컬 서명, 여러 지갑 일괄 인출에 적합.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="유동성 제거"><figcaption><p>유동성 제거 페이지</p></figcaption></figure>

### 2. LP 포지션 찾기 및 선택

지갑 연결 또는 가져온 뒤 '새로고침'을 누르면 '내 유동성'에 보유 풀, LP 잔액, LP 비율, 평가액이 나열됩니다. 풀을 확인하고 '선택'을 누릅니다.

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="LP 포지션"><figcaption><p>빨간 상자: 인출할 LP 포지션 선택</p></figcaption></figure>

### 3. 인출 비율 설정

**25%, 50%, 75%, 100%** 또는 사용자 정의 LP 수량을 입력합니다. 페이지에 예상 반환 기초·기준 토큰 수량이 표시됩니다.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="인출 비율"><figcaption><p>빨간 상자: 100% 선택 또는 사용자 정의 비율 입력</p></figcaption></figure>

### 4. 서명 및 확인

'지갑 N개에서 인출'을 누르고 지갑에서 거래를 확인합니다. 완료 후 지갑의 두 토큰 잔액을 확인하고 TON 블록 탐색기에서 거래 결과를 대조합니다.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="인출 버튼"><figcaption><p>빨간 상자: 확인 후 '지갑 1개에서 인출'</p></figcaption></figure>

## 결과와 주의사항

* 지갑 확인 후 LP가 소각되고 풀이 현재 준비금과 LP 지분대로 두 자산을 반환하면 인출 완료입니다.
* 플랫폼 서비스 요금 2 TON/지갑 작업에 온체인 Gas 별도이며 여러 지갑은 각각 서명·과금합니다.
* 실제 반환 수량은 온체인 실행 시점 풀 상태가 결정하며 미리보기와 약간 다를 수 있고 비영구적 손실 요인이 포함됩니다.
* 인출은 되돌릴 수 없으므로 서명 전 풀, LP 수량, 인출 비율을 확인하세요.

## 자주 묻는 질문

### Q: 인출 시 두 토큰이 모두 반환되나요?

**A:** 그렇습니다. LP 소각 후 풀이 현재 준비금과 LP 지분대로 기초·기준 토큰을 반환하며 실제 수량은 온체인 결과 기준입니다.

### Q: 인출에 추가 가격 위험이 있나요?

**A:** 있습니다. 풀 비율이 거래에 따라 변하고 인출 시 그 시점 비율로 정산되어 비영구적 손실이 포함될 수 있으며 미리보기는 추정치입니다.

### Q: 여러 지갑은 어떻게 인출하나요?

**A:** '개인키 작업'으로 전환해 여러 지갑 개인키/니모닉을 가져오고 인출 비율을 선택해 하나씩 서명하며 지갑마다 서비스 요금을 따로 계산합니다.

### Q: 인출 서비스 요금은 얼마인가요?

**A:** 2 TON/지갑 작업에 온체인 Gas 별도이며 지갑 확인 화면 금액을 기준으로 합니다.

## GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
