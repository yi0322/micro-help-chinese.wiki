如果你使用的是 Linux 控制台（`TERM=linux`），那么 shift-arrows 、 alt-arrows 和 ctrl-shift-arrows 不会被报告给 micro 。不过有一个简单的解决方法。

制作一个叫 `supplemental.kmap` 的文件，包含以下内容。


```
# The following is a map with supplemental key mappings for the linux console.
# Using these mappings will allow distinction between key presses for several
# keys with and without control and shift modifiers.

# These mappings can be loaded with the loadkeys(1) program. Simply run
#   loadkeys supplemental.kmap
# as root to add these mappings to your console. How to make these changes
# permanent depends on your distribution. There are also two ways to make these
# changes permanent: create a keymap which contains this file, or add a job
# which is run on startup and executes the above loadkeys command.

# Debian (or Debian based such as Ubuntu):
#   Add the contents of this file to /etc/console-setup/remap.inc and run
#   "dpkg-reconfigure -u keyboard-configuration" as root. Adding the mappings
#   to the remap.inc file will ensure that the mappings are activated, even if
#   another keyboard layout is chosen at a later time.

# Right
control keycode 106 = F100
shift keycode 106 = F101
control shift keycode 106 = F102
# Left
control keycode 105 = F103
shift keycode 105 = F104
control shift keycode 105 = F105
# Up
shift keycode 103 = F106
# Down
shift keycode 108 = F107

string F100 = "\033[1;5C"
string F101 = "\033[1;2C"
string F102 = "\033[1;6C"
string F103 = "\033[1;5D"
string F104 = "\033[1;2D"
string F105 = "\033[1;6D"
string F106 = "\033[1;2A"
string F107 = "\033[1;2B"
```
(由 Tilde 编辑器中使用的 `supplemental.kmap` 文件修改而成)

然后调用 `sudo loadkeys supplemental.kmap` 来加载该文件。特殊的方向键绑定现在就可以 micro 中工作了。

注意你必须在每次开机时调用 `sudo loadkeys supplemental.kmap` ，所以你可能想制作一个运行该命令的开机启动项。

原始讨论见 #802。 
