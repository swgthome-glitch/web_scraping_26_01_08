# Web Scraping 프로젝트

웹 스크래핑을 위한 파이썬 프로젝트입니다.

## 프로젝트 환경 설정

### 파이썬 가상환경

이 프로젝트는 파이썬 가상환경(`venv`)을 사용하여 패키지를 관리합니다.

#### 가상환경이란?

가상환경은 프로젝트별로 독립된 파이썬 환경을 제공합니다.

- **패키지 격리**: 프로젝트마다 다른 버전의 라이브러리 사용 가능
- **깔끔한 관리**: 시스템 파이썬 환경을 오염시키지 않음

- **재현성**: `requirements.txt`로 환경 복제 가능

---

## 시작하기

### 1. 가상환경 활성화

프로젝트 폴더에서 아래 명령어를 실행합니다:

**Windows (PowerShell)**
```powershell
.\venv\Scripts\activate
```

**Windows (CMD)**
```cmd
venv\Scripts\activate.bat
```

활성화되면 터미널 프롬프트 앞에 `(venv)`가 표시됩니다.

### 2. 패키지 설치

```powershell
pip install -r requirements.txt
```

### 3. 가상환경 비활성화

작업이 끝나면 아래 명령어로 가상환경을 비활성화합니다:

```powershell
deactivate
```

---

## 패키지 관리

### 새 패키지 설치

```powershell
pip install 패키지이름
```

### 설치된 패키지 목록 저장

```powershell
pip freeze > requirements.txt
```

### 설치된 패키지 확인

```powershell
pip list
```

---

## 프로젝트 구조

```
web_scrap/
├── venv/               # 파이썬 가상환경 (Git에서 제외)
├── requirements.txt    # 의존성 패키지 목록
└── README.md           # 프로젝트 설명서
```

---

## 참고사항

- `venv/` 폴더는 `.gitignore`에 추가하여 버전 관리에서 제외하세요
- 새로운 환경에서 프로젝트를 시작할 때는 `python -m venv venv` 명령어로 가상환경을 새로 생성하세요
