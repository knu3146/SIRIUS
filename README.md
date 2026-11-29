<div align="center">

<!-- 팀 로고: docs/images/logo.png 위치에 로고 파일을 넣으면 표시됩니다 -->
<img src="docs/images/logo.png" alt="SIRIUS 팀 로고" width="180" />

# SIRIUS

### 수막종 위치 맞춤 경과관찰 도우미

MRI와 MRI 사이의 공백을 **위치 맞춤 자가 체크**와 **기록**으로 채우는 로컬 웹 프로젝트

![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EfficientNet--B0-EE4C2C?logo=pytorch&logoColor=white)
![Tests](https://img.shields.io/badge/JS%20tests-132%20passed-brightgreen)
![Status](https://img.shields.io/badge/status-학습·시연용-lightgrey)

</div>

> [!WARNING]
> 학습·시연용 프로젝트입니다. 임상 검증된 검사나 진단 도구가 아니며, 분석 결과는 의료 진단이 아닙니다. 갑작스러운 마비·말 어눌함·극심한 두통·급격한 시력 변화가 있으면 웹 서비스 확인을 기다리지 말고 119 또는 응급진료를 이용하세요.

<br />

## 🖥️ 웹 화면

<!-- 웹 화면 캡처를 docs/images/ 폴더에 아래 파일명으로 넣으면 표시됩니다. 파일명은 자유롭게 바꿔도 됩니다. -->

| 로그인 | 위치·MRI 입력 | 자가 체크 | 진료 요약 |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/screen-login.png" width="200" /> | <img src="docs/images/screen-location.png" width="200" /> | <img src="docs/images/screen-check.png" width="200" /> | <img src="docs/images/screen-summary.png" width="200" /> |
| 이메일 없는 기기 전용 계정 | 판독지 기준 위치·크기·촬영일 | 양손 탭 · 4방향 시야 | 기준점 대비 변화 · 인쇄용 1페이지 |

<br />

## 1. 연구 배경

**수막종은 가장 흔한 원발성 뇌종양이지만, 상당수는 "바로 치료"가 아니라 "지켜보기"로 관리됩니다.**

- 미국 CBTRUS 보고서 기준 수막종은 **원발성 뇌·중추신경계 종양의 38.3%**로, 비악성 종양 중 가장 흔합니다.
- 국내 전국 등록 자료(2013년, 11,827명)에서도 **수막종이 37.3%로 1위**였습니다.
- MRI가 보편화되면서 증상 없이 **우연히 발견되는 수막종**이 늘고 있습니다. 중·노년 인구 대상 MRI 연구에서 우연 발견 빈도는 **약 2.5%**였습니다.
- 작고 증상 없는 수막종은 보통 **경과관찰(active surveillance)**을 합니다. 유럽신경종양학회(EANO)는 1등급·추정 수막종에 대해 **5년간 매년 MRI, 이후 간격을 두 배로** 늘리는 방식을 권고합니다.

```mermaid
pie showData
    title 원발성 뇌·중추신경계 종양 중 수막종 비율 (CBTRUS)
    "수막종" : 38.3
    "기타 원발성 종양" : 61.7
```

**문제는 MRI와 MRI 사이의 1년입니다.**

환자는 1년에 한 번 MRI를 찍고 나머지 기간은 스스로 몸의 변화를 살펴야 합니다. 그런데 수막종의 증상은 **종양 위치에 따라 다릅니다** — 시신경 근처라면 시야, 운동 영역 근처라면 손 움직임, 후각구 근처라면 후각이 먼저 영향을 받을 수 있습니다. 일반적인 증상 체크리스트로는 "내 종양 위치에서 무엇을 봐야 하는지" 알기 어렵고, 기록이 남지 않으니 진료실에서 변화를 설명하기도 어렵습니다.

<br />

## 2. 연구 목적

SIRIUS는 **경과관찰 중인 수막종 환자가 MRI 사이의 기간을 기록으로 채울 수 있도록** 돕는 것을 목표로 합니다.

| # | 목적 | SIRIUS에서의 구현 |
|:-:|---|---|
| 1 | **위치 맞춤 자가 체크** | 판독지의 종양 위치(6개 + 모름)를 고르면 그 위치에 맞는 체크(손가락 탭·시야·후각·청력 등)를 안내 |
| 2 | **개인 기준점 비교** | 정상/이상 판정이 아니라 *나의 첫 기록* 대비 변화를 수치·그래프로 표시 |
| 3 | **MRI 추이와 함께 보기** | 사용자가 입력한 MRI 크기(mm)·촬영일과 자가 체크 기록을 같은 타임라인에 표시 |
| 4 | **진료 준비** | 기록을 A4 1페이지 진료 요약과 의사에게 물어볼 질문으로 정리 |
| 5 | **개인정보 보호** | 이메일 없이 기기 전용 계정, 기록은 브라우저에 AES-GCM 암호화 보관, 영상은 로컬에서만 처리 |

> SIRIUS는 진단하거나 치료를 결정하지 않습니다. 위치·크기는 AI가 추정하지 않고 판독지를 보고 사용자가 입력합니다.

<br />

## 3. 근거

### 3-1. 지켜보는 수막종이 대부분이다 → 장기 자가 관찰 도구가 필요

- 우연히 발견된 수막종을 추적한 전향적 연구에서 **86%가 처음 4년간 치료 없이 관찰**되었고, 대부분은 성장 폭이 20% 이내였으며 증상이 생긴 경우는 매우 적었습니다.
- 다른 전향적 장기 추적 연구는 적극적 모니터링을 안전한 1차 관리로 보았고, 성장이 느린 종양에서는 **40% 이상이 치료를 피할 수 있었다**고 보고했습니다.
- 다만 개인별 성장 속도는 예측하기 어려워 **연속적인 영상 추적이 필요**합니다. → 관찰 기간이 길기 때문에 그 사이를 꾸준히 기록할 도구가 의미를 가집니다.

### 3-2. 증상은 위치에 따라 다르다 → "위치 맞춤" 체크가 필요

- 미국 국립암연구소(NCI)는 수막종 증상이 **종양 위치에 따라 달라지며**, 시력 변화·청력/후각 저하·발작·두통 등이 나타날 수 있다고 설명합니다.
- 예를 들어 **안장결절(tuberculum sellae) 수막종**은 전체 수막종의 5~10%이며, 62명 환자 분석에서 **첫 증상이 시력 저하인 경우가 87.1%**, 진찰상 **시야 장애가 64.5%**였습니다.
- 그래서 SIRIUS의 시야 체크는 종양 위치·치우친 쪽에 따라 검사 지도를 바꿉니다(기본 28점, 안장결절 34점 — 집중 구역 3쌍 추가).

### 3-3. 개인 기준점 비교 → 정상 범위가 아닌 "나의 변화"

- 집에서 하는 간단한 체크는 병원 검사의 정상 범위와 직접 비교할 수 없습니다. 대신 **같은 기기·같은 조건에서 자신의 첫 기록과 비교**하는 방식으로 설계했습니다.
- 같은 시야 지도(mapId)로 측정한 기록끼리만 기준선과 비교해, 측정 조건이 달라서 생기는 오차를 줄입니다.

<br />

## 4. 근거 자료 수치화

### 4-1. 역학·임상 수치 요약

| 구분 | 수치 | 출처 |
|---|---:|---|
| 원발성 뇌·CNS 종양 중 수막종 비율 (미국) | **38.3%** | CBTRUS 2013–2017 |
| 원발성 뇌·CNS 종양 중 수막종 비율 (한국) | **37.3%** | 국내 전국 등록 자료 2013 (11,827명) |
| 중·노년 MRI에서 우연 발견 수막종 빈도 | **2.5%** | 인구 기반 신경영상 연구 |
| 우연 발견 수막종 중 4년간 치료 없이 관찰 | **86%** | Acta Neurochirurgica 2021 |
| 적극적 모니터링으로 치료를 피한 비율 | **> 40%** | Neuro-Oncology Practice 2022 |
| 권고 MRI 추적 간격 (1등급·추정) | **매년 × 5년 → 이후 2배** | EANO 가이드라인 2021 |
| 안장결절 수막종의 전체 수막종 중 비율 | **5–10%** | 다수 수술 연구 |
| 안장결절 수막종의 첫 증상이 시력 저하 | **87.1%** | Surgical Neurology 2006 (62명) |
| 안장결절 수막종 진찰상 시야 장애 | **64.5%** | Surgical Neurology 2006 (62명) |

### 4-2. SIRIUS 구현·검증 수치

| 항목 | 수치 |
|---|---:|
| 선택 가능한 종양 위치 | **6개 + 모름** |
| 손가락 탭 체크 | **양손 각 10초** |
| 간단 시야 체크 | **한 눈씩 4방향** |
| 정밀 시야 지도 (기본 / 안장결절) | **28점 / 34점** (눈마다) |
| 진료 요약 출력 | **A4 1페이지** |
| JavaScript 회귀 테스트 | **132개 통과** |
| 실제 브라우저 검증 화면 | **데스크톱 + 390px 모바일** |

### 4-3. 영상 보기(참고용 유형 분류) 모델 수치

같은 5개 그룹 분할(유사 이미지 그룹 단위)에서 비교한 평균 macro-F1입니다.

| 모델 | 평균 macro-F1 | 상태 |
|---|---:|---|
| HOG + SVM | 0.9166 | 전통적 머신러닝 기준선 |
| MobileNet V3 Small (고정 특징) | 0.9210 | 비교 후보 |
| MobileNet V3 Small (미세조정) | 0.9299 | 비교 후보 |
| **EfficientNet-B0 (고정 특징) + 로지스틱 회귀** | **0.9307** | **현재 기본 모델** |
| SiriusNet 자체 CNN | 0.9326 | 내부 비교용, 미적용 |

- 현재 모델은 중복 점검한 내부 탐색용 테스트 **1,376장에서 정확도 97.60%**를 기록했습니다. 이전 실험에서도 확인한 자료이므로 **독립 평가나 임상 성능을 뜻하지 않습니다.**
- Figshare 원본 **3,064장 · 233개 환자 그룹**을 감사해 공식 5분할 간 환자 중복 0건을 확인했습니다(정상 클래스가 없어 4유형 독립 평가는 아님).
- 차이가 작은 CNN 후보 사이의 통계적 우위는 단정하지 않습니다. 자세한 내용은 [모델 선택 기록](reports/model-selection.json)과 [학습 작업 기록](TRAINING_PROGRESS.md)을 참고하세요.

#### 내부 검증 그래프

> 이미지 경로 · `docs/images/internal-validation.png`

<!-- 파일을 추가한 뒤 아래 이미지 줄의 주석을 해제하면 그래프가 표시됩니다.
![내부 검증 그래프](docs/images/internal-validation.png)
-->

#### 외부 검증 그래프

> 이미지 경로 · `docs/images/external-validation.png`

<!-- 파일을 추가한 뒤 아래 이미지 줄의 주석을 해제하면 그래프가 표시됩니다.
![외부 검증 그래프](docs/images/external-validation.png)
-->

### 참고 문헌

1. Ostrom QT et al. *CBTRUS Statistical Report: Primary Brain and Other CNS Tumors Diagnosed in the United States in 2013–2017.* Neuro-Oncology, 2020. [PMC7596247](https://pmc.ncbi.nlm.nih.gov/articles/PMC7596247)
2. *An Updated Nationwide Epidemiology of Primary Brain Tumors in Republic of Korea, 2013.* Brain Tumor Research and Treatment, 2017. [KoreaMed](https://synapse.koreamed.org/articles/1059712)
3. *Incidental meningioma natural history, growth rate and growth curve (volumetry).* Neurologia medico-chirurgica, 2020. [PMC7073704](https://pmc.ncbi.nlm.nih.gov/articles/PMC7073704)
4. *Incidental asymptomatic meningioma volumetric growth cohort.* Acta Neurochirurgica 163(6):1665–1675, 2021. [doi:10.1007/s00701-021-04815-1](https://doi.org/10.1007/s00701-021-04815-1)
5. *Growth dynamics of incidental meningiomas: A prospective long-term follow-up study.* Neuro-Oncology Practice, 2022.
6. Goldbrunner R et al. *EANO guideline on the diagnosis and management of meningiomas.* Neuro-Oncology 23(11):1821–1834, 2021. [PMC8563316](https://pmc.ncbi.nlm.nih.gov/articles/PMC8563316)
7. *Tuberculum sellae meningioma: clinical presentation and long-term functional outcome (62 patients).* Surgical Neurology 66(1):37–45, 2006. [doi:10.1016/j.surneu.2005.11.059](https://doi.org/10.1016/j.surneu.2005.11.059)
8. National Cancer Institute. [Meningioma](https://www.cancer.gov/rare-brain-spine-tumor/tumors/meningioma).
9. Cheng J. *Brain tumor dataset* (Figshare v8). [doi:10.6084/m9.figshare.1512427.v8](https://doi.org/10.6084/m9.figshare.1512427.v8)

---

# 🛠 실행 및 개발 안내

수막종 위치에 맞춰 자가 체크를 기록하고, MRI 크기·기준점과의 변화·진료 질문을 함께 살펴보는 로컬 웹 프로젝트입니다. 기존 MRI 뷰어와 참고용 유형 분류는 영상 보기에서 유지합니다.

## 빠른 시작

Node.js 20 이상을 설치한 뒤 실행합니다. 보안 수정이 지원되는 Nodemailer 10을 사용하기 위한 최소 버전입니다.

```sh
git clone https://github.com/KYU-SW/SIRIUS.git
cd SIRIUS
npm ci
npm start
```

브라우저에서 http://localhost:3000 을 엽니다. Windows에서는 `start.bat` 또는 `mri-reader.code-workspace`를 열고 F5로 실행할 수도 있습니다. 서버는 `127.0.0.1`에만 연결됩니다. 이메일 없이 이 기기 전용 아이디·비밀번호로 가입하고 로그인합니다. 기록은 브라우저에 암호화 보관되며 기기 간 자동 동기화는 하지 않습니다.

시작 화면은 `index.html`입니다. `mri-reader.html`은 이전 단일 파일 데모로 보존한 파일입니다. 현재 기능 수정은 `index.html`, `js/`, `css/`를 기준으로 진행하세요.

## 구성

| 경로 | 역할 |
|---|---|
| `index.html`, `css/style.css` | 현재 화면과 스타일 |
| `js/engine.js`, `js/viewer.js` | 분석 엔진, 이미지 처리와 뷰어 |
| `js/store.js`, `js/auth-*.js` | 브라우저 암호화 저장 및 인증 UI·어댑터 |
| `js/report.js`, `js/render.js`, `js/glossary.js` | 설명, 결과 표시와 용어 사전 |
| `js/config.js`, `js/state.js`, `js/shell.js`, `js/app.js` | 설정·상태·화면 전환·웹 화면 진입 |
| `server.js`, `api/` | 로컬 웹 서버, 메일 인증, 아이디 등록 API |
| `ml/` | EfficientNet 특징 기반 분석 서버, 비교 모델과 재학습 코드 |
| `train/` | 별도 Colab/TensorFlow 학습 노트북과 연결 예제 |
| `scripts/check.mjs`, `test/` | 문법·참조 경로 검사 및 서버 회귀 검증 |

`index.html` 하단 스크립트 순서는 의존 관계가 있으므로 유지하세요. [개발·업로드 안내](CONTRIBUTING.md)를 함께 참고하세요.

## 메일 인증 설정

기본 `auth:local`은 로그인 필수이며 이메일 수집·발송과 비밀키 환경 파일 자동 생성을 사용하지 않습니다. 메일 인증을 명시적으로 활성화한 경우에만 `.env.local`과 인증 암호화 키가 생성됩니다. 직접 준비하려면 `.env.example`을 `.env.local`로 복사하세요.

Gmail 사용 시 아래 항목을 채웁니다. `GMAIL_APP_PASSWORD`는 Google 계정의 앱 비밀번호입니다.

```dotenv
GMAIL_USER=your-address@gmail.com
GMAIL_APP_PASSWORD=your-app-password
```

다른 SMTP 서버를 쓰려면 `SMTP_HOST`, `SMTP_PORT`를 추가합니다. Resend를 사용하려면 Gmail 항목을 비우고 `RESEND_API_KEY`, `MAIL_FROM`을 설정합니다. 제공업체의 발송·도메인 정책을 확인하세요. `AUTH_SECRET`은 서버가 생성한 값을 유지합니다. `.env.local`은 Git에 올리지 않습니다.

## 선택: Python 분석 서버

기본 분석은 브라우저의 데모 휴리스틱입니다. 학습 모델이 준비되어 있으면 다음 흐름으로 분석합니다.

현재 로컬 기본 모델은 EfficientNet 고정 특징과 MRI 데이터로 학습한 분류 헤드를 사용합니다. 5개 그룹 분할의 평균 macro-F1을 기준으로 선택했습니다. 기존 모델과의 비교 및 평가 한계는 [학습 작업 기록](TRAINING_PROGRESS.md), [모델 선택 기록](reports/model-selection.json)에 있습니다.

```text
브라우저 → /api/analyze → Node.js → 127.0.0.1:5001 Python
```

Python 3.11 이상 환경에서:

```sh
python -m pip install -r ml/requirements.txt
python -m pip install torch==2.15.0 torchvision==0.29.2 --index-url https://download.pytorch.org/whl/cpu
python ml/infer_server.py
```

Windows에서는 `start-ml.bat`을 사용할 수 있습니다. 웹 서버와 분석 서버를 각각 실행하세요.

모델 가중치(`*.joblib`, `*.pth`)는 Git에서 제외되므로 clone만으로는 Python 분석이 켜지지 않습니다. 기존 로컬 모델을 사용하거나 다음 구조의 데이터로 후보를 학습하세요. `Training/Testing`과 `glioma/meningioma/pituitary/notumor` 폴더 이름도 지원합니다.

```text
dataset/
  train/{glioma_tumor,meningioma_tumor,pituitary_tumor,no_tumor}/*.jpg
  test/{glioma_tumor,meningioma_tumor,pituitary_tumor,no_tumor}/*.jpg
```

```sh
python ml/train_model.py "path/to/dataset" --output ml/experiments/my-run --source "데이터 출처"
```

후보 모델과 평가 보고서는 별도 실험 폴더에 생성되며 기본 모델을 자동으로 덮어쓰지 않습니다. 검토 후 `python ml/promote_model.py ml/experiments/my-run`으로 활성화하면 기존 모델을 백업합니다. 모델 종류에 따라 필요한 라이브러리 버전과 가중치 해시를 확인합니다. Python 서버에 연결할 수 없으면 웹 서비스는 데모 분석으로 돌아갑니다. [Colab 학습 안내](train/README.md)는 별도의 TensorFlow 연결 예제입니다.

## 검사

```sh
npm run check
npm test
```

첫 명령은 JavaScript 문법과 화면의 스크립트 경로를 확인합니다. 두 번째는 별도 임시 폴더에서 웹 서버를 실행해 화면·상태 API·비공개 경로 차단·잘못된 URL 처리를 검사합니다. 실제 메일 발송과 학습 모델 추론, 브라우저 화면 전체 동작은 별도 확인이 필요합니다.

## 데이터와 배포 범위

- MRI는 브라우저에서 처리하며 Python 분석을 켜면 같은 컴퓨터의 분석 서버에도 전달됩니다.
- 회차 기록은 브라우저에 암호화해 보관합니다. 계정·기록은 브라우저에 종속되며 복구 키 관리가 필요합니다.
- 메일 인증은 외부 메일 제공업체를 이용합니다. 브라우저 TTS의 외부 통신 여부는 사용 음성에 따라 다릅니다.
- `data/`의 등록 정보, 환경변수, 학습 데이터, 백업, 의존성 폴더는 업로드 대상에서 제외합니다.
- 현재는 로컬 실행을 기준으로 합니다. GitHub 업로드만으로 웹 서비스가 배포되지는 않습니다. 서버 배포 시 등록부 영속 저장소, 호출 제한, Python 프로세스 운영 및 이미지 전송 안내를 별도로 설계해야 합니다.

## 클로드로 수정한 뒤 반영하기

클로드가 이 저장소의 로컬 파일을 수정하면 그 변경을 Git으로 확인하고 커밋·푸시하세요. 파일을 저장하는 것만으로 GitHub가 자동 갱신되지는 않습니다.

```sh
git status
npm run check
npm test
git add -A
git diff --cached --stat
git commit -m "변경 내용을 설명"
git push origin main
```

다른 컴퓨터 또는 GitHub에서도 수정했다면 로컬 작업을 시작하기 전에 깨끗한 작업 폴더에서 `git pull --ff-only`로 동기화하세요. 충돌이 생기면 강제 푸시하지 말고 변경을 비교해 병합하세요.

## 재현 가능한 추가 학습

현재 서비스 모델을 덮어쓰지 않고 후보 모델을 별도 디렉터리에 학습할 수 있습니다.

```sh
python ml/audit_dataset.py datasets/brain-tumor-7023 --output datasets/audit-7023.json
python ml/train_candidates.py datasets/brain-tumor-7023 --output ml/experiments/new-run --source masoudnickparvar/brain-tumor-mri-dataset --audit datasets/audit-7023.json
```

감사 파일을 지정하면 pHash 거리 4 이하의 유사 이미지를 학습·테스트 사이에서 제외하고, 학습·검증도 유사 이미지 그룹 단위로 나눕니다. 모델은 검증 macro-F1로 선택합니다. 환자 식별자가 없는 공개 이미지이므로 환자 단위 독립성은 보장하지 못합니다. 같은 테스트를 여러 실험에서 다시 본 결과는 탐색 결과로 구분해야 합니다.

후보를 기존 모델과 분리해 실행하려면 PowerShell에서:

```powershell
$env:MODEL_DIR = 'C:\neuro\ml\experiments\new-run'
.\.venv\Scripts\python.exe ml/infer_server.py
```

`MODEL_DIR`에는 해당 실험의 모델 파일과 메타데이터가 함께 있어야 합니다. 기본 웹 서비스와 연결하려면 기존 분석 서버를 종료하고 후보 서버를 실행하세요. `start-ml.bat`은 프로젝트의 `.venv`가 있으면 우선 사용합니다.

`ml/train_transfer.py`는 MobileNet 또는 EfficientNet의 고정 특징으로 분류 헤드를 학습하고, `ml/train_finetune.py`는 MobileNet의 마지막 층도 미세조정합니다. 후보 선택에 사용하는 그룹 분할은 실험 보고서에 기록해 다른 모델에도 동일하게 적용합니다. 원본 영상·가상환경·가중치·전체 실험 산출물은 Git에 포함하지 않습니다.

## 추가 데이터 조사

Kaggle의 MRI 12K·PMRAM·Brain Cancer MRI와 BRISC 평가 자료를 내려받아 기존 개발 자료와의 중복을 조사했다. 후보별 구성과 실제 잔존 수는 [데이터 조사 보고서](reports/dataset-candidates.md)에 기록했다. MRI 12K는 네 유형 총 1,418장이 중복 감사 후 남았지만, 환자 단위 독립성이나 회전·크롭 증강 중복을 검증한 결과는 아니다. 이 후보 자료로 새 정확도를 계산하거나 모델을 추가 학습하지 않았다.

일반 후보 검사는 아래와 같이 재현한다. 경로와 원 게시물은 내려받은 자료에 맞게 지정한다.

```sh
python ml/audit_candidate.py --dataset datasets/new-candidate --references datasets/audit-7023.json datasets/audit-sartaj.json --source https://www.kaggle.com/datasets/OWNER/DATASET --output datasets/candidate-audit.json --summary reports/candidate-audit.json
```

후보 유사 이미지 그룹 전체가 기존 자료에 연결되는지도 확인한다. 이미지별 경로·해시가 들어간 전체 감사 파일과 원본 영상은 Git에 포함하지 않는다.

## 개인정보 보호 기본값

기본 실행은 이메일을 수집하지 않는 기기 전용 로그인이다. 계정별 비밀번호로 잠근 암호화 보관함에 사용자가 선택한 기록을 저장한다. 외부 메일 및 서버 계정 API는 기본 비활성화하고, 영상은 이 컴퓨터의 분석 서버에서만 처리한다. 영상에 찍힌 이름·환자번호는 자동으로 지워지지 않는다. 기존 계정의 보관 범위와 설정 변경 방법은 [개인정보 보호 동작](PRIVACY.md)을 확인한다. 변경 후에는 로컬 서버를 재시작하고 페이지를 새로고침한다.

## 자동 검사

GitHub의 [Code checks](https://github.com/KYU-SW/SIRIUS/actions) 워크플로는 push와 pull request에서 JavaScript 문법·회귀 테스트 및 Python 테스트를 실행합니다. 실제 MRI 데이터를 사용하지 않으며, 모델의 임상 성능을 검증하는 검사도 아닙니다.

Windows 실행 스크립트는 프로젝트 `.venv`를 우선 사용합니다. `start.bat`은 로컬에 준비된 `.runtime/node/node.exe`가 있으면 사용하고, 없으면 설치된 Node.js를 찾습니다. 이 로컬 실행 파일 역시 Git에서 제외합니다.

## 공유 산출물
- 실행 모델: `ml/backbone.pth`, `ml/classifier.joblib`. 파일 무결성은 [모델 해시 목록](reports/model-artifacts.json)을 참고하세요.
- 과거 RF 기준선과 Sirius ONNX 후보도 보존했습니다. 후보 ONNX는 현재 서버의 기본 모델이 아닙니다. [과거 후보 결과와 한계](ml/candidates/sirius_cnn_v1/README_KO.md)를 확인하세요.
- [3분 발표 Word](deliverables/NEURIA/NEURIA_3minute_presentation_20261030.docx), [PDF](deliverables/NEURIA/NEURIA_3minute_presentation_20261030.pdf): 2026-10-30 기준 스냅샷입니다.
- [원본 Figshare 환자 그룹 감사](reports/figshare-patient-audit.json): 3,064장·233개 환자 그룹, 공식 5분할 간 환자 중복 0건. 정상 클래스가 없고 기존 개발 데이터와 출처가 겹치므로 새로운 독립 4클래스 평가가 아닙니다.

원본 MAT 감사는 `pip install -r ml/requirements-data.txt` 후 `python ml/audit_patient_groups.py --source datasets/figshare-original --output datasets/figshare-original/patient-audit.json --summary reports/figshare-patient-audit.json`으로 실행합니다. 원본 파일과 Figshare API 메타데이터 `source.json`이 필요합니다. 환자 그룹별 상세 목록은 공개하지 않습니다.

원본 MRI, 이미지별 목록·예측 배열, 비밀 설정, 실행 환경, 중간 체크포인트와 문서 검수 이미지는 공개 저장소에서 제외합니다.

추가 Sirius 5분할 비교가 완료됐으며 평균 macro-F1은 0.93255입니다. [최종 집계](reports/sirius-grouped-cross-validation.json)를 공개합니다. 이는 내부 에폭 선택용 비교이며, 활성 EfficientNet 모델을 자동 교체하지 않았습니다.

## 위치 맞춤 자가 체크 사용 흐름

1. 이 브라우저에서 쓸 별칭 아이디와 비밀번호로 가입하고 복구 키를 안전하게 보관합니다. 이메일 인증이나 익명 진입은 없습니다.
2. 판독지에서 확인한 종양 위치를 목록에서 고르고 크기(mm), 촬영일, 다음 MRI 예정일을 입력합니다. 위치를 모르면 모름을 선택합니다. AI가 위치나 크기를 자동 판독하지 않습니다.
3. 위치에 맞춰 안내되는 손가락 탭·간단 시야·자가 기록을 수행합니다. 같은 기기와 조건에서 비교하세요. 직접 측정은 병원 검사를 대신하지 않습니다.
4. 기준점과의 수치 변화와 MRI 추이를 함께 보고 진료 요약을 인쇄합니다. 정상/이상이나 치료 결정을 자동 판정하지 않습니다.
5. 로그아웃하면 세션을 잠급니다. 다음 로그인 때 같은 브라우저에 남아 있는 암호화 기록을 복원합니다. 브라우저 데이터를 지우면 복구 키만으로 기록을 되살릴 수 없습니다.

시야 기록(정밀 시야검사)은 경과 관찰의 종양 위치·치우친 쪽으로 검사 지도를 정합니다(`js/vf-map.js`). 기본 `base-v1` 28점/14쌍, 안장결절 `sellar-mid-v1`·`sellar-left-v1`·`sellar-right-v1` 은 눈마다 34점(집중 구역 3쌍 추가), 예전 기록은 `legacy-30` 으로 읽습니다. 기록마다 mapId·점 목록을 저장하고 같은 지도 기록끼리만 기준선과 비교하며, 결과는 계정 암호화 보관함에 자동 저장됩니다. 화면 숫자는 ‘앱 점수’(0~30)로 표시합니다. 기존 `.sirius` 암호화 파일은 백업용으로 보존합니다. 파일 비밀번호와 계정 비밀번호는 다른 역할입니다. 카메라 자동 진단, 음성의 외부 전송, 새 환자 데이터 수집이나 자동 학습은 하지 않습니다.

복구 키가 없으면 비밀번호 재설정으로 기록을 복호화할 수 없습니다. 갑작스러운 마비·말 어눌함·얼굴 처짐·극심한 두통·급격한 시력 변화 등은 웹 자가 체크를 기다리지 말고 119 또는 응급진료를 이용하세요.

경과 관찰의 백업 화면에서 별도 비밀번호로 암호화한 `.sirius-followup` 파일을 내려받을 수 있습니다. 이 파일에는 경과관찰 기록이 들어가며 계정 자격증명이나 원본 영상은 포함하지 않습니다. 불러오기는 복호화한 미리보기를 확인하고 명시적으로 동의한 뒤 현재 경과관찰 기록 전체를 교체합니다. 다른 사람의 기록을 섞지 마세요. 기존 고급 시야 도구의 `.sirius` 파일과는 서로 다른 형식입니다.

여러 탭에서 같은 계정을 수정하면 최신 기록을 덮어쓰지 않도록 이전 탭을 잠급니다. 저장에는 Web Locks를 지원하는 브라우저가 필요합니다. 지원하지 않으면 저장을 거절하고 안내합니다. 시야 체크 도중 화면 폭이나 배율이 바뀌면 해당 측정을 기록하지 않고 다시 시작하도록 안내합니다.

## 👥 팀원 및 역할

| 팀원 | 역할 | 담당 |
|:---:|:---:|---|
| **권나윤** | `ENG` · `QA` | 개발 · 품질 검증 |
| **김우진** | `CM` · `PM` | 형상관리 · 프로젝트 관리 |
