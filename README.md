# HxD-Editzer

파일을 16바이트씩 헥스와 문자로 보여 주는 PyQt5 헥스 뷰어입니다.

## 되는 것

- File > Open(Ctrl+O)으로 파일을 엽니다. 파일마다 탭이 하나씩 열립니다.
- 오프셋, 헥스, 문자(Decoded text)를 세 칸으로 보여 줍니다. 읽기 전용입니다.
- PNG 파일이면 시그니처(`89 50 4E 47 0D 0A 1A 0A`)와 IEND 청크(`49 45 4E 44 AE 42 60 82`)의 바이트에 색을 칠합니다.
- 오른쪽 File Info 칸에 파일 형식과 크기, PNG의 IHDR 값(너비, 높이, 비트 깊이, 색 형식, 압축, 필터, 인터레이스)과 tEXt, zTXt, iTXt, tIME, pHYs 청크의 값을 보여 줍니다.

## 실행

```bash
pip install PyQt5
python main.py
```

## 구조

```text
main.py            진입점
main_window.py     창, 탭, 정보 칸
viewer/            헥스 보기와 시그니처 색칠
formats/           파일 형식별 분석(registry.py 에 등록, 지금은 PNG)
info/              File Info 칸
menu/, toolbar/, status/
```
