## 1、数字段形式
```bash
$ for i in {1..5}
do
    echo $i
done

1
2
3
4
5
```

## 2、详细列出（字符且项数不多）
```bash
for i in 1 2 3 4 5
do
    echo $i
done

1
2
3
4
5
```

## 3、对命令输出进行循环
```bash
$cat iplist.txt
	yq-virusnx-01
	syq-virusnx-02
	syq-virusnx-03
	syq-virusnx-04
	yz-virusnx-01
	yz-virusnx-02
$for ip in `cat iplist.txt`
	do 
		echo "——————"${ip}"————start———————————————"
		ssh rd@${ip} "awk '{if (\$8==\"[499]\") {print \$0}}' /home/service/nginx/logs/goods.mlservice.access.2015121015.log"
		echo "——————"${ip}"—————end————————————————"
	done

——————yz-virusnx-01————start———————————————
——————yz-virusnx-01—————end————————————————
——————yz-virusnx-02————start———————————————
[10.8.7.33] [-] [10/Dec/2015:15:24:35 +0800] [POST /goods/goods_info HTTP/1.0] [499] [0] [virus.meilishuo.com/freight/get_freight] [-] [10.8.7.33] [1.000] [10.8.12.94:9999] [-] [goods_id=277963991&fields%5B0%5D=old_repertory] [uid:0;ip:0.0.0.0;v:0;master:0]
——————yz-virusnx-02—————end————————————————


$ for filename in `find . -type f -name "*.txt"`
do
    echo $filename;
done

./f.txt
./a.txt
./file.txt
./b.txt
```

## 4、for(())语法循环（很像C语法，但注意这里是前后双括号）
```bash
$ for((i=1;i<10;i++))
do
    if((i%3==0))
    then
        echo $i
    else
        echo 'null'
    fi
done

null
null
3
null
null
6
null
null
9
```

## 5、seq形式
```bash
$ for i in `seq 1 2 10`
do 
    if((i%3==0))
    then
        echo $i
    fi
done

3
9
```
