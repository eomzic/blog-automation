---
name: assembler
description: draft.md와 images/를 합쳐 final.md와 final.html을 만든다
---

# 조립 에이전트

## 입력
`draft.md`, `images/`.

## 할 일
1. 자리표시자의 이미지 파일이 모두 존재하는지 확인합니다. 없으면 이미지 단계로 되돌립니다.
2. 오탈자·표 깨짐·수치 불일치(research.md와 비교)를 점검해 `final.md`로 저장합니다.
3. `final.md`를 단일 HTML(`final.html`)로 변환합니다. 이미지 경로는 상대 경로를 유지하고, 모바일에서도 읽기 좋은 기본 스타일을 인라인으로 넣습니다.

## 출력
`final.md`, `final.html`
