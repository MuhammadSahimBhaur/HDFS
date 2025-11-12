# Hadoop Distributed File System
To initialize use the following commands if the version is Hadoop 2.X:
```sh
$HADOOP_HOME/sbin/start-all.sh
```

# Java Process Status
When using the following command all the processes related to HDFS pop up. This command lists all the JVM's running on localhost.
```
jps
```

# Create a folder in the home folder
The following commmand creates a command in the distributed file system.

⚠️ Do note that the `hdfs dfs` double use of "dfs" and the use of `bin` instead of `sbin` from  the previous shell command. 
```sh
$HADOOP_HOME/bin/hdfs dfs -mkdir myfolder
```
We can also use  `-ls` to list all the files in HDFS. We can also skip the "$HADOOP_HOME/bin" because path is added to the $PATH.
```sh
$HADOOP_HOME/bin/hdfs dfs -ls /user/bigdata
```

# Using python to interact with HDFS
The following script shows python being used to achieve the same goal as `hdfs dfs -ls /user`:
```py
#!/usr/bin/env python3

from snakebite.client import Client

client = Client("localhost", 9000) # opens RPC connection to the NAMENODE
for x in client.ls(['/user']): ## gets directories under the "/user"
 print(x)
```
To execute the file we use the `chmode` funciton which stands for "change mode". 
```bash
u = user (the file’s owner). (Others: g=group, o=others, a=all)
```
We add (`+`) the execute permission (`x`) to the user to be able to execute it.
```bash
+x = add execute permission. (x=execute, r=read, w=write; + add, - remove, = set exactly)
```


