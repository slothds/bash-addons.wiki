### Example 1
![Example 1](https://raw.githubusercontent.com/slothds/bash-addons/master/bash-prompt/examples/example1.png)  
  
__.bash_prompt__  
```bash
color_enable="yes"
color_user="-"
color_path="-"
color_char="-"

string_user="\u@\H"
string_path="\W"
string_char="\$"

time_enable="yes"
string_time="\t "
color_time="-"

color_prompt="1;31"
prompt='${string_time} ${color_prompt}${string_user} ${string_path}${string_char}${color_close}'
```
-------------
### Example 2
![Example 2](https://raw.githubusercontent.com/slothds/bash-addons/master/bash-prompt/examples/example2.png)  
  
__.bash_prompt__  
```bash
color_enable="yes"

color_user="0;32"
color_path="0;33"
color_char="6;31"

string_user="\u"
string_path="\w"
string_char="\$"

export PROMPT_DIRTRIM=2

git_enable="yes"
string_git=" (%s)"
color_git="6;36"

if [ ${cmd_exit_status} -gt 0 ];then
    cmd_return="\342\234\227"
    color_cmd="3;31"
else
    cmd_return="\342\234\223"
    color_cmd="3;32"
fi

string_shell=${SHELL##/bin/}
color_shell="0;36"

prompt='${string_time}${string_user}(${string_shell} ${color_cmd}${cmd_return}${color_close}): ${string_path}${string_git} ${string_char}'
```