# iOS 화면별 조회 API

아래 경로는 `/api/v1` 기준이며, 열린 PR의 구현을 포함한다. 화면 상세에 들어가기 전에 목록 카드마다 추가 조회해야 하는지 함께 표시했다. [iOS 화면과 기능 명세](https://www.figma.com/design/W8kTOWfCJQIrtP6A0THaBM/Proov?node-id=1-8166)

| 앱 화면 | 서버에서 읽는 값 | 경로와 PR |
| --- | --- | --- |
| 가입 닉네임 입력 | 기본 닉네임 추천과 입력한 이름의 사용 가능 여부 | `GET /nicknames/suggestion`, `GET /nicknames/availability` [#35](https://github.com/Team-Proov/Proov-Server/pull/35) |
| 초대 코드 입력과 공유 | 입력한 코드의 모임 미리보기, 참여 중인 모임의 현재 초대 코드 | `POST /groups/invitations/check`, `GET /groups/{groupId}/invitations` [#18](https://github.com/Team-Proov/Proov-Server/pull/18) |
| 홈 | 온보딩 단계, 이번 주 달성률, 오늘의 인증 건수, 주간 캘린더와 내 공약 카드 | `GET /home` [#33](https://github.com/Team-Proov/Proov-Server/pull/33) |
| 모임 목록과 공약 생성 시 모임 선택 | 참여 중이거나 종료된 모임, 내 역할, 모임장, 인원, 평균 달성률 | `GET /groups?status=ACTIVE` 또는 `ENDED` [#25](https://github.com/Team-Proov/Proov-Server/pull/25) |
| 모임 상세, 멤버 관리, 모임 수정 | 내 참여 ID, 멤버 목록과 역할, 내 공약과 친구 공약, 공약별 주간 목표 일수와 하루 목표 인증 횟수, 오늘 인증 미리보기, 모임 정원과 대표 이미지 | `GET /groups/{groupId}` [#25](https://github.com/Team-Proov/Proov-Server/pull/25), [#51](https://github.com/Team-Proov/Proov-Server/pull/51) |
| 모임 나가기 확인 | 나갈 때 사라질 내 공약 수, 인증 수, 그 공약과 인증에 받은 응원 수, 내가 보낸 응원 수 | `GET /groups/{groupId}/members/me/leave-preview` [#45](https://github.com/Team-Proov/Proov-Server/pull/45) |
| 공약 상세와 수정 | 저장한 목표와 기간, 인증 방식과 실적, 같은 모임원이 볼 수 있는 공약의 유형별 받은 응원 횟수와 최근 수신 순서 | `GET /promises/{promiseId}`, `GET /promises/{promiseId}/cheers` [#26](https://github.com/Team-Proov/Proov-Server/pull/26), [#32](https://github.com/Team-Proov/Proov-Server/pull/32) |
| 인증 기록과 인증 상세 | 공약별 기록, 날짜순 내 기록, 내 공약별로 묶은 기록, 특정 인증의 내용과 사진 및 조회자가 보낸 마지막 응원 | `GET /promises/{promiseId}/verifications`, `GET /users/me/verifications`, `GET /users/me/verifications/by-promise`, `GET /verifications/{verificationId}` [#31](https://github.com/Team-Proov/Proov-Server/pull/31), [#47](https://github.com/Team-Proov/Proov-Server/pull/47), [#50](https://github.com/Team-Proov/Proov-Server/pull/50) |
| 응원과 마이페이지 | 해당 공약에 내가 직접 보낸 응원, 내가 받은 응원, 현재와 최고 연속 인증 일수 | `GET /promises/{promiseId}/cheers/me`, `GET /users/me/cheers`, `GET /users/me/summary` [#32](https://github.com/Team-Proov/Proov-Server/pull/32), [#49](https://github.com/Team-Proov/Proov-Server/pull/49) |
| 내 프로필과 닉네임 수정 | 현재 닉네임과 프로필 사진, 본인의 현재 이름을 고려한 사용 가능 여부 | `GET /users/me`, `GET /users/me/nickname/availability` [#40](https://github.com/Team-Proov/Proov-Server/pull/40), [#48](https://github.com/Team-Proov/Proov-Server/pull/48) |

모임장은 처음 모임을 만든 회원으로 고정한다. 일반 멤버는 나갈 수 있고, 모임장은 모임을 종료하거나 다른 멤버를 내보낼 수 있다. 나가기 시안의 모임장 자동 승계 문구는 팀에서 확정한 정책과 다르다. [모임 관리 이슈 #37](https://github.com/Team-Proov/Proov-Server/issues/37)

인증 완료 화면에 필요한 값은 인증 등록 성공 응답으로 전달한다. 사진은 접근할 수 있는 회원에게 제한된 시간 동안 조회할 수 있는 주소를 제공한다. [인증 완료 #50](https://github.com/Team-Proov/Proov-Server/pull/50), [사진 조회 #44](https://github.com/Team-Proov/Proov-Server/pull/44)
