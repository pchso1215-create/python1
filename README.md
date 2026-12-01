# 나의 방학 생활 계획표 - 웹 버전

기존 Tkinter 방학 시간표 프로그램을 Streamlit 웹 앱으로 변환한 프로젝트입니다.

## 포함 기능
- 월요일~일요일 요일별 시간표
- 기본 시간표 자동 생성
- 일정 추가 및 삭제
- 일정 완료 체크
- 선택한 요일의 달성률 자동 계산
- 보라색 계열 웹 디자인
- JSON 파일 읽기/저장

## 파일 구성
- `vacation_planner.py`: Streamlit 웹 앱
- `vacation_data.json`: 요일별 시간표 데이터
- `requirements.txt`: 설치할 라이브러리
- `.streamlit/config.toml`: 보라색 테마 설정

## GitHub 업로드 및 Streamlit 배포
1. 이 폴더 안의 파일을 GitHub 저장소에 업로드합니다.
2. https://share.streamlit.io/ 에 접속해 GitHub 계정으로 로그인합니다.
3. Create app에서 저장소와 브랜치를 선택합니다.
4. Main file path에 `vacation_planner.py`를 입력합니다.
5. Deploy를 누릅니다.

## 중요: 데이터 영구 저장
현재 코드는 `vacation_data.json`에 저장하는 간단한 방식입니다.
Streamlit Cloud의 앱 파일 시스템은 영구 저장소가 아니므로 앱 재시작이나 재배포 후 사용자 변경 데이터가 유지된다고 보장할 수 없습니다.
여러 사용자 또는 장기간 데이터를 보존하려면 SQLite가 아닌 외부 영구 데이터베이스(예: Supabase 등)를 연결하는 것이 좋습니다.

## 로컬 실행
```bash
pip install -r requirements.txt
streamlit run vacation_planner.py
```
