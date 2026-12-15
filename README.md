# 🛡️ ShieldChat
**AI 기반 사내 메신저 민감정보 유출 방지 시스템 — 최종 시연 앱**

사내 메신저로 전송되는 메시지와 첨부 파일을 전송 직전에 검사해 계좌번호, 주민등록번호, API 키, 비밀번호 같은 민감정보를 찾아내고, 위험도에 따라 허용·경고·마스킹·차단을 결정하는 Hybrid DLP(Data Loss Prevention) 프로젝트입니다.

이 저장소는 최종 발표 시연에 사용한 Streamlit 메신저 앱과 학습된 모델을 정리한 것입니다. 팀 협업 기록, 데이터 전처리, 탐지 엔진 모듈, 규칙 필터 코드는 팀 저장소 [ShieldChat](https://github.com/MinHyeok39/ShieldChat)에 있습니다.

| 항목 | 내용 |
|---|---|
| 과정 | SK쉴더스 루키즈 모듈 프로젝트 1 |
| 기간 | 2026.07.13 – 2026.07.20 (최종 발표 7/20) |
| 팀 | 2조 · 8명 |
| 담당 | ML/DL/LLM 파트 — 1차 탐지 규칙 필터(Rule Filter) 설계·개선, 최종 시연 코드 정리 |

<br>

## 메시지 처리 흐름

```mermaid
flowchart LR
    I[메시지 입력<br/>또는 텍스트<br/>파일 첨부] --> M[ML 1차 탐지<br/>Kiwi 토큰<br/>단위 분류]
    M -->|민감 토큰 없음| S[전송]
    M -->|마스킹 후보| L[LLM 2차 검토<br/>오탐 제거<br/>핀셋 마스킹]
    L -->|문제 없음| S
    L -->|민감정보 확인| C{사용자 선택}
    C --> C1[마스킹하여 전송]
    C --> C2[원본 전송<br/>감사 로그 기록]
    C --> C3[취소]
```

1. 메시지나 첨부 파일의 텍스트를 Kiwi로 형태소 분석하고, 토큰마다 민감정보 라벨을 예측합니다.
2. 마스킹 후보가 있으면 원문과 ML 탐지 결과를 함께 LLM에 넘깁니다. LLM은 ML이 잘못 잡은 일반 단어를 걸러내고, 실제 민감값만 정확한 위치에 마스킹합니다.
3. 민감정보가 남으면 원본과 마스킹본을 함께 보여 주고 전송 방식을 사용자가 고르게 합니다. 원본을 그대로 보내면 감사 로그에 남깁니다.

<br>

## 주요 기능

| 기능 | 내용 |
|---|---|
| 로그인·세션 | 사용자 ID로 입장하고 세션 단위로 채팅 상태를 관리 |
| 실시간 채팅 | 2초 간격 자동 새로고침으로 여러 사용자가 같은 채팅방 사용 (ngrok으로 외부 접속 시연) |
| 파일 첨부 검사 | 첨부한 텍스트 파일 내용을 메시지와 같은 경로로 검사하고, 마스킹본은 `masked_` 파일로 전송 |
| ML 1차 탐지 | Kiwi 토큰 feature → `DictVectorizer` → OneVsRest(SGD)와 TruncatedSVD + MLP 앙상블 중 높은 확률 채택 |
| LLM 2차 검토 | OpenAI GPT-4o가 ML 결과를 검토해 오탐을 제거하고, 마스킹 대상 문자열(`exact_target`)만 원문 글자 수를 유지한 채 가림 |
| 감사 로그 | 경고를 무시하고 원본을 전송하면 사용자, 시각, 탐지 사유를 기록 |
| 사용 평가 | 채팅 종료 후 사용자 평가를 기록해 오탐·미탐 개선 자료로 사용 |

<br>

## 결과

팀 최종 평가 기준(카테고리별 개별 threshold 적용, 이진 분류)입니다. 라벨별 상세 결과는 [팀 저장소](https://github.com/MinHyeok39/ShieldChat#결과)에 있습니다.

| Accuracy | Precision | Recall | F1-score | 정상 메시지 통과율 |
|:---:|:---:|:---:|:---:|:---:|
| 95.20% | 71.02% | 84.42% | 77.14% | 96.35% |

<br>

## 파일 구성

```text
ShieldChat_SC/
├── app10.1.py                    # Streamlit 메신저 앱 (로그인, 채팅, 파일 첨부, 경고·선택, 평가)
├── build_token_features.py       # Kiwi 토큰화 → feature → 모델 판정 → 마스킹
├── censor_runtime_interface.py   # 모델 로드·추론 인터페이스, 첨부 파일 텍스트 추출
├── censor_ensemble_model.py      # ML(SGD) + DL(SVD·MLP) 앙상블 정의 (모델 로드에 필요)
├── censor_adapter.py             # 앱과 LLM 검토 모듈 연결
├── llm_censor_3.py               # LLM 2차 검토·핀셋 마스킹 (gpt-4o)
├── llm_masking_extension.py      # LLM 프롬프트용 라벨 정의
├── label_mapping.py              # 세부 라벨 → ShieldChat 대표 라벨 매핑
├── config_1.py                   # 환경 변수 로드
├── build_llm_payload.py          # (앱에서 쓰지 않음) LLM 검토 요청 구성 참고 코드
├── llm_review_masker.py          # (앱에서 쓰지 않음) 이전 버전 참고 코드
├── pii_masker.py                 # (앱에서 쓰지 않음) 형식 기반 span 탐지·마스킹 참고 코드
├── streamlit_integration_example.py  # 앱 연동 예시
├── test_llm_logic.py             # LLM 검토 로직 점검 스크립트
├── final_censor_model_kiwi.joblib  # 학습된 앙상블 모델
├── dict_vectorizer_kiwi.pkl      # 학습된 DictVectorizer
└── requirements.txt
```

<br>

## 실행 방법

```bash
pip install -r requirements.txt
```

프로젝트 폴더에 `.env` 파일을 만들고 OpenAI API 키를 넣습니다. 이 파일은 저장소에 올리지 않습니다.

```dotenv
OPENAI_API_KEY=
```

```bash
streamlit run app10.1.py
```

저장된 모델은 scikit-learn 1.9.0으로 학습했기 때문에 같은 버전을 사용합니다.

<br>

## 한계와 개선 방향

- 감사 로그에 원본 메시지가 평문으로 남습니다. 실제 운영에서는 마스킹된 값이나 해시만 기록해야 합니다.
- 로그인은 시연용 공용 비밀번호 방식입니다.
- LLM 검토 모듈은 규칙 필터 결과를 확정 근거로 받을 수 있게 만들었지만, 이 시연 앱에서는 규칙 필터를 연결하지 않았습니다(`regex_findings=[]`). 팀 저장소의 규칙 필터를 1단계로 연결하면 형태가 분명한 값은 LLM 호출 없이 확정할 수 있습니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 | Python |
| NLP·ML | Kiwi(kiwipiepy), scikit-learn (OneVsRest + SGDClassifier, TruncatedSVD + MLPClassifier, DictVectorizer) |
| LLM | OpenAI API (GPT-4o) |
| UI | Streamlit, streamlit-autorefresh |

<br>

## 팀 구성

| 파트 | 역할 | 담당 |
|---|---|---|
| Frontend | Streamlit 메신저 UI, 로그인·알림·피드백 화면 | 김\*\*, 안\*\* |
| Data | 데이터 수집·라벨 정리·전처리, Feature Engineering | 김\*\*, 김\*\* |
| ML/DL/LLM | Rule Filter, Token Classifier, LLM Context Review, Policy Engine | 신\*\*, **김민혁**, 송\*\*, 정\*\* |
