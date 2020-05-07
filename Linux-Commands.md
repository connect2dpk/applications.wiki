
**Find List of files in a directory and there sizes on the disk**

`find *.log -exec du -h {} \;`

**Commonly used commands**

date, history , ping www.google.com, curl, touch, mkdir, cp -r, head, tail, top(to view system app)

**Read file content**

`cat server.json`

**history**

`!94 (where 94 is the history item)`

`control + r (to search in your history)`

**grep**
* `grep -v (to filter out)`

**Copy remote to local**

`rsync` 

**calendar**

* cal
* cal 2019

**Calculator**

bc (to back -> quit)

echo 2 + 3 | bc

**View a file content**

less file_name (shift+g to go to the end)

**Keyboard shortcuts**

* ctrl+a : To go to the beginning of the text 
* ctrl+e: To go to the end of the text
* ctrl+l or cmd+l : To clear the screen

**Brace expansion : Multiple Options**

* echo test{1..10}
* mkdir test{1..10}

**View Log and reformat output**

* `grep "hello" 20191005.log | cut -b 70- | awk {'print $15'} | grep -v 'garbage' | sed 's/"//g | sed 's/,//g'`
* `grep "hello" 20191005.log | cut -b 70- | awk {'print $15'} | grep -v 'garbage' | sed 's/"//g | sed 's/,//g' | sort | uniq -c`


* awk is column based String algorithm
* sed is used for String manipulation using regex(g is for global)
* sort is for sorting, uniq is for unique and -c is for count


