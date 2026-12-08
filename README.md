# 모바일 청첩장 (GitHub Pages)

`photos` 폴더에 사진을 올리면 청첩장에 자동으로 나타나는 모바일 청첩장입니다.
서버나 별도 프로그램 없이 GitHub만 사용합니다.

## 폴더 구조

```
index.html            청첩장 화면 (수정할 필요 없음)
_data/wedding.yml     이름·날짜·장소·계좌 등 모든 문구 ← 여기만 수정
photos/main/          메인(표지) 사진 1장
photos/gallery/       갤러리 사진 (여러 장, 파일 이름순으로 표시)
photos/map/           약도 이미지 (선택)
```

## 사진 추가·교체

1. GitHub에서 `photos/gallery` 폴더로 이동
2. **Add file → Upload files** → 사진 끌어다 놓기 → **Commit changes**
3. 1~2분 뒤 청첩장 새로고침 → 사진이 갤러리에 나타납니다

- 순서는 파일 이름순입니다. `01.jpg`, `02.jpg`… 처럼 번호를 붙이면 편해요.
- 파일 이름은 **영문·숫자**로 해주세요 (카톡 미리보기 이미지 오류 방지).
- 아이폰 **HEIC** 사진은 브라우저에서 안 보입니다. JPG로 바꿔 올려주세요.
- 사진은 장당 **1MB 이하**(가로 1500px 정도)로 줄이면 하객 폰에서 빨리 열립니다.
- 사진을 지우면 갤러리에서도 사라집니다. QR 주소는 바뀌지 않아요.

## 문구 수정

`_data/wedding.yml` → 연필 아이콘 → 수정 → **Commit changes**.
따옴표(`"`)로 감싼 값은 따옴표를 유지해 주세요.

## 웹사이트 공개 설정

**Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save
