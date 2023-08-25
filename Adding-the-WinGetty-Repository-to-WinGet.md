## Adding the WinGetty Repository to WinGet

Once you have WinGetty up and running, you can easily add the repository to WinGet by following these steps:

1. Access the WinGetty web interface by opening your browser and navigating to http://localhost:8080. If you're running WinGetty on a remote server, replace localhost with the appropriate IP address or hostname.
2. Log in to the web interface using your registered user credentials.
3. In the navigation menu, click on the "Setup" tab. This tab provides you with the necessary command to add the WinGetty repository to WinGet.
4. On the "Setup" page, you will see the exact command you need to enter in your command prompt or PowerShell window to register the WinGetty repository. The command will look similar to the following:
`winget source add -n WinGetty -t "Microsoft.Rest" -a https://wingetty.dev/wg/`  
This command adds the WinGetty repository as a source in WinGet.
5. Copy the command from the web interface.
6. Open your command prompt or PowerShell and paste the copied command.
7. Press Enter to execute the command. WinGet will now register the WinGetty repository as a source.

**You can now search for and install packages from your private repository using WinGet.**

> ⚠️ **Note**: The command provided in the "Setup" tab assumes that you are running WinGetty on the domain "wingetty.dev" using https. If you are running WinGetty on a remote server or using a different port, make sure to modify the command accordingly.