## Issue 목록 및 해결 모음

Q: K9S로 접속했을때 `n/a`로 나오는 문제가 있습니다.

A: 해당 이슈는 K9S관련 [이슈](https://github.com/derailed/k9s/issues/867)입니다. K3s Cluster context로 전환한뒤 `kubectl top node`를 최초 1회 실행한 뒤 다시 k9s로 접속해주세요. 만약 GUI가 편하시다면 [Lens](https://k8slens.dev/)도 추천드립니다.