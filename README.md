# study-blog-writer

공부한 폴더를 블로그 글 초안으로 바꿔 주는 Claude Code 스킬입니다.

## 주요 기능

- 폴더의 README, `.py`, `.html`, `.css`, `.js` 파일을 읽고 하위 폴더는 폴더별로 한 줄씩 요약합니다.
- 사용한 툴, 핵심 코드, 배운 점을 정리합니다.
- 툴의 공식 문서와 릴리스 노트를 웹 검색해서 같이 알아보면 좋은 팁을 최대 3개 붙입니다. 모든 팁에는 출처 링크와 확인일이 들어갑니다.
- 검색으로 확인하지 못한 내용은 팁에 넣지 않습니다. 팁이 부족하면 개수를 줄이고 이유를 적습니다.
- 저장은 요청할 때만 하며, 요청하면 `blog/<폴더명>.md`로 저장하고 GitHub 링크를 넣습니다.
- API 키와 `.env` 내용은 글에 넣지 않고, 커밋과 푸시는 직접 하지 않습니다.

## 빠른 시작

Claude Code 안에서 플러그인으로 설치합니다.

```
/plugin marketplace add ziieun978/study-blog-writer-skill
/plugin install study-blog-writer@study-blog-writer-skill
```

직접 복사해서 설치하려면 PowerShell에서 실행합니다.

```powershell
git clone https://github.com/ziieun978/study-blog-writer-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force study-blog-writer-skill\plugins\study-blog-writer\skills\study-blog-writer "$HOME\.claude\skills\"
```

설치 후 Claude Code를 새로 시작하면 모든 프로젝트에서 쓸 수 있습니다.

## 사용법

```
/study-blog-writer:study-blog-writer <폴더명>
```

직접 복사해서 설치했다면 `/study-blog-writer <폴더명>`으로 실행합니다.
말로 요청해도 됩니다.

```
<폴더명> 블로그 글로 정리해줘
```

`<폴더명>`에는 정리할 폴더의 이름이나 경로를 넣습니다.

초안에는 제목과 개요, 폴더별 요약, 사용한 툴, 핵심 코드, 배운 점, 같이 알아보면 좋은 팁이 들어갑니다.

## 폴더 구조

```
study-blog-writer-skill/
├─ README.md
├─ .claude-plugin/
│  └─ marketplace.json
└─ plugins/study-blog-writer/
   ├─ .claude-plugin/
   │  └─ plugin.json
   └─ skills/study-blog-writer/
      └─ SKILL.md
```

## 참고

- 팁은 웹 검색 결과에 따라 달라집니다. 게시 전에 출처 링크를 직접 열어 확인하세요.
- 생성된 초안은 벨로그 등에 직접 붙여넣어 사용합니다. 자동 업로드는 지원하지 않습니다.
