# meta-research-image

meta-research 워처 이미지를 짓는 곳. 소스는 없다. Actions가 서버(`research.signpostlab.com`)에서
`/i/Dockerfile`·`/i/watcher.mjs`·`/i/root.tar`를 받아 x86·ARM 이미지를 지어 올린다.

- 이미지: `ghcr.io/korthomasjeong/meta-research-watcher:<판>`
- 판: 세 파일 내용 해시 16자 — `sha256sum Dockerfile watcher.mjs root.tar | cut -d' ' -f1 | sha256sum | cut -c1-16`
- 서버의 `/i/version`과 계산한 판이 같을 때만 올린다. 기기 설치 한 줄은 그 판을 받고, 못 받으면 기기에서 직접 짓는다.

## 돌리기

meta-research를 배포한 뒤:

```sh
gh workflow run image.yml -R KORThomasJeong/meta-research-image
```

이미지에 비밀은 없다. 기기 토큰과 사용자 Claude 토큰은 실행 때만 넘어간다.
