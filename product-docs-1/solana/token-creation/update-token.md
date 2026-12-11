---
description: '업데이트 권한을 유지한 상태에서 토큰 이름, 심볼, 로고, 소개, SNS 링크 수정.'
---

# Solana 토큰 정보 변경 튜토리얼

이 튜토리얼은 이미 발행한 토큰의 온체인 표시 정보(메타데이터)를 수정하는 방법을 설명합니다. 토큰 이름, 심볼, 로고, 소개, 공식 웹사이트, SNS 링크를 포함합니다. 주로 프로젝트 브랜드 개편, 로고 교체, 생성 시 잘못 입력한 정보 수정에 사용합니다.

수정 가능 여부는 업데이트 권한(Update Authority)에 따릅니다. 토큰 생성 시 업데이트 권한을 포기하지 않았고 현재 연결된 지갑이 그 권한을 보유해야 수정할 수 있습니다. 권한을 포기하면 정보를 더 이상 바꿀 수 없습니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## 준비 사항

1. 해당 토큰의 업데이트 권한을 보유한 Solana 지갑.
2. 수수료를 낼 충분한 SOL: 토큰 정보 업데이트에는 0.05 SOL이 필요합니다.
3. 수정할 토큰 주소와 새 이름, 심볼, 로고 등 자료.

## 진행 단계

### 1. 토큰 업데이트 페이지로 이동해 지갑 연결

토큰 업데이트 페이지 [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)를 엽니다.

지갑을 연결하고 네트워크 노드에서 **Main**(메인넷)을 선택합니다.

<figure><img src="../../.gitbook/assets/en-soltok-meta-connect-modal.png" alt=""><figcaption><p>지갑 연결 및 메인넷 선택</p></figcaption></figure>

### 2. 토큰 입력 및 업데이트 권한 확인

토큰 주소를 입력하면 페이지가 해당 토큰의 현재 정보를 불러와 표시합니다.

<figure><img src="../../.gitbook/assets/en-soltok-meta-loaded.png" alt=""><figcaption><p>토큰 주소 입력 후 정보 로드</p></figcaption></figure>

현재 지갑에 업데이트 권한이 없으면 페이지 아래에 수정할 수 없다고 표시됩니다. 이때는 업데이트 권한을 보유한 지갑으로 바꾸세요. 업데이트 권한이 이미 포기되었다면 해당 토큰 정보는 더 이상 수정할 수 없습니다.

<figure><img src="../../.gitbook/assets/en-soltok-meta-no-authority.png" alt=""><figcaption><p>권한이 없을 때의 화면</p></figcaption></figure>

### 3. 새 토큰 자료 입력

업데이트 권한이 있음을 확인한 뒤 필요한 정보를 입력합니다.

**토큰 이름**: 토큰 이름(예: GTEST). 영문, 한글 또는 혼용, 최대 32자.

**토큰 심볼**: 토큰 기호(예: GTT). 영문, 한글 또는 혼용, 최대 10자.

**Logo**: 토큰 프로필 이미지, 지갑 등에 표시, 2M 이하.

아래는 선택 정보입니다.

**소개(선택)**: 토큰 소개.

**공식 웹사이트**: 프로젝트 공식 웹사이트 링크.

**Telegram**: Telegram 링크.

**Twitter**: Twitter(X) 링크.

**Discord**: Discord 링크.

### 4. '확인'을 눌러 수정 제출

정보를 확인하고 '확인'을 누른 뒤 지갑에 거래 확인이 뜨면 '`Confirm`'을 누릅니다.

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>

{% hint style="warning" %}
일반적으로 수수료가 차감되면 정보 수정이 성공한 것입니다. 지갑에서 수수료가 차감되었는데 페이지가 수정 실패를 표시하면 반복해서 누르지 말고 먼저 Solana 탐색기에서 컨트랙트 주소를 검색해 정보가 수정되었는지 확인하세요.
{% endhint %}

### 5. 수정 성공 확인

지갑에서 토큰 정보를 보거나 [Solana 탐색기](https://solscan.io/)에서 토큰 주소를 검색해 확인할 수 있습니다.

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>온체인 정보 대조</p></figcaption></figure>

## 결과와 주의사항

* Solana 탐색기에 새 정보가 표시되면 수정이 성공한 것입니다. 온체인 데이터는 즉시 갱신되며 지갑 내 표시는 지갑이 데이터를 다시 수집한 뒤 바뀝니다.
* 업데이트 권한을 포기하지 않는 한 이론적으로 무한히 수정할 수 있지만 프로젝트의 장기 운영을 위해 신중하게 조작하는 것을 권장합니다.

## 자주 묻는 질문

### Q: GTokenTool로 어떤 토큰 정보를 업데이트할 수 있나요?

**A:** 토큰 전체 이름, 심볼, 로고, 소개, 관련 링크 등 메타데이터 수정을 지원합니다.

### Q: 토큰 정보 업데이트 수수료는 얼마인가요?

**A:** 0.05 SOL입니다.

### Q: 업데이트가 즉시 적용되나요?

**A:** 그렇습니다. 온체인 데이터는 즉시 갱신되며 지갑 내 데이터는 지갑이 다시 수집한 뒤 바뀝니다.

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
