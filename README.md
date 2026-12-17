# game-asset-rag

아이템 아이콘을 비전 LLM으로 자동 라벨링해 아이템 문서를 보강하고, 검색으로 찾은 문서만 근거로 답하는 게임 NPC 프로토타입입니다. Python 서버와 Unity 6 클라이언트로 되어 있습니다.

석사 때 이미지 정보를 텍스트로 바꿔 검색에 쓰는 연구를 했는데, 당시에는 정답셋으로 효과를 재지 못했습니다. 그 부분을 지금 도구로 다시 해 본 개인 프로젝트입니다. 구현은 Claude Code로 했습니다.

![NPC 데모](docs/images/npc-demo.gif)

데모에서는 능력치로 찾는 질문, 아이콘 생김새로 찾는 질문, 데이터에 답이 없는 질문을 차례로 묻습니다. "뱀이 감겨 있는 지팡이"는 아이템 설명에 뱀이라는 말이 없어서 자동 라벨이 있어야 찾을 수 있고, 답이 없는 질문에는 지어내지 않고 기록에 없다고 답합니다. API 키는 로컬 서버에만 두고 Unity 클라이언트에는 넣지 않았습니다.

## 구성

1. 아이콘 이미지만 보고 비전 LLM이 분류, 형태, 용도를 JSON 라벨로 생성
2. 아이템 설명과 라벨을 합쳐 임베딩 인덱스 생성
3. Unity NPC 대화창에서 질문하면 로컬 서버가 상위 문서를 찾아, 그 문서만 인용해 답하고 근거 아이템 아이콘을 함께 보여 줌

## 해 보고 알게 된 것

질문 50개와 정답 아이템을 정해 두고, 설명만 쓴 검색과 라벨을 더한 검색을 비교했습니다.

- 라벨을 더하면 생김새를 묻는 질문은 잘 찾게 됐지만, 능력치나 퀘스트를 묻는 질문에는 차이가 없었습니다. 전체 평균만 보면 효과가 커 보입니다.
- 정확도가 낮은 모델로 만든 라벨은 오히려 원래 잘 찾던 질문까지 망쳤습니다. 틀린 라벨은 없는 것보다 나빴습니다.
- 라벨이 아이콘을 잘못 읽은 경우에는 검색이 맞는 문서를 찾아와도 답이 틀렸습니다. 검색 점수만으로는 보이지 않아서 답변까지 확인해야 했습니다.

질문 수가 적어서 이 데이터에서 나온 결과일 뿐 일반화할 수는 없습니다. 자세한 표는 [`results/`](results/)에 있습니다.

## 실행

```bash
pip install -r requirements.txt
python src/server.py        # http://127.0.0.1:8765
```

서버를 띄운 뒤 Unity 6로 `unity/`를 열고 `Assets/Scenes/NpcDemo`를 실행합니다. 평가 스크립트는 `src/` 아래에 있습니다.

## 데이터와 라이선스

- 코드, 문서, 아이템과 퀘스트 텍스트는 [MIT](LICENSE)입니다. 게임 데이터는 이 저장소를 위해 만든 가상 데이터입니다.
- 아이콘 150개와 NPC 초상은 [game-icons.net](https://game-icons.net)의 아이콘으로 **CC BY 3.0**입니다(MIT 아님). NPC 초상은 lorc의 `cowled`이고, 아이콘별 원작자는 `data/icon_map.csv`의 `icon_author` 열과 [`data/icons/ATTRIBUTION.md`](data/icons/ATTRIBUTION.md)에 있습니다.

---

A Unity NPC prototype that answers only from retrieved item documents, with item icons auto-labeled by a vision LLM. Personal project written with Claude Code. Code MIT, icons CC BY 3.0 from game-icons.net.
