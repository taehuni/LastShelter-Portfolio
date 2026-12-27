<div align="center">

<img src="assets/last-shelter-intro.png" width="100%" alt="Last Shelter 실제 게임 인트로 · 백신이 완성되기까지 14일을 버텨라">

**낮에 지은 방어벽이 밤에 무너졌다. 다음 도전에서는 그 자원으로 포탑을 지을 수 있을까?**

Unity 6 · C# · 3인칭 생존 디펜스 · 팀 프로젝트

[민태훈](https://github.com/taehuni)　|　자원과 생존자 관리 · 시설 운영 · 저장과 재도전

</div>

## 14일 동안 쉘터를 지키는 게임

낮에는 마을을 탐사해 자원을 모으고 생존자를 구출합니다. 기지로 돌아오면 한정된 재료를 방어 시설과 연구에 나눠 씁니다. 밤에는 직접 무기를 들고 코어를 지킵니다. 7일차 중간 보스를 넘기고 14일차 마지막 공격을 막아 백신을 완성하는 것이 목표입니다.

<table>
  <tr>
    <td width="50%" align="center"><a href="assets/gameplay/gathering.png"><img src="assets/gameplay/gathering.png" width="100%" alt="상점에서 식량을 채집하는 플레이어"></a><br><b>낮 채집</b></td>
    <td width="50%" align="center"><a href="assets/gameplay/building.png"><img src="assets/gameplay/building.png" width="100%" alt="기지에 방어벽을 세울 위치를 미리 보는 화면"></a><br><b>건설</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/gameplay/night-defense.png"><img src="assets/gameplay/night-defense.png" width="100%" alt="포탑과 함께 몰려오는 적을 막는 야간 전투"></a><br><b>야간 방어</b></td>
    <td width="50%" align="center"><a href="assets/gameplay/boss.png"><img src="assets/gameplay/boss.png" width="100%" alt="쉘터 입구에 나타난 최종 보스"></a><br><b>보스전</b></td>
  </tr>
</table>

<sub>Unity 플레이 모드에서 촬영한 화면입니다. 보스전은 발표용으로 전투 상황을 구성해 촬영했습니다. 각 이미지를 누르면 원본을 볼 수 있습니다.</sub>

## 이어하기와 재도전은 어디서 시작해야 할까?

플레이어가 아침에 모은 금속을 전부 방어벽에 쓰고 게임을 저장했다고 가정해 봅시다. 잠깐 쉬고 돌아온 사람은 방어벽이 그대로 있기를 기대합니다. 반면 그날 밤에 패배한 사람은 금속을 쓰기 전부터 다른 전략을 시도하고 싶을 수 있습니다.

저는 **이어하기는 저장한 순간으로, 재도전은 그날 아침으로** 돌아가도록 만들었습니다.

```mermaid
flowchart LR
    A["아침 · 하루 시작"] --> B["낮 · 방어벽 건설"]
    B --> C["수동 저장"]
    C --> D["밤 · 방어 실패"]
    D -->|재도전| A
    C -->|이어하기| E["방어벽이 있는 상태로 복귀"]
    A -. 다른 선택 .-> F["포탑 건설"]
```

수동 저장할 때 현재 진행 상황과 그날 아침의 상태를 함께 보관했습니다. 덕분에 게임을 껐다가 이어서 플레이한 뒤 패배하더라도 그날의 자원 배분을 다시 결정할 수 있습니다.

## 제가 맡은 다른 작업

| 작업 | 플레이 중 해결한 문제 |
| --- | --- |
| 자원과 생존자 관리 | 채집 지역과 기지를 오갈 때 같은 자원이나 구조한 생존자가 중복되지 않도록 처리했습니다. |
| 생존자 역할 | 채집가는 자원 획득량에, 연구원은 연구 시간에 영향을 주고 정비공은 밤에 손상된 시설을 수리하도록 연결했습니다. |
| 시설과 연구 | 의료소와 탄약고, 방어벽 보강 연구를 구현하고 저장한 시설의 상태를 복원하도록 했습니다. |

전투, 적 AI, 건설, 타워와 UI는 팀원들과 나눠 개발했습니다.

---

이 저장소에는 개인 개발 경험을 정리했습니다. 외부 구매 에셋이 포함된 Unity 프로젝트와 소스 코드는 비공개로 관리합니다.
