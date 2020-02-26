Feature:
can specify cpu usage threshold and run time threshold.
for exameple: cpu usage threshold: 80, run time threshold: 200 minutes.
can use parameters to change them, when run the monitor tools.

Implimentation:
1) Use "who" command to get the users login ttys.
the result of "who" as the follow:
yang.zilie  pst/1  date_time
cheng.xiaoming  pst/2  date_time

2) Use "top -b -n 1" command to get thread information.
Notice: if the user name more than 8 characters, will display the first eight only.
pick up the threads that the cpu and run time exceed the threshold.

3) Use "ps -p $PID  ruser=userForLongName " to get the full user name.
Notice: sometimes, the result is blank, because the thread maybe over.

4) Use "echo \“$sessage_str\” \| write username  pst/xx" command to print warning information to users terminals.

Notice: some abnormal thread's user maybe exit the terminals, but they thread running yet. we can't print warning message to them for this case. So need to record this information, and kill those abnormal thread manual.

