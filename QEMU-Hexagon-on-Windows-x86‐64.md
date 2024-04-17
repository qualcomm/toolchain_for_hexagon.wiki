## Dependencies

To run qemu-system-hexagon on Windows, you will need to install some dependencies:

1. First download and install msys2: [https://www.msys2.org/](https://www.msys2.org/)
2. On msys2, install the dependency packages:

```
    pacman -S mingw-w64-x86_64-libwinpthread-git mingw-w64-x86_64-glib2 \
              mingw-w64-x86_64-pixman mingw-w64-x86_64-libpng \
              mingw-w64-x86_64-gettext mingw-w64-x86_64-pcre2 \
              mingw-w64-x86_64-libiconv
```
3. Set up the Windows PATH variable to include the mingw directory when looking for DLLs. You can do that easily at CMD using pathman (See the troubleshooting section bellow for an alternative):
   1. First install pathman: `curl.exe -sA "MS" https://webinstall.dev/pathman | powershell`
   2. Them add the two required paths:
   ```
   cmd /c "pathman add C:\msys64\mingw64\bin"
   cmd /c "pathman add C:\msys64\mingw64\lib"
   ```

4. Done! You should now be able to open CMD or PowerShell and run `qemu-system-hexagon.exe --help`:
<img src="https://github.com/quic/toolchain_for_hexagon/assets/122885593/57709036-f1d7-449e-abf7-7c66bb0ceac4">

## Troubleshooting

- If you get the following error when trying to install the libs with pacman:
`error: failed to synchronize all databases (unable to lock database)`, it means another pacman instance is running or it was running but ended abruptly, in which case you can run `rm -f /var/lib/pacman/db.lck` in a msys2 shell and retry the installation.

- If you see an error like `error: failed retrieving file 'ucrt64.db' from  mirror.msys2.org: SSL certificate problem: self-signed certificate in certificate chain` in a company network, that is likely because your company has a custom TLS CA certificate that prevents pacman from verifying the connections. MinGW has instructions on how to fix that at: [https://www.msys2.org/docs/faq/#how-can-i-make-msys2pacman-trust-my-companys-custom-tls-ca-certificate](https://www.msys2.org/docs/faq/#how-can-i-make-msys2pacman-trust-my-companys-custom-tls-ca-certificate).

- If you had any issues updating the windows PATH variable with [pathman](https://webinstall.dev/pathman), you can also do it manually through the GUI:

    1. In the Windows Menu, search for "system variables", then click on "Edit the system environment variables"

       <img src="https://github.com/quic/toolchain_for_hexagon/assets/122885593/87912a1d-e5da-444f-a613-c91f1a9a154f" height="500">
    2. Click on "Environment Variables"

       <img src="https://github.com/quic/toolchain_for_hexagon/assets/122885593/5c5a52f1-1c95-48db-a320-3fdbf7ebd46c" height="500">
    3. At the bottom section, look for the "PATH" entry. Select it and click "edit"

       <img src="https://github.com/quic/toolchain_for_hexagon/assets/122885593/53f583b4-5677-4b94-9e56-13971cfb38f1" height="500">
    4. Add two new entries:
    ```
        C:\msys64\mingw64\bin
        C:\msys64\mingw64\lib
    ```
    <img src="https://github.com/quic/toolchain_for_hexagon/assets/122885593/bd837fab-1c4f-4b64-bfcb-ab797d8e88f3" height="500">

    5. Click "OK" in all the menu windows to save.