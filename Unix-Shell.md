### Capture Command Output in Array
Note that more simplistic approaches don't address parsing command output that contains spaces or wildcards.
This approach is from [https://www.baeldung.com/linux/reading-output-into-array](https://www.baeldung.com/linux/reading-output-into-array), and works in Bash including older versions on macOS.  
`IFS=$'\n' read -r -d '' -a my_array < <( COMMAND && printf '\0' )`  
example:
```
    IFS=$'\n' read -r -d '' -a dbFiles < <(
            ls "$dbDir"/aamfetch "$dbDir"/aamfetch_* | grep -E "/aamfetch(_\d+)?$" &&                          \
            printf '\0')
```