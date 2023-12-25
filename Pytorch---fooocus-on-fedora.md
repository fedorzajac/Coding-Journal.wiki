Instal specific python on fedora

fedora 39 is shipped with python 3.12, but you need 3.11 for pytorch. so...

```bash
$ sudo yum install python3.11-3.11.7-1.fc39

$ python --version
	Python 3.12.0

$ python3.11 --version
	Python 3.11.7

$ python3.11 -m pip install -r requirements.txt
	/usr/bin/python3.11: No module named pip

$ python3.11 -m ensurepip
	…
	Successfully installed pip-23.2.1 setuptools-67.7.2

$ python3.11 -m venv fooocus
$ source fooocus/bin/activate

(fooocus) $ ls
	…

(fooocus) $ python3.11 -m pip install -r requirements_versions.txt
	…
	[notice] A new release of pip is available: 23.2.1 -> 23.3.2
	[notice] To update, run: pip install --upgrade pip

(fooocus) $ python3.11 entry_with_update.py --preset anime
	Already up-to-date
	Update succeeded.
	[System ARGV] ['entry_with_update.py', '--preset', 'anime']
	Loaded preset: /home/fedorko/Documents/projects/Fooocus/presets/anime.json
	…
```