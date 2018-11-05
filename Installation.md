# It is very simple to install DremJS.
## Just follow these steps!

### Step 1
Go to the repository and click "Clone or Download". From here, you will then click "Download ZIP".

### Step 1.1
If you do not already have MiniWeb, please download it [here.](https://sourceforge.net/projects/miniweb/) MiniWeb is an HTTP server for Windows. This is recommended since Windows doesn't support Apache2. If you have Linux feel free to use Apache2 instead.

**_NOTE (BUG): If you use the MiniWeb solution, then the 404 Crash Handler will be unable to run. We are currently trying to find a workaround to this_**

**NOTE:** Apache2 use is untested. More than likely, there will be no bugs there, except maybe the same problem with MiniWeb.


### Step 2
Remove the index.htm and icon.ico _<verify>_ files inside the MiniWeb folder. Then, copy all the files inside the DremJS ZIP file.

### Step 3 (optional)
If you want to access DremJS from the outside world, allow port 8000 on your router.

### Step 4
Start your server. If all goes well, DremJS will start when you go to your ip (example: 128.0.0.1:8000)

# DremJS Updates Frequently
Because DremJS updates very frequently, you may want to also know how to [update](https://github.com/sparrdrem/DremJS/wiki/Updating) it.