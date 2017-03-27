# Install

# Configure

# Start

## 1.0 start the redis

> [设置REDIS及REDIS SENTINEL](https://github.com/JiangLiNSCC/eHPC/wiki/Build-a-no-single-point-failure-system-with-redis-and-supervisor)

在 doc 中设置 redishosts ， 然后在master 节点运行 startredis.sh

## 2.0 run worker 

```
supervisorctl start runworker
```

## 3.0 运行 web server

```
supervisorctl start run_server
```
