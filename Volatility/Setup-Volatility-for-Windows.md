# Setup Volatility for Windows

## Using git-bash
In order to prevent dependency conflicts, downgrade to an earlier version of Python 3. I recommend Python 3.11. This ensures that Volatility 3 developers have had ample time to handle conflicts between the application and Python versions.

You'll also be creating a separate, clean virtual environment to protect your main Windows OS from rogue packages coming from the installation. This environment is a feature provided by Python.

Create separate environment:
```
py -3.11 -m venv volenv
source volenv/Scripts/activate
ls volenv
```

Install Volatility:<br>
`pip install volatility3`

Run with:<br>
`vol -f temp_extract_dir/memory.dmp windows.pslist`

venv (Virtual Environment Tool) creates an isolated Python installation inside the volenv folder, including:
1. A copy of the Python interpreter (specific to version 3.11).
2. Its own `site-packages` folder (where pip installs packages)
3. Its own `pip` (so you can install packages locally)
4. Activation scripts (to switch between environments)

source volenv/Scripts/activate is the activation script which modifies your current shell session in multiple ways. `/activate` is a function found inside the /Scripts directory.
1. Changes the PATH environment variable. It prepends the virtual environment's `scripts` folder to your system PATH. This means when you type `python` or `pip`, your shell finds the virtual environment's version FIRST, not your global Python installation. 
Before activation:
`which python  # Shows: /c/Users/Ivan/AppData/Local/Programs/Python/Python311/python`
After activation:
`which python  # Shows: /c/Users/Ivan/volenv/Scripts/python`
Any installations now go to the virtual environment's PATH.
2. It adds `(volenv)` underneath any output from commands. Type `ls` to see this.
3. It sets environment variables. It creates or modifies several Python-specific environment variables:
    * VIRTUAL_ENV -  points to your virtual environment's root folder
    * PYTHONHOME  -  usually unset or modified to prevent conflicts
4. Creates a `deactivate` function that you can call to exit your virtual environment. Everything reverts when you run this. What happens in the `venv` stays in the `venv`.
5. No sudo/administrator needed. Everything lives in your user directory.

Dump file based on PID:
```
vol -f temp_extract_dir/memory.dmp -o ~/temp_extract_dir windows.dumpfiles --pid 4628
```

Find out a PE's (Portable Executable) information with `pecheck`. 
First, download the package that many PE info tools depend on:<br>
`pip install pefile`

Download an entire suite of useful tools:<br>
```
git clone https://github.com/DidierStevens/DidierStevensSuite.git
cd DidierStevensSuite
```

You now have access to many different tools. But for now, we're checking Portable Executables, and you'll need to run it with Python. This will display a wealth of information, including file headers, creation timestamp, hashes, etc:<br>
`python peinfo.py /path/to/file.exe`

After finding a suspicious process that you'd like to investigate, you can use the `malfind` command. This command works by looking at memory pages that have suspicious properties, such as a `PAGE_EXECUTE_READWRITE` permission in the `Protection` column.<br>
`vol -f <memory_file> windows.malfind --pid <suspicious_process_PID>`