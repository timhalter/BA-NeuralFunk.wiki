Welcome to the BA-NeuralFunk wiki!

**How to connect to the AI-Server with VS Code SSH-Remote**
1. Open VS Code and Install the "Remote - SSH" Extension
2. Press Ctrl+Shift+P to Open the Command Palette
3. Enter "Remote-SSH" and select the option "Open SSH Configuration File". 
4. Pick the first option to create a new config file in your local .ssh directory
5. Copy + Paste the following code:

```
Host ai_remote
       HostName srv-app-t-532
       User root
       Port 2222
       IdentityFile C:/Users/<Username>/.ssh/id_ba_funk_ai
```
6. Don't forget to insert your username at the <Username> placeholder above and save the file.
7. Press Ctrl+Shift+P again and enter "Remote-SSH". Select the option "Connect to Host..." and then choose your server alias to connect to the server. A new window should be opened, which will be your server workspace.
8. Open the explorer on the left menu and select "Open Folder". Click on "Ok" to open the /root/ folder of the server.
9. Make sure you have selected the right interpreter. Press Ctrl+Shift+P, search for "Python: Select Interpreter" and select the Python 3.8.13 ('py38':conda) Interpreter.
10. Open a new Terminal in VS Code (Terminal->New Terminal) and activate your anaconda environment if not automatically done already by entering `conda activate py38`.

**Close Connection**\
To close the SSH Connection press Ctrl+Shift+P, enter "Close connection" and select "Remote: Close Remote Connection".

For visual instructions watch this [youtube video](https://www.youtube.com/watch?v=lKXMyln_5q4&t=360s).