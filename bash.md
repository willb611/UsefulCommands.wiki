# More of my bash scipts?
Try [my Bitbucket bash repository of scripts](https://bitbucket.org/Will61/bash_scripts)
# Rename all jpg files to pdfs
`for file in `ls | grep jpg`; do echo $file | cut -f 1 -d . | { read myvar; mv "${myvar}.jpg" "${myvar}.pdf"; } done`

# Recursive wc 
`find <PATH> -type f | xargs wc -l`

# Recursive diff summary (i.e. names of files which differ ignoring whitespace)
`diff -rqw`