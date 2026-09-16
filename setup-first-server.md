# Setting up your first ElliNetIRCd server

This guide will teach you how to set up a ElliNetIRCd server.

1. First we need to set up the folder, ElliNetIRCd uses files from the folder its ran from so its good to use a empty folder. Create a new folder and open a terminal in it.
2. Create a Python venv to keep ElliNetIRCd from your other python packages. `python -m venv .venv`
3. Activate the venv using the correct command for your OS and shell:
    - Linux `source .venv/bin/activate`
    - Windows Powershell `.\.venv\Scripts\Activate.ps1`
    - Windows CMD `.venv\Scripts\activate.bat`
    - Later if you want to leave the venv run `deactivate`
4. Install ElliNetIRCd via pip `pip install ellinetircd` (to update use `pip install --upgrade ellinetircd`)
5. After it is done installing, set your environment variables, depending on your OS and shell, it may be different:
    - This is what setting environment variables look like for Windows and Linux:
        - Windows Powershell uses `$env:KEY="value"`
        - Linux uses `export KEY=value`
        - You can also in Linux do it like this `KEY=value python -m ellinetircd`
    Environment variables to set:
    - And these are what you should set
        - Set `HOST` to where you want to host it, `0.0.0.0` to make it public and `127.0.0.1` for testing on your computer only.
        - Set `LOGLEVEL` to what type of logs you want to see, `DEBUG` enables some testing features and gives you everything that is happening and `INFO` is just what matters to a normal host. Recommended to use `INFO` and only use `DEBUG` if developing or having issues.
6. Start the server, everything required is all set up and you can now start the server using `python -m ellinetircd`.

> [!NOTE]
> ## Having problems?
> Check [troubleshooting](https://github.com/ElliNet13/ElliNetIRCd/wiki/troubleshooting) for help with issues.