# Games
- [Cyberpunk2077](Cyberpunk2077)
- [Rune Factory 5](Rune-Factory-5)
- [Empire of Sin](Empire-of-Sin)

# 문제 및 해결

## XBox
### 게임 인스톨 혹은 실행시 0x000000001 에러
관리자 권한으로 PowerShell 실행, 다음 명령을 입력.
```
Get-AppxPackage *gamingservices* -allusers | remove-appxpackage -allusers
```
Xbox 런처를 다시 실행해서, 게이밍 서비스를 업데이트.

## Epic Games
### How to change the game's language from Epic?
 
In Epic global settings scroll down to the game specific ones, select this game and add this command
```-language=“en”```

# Study
- [日本語](日本語)
