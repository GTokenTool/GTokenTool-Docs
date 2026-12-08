---
description: 코드 없이 Solana에서 SPL 토큰을 원클릭 생성. 배니티 컨트랙트 주소 생성도 지원합니다.
icon: coins
---

# Solana 원클릭 토큰 생성(배니티 주소)

GTokenTool 원클릭 발행은 SPL 토큰 생성을 시각 폼으로 제공합니다. 이름·티커·소수자리·공급량·Logo를 채운 뒤 확정하면 Solana에 발행됩니다. 배니티 주소와 업데이트·프리즈·민트 권한 포기도 생성 시 선택할 수 있습니다.

본 편은 표준 SPL입니다. 전송 수수료 토큰은 [Solana SPL Token-2022 수수료 토큰 생성](token-2022-creation.md)을 참고하세요.

## 영상 튜토리얼

{% embed url="https://youtu.be/mn9crkzC3vs?si=t8B6hd5b8YZ32Qix" %}

## 준비물

1. Solana 지갑(Phantom 권장).
2. 서비스 수수료 0.05 SOL(렌트·네트워크비 포함 시 그 이상. 제출 전 표시 우선).
3. VPN/가속기.
4. Logo와 토큰 메타데이터.
5. 모바일은 Phantom 또는 OKX. TP 불가.

## 단계

### 1. Phantom 연결

[https://sol.gtokentool.com/ko/Token/createToken](https://sol.gtokentool.com/ko/Token/createToken)을 열고 연결한 뒤 **Main**을 선택합니다.

<figure><img src="../../.gitbook/assets/ko-iMm1uAu3UcoApDpKoYMQ-image.png" alt=""><figcaption><p>连接钱包</p></figcaption></figure>

### 2. 표준 토큰 모드와 정보 입력

「토큰 모드」에서 표준 토큰을 고르고 정보를 입력·Logo를 업로드합니다.

<figure><img src="../../.gitbook/assets/ko-5DNYOrQ4WeS0rOB3R564-image.png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>精度参数参考</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ko-4Z9FIOLWCNlt9zIeUNFC-image.png" alt=""><figcaption><p>添加联系方式</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ko-H79VcelDQTFvrxaJqp12-image.png" alt=""><figcaption><p>靓号合约生成</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ko-wlQE5qylrfyWto2mUyqe-image.png" alt=""><figcaption><p>高级设置</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ko-w7qYNPAZdfIdk8TaLHKk-image.png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

### 3. 확정하여 생성

확인 후 확정하고 지갑에서 승인합니다. 성공 시 컨트랙트 주소가 표시됩니다.

<figure><img src="../../.gitbook/assets/ko-G3uifoslL3ygBwC5Ycza-Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>区块链浏览器代币信息显示</p></figcaption></figure>

## 결과와 주의사항

* 성공 팝업과 Mint 주소가 보이면 완료입니다. Solscan에서 확인하세요.
* 권한 포기는 되돌릴 수 없습니다.

## GTokenTool 연결 <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스**: [GitHub 저장소](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독](https://www.youtube.com/@GTokenTool)

> **위험 고지 및 면책**
>
> GTokenTool은 사유를 불문하고 사전 통지 없이 본 고지를 변경·수정·취소할 권리를 보유합니다.
>
> 위 정보는 참고용입니다. GTokenTool은 본 플랫폼의 가상자산·제품·프로모션에 대해 추천하거나 보장하지 않습니다. 가상자산 가격은 크게 변동하며 거래에는 상당한 위험이 따릅니다. **신중히 투자하세요.**
