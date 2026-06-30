# yjs_marketplace

Claude Code 플러그인 마켓플레이스

## 플러그인 목록

| 플러그인 | 설명 |
|---------|------|
| `yjs_skill` | analyze · load · ask 워크플로우 스킬 |

## 설치 방법

### 1. 마켓플레이스 등록

Claude Code에서:
```
/marketplace add yjs_marketplace https://github.com/noyyo/yjs_marketplace.git
```

또는 `~/.claude/plugins/known_marketplaces.json`에 추가:

```json
"yjs_marketplace": {
  "source": {
    "source": "git",
    "url": "https://github.com/noyyo/yjs_marketplace.git"
  }
}
```

### 2. 플러그인 설치

```
/plugin install yjs_skill@yjs_marketplace
```

## 포함 스킬

- `analyze` — 솔루션/프로젝트 구조를 분석해 `Summary.md`·`ProjectOverview.md`로 정리 (항상 재분석)
- `load` — 정리된 md를 읽어 맥락만 적재 (없으면 `analyze` 자동 실행)
- `ask` — 구현 요청 시 자동 발동: 요구사항 명료화 → 복잡도 적응형 계획 → 구현 → 외부 근거 검증
