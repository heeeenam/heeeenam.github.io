# 📖 *La Nausée* 속 *exister*와 *être* Word2Vec 분석 (중간발표)

- **작품 / 작가:** *La Nausée* / Jean-Paul Sartre
### 분석 개요 및 목표
*La Nausée*에는 *être*(존재하다·이다)와 *exister*(현존하다·실존하다)라는 두 개념이 나타나며, 이는 사르트르 실존주의와 직결된다. 본문에서 두 동사가 각각 어떤 어휘와 함께 쓰이는지 분석하고, 이를 바탕으로 내포된 의미를 규명한다.
![슬라이드 2](./슬라이드%20이미지/a2.png)
- **목적:** 원문 추출·전처리, Word2Vec 연관어 및 PCA 시각화, 4단계 한계 분석·선별 문장(10·57·60·76번) 독해 및 수정 과제 정리

## 폴더 구성
| 경로 | 설명 |
| :--- | :--- |
| `notebooks/` | Colab 분석 노트북 |
| `data/` | 구조화 CSV, 상위 15개 연관어 CSV/XLSX, 키워드 추출 문장 |
| `outputs/` | 한국어 매핑 표 이미지 및 PCA 군집 시각화 |
| `docs/` | 중간보고서 및 발표 슬라이드 |

## 진행 단계 요약
1. **원문 추출 및 전처리:** `spaCy` 표제어 추출 및 조동사(`AUX`) `être` 제외 (*exister* 120회, *être* 207회)
2. **Word2Vec 표 및 그래프:** Skip-gram 학습 후 상위 15개 연관어 표와 2차원 PCA 시각화 생성
3. **연관어 의미 분석:** *exister*(전개·흔들림·고통)와 *être*(확증·이유 묻기·정식화)의 결 비교
4. **한계 및 추가 독해:** 전처리 잔재·PCA 라벨 겹침 점검, 10·57·60·76번 문장 직접 해석, 수정 방향 도출

## 결과 요약 주요 시각화
| *exister* 연관어 표 | 
| :---: |
| <img width="2501" height="1583" alt="table_exister_ko 번역포함 표" src="https://github.com/user-attachments/assets/9a06347a-3c31-4693-a810-d3cc7b14c719" /> |

| *être* 연관어 표 |
| :---: |
| <img width="2501" height="1584" alt="table_etre_ko 번역포함 표" src="https://github.com/user-attachments/assets/dfeb345b-fd49-4208-9519-fa30976933d4" /> |

| *exister* PCA |
| :---: |
| <img width="2929" height="2217" alt="pca_exister 그래프" src="https://github.com/user-attachments/assets/3660dbfa-7497-45c0-ab60-7fc4aad09b38" /> |

| *être* PCA |
| :---: |
| <img width="2914" height="2217" alt="pca_etre 그래프" src="https://github.com/user-attachments/assets/743c8521-9fac-47e6-8142-0dae5dde0d2a" /> |

## 진행과정
![슬라이드 3](./슬라이드%20이미지/3.png)

![슬라이드 4](./슬라이드%20이미지/4.png)

![슬라이드 5](./슬라이드%20이미지/5.png)

![슬라이드 6](./슬라이드%20이미지/6.png)
---
###결과를 통한 의미분석
![슬라이드 7](./슬라이드%20이미지/7.png)
  <h3>의미 차이 분석 (심화)</h3>
  <p>
    <em>La Nausée</em>에서 <em>exister</em>(현존하다·실존하다)와 <em>être</em>(존재하다·이다)는 모두 존재를 다루지만,
    실제로 함께 쓰이는 어휘의 결을 따라보면 서로 다른 층위의 의미를 드러낸다. <em>exister</em>는 주체가 미리 정해진 본질이나
    안정된 틀 안에 안착한 상태라기보다, 특정 시점(<em>jusque-là</em>, 그때까지)을 경계로 사건과 감각이 펼쳐지고(<em>dérouler</em>)
    이어지는(<em>continuer</em>) 시간적 과정과 맞물려 나타난다. 여기에 흔들림(<em>ballotter</em>), 고통스러움(<em>douloureux</em>),
    피로(<em>fatiguer</em>), 법칙(<em>loi</em>) 같은 어휘가 함께 포착된다는 점은, 기존의 질서나 통제감이 흔들릴 때 화자가 몸과 감각으로
    부딪히는 날것의 실존적 긴장을 보여준다.
  </p>
  <p>
    반면 조동사를 제외한 <em>être</em>는 사건의 전개나 감각적 마찰보다 진위 확인, 이유 탐색, 정체성·개념 규정의 문맥과 더 강하게
    겹친다. <em>vraiment</em>(정말로·실제로), <em>évidence</em>(명백함·자명함), <em>pourquoi</em>(왜)가 상위권에 놓인다는 것은 어떤 상태나
    사실을 참·명백한 것으로 확증하거나 그 근거를 묻는 태도를 반영하며, <em>métier</em>(직업·생업), <em>liberté</em>(자유),
    <em>sympathie</em>(공감·동감), <em>formuler</em>(표현하다·정식화하다)는 존재를 사회적 역할이나 언어적·철학적 틀로 세우려는 시도를
    드러낸다. 결국 두 동사의 차이는 '시간 속에서 흔들리며 감각되는 현존'과 '규정·근거·정식화를 요청하는 존재' 사이의 간극으로
    요약할 수 있으며, 다만 단일 소설 말뭉치 기반의 통계적 공출현 결과인 만큼 전처리 잔재나 서사 배경 어휘가 섞일 수 있다는
    한계도 함께 고려해야 한다.
  </p>
</section>
---

![슬라이드 8](./슬라이드%20이미지/8.png)

![슬라이드 9](./슬라이드%20이미지/9.png)

![슬라이드 10](./슬라이드%20이미지/10.png)

