---
description: 'Chrome에서 특정 사이트의 사이트 데이터를 삭제해 GTokenTool 또는 지갑 확장 프로그램의 캐시 이상을 점검.'
---

# Chrome 캐시 삭제 튜토리얼

페이지가 비어 있거나 이전 UI가 보이거나 지갑 연결이 비정상일 때 먼저 **sol.gtokentool.com**(또는 해당 사이트)의 사이트 데이터를 지운 뒤 강력 새로고침하세요. 브라우저 전체 기록을 지울 필요는 없습니다.

## 준비 사항

1. Google Chrome 사용(Edge도 비슷한 절차).
2. 정리할 사이트 도메인 확인(예: `sol.gtokentool.com`).
3. 정리 전 저장하지 않은 양식 내용이 있으면 백업하세요. 확장 지갑 자체 데이터는 보통 '단일 사이트 데이터' 삭제에 영향받지 않지만 지갑 백업 여부를 먼저 확인하세요.

## 진행 단계

### 1. 설정 → 개인정보 및 보안 열기

Chrome 메뉴 → **설정** → **개인정보 및 보안**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. 사이트 설정 / 쿠키로 이동

**사이트 설정**(또는 '쿠키 및 사이트 데이터')을 엽니다.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. 사이트별 권한과 데이터 보기

'기기의 각 사이트 권한 및 저장된 데이터 보기' 목록으로 들어갑니다.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. 대상 사이트 검색 후 삭제

`gtokentool` 또는 구체적인 도메인을 검색하고 해당 사이트를 열어 **데이터 삭제** / 정리를 누릅니다.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. 사이트로 돌아가 강력 새로고침

GTokenTool을 다시 열고 `Ctrl+Shift+R`(macOS: `Cmd+Shift+R`)로 강제 새로고침한 뒤 지갑을 다시 연결합니다.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## 결과와 주의사항

* 주소창 자물쇠 아이콘 → 사이트 설정 → 데이터 삭제로도 가능하며 경로는 Chrome 버전에 따라 조금 다릅니다.
* 문제가 지갑 확장 프로그램에 있다면 `chrome://extensions`에서 Phantom이 활성화되어 있고 공식 확장인지 확인하세요. 필요하면 해당 사이트 승인만 재설정하고 '지갑 초기화'는 함부로 하지 마세요.

## 자주 묻는 질문

### Q: 캐시를 지우면 니모닉이 사라지나요?

**A:** 사이트 쿠키/로컬 저장소 삭제는 보통 Phantom 확장 내 지갑을 삭제하지 않으며 니모닉은 오프라인 백업을 기준으로 합니다. 브라우저 동기화를 사용했다면 동기화 위험을 별도로 검토하세요.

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
