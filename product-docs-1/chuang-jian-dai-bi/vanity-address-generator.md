# 컨트랙트 배니티 주소 생성 튜토리얼

{% hint style="success" %}
컨트랙트 배니티 주소는 CREATE2로 미리 계산합니다. 배포 전에 salt를 스캔해 접두사나 접미사가 일치하는 주소를 찾은 뒤 배포합니다. 주소는 생성되는 순간 고정되며 이후 변경할 수 없고 컨트랙트 보안에도 영향을 주지 않습니다.\
도구 입구: https://www.gtokentool.com/tool/vanity?chainId=56
{% endhint %}

## 컨트랙트 배니티 주소 생성 흐름

### 1. 토큰 생성 페이지로 이동

여기서는 표준 토큰을 선택하고 토큰 이름 등을 입력합니다.

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-51-51.jpg" alt=""><figcaption><p>토큰 생성</p></figcaption></figure>

### 2. 생성 클릭 후 배니티 주소 생성기 열기

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-50-38.jpg" alt=""><figcaption><p>배니티 주소 생성기 열기</p></figcaption></figure>

### 3. 원하는 배니티 번호 입력

접두사 또는 접미사를 선택할 수 있습니다. 여기서는 접미사 9999를 선택하고 스캔을 누릅니다.

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-56-10.jpg" alt=""><figcaption><p>원하는 배니티 번호 입력</p></figcaption></figure>

### 4. 컨트랙트 주소 확인 후 생성 확인 클릭

스캔이 끝나면 위쪽 예상 주소 접미사에 원하는 9999가 나타납니다. 성공한 것이므로 생성을 확인하면 컨트랙트 접미사가 9999가 됩니다.

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-58-13.jpg" alt=""><figcaption><p>생성 확인</p></figcaption></figure>

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
