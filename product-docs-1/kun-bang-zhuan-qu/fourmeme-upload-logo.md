---
description: 'Four.meme 등 공개 접근 가능한 곳에 먼저 로고를 업로드해 static 링크를 받은 뒤 GTokenTool Four 전용에 입력.'
---

# FOURMEME 로고 업로드 튜토리얼

GTokenTool Four 전용은 이미지를 저장하지 않습니다. 로고는 먼저 Four.meme(또는 공개 접근 가능한 다른 이미지 호스팅)에 업로드해 `https://static.four.meme/...` 같은 이미지 링크를 받은 뒤 Four 전용의 Logo URL에 입력해야 합니다.

## 준비 사항

1. 로고 이미지: JPG / PNG / GIF / SVG, 1 MB 이하 권장.
2. Four.meme 생성 페이지를 열 수 있는 브라우저.
3. BSC 지갑([MetaMask 설치 튜토리얼](../fu-zhu-xin-xi/metamask-installation.md)).
4. GTokenTool Four 전용: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## 진행 단계

### 1. Four.meme에서 이미지 업로드 후 static 링크 복사

Four.meme 생성 페이지를 열어 로고를 업로드한 뒤 F12로 브라우저 개발자 도구를 열고 Network 패널로 이동해 `static.four.meme`을 필터링한 다음 업로드 후 반환된 이미지 주소를 복사합니다.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Four.meme에서 이미지 업로드 후 Network 패널에서 static.four.meme 링크 찾기</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>이미지 링크 복사</p></figcaption></figure>

Four.meme 페이지는 개편될 수 있으므로 시크릿 창에서 직접 열리는 이미지 링크를 확보하면 됩니다.

### 2. 링크를 Four 전용에 붙여 넣고 생성 계속

[Four 전용](https://www.gtokentool.com/bundle)을 열고 '토큰 정보 → Logo URL'의 '이미지 링크 붙여 넣기' 상자에 링크를 붙여 넣습니다.

왼쪽 미리보기 이미지가 정상 표시되는지 확인한 뒤 토큰 이름, 심볼, 설명을 입력하고 [FOUR 토큰 생성 및 번들 매수 튜토리얼](four-create-and-buy.md)에 따라 생성을 완료합니다.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>static.four.meme 이미지 링크를 Four 전용의 Logo URL에 붙여 넣기</p></figcaption></figure>

## 결과와 주의사항

* 이미지는 Four.meme 또는 선택한 호스팅에 저장되며 GTokenTool을 거치지 않습니다. GTokenTool은 링크를 생성 파라미터에 넣기만 합니다.
* 링크는 공개 접근 가능한 `https://` 주소여야 하며 `blob:`, 로컬 파일 경로, 로그인이 필요한 링크는 안 됩니다.
* `static.four.meme` 링크가 가장 안정적이며 다른 호스팅을 쓸 때는 시크릿 창에서 바로 열리는지 먼저 확인하세요.
* 이미지는 1 MB 이하를 권장하며 JPG / PNG / GIF / SVG를 지원합니다.
* 제출 전에 미리보기를 다시 확인하세요. 생성 후 로고 변경은 Four.meme 규칙에 따라 제한될 수 있습니다.

## 자주 묻는 질문

### Q: 로고는 어디서 업로드하나요?

**A:** Four.meme 생성 페이지에서 업로드하고 이 글 1단계대로 `static.four.meme` 링크를 받으세요. 다른 공개 호스팅에 올려 직접 열리는 이미지 링크를 받아도 됩니다.

### Q: 링크 형식은 무엇인가요?

**A:** `https://static.four.meme/...`를 권장하며 다른 `https://` 이미지 링크도 되지만 공개 접근 가능해야 합니다.

### Q: 링크를 붙여 넣어도 미리보기가 안 보입니다.

**A:** 링크가 시크릿 창에서 직접 열리는지, `blob:`이나 로컬 경로가 아닌지 확인하세요. 열리지 않으면 다시 업로드해 링크를 복사하세요.

### Q: 이미지 크기는 얼마가 적당한가요?

**A:** 1 MB 이하를 권장하며 정사각형 이미지가 가장 잘 보입니다. JPG / PNG / GIF / SVG를 지원합니다.

### Q: 생성 후 로고를 바꿀 수 있나요?

**A:** Four.meme 규칙과 토큰 컨트랙트가 메타데이터 업데이트를 허용하는지에 따릅니다. 생성 후 변경을 피하려면 제출 전에 미리보기를 확인하세요.

## GTokenTool 연결

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/GTokenTool/GTokenTool-Docs)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
