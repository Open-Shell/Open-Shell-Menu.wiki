
- Get Sysinternals [ProcDump](https://docs.microsoft.com/en-us/sysinternals/downloads/procdump) tool.
- Run `procdump.exe -ma -e explorer.exe` from command line.
- Replicate the crash. Dump file (`explorer.exe_*.dmp`) should be created.
- Compress dump (e.g. ZIP).
- Attach dump to Github issue. Eventually upload to some cloud storage (OneDrive, GoogleDrive, DropBox, ...) and post a link to it.