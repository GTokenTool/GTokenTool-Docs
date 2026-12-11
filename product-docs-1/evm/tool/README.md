---
description: 컨트랙트 배니티 주소, 토큰 스냅샷, 이미지 업로드, 소유권, 컨트랙트 호출, 인스크립션, 유동성 복구 등 온체인 도구.
---

# 도구

토큰을 발행하지 않아도 쓸 수 있는 온체인 도구입니다. 컨트랙트 배니티 주소, 토큰 스냅샷, 이미지 일괄 업로드, 임의 컨트랙트 읽기·쓰기, 문자열을 거래 calldata에 쓰기, 컨트랙트 소유권 이전·포기, V2 풀의 준비금을 목표값으로 조정하기 등입니다. 대부분의 작업은 EVM 지갑 하나와 Gas만 있으면 됩니다.

각 튜토리얼은 '준비 사항 → 진행 단계 → 결과와 주의사항 → 자주 묻는 질문' 순서로 작성되었습니다. 쓰기가 포함된 도구는 서명 전에 먼저 시뮬레이션을 실행해 파라미터가 잘못되면 서명 전에 막아 Gas 낭비를 방지합니다.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-key">:key:</i></h3></td><td><strong>소유권 도구: 컨트랙트 소유권 이전 / 포기</strong></td><td>owner()를 읽고 새 주소로 이전하거나 영구 포기</td><td><a href="ownership.md">ownership.md</a></td></tr><tr><td><h3><i class="fa-square-terminal">:square-terminal:</i></h3></td><td><strong>컨트랙트 호출 도구: ABI를 붙여 임의 컨트랙트 읽기·쓰기</strong></td><td>ABI로 메서드를 나열하고 N번 반복 호출 가능</td><td><a href="call.md">call.md</a></td></tr><tr><td><h3><i class="fa-pen-nib">:pen-nib:</i></h3></td><td><strong>EVM 인스크립션 새기기</strong></td><td>텍스트나 16진수를 calldata에 기록, 다중 지갑 일괄 지원</td><td><a href="inscriber.md">inscriber.md</a></td></tr><tr><td><h3><i class="fa-fill-drip">:fill-drip:</i></h3></td><td><strong>유동성 복구</strong></td><td>목표 준비금을 입력하면 컨트랙트가 차액만 보충하고 LP 발행</td><td><a href="repair-liquidity.md">repair-liquidity.md</a></td></tr><tr><td><h3><i class="fa-cube">:cube:</i></h3></td><td><strong>컨트랙트 배니티 주소 도구</strong></td><td>CREATE2 salt를 스캔해 주소에 8888 같은 표시 부여</td><td><a href="../../kuai-jie-gong-ju/vanity-address-generator.md">../../kuai-jie-gong-ju/vanity-address-generator.md</a></td></tr><tr><td><h3><i class="fa-camera-viewfinder">:camera-viewfinder:</i></h3></td><td><strong>토큰 스냅샷</strong></td><td>보유 주소와 잔액을 내보내기, 필터 후 내보내기 가능</td><td><a href="../../kuai-jie-gong-ju/token-snapshot.md">../../kuai-jie-gong-ju/token-snapshot.md</a></td></tr><tr><td><h3><i class="fa-camera-viewfinder">:camera-viewfinder:</i></h3></td><td><strong>이미지 일괄 업로드</strong></td><td>이미지를 올려 링크를 받아 컨트랙트에 바로 기록</td><td><a href="../../kuai-jie-gong-ju/upload-images.md">../../kuai-jie-gong-ju/upload-images.md</a></td></tr></tbody></table>
