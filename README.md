# WHY4SOCIAL

Young Do Park의 연구 블로그 (https://why4social.github.io). Quarto로 만들고, `main`에 push하면 GitHub Actions가 사이트를 빌드해서 게시합니다.

## 폴더

| 위치 | 내용 |
|---|---|
| `index.qmd` | 홈 (소개 + 최근 글) |
| `research.qmd` | Research |
| `about.qmd` | About (bio, 학력) |
| `methods/` | 통계 방법 노트. 글 하나 = 폴더 하나 (`methods/lpa/index.qmd`) |
| `blog/` | 블로그 글. 글 하나 = 폴더 하나 |
| `theme.scss` | 다크 테마 색과 글꼴 |
| `_quarto.yml` | 메뉴, 사이트 설정 |

## 새 글 쓰기

1. `methods/_template/` (또는 `blog/_template/`) 폴더를 복사해서 이름을 바꿉니다. 예: `methods/lpa/`. 밑줄(`_`)로 시작하는 폴더는 사이트에 안 올라갑니다.
2. `index.qmd` 맨 위의 title, description, date, categories를 고칩니다. 한국어 글이면 `lang: ko`를 넣습니다.
3. RStudio에서 **Render**로 확인합니다 (또는 터미널에서 `quarto preview`).
4. R 코드가 있는 글이면 렌더하면서 생긴 `_freeze/` 폴더도 같이 커밋합니다. GitHub에는 R이 없어서, 저장된 결과로 사이트를 만듭니다.
5. commit, push. 2~3분 뒤 사이트에 뜹니다.

`docs/` 폴더를 직접 만들거나 올릴 필요는 없습니다.
