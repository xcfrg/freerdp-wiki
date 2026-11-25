# RemoteApp

RemoteApp is defined in [\[MS-RDPERP\]: Remote Desktop Protocol: Remote Programs Virtual Channel Extension](http://msdn.microsoft.com/en-us/library/cc242568/)

## Packet Captures

Windows 7 SP1 to Windows Server 2008 R2 (Firefox 4):
[mstsc_remoteapp.zip](files/pcap/mstsc_remoteapp.zip)

## Virtual Channels

Even though \[MS-RDPERP\] mentions a single virtual channel, “rail”, the
packet capture shows the client registering “rail”, “rail_ri” and
“rail_wi”.

More details about “rail_ri” and “rail_wi” can be found on this
[page](https://learn.microsoft.com/en-us/archive/msdn-technet-forums/d91b20a2-96af-406c-aa56-085058a0af44).

## Usage

`sdl-freerdp /u:<username> /p:<password> "/app:program:<exe_or_file>,workdir:<working_dir>,cmd:<arguments>" /v:<hostname>`

**exe_or_file**: usually a program alias prefixed with “\|\|”, otherwise
a full path to an executable file.

**working_dir**: the working directory to use for running the
application

**arguments**: arguments to pass to the application when it is being
launched (it has to be allowed on the server explicitly)

For instance, if you configure your server to export the command prompt,
it will have the “cmd” alias by default. You could then get the windows
command prompt with a command like this:

`sdl-freerdp /u:Administrator /p:Password "/app:program:||cmd" /v:192.168.1.200`

Alternatively, it is possible to use full paths to launch a program
instead of an alias. Please note, however, that Windows Server 2008 R2
SP1 disallows this by default and you need to enable it in the group
policies. In this case, the command would look like:

`sdl-freerdp /u:Administrator /p:Password "/app:program:C:\Windows\System32\cmd.exe" /v:192.168.1.200`
