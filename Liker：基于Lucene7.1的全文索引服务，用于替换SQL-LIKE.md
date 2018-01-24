## 设计背景
工作中遇到这种情况，mysql中有一张表，存储了数千万条数据，但是又必须要对某些列做模糊匹配，考虑到用like查询效率十分低下，但是又不想使用solr等重量级服务，于是使用Lucene7.1类库实现可一个简单的全文索引服务，用于替换SQL LIKE。
## 主要功能
删繁就简，围绕核心需求（替换SQL LIKE）主要提供以下功能：实现索引的增删改查，并http接口和thrift接口对外屏蔽实现细节。
## 安装部署
通过mvn install命令可打包成一个可执行jar，通过java -jar Liker-1.0.0.jar即可启动程序，http服务绑定80端口，thrift服务绑定81端口，通过SystemConfig.properties配置文件可修改端口；通过http://127.0.0.1/swagger-ui.html ，即可查看在线api文档。
## Http接口示例
### 1. 新建索引
```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '[{
	"doc": {
		"fields": [{
			"fieldName": "id",
			"fieldValue": "123456",
			"indexed": false
		},
		{
			"fieldName": "name",
			"fieldValue": "你好，世界！",
			"indexed": true
		}]
	},
	"type": "Add"
}]' 'http://127.0.0.1/addIndexTask'
```
type为任务的类型，Add即创建索引、Update为修改索引、Delete为删除索引；doc文档，相当于mysql表中的一行、一条记录，doc中包含的field，相当于mysql 表中的列（主要是需要模糊匹配的列以及主键），若indexed为true，则会进行分词、索引但不存储（存储原值没有意义，例如需要模糊匹配的列），若indexed为false，则会进行不分词、不索引但存储（例如主键）。
### 2.修改索引

### 3.删除索引
### 4.全文检索