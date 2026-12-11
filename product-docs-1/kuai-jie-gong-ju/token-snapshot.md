---
description: '토큰 보유자를 빠르게 필터링해 스냅샷을 만들고 시가총액 관리나 대규모 에어드롭 마케팅에 활용.'
---

# 토큰 스냅샷

**GTokenTool 토큰 스냅샷 도구**는 프로젝트 팀, 개발자, 커뮤니티 운영자를 위해 특정 블록 높이에서 보유 주소와 잔액을 정확히 추출하도록 만들어졌습니다. **효율적이고 안정적이며 조작이 간단하고 데이터가 투명**하고 온체인 명세를 원클릭으로 내보낼 수 있습니다. 토큰 에어드롭, 화이트리스트 필터링, 보유자 배당, 커뮤니티 거버넌스 투표에 필수적인 도구입니다.

## 준비 사항

* 토큰 컨트랙트 주소를 준비합니다.
* 스냅샷 블록 또는 시점을 확인합니다(페이지 표시 기준).
* 도구는 읽기 전용이며 지갑 연결이 필요하지 않습니다.

## 진행 단계

### 1. 메인넷 연결 및 토큰 입력

[토큰 스냅샷](https://gtokentool.com/tool/snapshot?chainId=56)을 열고 지갑을 연결한 뒤 스냅샷할 토큰 컨트랙트 주소를 입력합니다. 과거 블록 기준으로 스냅샷하려면 블록 번호를 입력합니다.

<figure><img src="../.gitbook/assets/batch2-snap-token.png" alt=""><figcaption><p>토큰 주소 입력, 블록 번호는 선택</p></figcaption></figure>

### 2. '조회' 클릭

조회하면 보유 주소와 잔액을 읽고 아래 목록에 결과가 표시됩니다.

<figure><img src="../.gitbook/assets/batch2-snap-result.png" alt=""><figcaption><p>조회 결과: 보유 주소와 잔액</p></figcaption></figure>

### 3. 명단 필터링

보유 수량, 주소 등의 조건으로 필터링해 필요 없는 주소를 제거합니다.

<figure><img src="../.gitbook/assets/batch2-snap-table.png" alt=""><figcaption><p>보유 명단 필터링</p></figcaption></figure>

### 4. 즉시 스냅샷 및 내보내기

명단을 확인하고 '즉시 스냅샷'을 누르면 이후 에어드롭이나 배당에 쓸 표를 내보낼 수 있습니다.

<figure><img src="../.gitbook/assets/batch2-snap-bottom.png" alt=""><figcaption><p>즉시 스냅샷 후 명단 내보내기</p></figcaption></figure>

## 결과와 주의사항

* 스냅샷은 특정 블록의 보유 주소와 잔액을 내보내며 주로 에어드롭 명단에 쓰입니다.
* 결과는 온체인 데이터이며 읽기 전용이라 비용이 없습니다.
* 내보내기 전에 토큰 주소와 스냅샷 블록을 확인하세요.

## 자주 묻는 질문

### Q: 토큰 스냅샷은 어떤 기능인가요?

**A:** 지정한 블록 높이에서 모든 보유 주소의 잔액을 캡처해 에어드롭, 배당, 화이트리스트 집계 등에 사용합니다.

### Q: 어떤 토큰을 지원하나요?

**A:** BSC의 모든 표준 BEP20 토큰을 지원하며 컨트랙트 주소를 입력하면 스냅샷할 수 있습니다.

### Q: 스냅샷에 승인이나 Gas가 필요한가요?

**A:** 필요 없습니다. 온체인 읽기 조회로 전송도, 온체인 기록도, 수수료도 없습니다.

### Q: 스냅샷 결과는 정확한가요?

**A:** 온체인 블록 정보를 직접 읽으므로 정확하며 BscScan과 대조할 수 있습니다.

### Q: 결과를 내보낼 수 있나요?

**A:** Excel 표로 내보낼 수 있으며 지갑 주소, 지갑 잔액, 보유 수량 등의 명세가 포함됩니다.

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/GTokenTool/GTokenTool-Docs)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
