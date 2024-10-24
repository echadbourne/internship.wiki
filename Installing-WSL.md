WSL gave me some problems, here's how I did it:

Turns out you have to run `wsl.exe -update` from a non-privileged powershell instance and then allow it to make changes. 

After that I could successfully install kali with `wsl --install -d kali-linux`

I then linked my windows downloads folder with ~/downloads, so anything I download to the computer can be accessed from there
 - `ln -s /mnt/c/Users/<windows_username>/Downloads ~/downloads`

![image](https://github.com/user-attachments/assets/2c9e4926-c4f1-475f-9077-2320ae1524bf)

Sources
 - https://learn.microsoft.com/en-us/windows/wsl/install-manual
 - https://documentation.ubuntu.com/wsl/en/latest/guides/install-ubuntu-wsl2/
 - https://github.com/microsoft/WSL/issues/10179