# Configure Windows machine for resolution change.

# Steps

01. In Proxmox, after installation of **Windows** machine, set `Display` to `SPICE` and RAM to `32` MB. After setting it will show `SPICE(qxl,memory=32)`.
02. Increase the resolution to any preferred resolution, so you can work for the time being.
03. [Download](https://github.com/anandphulwani/vd_agent/releases/latest/download/VMware-tools-windows-9.4.6_MouseDrivers.rar) the mouse driver rar file, extract the drivers, Update the "Mouse driver" from the "Device Manager" window. Once the driver is updated, the mouse device is shown as "VMware Pointing Device". (to rectify the problem of mouse misbehaving in noVNC).
04. Download [SPICE guest tools](https://www.spice-space.org/download/windows/spice-guest-tools/spice-guest-tools-latest.exe) and install it.
05. Download latest [vdagent.exe](https://github.com/anandphulwani/vd_agent/releases/latest/download/vdagent.exe) executable.
06. Download latest [SilentCMD.zip](https://github.com/anandphulwani/vd_agent/releases/latest/download/SilentCMD.zip) zip file.
07. Extract the `SilentCMD.zip` archive, it will extract a `SilentCMD.exe` file.
08. Move both `vdagent.exe` and `SilentCMD.exe` files to `C:\Windows\System32` folder.
09. Add a new task into Task Scheduler by [Creating a task using the steps](#creating-a-task-using-the-steps) **OR**  [Importing the file below](#importing-the-file-below) directly into task scheduler.
10. Restart your computer to reflect the changed done.

***
### Creating a task using the steps
- Open `Task Scheduler`, In `Action` click on `Create Task`.
  - General
    - Name: Set custom resolution on startup
    - Security Options: Run only when user is logged on
    - Security Options: `Check` on checkbox: "Run with highest privileges".
  - Triggers
    - Click on `New...` button.
    - Begin the task: `At log on`
    - Settings: `Check` on radio button: "Any user".
    - Advanced Settings: `Check` on checkbox: Delay task for `5 seconds`.
    - Advanced Settings: `Check` on checkbox: Enabled.
    - Advanced Settings: Make sure all other check boxes are `Unchecked`.
    - Click On `OK` to close the "Edit Trigger" window.
  - Actions
    - Click on `New...` button.
    - Action: `Start a program`
    - Settings: Program/script: `SilentCMD.exe`
    - Settings: Add arguments(optional): `vdagent.exe -w 1600 -h 1000 --info`
    - Settings: Start in(optional): `C:\Windows\System32`
    - Click On `OK` to close the "Edit Action" window.
  - Conditions
    - Make sure all check boxes are `Unchecked`.
  - Settings
    - `Check` on checkbox: Allow task to be run on demand.
    - `Check` on checkbox: Run task as soon as possible after a scheduled start is missed
    - `Check` on checkbox: If the task fails, restart every: `5 minutes`
      - Attempt to restart up to: `5` times
    - `Check` on checkbox: Stop the task if it runs longer than: `1 hour`
    - `Check` on checkbox: If the running task does not end when requested, force it to stop
    - Make sure checkbox is `Unchecked`: If the task is not scheduled to run again, delete it after:
    - If the task is already running, then the following rule applies: `Do not start a new instance`
- Click On `OK` to save the task.
***
### Importing the file below

- Create a file with name: __Set custom resolution on startup.xml__
- Save the below contents into the file
```
<?xml version="1.0" encoding="UTF-16"?>
<Task version="1.2" xmlns="http://schemas.microsoft.com/windows/2004/02/mit/task">
  <RegistrationInfo>
    <Date>2023-07-21T20:34:23.1066466</Date>
    <Author>FileSync01\Administrator</Author>
    <URI>\Set custom resolution on startup</URI>
  </RegistrationInfo>
  <Triggers>
    <LogonTrigger>
      <Enabled>true</Enabled>
      <Delay>PT5S</Delay>
    </LogonTrigger>
  </Triggers>
  <Principals>
    <Principal id="Author">
      <UserId>S-1-5-21-372037258-2038450140-1637890748-500</UserId>
      <LogonType>InteractiveToken</LogonType>
      <RunLevel>HighestAvailable</RunLevel>
    </Principal>
  </Principals>
  <Settings>
    <MultipleInstancesPolicy>IgnoreNew</MultipleInstancesPolicy>
    <DisallowStartIfOnBatteries>false</DisallowStartIfOnBatteries>
    <StopIfGoingOnBatteries>true</StopIfGoingOnBatteries>
    <AllowHardTerminate>true</AllowHardTerminate>
    <StartWhenAvailable>true</StartWhenAvailable>
    <RunOnlyIfNetworkAvailable>false</RunOnlyIfNetworkAvailable>
    <IdleSettings>
      <StopOnIdleEnd>true</StopOnIdleEnd>
      <RestartOnIdle>false</RestartOnIdle>
    </IdleSettings>
    <AllowStartOnDemand>true</AllowStartOnDemand>
    <Enabled>true</Enabled>
    <Hidden>false</Hidden>
    <RunOnlyIfIdle>false</RunOnlyIfIdle>
    <WakeToRun>false</WakeToRun>
    <ExecutionTimeLimit>PT1H</ExecutionTimeLimit>
    <Priority>7</Priority>
    <RestartOnFailure>
      <Interval>PT5M</Interval>
      <Count>5</Count>
    </RestartOnFailure>
  </Settings>
  <Actions Context="Author">
    <Exec>
      <Command>SilentCMD.exe</Command>
      <Arguments>vdagent.exe -w 1600 -h 1000 --info</Arguments>
      <WorkingDirectory>C:\Windows\System32</WorkingDirectory>
    </Exec>
  </Actions>
</Task>
```
- Open `Task Scheduler`, In `Action` click on `Import Task`, Locate the file saved above and click `OK`.
- It will open a box with all configuration loaded, click `OK` to save.