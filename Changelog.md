Changelog for OffensiveNotion

## v1.0.0 "Iron Age"
Released! 

## v1.0.0  - "Iron Age"
### MUST

<details>
<summary> Done </summary>

  ### Documentation
- [x] Quickstart
- [x] Install
- [x] Agent interaction
  - [x] Commands
  - [x] Linux commands
  - [x] Windows commands

#### Misc
- [x] YARA Rules
#### Setup
- [x] Python Setup Script for config options
- [x] Dynamic Docker container spin up/tear down for agent generation
- [x] Parse args for Docker build options

#### Agent
- Commands:
  - [x] `shell`
  - [x] `cd`
  - [x] `download`
  - [x] `ps`
  - [x] `pwd`
  - [x] `save`
  - [x] `shutdown`
  - [x] `sleep [#]` to adjust callback

</details>

### SHOULD

<details>
<summary> Done </summary>

#### Agent
- [x] Jitter interval for callback time
- Commands:
  - [x] `getprivs`
  - [x] `sleep [#][%]` to adjust callback and jitter
  - [x] `portscan`
- [x] Linux `elevate sudo`
- [x] Windows `elevate fodhelper`
- [x] Linux `persist bashrc`
- [x] Linux `persist cron`
- [x] Linux `persist service`
- [x] Windows `inject`
- [x] Windows `persist startup`
- [x] Windows `persist registry`

- Persist:
  - [x] Windows `persist schtasks`
  - [x] (Bonus) `wmic`
  
</details>

### COULD

<details>
<summary> Done </summary>

- [x] Compiles with Notion icon
- [x] Mirror the notion.ico file 😈 (slightly red tint to logo)
- [x] "Web delivery" via Flask and one-liner for remote download/exec (https://www.offensive-security.com/metasploit-unleashed/web-delivery/)
- [x] Agent checks in by POSTing hostname and username to page title with asterisk if in an admin context (getprivs at checkin)
- [x] Agent can spawn in kiosk mode Notion.so page at startup

</details>

<details>
<summary> For Next Release </summary>
  
  - [ ] Linux `persist rc.local`
  - [ ] Linux `inject` (more of a shellcode runner than injection)
  - [ ] Windows `runas` (SCshell)
  - [ ] Windows `inject-assembly` (⚠️ large lift ⚠️)
  - [ ] (Bonus) Windows `persist comhijack`
  - [ ] (Bonus) Windows `persist xll`

</details>