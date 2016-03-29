# 语法

## 1、while []，此处注意'while [ $min -le $max ]'之间的每处空格
```bash
$ min=1;max=10;\
while [ $min -le $max ]
    do
        echo $min;
        min=`expr $min + 1`;
    done

1
2
3
4
5
6
7
8
9
10
```

## 2、$(())
```bash
$ i=1;\
while(($i<10))
    do
        echo $i;
        i=$((i+1));
    done

1
2
3
4
5
6
7
8
9
10
```

## 3、while与read配合读取文件
key点：控制进程数量
```bash
$ cat a.txt
3
$ cat a.txt | while read line
    do 
        while [ 1 -eq 1 ]
            do
                psNum=`ps -ef | grep "test.php" | grep -v "grep" | wc -l`;
                if [ $psNum -lt $line ]
                then
                    echo $psNum
                    echo '+1'
                    nohup /home/service/php/bin/php test.php &
                elif [ $psNum -gt $line ]
                then
                    echo $psNum
                    echo '-1'
                    ps -ef | grep "test.php" | grep -v "grep" | tail -1 | awk '{print $2}' | xargs kill -9
                else
                    echo $line
                    break
                fi
            done
    done

0
+1
1
+1
2
+1
3
$ ps -ef | grep "test.php" | grep -v "grep"
work     17300     1  0 14:25 pts/0    00:00:00 /home/service/php/bin/php test.php
work     17315     1  0 14:29 pts/0    00:00:00 /home/service/php/bin/php test.php
work     17321     1  0 14:29 pts/0    00:00:00 /home/service/php/bin/php test.php /home/service/php/bin/php test.php
$ echo 1 > a.txt
$ cat a.txt
1
$ cat a.txt | while read line
    do 
        while [ 1 -eq 1 ]
            do
                psNum=`ps -ef | grep "test.php" | grep -v "grep" | wc -l`;
                if [ $psNum -lt $line ]
                then
                    echo $psNum
                    echo '+1'
                    nohup /home/service/php/bin/php test.php &
                elif [ $psNum -gt $line ]
                then
                    echo $psNum
                    echo '-1'
                    ps -ef | grep "test.php" | grep -v "grep" | tail -1 | awk '{print $2}' | xargs kill -9
                else
                    echo $line
                    break
                fi
            done
    done

3
-1
2
-1
1
$ ps -ef | grep "test.php" | grep -v "grep"
work     17300     1  0 14:25 pts/0    00:00:00 /home/service/php/bin/php test.php
```