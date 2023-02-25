# Automatic (Windows x64 only)
**WARNING** Installer might break, if it does, use manual installation guide below!

* Download `osu-python-installer-windows-amd64.exe` from latest release
* Run downloaded file and wait
* After installation is finished, locate `osu!python.exe` file in `C:\osu-python` folder. You can move it to any folder you want.


# Manual
* Download source code or `osu-python.zip` file from latest release. Second option is recommended
* Create folder `osu-python/source` in root directory (`C:` for windows and "/" for linux)
* Extract `osu-python.zip` to created folder
* Install [Python](https://python.org/download) 3.11.* or 3.10.9 (recommended)
* Execute these commands in terminal (cmd.exe for windows)
```
cd /osu-python
python -m venv venv
cd /osu-python/source
/osu-python/venv/Scripts/python.exe -m pip install -r requirements.txt
```
* Download `osu!python.exe` file from latest release. Execute it to run osu!python (you can move this file anywhere you want)