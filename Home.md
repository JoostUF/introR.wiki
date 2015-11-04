#Installing R
## Windows
Follow this link to download R: [http://cran.wustl.edu/bin/windows/base/R-3.2.2-win.exe](http://cran.wustl.edu/bin/windows/base/R-3.2.2-win.exe)

## Mac

Program R for mac: visit [https://cran.r-project.org/ ](https://cran.r-project.org/ ) and select “Download R for (Mac) OS X”, and then click to download R-3.2.2.pkg. When download is complete, use 'Finder' to navigate to the downloads folder, click and select 'open' to install.

Doubleclick to open and install R; you can accept all default settings. 

After installation is complete, there will be two 'R' icons on the desktop (i386, 64 bit), either one will work.

### Quick test

After clicking the icon to open the program type: `a = 1` or `a <- 1`, this assigns the value `1` to variable `a`. Then type `a` which is asking R what the value of `a` is.

R should answer with: `[1] 1`

Now type: `a+3`

R should answer with: `[1] 4`

### FAQ

Frequently asked questions (R for Windows) [http://cran.wustl.edu/bin/windows/base/rw-FAQ.html](http://cran.wustl.edu/bin/windows/base/rw-FAQ.html)


### Tutorial

See this tutorial for an introduction of the features: [https://cran.r-project.org/doc/manuals/R-intro.pdf](https://cran.r-project.org/doc/manuals/R-intro.pdf)

### Common problems

In the examples, I am using `setwd` to set the working directory (e.g. `setwd('E:teaching/2015_acg5075_r/introR')` -- will make R look for a file in that directory, so no paths to a file need to be included).

These are general problems:
- long paths with spaces: try making a directory 'higher' in the tree (like /Users/Joost/myRfiles on Mac)
- use of '/' on Windows: if the command doesn't work, try using the backslash, like `C:\myFiles\` 

If `setwd` still doesn't work, you can skip this command all together, and specify file names with the full path (like: `myData = read.csv("E:teaching/2015_acg5075_r/introR/chapter14/dataset.csv")`). If the full path causes problems, try making a folder close to the drive root (like "C:\myRfiles", and load as `myData = read.csv("C:\myRfiles\dataset.csv")`).

