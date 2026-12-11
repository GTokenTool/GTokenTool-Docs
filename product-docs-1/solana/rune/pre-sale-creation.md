# ⏰ Solana 프리세일 생성

## 📌 핵심 요약

* **기능 정의**: Solana 온체인 **토큰 공정 출시/프리세일 구성 도구**로, 토큰 판매 규칙을 정하고 분배를 자동 실행합니다.
* **핵심 파라미터**:
  * **가격**: '1건 가격(SOL)'과 '1건 수량(토큰)'을 설정.
  * **총량**: '총 건수'를 설정하며 지갑 잔액 ≥ 총 건수 × 1건 수량이어야 합니다.
  * **구매 제한**: '주소당 구매 제한'으로 한 대형 보유자의 독점을 방지.
  * **모드**: 스위치 제어. **켜짐** = 현물 모드(결제 즉시 입금), **꺼짐** = 프리세일 모드(수동/이후 지급 필요).
* **사전 조건**: 토큰 주소, 분배할 충분한 토큰, Gas용 SOL 보유.

## 영상 튜토리얼

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## 프리세일 생성 단계

### 1. 지갑 연결

SOL 프리세일 생성 링크: [https://sol.gtokentool.com/zh-CN/presale](https://sol.gtokentool.com/zh-CN/presale)

룬 생성 페이지에 들어가 오른쪽 위 '`Connect`'를 눌러 지갑을 연결하고 Main 네트워크 노드를 선택합니다. 여기서는 테스트넷으로 설명합니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-04-35.png" alt=""><figcaption><p>지갑 연결 및 네트워크 선택</p></figcaption></figure>

### 2. 파라미터 입력

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-10-27.png" alt=""><figcaption><p>파라미터 입력</p></figcaption></figure>

**이름:** 만들려는 테마/프로젝트 이름.

**토큰 주소:** 프리세일할 토큰 주소, 수수료 토큰은 지원하지 않습니다.

**1건 가격(SOL):** 건당 가격, 배수 입력 지원.

**1건 수량:** 1건으로 받을 토큰 수량.

**총 건수:** 총 프리세일 건수. 계정에 충분한 토큰(총 건수 × 1건 수량)이 없으면 생성에 실패하며 손실은 본인이 부담합니다.

**주소당 구매 제한:** 주소마다 최대 구매 건수.

**실시간 토큰 수령:** 켜면 룬, 끄면 프리세일입니다.

### 3. '확인'을 눌러 프리세일 생성

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-13-17.png" alt=""><figcaption><p>1차 지갑 확인</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>2차 지갑 확인</p></figcaption></figure>

생성에 성공하면 '생성 성공' 알림이 뜹니다. 이후 '`룬 관리`'에서 프리세일 현황을 볼 수 있습니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>생성 성공 안내</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>룬 목록</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>룬 조회</p></figcaption></figure>

## ❓ 자주 묻는 질문

### Q: 생성한 룬은 어디서 보나요?

**A:** [룬 관리](https://sol.gtokentool.com/zh-CN/presale/managementPresale) 페이지에서 볼 수 있으며 해당 지갑을 연결해야 합니다.

### Q: 생성 후 이름이나 공급량을 바꿀 수 있나요?

**A:** 온체인에 올라가면 수정할 수 없습니다.

### Q: 룬 생성 요금은 어떻게 되나요?

**A:** 생성에 약 0.5 SOL의 Solana 거래 실행 비용이 들며 판매 1건마다 수익의 2%를 받습니다.

### 🤝 GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **📚 공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **💻 오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> ⚠️ 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
