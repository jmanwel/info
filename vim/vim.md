# VIM

### VIM Open files in tabs
Open file1: 
$ vim file1
2.Type, :tabedit file2 , to to edit file2 in a new tab.
3.Type, :tabedit file3 , to to edit file3 in a new tab.

You can also use: $ vim -p file1 file2 file3

### To navigate between tabs:
**Next tab**: :tabn
**Previous tab**: :tabp
**Go to tab i**: <i>gt e.g: Go to tab 2-> 2gt
**First Tab**: :tabfirst
**Second Tab**: :tablast
**List all the tabs**: :tabs
Close Tabs
**Close a current tab**: :tabclose
**Close all expect current**: :tabonly
enter the command mode.
Type, :mksession work.vim . Now, our current session of open tabs is stored in a file namedwork.vim .
Close all the tabs.
$vim -S work.vim
chage /l {{ user }}

**:s/.*/<p>\r&\r<\/p>/** => Wrap the line between <p> and </p>
**:-1s/–/\&mdash;/g**    => Replace every occurrence of the string ‘–‘ by ‘&mdash;’ in the preceding line
**:/user-friendly/m$**  => Move the next line containing the string ‘user-friendly’ to the end of the file
**:/Cons/+1m-2**   => Move two lines up the line following ‘Cons’
**:$r! date "+Data obtained the \%c"** => Add the output of the date command at the end of the file
**:%g/^\s*$/d** => borrar líneas en blanco
**dat** => Delete around an HTML tag, including the tag
**dit** => Delete inside an HTML tag, excluding the tag
**gUw** => Uppercase until end of word (u for lower, ~ to toggle)
**gUiw** => Uppercase entire word (u for lower, ~ to toggle)
**gUU** => Uppercase entire line
**gu$** => Lowercase until the end of the line
**da"** => Delete the next double-quoted string
**+**  => Move to the first non-whitespace character of the next line
**S** => Delete current line and go into insert mode
**W sudo! Tee %** => da permisos de escritura al archivo abierto
**gg=G** => identa todo el documento
**ctrl** + w => borra una palabra hacia atras en insert mode
**ctrl** + o => permite ejecutar un comando de normal mode en insert mode
**W,E,B** => para moverse entre palabras

### Advanced Vim Commands

**:r filename**: Import content from another file with, if files are not in the same directory, provide the full path.
**Ctrl+Z**: Suspend Vim and return to your shell. 
**fg**: Reactivate Vim.
**:! {{command}}**: Run Linux command without exiting Vim.
**:e {{filename}}**: Open another file.
**:bp**: to move to the previous file.
**:bn**: for the next file.
**:bd**: to close the current file.
**%s/old_word/new_word/g**: Replace a word throughout the file.
**:split {{filename}}**: Split your screen horizontally.
**:vsplit {{filename}}**: vertical splits.
Navigate between them using Ctrl+W.
Edit two files side by side with vim -o file1 file2, or vertically with vim -O file1 file2.

```<bash>
#!/bin/bash
threshold=98 # Define the threshold for storage usage (98% in this case)
current_usage=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%') # Get the current disk usage percentage for the root filesystem
# Check if current usage is greater than the threshold
if [ "$current_usage" -gt "$threshold" ]; then
    # Run the specified commands
    rm /opt/logs/a.log
    rm /opt/logs/b.log
    echo "Disk usage is above $threshold%, running cleanup commands." # You can add additional actions or notifications here if needed
else
    echo "Disk usage is below $threshold%, no action needed."
fi
```