## Quick install command (no options)

Copy and paste this into a terminal for a one-command install: 

```sh
URL="https://github.com/RedBearAK/toshy/archive/refs/heads/main.zip" && FN="toshy_$(date +%Y%m%d_%H%M)" && cd ~/Downloads && (curl -L "$URL" -o "$FN.zip" || wget "$URL" -O "$FN.zip" || { echo "Download failed."; exit 1; }) && mkdir -p "$FN" && python3 -m zipfile -e "$FN.zip" "$FN" || { echo "Extract failed. No python3?"; exit 1; } && cd "$FN/toshy-main" && (./setup_toshy.py install || echo "Setup script execution failed.")
```

This doesn't give you a chance to use any of the installer options (unless you manually edit the command), but if it doesn't work you can just re-run the downloaded installer again the usual way, with appropriate options. See below for details about what the command does. 

## Explanation of the command sections

1. **Sets URL and Filename**: The `URL` variable is set to the location of the GitHub zip file, and `FN` is set to a timestamped filename to ensure uniqueness. 

```sh
URL="https://github.com/RedBearAK/toshy/archive/refs/heads/main.zip" && FN="toshy_$(date +%Y%m%d_%H%M)"
```

2. **Change Directory**: Changes to the `~/Downloads` directory to manage file downloads. 

```sh
cd ~/Downloads
```

3. **Download File**: Attempts to download the latest zip file using `curl`. If `curl` is not available, it uses `wget`. An error message is displayed if both methods fail. 

```sh
curl -L "$URL" -o "$FN.zip" || wget "$URL" -O "$FN.zip" || { echo "Download failed."; exit 1; }
```

4. **Create Directory and Extract**: Creates a directory with the same name as the timestamped file and uses Python to extract the zip file contents into this directory. If there's no Python 3.x on the system, this will fail. 

```sh
mkdir -p "$FN" && python3 -m zipfile -e "$FN.zip" "$FN" || { echo "Extract failed. No Python 3?"; exit 1; }
```

5. **Navigate and Install**: Changes into the directory containing the extracted project files (`toshy-main` within the timestamped folder) and runs the installation script. 

```sh
cd "$FN/toshy-main" && (./setup_toshy.py install || echo "Setup script execution failed.")
```
