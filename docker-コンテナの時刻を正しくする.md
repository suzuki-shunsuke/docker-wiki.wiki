python:3.6.1のコンテナを起動した直後だと時刻がずれていた。

```
❯ docker run --rm -ti python:3.6.1 bash                    
root@fb4524d9ed26:/# date                  
Sat May 20 16:02:35 UTC 2017                       
```

これをNTPサーバを使って正しい時刻にしたい。