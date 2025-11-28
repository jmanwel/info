# Commands

## Poweshell commands

| Command | Description 
|:--------------:|:--------------:
| ipconfig /release | Release DHCP IP Address.
| ipconfig /renew   | Renew DHCP IP Address.
| {{ command }} \| findstr {{ value }}   | Just like grep.
| getmac    | Show mac address associated.
| {{ command}} \| clip   | Redirect output to clipboard.
| netsh wlan show wlanreport    | Wireless report.
| netsh wlan show interfaces    | Wireless interfaces status.
| netsh interface show interface    | Wireless interfaces status.
| netsh advfirewall set allprofiles state {{off-on}} | Toogle windows fw.
| tasklist  | List active tasks.
| tasklist \| findstr script | Filter active tasks.
| taskkill /f pid xxxx  | Kill a process by pid.
| netsat -af    | Show open ports.
| netsat -o | Show port number.
| netsat -e -t 5    | Show statistics each 5''.
| route print   | Show routing table.
| route add {{ x.x.x.x }} mask {{ x.x.x.x }} {{ gw }}   | Add a new route to routing table.
| route delete {{ x.x.x.x }}    | delete indicated route.
| shutdown /r /fw /f /t 0   | restart into system BIOS.
| assoc     | Show files binded to an application (only in cmd).
| type  |.
| copy  | copy.
| move  | cut.
| md    | create a new directory.
| xcopy | copy all directory tree.

## Shell commands

| Command | Description 
|:--------------:|:--------------:
| pushd | pushd/{{ path }} switch current directory to {{ path }}, saving the prev directory to popd.
| popd | Removes the top directory from stack and changes the current directory back to it.
| hostnamectl set-hostname {{ hostname}}    | Change hostname.
| curl ifconfig.me  | get public IP.
| command1; command2    | run commands sequentially
| command1 && command2    | if command1 fails wont run command2
| command1 || command2    | if command1 fails run command2
| column -s ',' -t data.csv | show tabular data from the file , separated values
| truncate -s 0 file.txt    | removes all data from file.
| mkdir -p dir/dir1/subdir1, dir2, dir3/subdir3 | create nested directories
| ps -u {{ user_name }} | list process by user
| ps -eFH   | list process (Full)
| lsof -i tcp   | List open files by protocol
| lsof -i 80    | List open files by port
| lsof -c {{ command }}     | List open files by command
| sed 's/{{old_text}}/{{new_text}}/' {{fileName}} | Replace the first occurrence of each line
| sed 's/{{old_text}}/{{new_text}}/g' {{fileName}}    | Replace the all occurrences
| sed -i 's/{{old_text}}/{{new_text}}/g' {{fileName>}} | Replace all occurrences & modify the original file
| sed 's/apple/orange/'file.txt | Replace the word "apple" with "orange" in a file
| sed '/error/d'file.txt    | Delete lines containing a specific pattern "error"
| sed '/start/i\New line to insert'file.txt | Insert a new line before a pattern match before lines containing "start".
| sed 's/cat/dog/g' file.txt    | Perform a global substitution of a pattern "cat" with a replacement "dog"
| sed -i 's/old/new/g' file.txt | In-place editing: Modify a file directly by saving changes without creating a separate output file.
| sed '/^$/d' input.txt | Removing Empty Lines.
| sed '{{lineNumber}} i\{{text}}' {{fileName}}  | Insert text at a specific line number.
| sed '{{lineNumber}}d' {{fileName}}    | Delete a specific line number.
| sed '/{text_or_regex}}/d' {{fileName}}    | Delete based on text/regex.
| sed -i "/^ *$/d" {{ archivo }}    | Delete empty lines.
| sed -n '/{{search_text}}/p' {{file}}  | Print lines that match a text/pattern.
| sed '/{{conditional_text}}/s/{{old_text}}/{{new_text}}/' {{file}} | Conditional replacement.
| .,$s/^/#/g    | Comment all lines (VIM).
| 11,17$s/^/#   | Comment fom 11 line to 17 (VIM).
| awk '/text_or_pattern/ { action }' {{file}}   | Print specific columns containing a text/pattern.
| {{linux_command}} \| awk { print $columnNumber, $columnNumber }  | Print specific columns with input from the command
| awk '{ print $columnNumber, $columnNumber}' {{file}}  | Print specific columns from a file.
| awk -v threshold=80 '$2> threshold { print $0}' scores.txt    | Assigns a value to a variable.
| find {{target_directory_path}} -user {{userName}} | Find files by specific user.
| find {{target_directory_path}} -perm {{octalNumber}}  | Find files by permissions
| find {{target_directory_path}} -size {{+/-size}}  | Find files by size.
| find {{target_directory_path}} -type l -name "symbolic_link_name"   | locates directories
| find {{target_directory_path}} -type f  | Find files by type (f: file, d: directory).



### Examples:
    df -h | awk 'NR>1 {print $5,$6}' | sort -rn
    awk '{ ipcount[$1]++ } END { for (ip in ipcount) print ip, ipcount[ip] }' access.log

### AWK parameters:
- F - Field separator.
- NF — Number of Fields: total fields in the current line.
- NR — Number of Records: total records processed.
- RS — Record Separator: delimiter for records (default is a new line).
- OFS — Output Field Separator: separator for fields’ output (default is one whitespace).
- ORS — Output Record Separator: separator for records’ output (default is a new line).

use different separator for password file: awk -F: ‘{print $1}’ /etc/passwd
use begin+end print table format:
    awk -F, ‘BEGIN {printf("%s %8s %15s %20s \n", “languagage”, “type”,”app”,”difficulty”)} {printf(“%5s %15s %15s %15s\n”, $1, $2, $3, $4)} END {printf (“total rows %5s\n”, NF)}’ awk.txt

condition filtering
    using if statement: awk -F, ‘{if ($4 ==”easy” ) {printf “%s %s %s %s\n”, $1 ,$2, $3, $4} }’ awk.txt
    or use ~: awk -F, ‘$4 ~ /easy|medium/ {printf “%s %s %s %s\n”, $1 ,$2, $3, $4} ‘ awk.txt


## Show Date and time in History

To view date and time on command history, use HISTTIMEFORMAT and choose how you want the date to be displayed.

HISTTIMEFORMAT="%d-%m-%y %r " history
%d – Day
%m – Month
%y – Year
%T / %r – Time in 24/12 hours format

Set it permanently, add in .bashrc: export HISTTIMEFORMAT="%d-%m-%y %r "

Efficient File Searching with `find` and `grep`

find . -name “*.txt”

However, if you’re looking for a particular file, such as `surnames.txt`, combining `find` with `grep` proves invaluable. Here’s how you can streamline the search:

find . -name “*.txt” | grep “surnames.txt”

Managing Dynamic DNS with No-IP

Managing dynamic DNS is crucial for users with frequently changing IP addresses. I explored No-IP, a service that allows you to associate a dynamic IP address with a domain name. The beauty of No-IP is that it eliminates the need to purchase a traditional domain name by providing a No-IP subdomain instead. This approach simplifies the process and reduces costs. For more information, visit [No-IP](https://www.noip.com/login).