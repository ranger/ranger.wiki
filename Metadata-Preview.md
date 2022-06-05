This python script adds metadata info to the top of the preview window.

### Install
1. Create this python script in ~/.config/ranger/metadata-lookup.py and give it execute permission
`chmod +x`
2. If needed, install the python modules listed in the imports section at the top of the script (pyyaml for example)
3. Modify ~/.config/ranger/rc.conf to optionally enable it by default, or optionally enable/disable it using keymaps (see comment in script)
4. Restart ranger

### Test
1. Add some metadata to a file with the ranger command
`meta title this is my great file`
2. Refresh the preview with `R` or `:reload_cwd`
```python
#!/usr/bin/env python

'''
ranger preview_script that looks up and prints metadata for the current
file, then calls scope.sh to print the file preview under the metadata info

add to rc.conf:
set preview_script ~/.config/ranger/metadata-lookup.py
map zS chain set preview_script ~/.config/ranger/scope.sh; reload_cwd
map zM chain set preview_script ~/.config/ranger/metadata-lookup.py; reload_cwd
'''

import sys
import subprocess
import json
import yaml
from os.path import exists

# 1. Print metadata if found
mdfile = ".metadata.json"
if exists(mdfile):
    try:
        fname = sys.argv[1].split("/")[-1]
        with open(mdfile, "r") as rf:
            data = json.load(rf)
            if fname in data:
                print("*** METADATA ***\n")
                print(yaml.dump(data[fname]))
                print("****************\n\n", flush=True)
    except Exception as e:
        print(f"Metadata read error: {e}")
        print("****************\n\n", flush=True)

# 2. Call scope.sh to print file preview
args = '" "'.join(sys.argv[1:])
call_scope_cmd = f"~/.config/ranger/scope.sh \"{args}\""
subprocess.run(f"{call_scope_cmd}", shell=True)

```
### Troubleshooting
You should be able to run the script on the command line with `./metadata-lookup.py`.  This should result in an "variable unbound" error as no parameters were given.  If there is any different error message, such as a syntax error, then run `python -V` on the command line. If it does not return a version of python3, then change the first line of the script to `#!/usr/bin/env python3` (and make sure pyyaml was installed in python3 environment).
