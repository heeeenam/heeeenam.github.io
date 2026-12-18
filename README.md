# 📖 *La Nausée* 속 *exister*와 *être* Word2Vec 분석 (중간발표)

- **작품 / 작가:** *La Nausée* / Jean-Paul Sartre
### 기획 의도
*La Nausée*에는 *être*(존재하다·이다)와 *exister*(현존하다·실존하다)라는 두 개념이 나타나며, 이는 사르트르 실존주의와 직결된다. 본문에서 두 동사가 각각 어떤 어휘와 함께 쓰이는지 분석하고, 이를 바탕으로 내포된 의미를 규명한다.
![슬라이드 2](./슬라이드%20이미지/a2.png)
- **목적:** 원문 추출·전처리, Word2Vec 연관어 및 PCA 시각화, 4단계 한계 분석·선별 문장(10·57·60·76번) 독해 및 중간발표 피드백용 수정 과제 정리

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

![슬라이드 7](./슬라이드%20이미지/7.png)

![슬라이드 8](./슬라이드%20이미지/8.png)

![슬라이드 9](./슬라이드%20이미지/9.png)

![슬라이드 10](./슬라이드%20이미지/10.png)

