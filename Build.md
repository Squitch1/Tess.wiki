**You need [Git](https://git-scm.com/), [Nodejs](https://nodejs.org), [npm](https://www.npmjs.com/) and [Python](https://www.python.org/) (>=3.6).**<br>
***On Windows, you also need [Windows Built Tools](https://github.com/felixrieseberg/windows-build-tools).<br>
On MacOS, an installed version of [XCode](https://developer.apple.com/xcode/) is needed.***
<br>
<br>

Clone the project and switch to folder:
```bash
git clone https://github.com/SquitchYT/Tess && cd Tess/
```

Install dependencies with [npm](https://www.npmjs.com/):
```bash
npm i
```

Build package:
```bash
npm run build
```
***Replace `build` by `build-win` on Windows and `build-mac` on MacOS***

Launch Tess:
```bash
npm run test
```
The executable will be located here:
* Linux `dist/linux-unpacked`
* Windows `dist/win-unpacked`
* MacOS `dist/mac-unpacked`

