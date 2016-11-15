# init プロセス

https://blog.phusion.nl/2015/01/20/docker-and-the-pid-1-zombie-reaping-problem/

## initプロセスとは

* プロセスIDが1のプロセス

## initプロセスの役割(initプロセスに必要な機能)

* initプロセスは自身が死ぬ前にサブプロセスを適切に終了しなければならない

## 親プロセスが死んだ時

* 子プロセスの親がいなくなる

## 子プロセスが死んだ時

## ゾンビプロセス(defunct process)

>  processes that have terminated but have not (yet) been waited for by their parent processes.

Unixでは子プロセスを終了するために親プロセスが明示的に"wait"し、終了状態をcollectする。
終了したが、親プロセスから"wait"されていないプロセス。

## reaping

子プロセスにwaitpid()システムコールを実行し、ゾンビプロセスを終了すること。
大抵のアプリケーションは適切にreapingする。

## orphaned (process)

親プロセスが死に、親プロセスを持たなくなったプロセス。
initプロセスは親プロセスを失ったプロセスの親になる責任がある。
initプロセスは子プロセスとして受け入れたプロセスを適切にreapingする(終了させる)責任がある

## なぜゾンビプロセスはダメなのか？

ゾンビプロセスはカーネルのプロセステーブルのスロットを解放しておらず、このテーブルが満たされると新しいプロセスを生成できなくなる

## Dockerにおけるinitシステム

大抵のプロセスは適切なinitプロセスとして動作するようになっていない。
適切にreapingしない

## initプロセスとしてbashを起動した場合

サブプロセスに適切なシグナルが送られない
bashにSIGTERMを送った場合、コンテナが終了し、サブプロセスにはSIGKILLが送られる。
SIGKILLはtrap出来ないので、プロセスが適切に終了できない。

---

* PID 1 zombie reaping problem
* init process that properly reaps child processes
* This init process is responsible for starting the rest of the system
* defunct process, also known as a zombie process
* Unix is designed in such a way that parent processes must explicitly "wait" for child process termination,
  in order to collect its exit status.
  The zombie process exists until the parent process has performed this action, using the waitpid() family of system calls.
  I quote from the man page: