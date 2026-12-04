# list
## 选型
- [全方位对比 Postgres 和 MySQL (2023 版)](https://my.oschina.net/u/6148470/blog/10088145)
- [神仙打架：PG 和 MySQL 到底哪个更好用？](https://www.tuicool.com/articles/AFJ3YnR)
- [MongoDB复制集原理: 复制集容忍失效数](https://developer.aliyun.com/article/64)
- [10 种数据库技术的发展历程与现状](https://my.oschina.net/u/4662964/blog/15956455)
- [2021年，史上最强的数据库资料集合12种数据库的全方位整理](https://github.com/0voice/newsql_nosql_library)

## 原则
参考:
- [亿联银行核心银行系统 TiDB 数据库实践之路](https://www.chainnews.com/articles/164828284690.htm)

数据库的建设思路分为`一上一下`:
- 一上

	将数据库的一些处理工作上升到应用层面去解决，**在数据库层面禁用存储过程、触发器、视图等功能**，让数据库变得轻量化和简单化. 这样做有两个好处：
	1. 减少数据库的压力，让数据库变得更好地满足业务的需求
	1. 让数据库应用层跟数据库层技术进行解耦，让上层的应用不依赖于底层的技术

- 一下

	将数据库的一些分库分表的功能给下放到底层分布式数据库层面来解决，减少一些研发的成本和工作量，让开发者更专注于代码功能的实现，加快项目的上线效率.

## 其他
- [记一次微信数据库解密过程](https://www.freebuf.com/articles/endpoint/195107.html), 也可参考[ppwwyyxx/wechat-dump(**推荐**)](https://github.com/ppwwyyxx/wechat-dump)

## 时序db
- [华为自用的时序数据库开源啦，来看看水平怎么样？](https://www.huaweicloud.com/news/2024/20240709153958154.html)
- [Time Series DBMS排名](https://db-engines.com/en/ranking/time+series+dbms)
- [VictoriaMetrics：每数据点仅 0.4 字节，Go 如何写出世界级时序数据库](https://mp.weixin.qq.com/s/AYHkHKzNBn668HfM_iessg)

## 大数据
- [《大数据理论与实践》课程学习材料仓库](https://github.com/ForceInjection/Big-Data-Theory-and-Practice)

## kv
- [Tendis : 一套完全兼容Redis 协议、数据全量落盘的分布式KV 存储](https://mp.weixin.qq.com/s/8N1PyJhk4ezua-ALLC65Qw)

## next db
### OceanBase
- [蚂蚁金服庆涛：OceanBase支撑2135亿成交额背后的技术原理](https://blog.51cto.com/u_14164343/2344929)

### badger
- [KV 存储引擎 - Badger源码分析](https://www.modb.pro/db/124963)

### polardb
- [PolarDB PostgreSQL更新路计划](https://github.com/ApsaraDB/PolarDB-for-PostgreSQL/tree/POLARDB_11_STABLE/docs/zh/roadmap)
- [十年磨一剑，云原生分布式数据库PolarDB-X的核心技术演化](https://mp.weixin.qq.com/s?__biz=MzkwOTIxNDQ3OA==&mid=2247579604&idx=1&sn=65a728b33d7ef37de351415933861cad)

### GaussDB
- [分布式数据库技术的演进和发展方向](https://my.oschina.net/u/4526289/blog/11049010)

### 分区表
- [TiDB：分区表使用的实践经验和技巧](https://tidb.net/blog/0515deee)

## tools
- [GoNavi](https://github.com/Syngnat/GoNavi)

	```bash
	# sudo apt install -y libgtk-3-0 libwebkit2gtk-4.1-0 libjavascriptcoregtk-4.1-0
	# ln -sf /usr/lib/x86_64-linux-gnu/libwebkit2gtk-4.1.so.0 /usr/lib/x86_64-linux-gnu/libwebkit2gtk-4.0.so.37
	# ln -sf /usr/lib/x86_64-linux-gnu/libjavascriptcoregtk-4.1.so.0 /usr/lib/x86_64-linux-gnu/libjavascriptcoregtk-4.0.so.18
	```
## 分布式事务
- [分布式事务终极指南：TCC 和 Saga](https://mp.weixin.qq.com/s/Wdawwr5fEV0GKNOz0JKK7Q)

## 练手
- [MiniOB](https://github.com/oceanbase/miniob)

## 备份
- [databasus](https://mp.weixin.qq.com/s/htHHt9KZa5BqZa7QMeRElw)