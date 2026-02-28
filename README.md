# Jupyter Notebook Boilerplate

LangChain과 OpenAI를 빠르게 실험할 수 있는 주피터 노트북 보일러플레이트입니다.

## 주요 구성

- JupyterLab 기반 노트북 개발 환경
- `uv` 기반 의존성/가상환경 관리
- `.env` 기반 환경변수 관리
- LangChain + OpenAI 기본 의존성 포함

## 요구사항

- Python 3.11+
- [uv](https://github.com/astral-sh/uv)

## 빠른 시작

```bash
# 1) 의존성 설치 (가상환경 자동 생성)
uv sync

# 2) 환경변수 파일 생성
cp .env.example .env

# 3) JupyterLab 실행
uv run jupyter lab
```

## 커널 등록 (선택)

여러 프로젝트를 함께 사용할 때 노트북 커널을 명시적으로 등록하려면:

```bash
uv run python -m ipykernel install --user --name boilerplate-jupyter --display-name "Python (boilerplate-jupyter)"
```

## 의존성 관리

```bash
# 패키지 추가
uv add <패키지명>

# 패키지 제거
uv remove <패키지명>
```
