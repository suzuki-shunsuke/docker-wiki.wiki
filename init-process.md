# init プロセス

https://blog.phusion.nl/2015/01/20/docker-and-the-pid-1-zombie-reaping-problem/

## initプロセスとは

* プロセスIDが1のプロセス

## initプロセスの役割(initプロセスに必要な機能)

## 親プロセスが死んだ時

* 子プロセスの親がいなくなる

## 子プロセスが死んだ時

---

* PID 1 zombie reaping problem
* init process that properly reaps child processes