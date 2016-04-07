1. Right click on the `Start Menu`
2. Open `Computer Management`
3. On left, click in the `Task Scheduler`
4. On right, click on `Create Task`
5. In the Name write `Launch Mintty DropDown`
6. In the Description write `Launch Mintty DropDown without a UAC`
7. Check `Run with highest privileges`

8. Go to triggers tab and click in the button `new`
9. In the `Begin the task` select `On Logon`
10. Select your user in the `configurations` box
11. In the `Advanced Configurations` check the `delay task for up to` and set to 30 seconds
12. Check `Enabled` and close the dialog

13. Go to the actions tab and click in the button `new`
14. In `Action` select `Start a Program`
15. In the `Settings` box add the path for the mintty-dropdown.exe
16. On `Start In` write the same **PATH** of the command above.
(E.g.: Program/Script: C:\Users\lara\Desktop\mintty-dropdown.exe
       Start In: C:\Users\lara\Desktop\)
17. Close the dialog

18. Go to the Conditions tab and Uncheck **ALL**
19. Go to the Settings tab and check **ONLY** `Allow task to be run on demand` (uncheck the rest)

20. Close the dialog and restart your PC. Done.