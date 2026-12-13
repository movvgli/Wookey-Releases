## 변경 사항

- Mac에 로그인할 때 단축키 등록이 잠시 거부되면, Wookey가 최대 1분 동안 실패한 단축키만 다시 등록합니다. 검색창과 앱 실행 단축키가 함께 반응하지 않던 문제를 개선했습니다.
- 잠자기에서 깨어나거나 사용자 세션으로 돌아오면 단축키와 Hyper 키 상태를 다시 확인합니다.
- 로그인 시 기본 창은 열지 않고, 메뉴 막대와 검색창은 바로 사용할 수 있도록 했습니다.

Apple 공증을 완료한 macOS 14 이상용 설치 파일입니다. 기존 단축키와 설정은 유지됩니다. Hyper 키를 사용하려면 기존처럼 손쉬운 사용과 입력 모니터링 권한이 필요합니다. 다른 앱에서 계속 사용 중인 단축키는 중복 등록할 수 없습니다.

## Changes

- Wookey retries shortcuts that macOS temporarily refuses at login for up to one minute, keeping working shortcuts in place. This addresses a case where both search and app shortcuts stopped responding after a restart.
- Wookey reconnects shortcuts and checks the Hyper key after wake or a user session switch.
- Login keeps the main window out of the way while leaving the menu bar and search panel available.

This Apple-notarized installer supports macOS 14 or later. Existing settings are preserved. Hyper still needs Accessibility and Input Monitoring. Shortcuts held by another app remain unavailable until released.

