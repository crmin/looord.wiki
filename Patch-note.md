Write patch notes after 2019.02.06 19:00 KST

## 2019.02.06 19:00 KST
* [ENG]
  * Fix problem which pick from all online member in servers which invited this bot when called `$leader` (Now, pick in online member of server which called this command)
  * Change result of command from raw text to embed except `$ack` (more pretty :))
  * Change to pass more than 2 letters when search muzzle attachment using `$muzzle`
  * Add `$status` command: check uptime, # of chats, # of commands
* [KOR]
  * leader 명령어가 해당 봇이 추가된 모든 서버의 online 인원에서 랜덤 선택하는 문제 수정 (이제는 명령어가 호출된 해당 서버에서만 추첨)
  * ack를 제외한 모든 명령어를 raw text에서 embed로 변경 (더 예뻐짐)
  * muzzle 명령어에서 검색할 때 두 글자 이상의 경우에서만 찾도록 수정
  * status 명령어 추가: uptime, # of chats, # of commands 확인

## 2019.02.06 23:00 KST
* [ENG]
  * Fix bug which share chat, command number data in all servers
* [KOR]
  * 채팅, 명령어 횟수가 모든 서버에서 공유되는 문제 수정