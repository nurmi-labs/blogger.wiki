## grep

recursively dump words from a directory

```sh
$ grep -o -E -r "\w+('\w+)*" directory | sort -u -f > output
$ cut -d : -f2 output | sort -u -f > words
$ 
```

print characters surrounding matched _PATTERN_ using extended regular expressions

`grep -o -E '.{0,10}string.{0,10}' myfile`