---
description: 'Solana 토큰의 추가 발행, 동결, 메타데이터 업데이트 권한 포기. 포기 후 복구 불가.'
---

# Solana 권한 관리(추가 발행, 동결, 포기)

이 튜토리얼은 GTokenTool로 Solana 토큰의 세 가지 권한을 포기하는 방법을 설명합니다. 추가 발행, 동결, 메타데이터 업데이트입니다. 포기 후에는 토큰의 이 설정들이 고정되어 프로젝트 팀도 더 이상 바꿀 수 없으며, 많은 프로젝트가 거래 시작이나 커뮤니티 신뢰 구축 전에 하는 단계입니다.

* **추가 발행 권한 포기**: 총 공급량을 고정하고 이후 토큰을 추가 발행할 수 없습니다.
* **동결 권한 포기**: 이후 어떤 보유자의 토큰도 동결할 수 없습니다.
* **업데이트 권한 포기**: 토큰 정보(이름, 아이콘 등)를 고정하고 이후 수정할 수 없습니다.

{% hint style="success" %}
GTokenTool에서 발행하고 로고를 업로드한 토큰은 이 세 권한을 갖습니다. 다른 플랫폼에서 발행한 토큰은 두 개 또는 한 개만 가질 수 있습니다. 어디서 만든 토큰이든 GTokenTool로 권한을 포기할 수 있습니다.
{% endhint %}

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## 준비 사항

1. 해당 토큰의 권한을 보유한 Solana 지갑. 현재 권한을 가진 지갑만 서명해 포기할 수 있습니다.
2. 수수료를 낼 충분한 SOL(페이지 표시 서비스 요금 0.05 SOL).
3. 작업할 토큰 주소.

## 진행 단계

### 1. '권한 포기' 페이지로 이동해 지갑 연결

권한 관리 페이지 [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)를 엽니다.

지갑을 연결하고 네트워크 노드에서 **Main**(메인넷)을 선택합니다.

<figure><img src="../../.gitbook/assets/en-soltok-auth-connect-modal.png" alt=""><figcaption><p>지갑 연결 및 메인넷 선택</p></figcaption></figure>

### 2. 토큰 주소 입력 및 로드

'토큰 주소'에 토큰 주소를 입력해 로드합니다. 페이지에 토큰 정보(이름, 토큰 표준, 총 공급량)가 표시되고 아래 '권한 제어' 영역에 동결 권한 포기, 추가 발행 권한 포기, 업데이트 권한 포기 세 항목이 나열됩니다.

<figure><img src="../../.gitbook/assets/en-soltok-auth-loaded.png" alt=""><figcaption><p>토큰 정보 입력 및 로드</p></figcaption></figure>

### 3. 해당 권한 보유 여부 확인

어떤 권한이 조작 가능한 스위치로 표시되면 현재 지갑이 그 권한을 보유해 포기할 수 있다는 뜻입니다.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>권한 미포기 상태</p></figcaption></figure>

어떤 권한이 '포기됨'으로 표시되면 현재 지갑에 그 권한이 없어 조작할 수 없습니다. 본인이 보유한 권한만 조작할 수 있습니다.

<figure><img src="../../.gitbook/assets/en-soltok-auth-revoked.png" alt=""><figcaption><p>포기된 상태</p></figcaption></figure>

### 4. 포기할 권한 선택 및 확인

포기할 권한의 스위치를 켜고 확인 버튼(현재 화면은 '확인 및 서명')을 누르면 지갑에 거래 확인이 뜹니다. 지갑에서 확인하면 페이지에 작업 성공이 표시됩니다.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>작업 성공 안내</p></figcaption></figure>

{% hint style="warning" %}
권한 스위치를 최소 하나 켜야 확인 버튼을 누를 수 있습니다.
{% endhint %}

## 결과와 주의사항

* 페이지에 작업 성공이 표시되면 토큰을 다시 로드하고 해당 권한이 '포기됨'으로 표시되는지 확인합니다.
* 권한 포기는 영구 적용되며 취소할 수 없습니다. 조작 전에 잘못 선택하지 않았는지 확인하세요.
* 권한 포기는 토큰의 정상 거래와 이체에 영향을 주지 않습니다.

## 자주 묻는 질문

### Q: 토큰 권한을 포기한 뒤 복구할 수 있나요?

**A:** 불가능합니다. 포기하면 영구 적용되며 취소할 수 없습니다.

### Q: 권한을 왜 포기하나요?

**A:** 권한 포기는 프로젝트 투명성을 높이고 커뮤니티 신뢰를 강화합니다.

### Q: 어떤 권한 포기가 가장 중요한가요?

**A:** 보통 Mint(추가 발행)와 Freeze(동결) 권한이며 토큰 공급과 보유자 계정의 안전을 보장하는 데 사용합니다.

### Q: 권한 포기가 토큰 거래에 영향을 주나요?

**A:** 아닙니다. 정상 거래와 이체에는 영향이 없습니다.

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
