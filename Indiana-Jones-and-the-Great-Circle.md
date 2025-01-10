1. Use DLSS to FSR **0.110** from **January 2025**. Download from here and rename to dbghelp.dll:
https://drive.google.com/file/d/1BdSIpjjC5QnR8WWW8WQZxkedxJB4su9q/view

2. Edit your TheGreatCircleConfig.local file (Savegames folder in Windows):

`r_streamlineDLSSGMode “0” `

`rt_pathtracingEnabled “0” `

before launching.

3. If you lock the unlimited frame rate using RTSS, delays may occur, so lock FPS **INGAME** to half of your monitor's refresh rate (72fps will give you 144). That will fix the latency issue.

-----------------------------------------------------------------------------

- Fixed first person weapon ghosting (0.110 january 2025 update)

-----------------------------------------------------------------------------
`OUTDATED`

`Issue`
`- first person weapon ghosting`

![image](https://github.com/user-attachments/assets/d239f927-af23-4107-9e5e-8c6ff66c90a4)
