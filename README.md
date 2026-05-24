# FastAPI Course Records API

FastAPI를 이용하여 수강기록(course records)을 관리하는 간단한 REST API 서버입니다.

수강기록 데이터는 Python 코드에 하드코딩하지 않고, `courses.json` 파일에 저장하고 관리합니다.

## 주요 기능

- `GET /courses` : 전체 수강기록 조회
- `POST /courses` : 새로운 수강기록 추가
- JSON 파일 기반 데이터 저장
- FastAPI의 Pydantic 모델을 이용한 요청 데이터 검증

## 프로젝트 구조

```text
.
├── main.py
├── courses.json
├── requirements.txt
├── .gitignore
└── README.md
```

## 실행 방법

### 1. 가상환경 생성

```bash
python3 -m venv venv
```

### 2. 가상환경 활성화

```bash
source venv/bin/activate
```

### 3. 패키지 설치

```bash
pip install -r requirements.txt
```

### 4. 서버 실행

```bash
uvicorn main:app --reload
```

서버 실행 후 아래 주소로 접속할 수 있습니다.

```text
http://127.0.0.1:8000
```

## API 사용 방법

### GET /courses

전체 수강기록을 조회합니다.

```text
GET http://127.0.0.1:8000/courses
```

응답 예시:

```json
[
  {
    "course_name": "자료구조",
    "year": "2025",
    "semester": "2",
    "grade": "A+"
  },
  {
    "course_name": "빅데이터프로그래밍",
    "year": "2025",
    "semester": "1",
    "grade": "A0"
  }
]
```

### POST /courses

새로운 수강기록을 추가합니다.

```text
POST http://127.0.0.1:8000/courses
```

요청 Body 예시:

```json
{
  "course_name": "인간로봇상호작용",
  "year": "2026",
  "semester": "2",
  "grade": "A+"
}
```

응답 예시:

```json
{
  "message": "course added successfully",
  "course": {
    "course_name": "인간로봇상호작용",
    "year": "2026",
    "semester": "2",
    "grade": "A+"
  }
}
```

## 데모 확인 흐름

1. 로컬 터미널에서 FastAPI 서버를 실행합니다.
2. Postman에서 `GET /courses`를 호출합니다.
3. 전체 수강기록이 반환되는 것을 확인합니다.
4. Postman에서 `POST /courses`를 호출하여 새로운 과목을 추가합니다.
5. 다시 `GET /courses`를 호출합니다.
6. 방금 추가한 과목이 응답에 포함되었는지 확인합니다.
7. `courses.json` 파일을 열어 추가한 과목 정보가 실제 파일에도 저장되었는지 확인합니다.

## 데이터 저장 방식

수강기록 데이터는 `courses.json` 파일에 list 형태로 저장됩니다.

예시:

```json
[
  {
    "course_name": "자료구조",
    "year": "2025",
    "semester": "2",
    "grade": "A+"
  }
]
```

POST 요청이 들어오면 기존 list에 새로운 수강기록을 추가한 뒤, 변경된 내용을 다시 `courses.json` 파일에 저장합니다.

## 사용 기술

- Python
- FastAPI
- Uvicorn
- JSON file