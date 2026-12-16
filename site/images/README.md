사진을 이 폴더에 넣고 config.js의 photos 목록에 파일 이름을 적으세요.
첫 번째 사진이 대표 사진과 카카오톡 미리보기 이미지로 쓰입니다.
긴 변 1600px, 장당 500KB 안팎으로 줄이면 모바일에서 빠르게 열립니다.

갤러리 격자는 `thumb/` 폴더의 같은 이름 파일(작은 버전)을 먼저 씁니다.
썸네일이 없으면 원본을 대신 보여주지만, 아래 명령으로 만들어 두면 훨씬 빠릅니다.

```sh
# macOS (원본은 site/images 밖에 두고, 원본이 있는 폴더에서 실행)
OUT=<저장소 경로>/site/images
mkdir -p "$OUT/thumb"
for f in *.jpg; do
  sips -Z 1600 -s format jpeg -s formatOptions 80 "$f" --out "$OUT/$f"
  sips -Z 630 -s format jpeg -s formatOptions 75 "$f" --out "$OUT/thumb/$f"
done
```
