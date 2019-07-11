Welcome to the tolua_runtime wiki!

# 配置mingw<br>

下载http://msys2.github.io/ <br>
64位
http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20150916.exe  <br>

pacman --needed -Sy bash pacman pacman-mirrors msys2-runtime  <br>
安装 <br>
关闭所有 MSYS2 shell，然后运行 autorebase.bat <br>

pacman -Su  <br>
安装  <br>
pacman -Sl | grep gcc  <br>
可以看到以下: <br>
mingw32 mingw-w64-i686-gcc 5.3.0-2 <br>
mingw32 mingw-w64-i686-gcc-ada 5.3.0-2 <br>
mingw32 mingw-w64-i686-gcc-fortran 5.3.0-2 <br>
mingw32 mingw-w64-i686-gcc-libgfortran 5.3.0-2 <br>
mingw32 mingw-w64-i686-gcc-libs 5.3.0-2 <br>
mingw32 mingw-w64-i686-gcc-objc 5.3.0-2 <br>
mingw64 mingw-w64-x86_64-gcc 5.3.0-2 <br>
mingw64 mingw-w64-x86_64-gcc-ada 5.3.0-2 <br>
mingw64 mingw-w64-x86_64-gcc-fortran 5.3.0-2 <br>
mingw64 mingw-w64-x86_64-gcc-libgfortran 5.3.0-2 <br>
mingw64 mingw-w64-x86_64-gcc-libs 5.3.0-2 <br>
mingw64 mingw-w64-x86_64-gcc-objc 5.3.0-2 <br>
msys gcc 4.9.2-6  <br>
msys gcc-fortran 4.9.2-6  <br>
msys gcc-libs 4.9.2-6  <br>
msys mingw-w64-cross-gcc 4.9.2-3   <br>

同样  <br>
pacman -Sl | grep make 可找到对应mingw-make 安装包  <br>
 
安装  <br>
pacman -S mingw-w64-i686-gcc   <br>
pacman -S mingw-w64-x86_64-gcc    <br>
pacman -S mingw-w64-i686-make    <br>
pacman -S mingw-w64-x86_64-make  <br>
pacman -S make   <br>

**注意:msys2 32位和64位是分开的两个环境，32位比如安卓用mingw32_shell.bat编辑。64位用mingw64_shell.bat编译**