
```
API调度过程

首先必须解析catalog文件，更新全局表结构数据。

Create Table
1. 解析create语句之后，调用catalog里的建表函数（先建文件夹和基本文件，在更新catalog文件将表结构存储进去）

Drop Table
1. 直接调用catalog里的删表函数（将整个文件夹删除）

Create Index
1. 更新catalog，先调用Record模块中线性扫描函数，返回整个表的列表，在api中调用过滤函数，形成只有（value，block）的列表，循环调用Index的单条插入函数，生成新的index tree

Drop Index
1.更新catalog，调用index模块里的drop函数执行对应index文件删除。

Insert 语句
1.没有非index的unique字段：（即所有unique字段都有index），循环调用Index模块的search函数，查找有index的字段中是否包含重复项，如果有，返回插入失败，如果没有，调用Record的插入函数，返回对应的tuple（报告插入record的block号），循环调用Index插入函数，对每个index做插入。
2.有非index的unique字段：先调用Record模块的带或的线性扫描函数（条件为所有unique字段），确定是否有重复项，如果没有重复字段，调用Record的插入函数，返回插入的tuple，之后对每条index做插入。

Select 语句（0个条件和1个条件和多个条件）
1.0个条件，调用record的线性扫描函数（传入filterList为空）
2.1个条件，该条件为index项，先调用index模块的search函数，返回符合条件的node列表，调用Record模块根据index查找函数，返回查找结果。
3.1个条件，该条件为非index项，直接调用Record模块的条件为与线性扫描函数（附带条件），返回查找结果。


Delete（不带条件的和带一条条件的）
1.不带条件时：调用record的重建函数及每个index的重建函数。
2.带条件且条件为index项时，先调用index模块的查找函数，再调用record模块的根据index删除函数，返回被删除的tuple list，再对每个index调用删除函数。
3.待条件且条件不为index项时，先调用record模块的线性扫描删除函数，返回删除的tuple，再对每个index调用删除函数。

execfile 

quit







数据结构
1. 全局表结构
struct Table
{
string table_name;
vector<Attribute> attr_list;
public:
Attribute GetAttribute(string attribute_name);
vector<string> GetIndexes();
vector<string> GetAllIndexes();
vector<string> GetUnique();
vector<string> GetAllUnique();
};

typedef vector<Filter> FilterList;

typedef pair<int,vector<string>> Tuple;
typedef vector<Tuple> TupleList;

typedef pair<int,string> IndexPair;
typedef vector<IndexPair> IndexPariList;

Record:
int InsertRecord(Table table,Tuple tuple);
TupleList SelectRecordLinearOr(Table table,FilterList filters);
TupleList SelectRecordLinear(Table table,FilterList filters);
TupleList SelectRecordByList(Table table ,string attr_name,IndexPairList pairs);
int DeleteRecordAll(Table table);
TupleList DeleteRecordLinear(Table table,Filter filter);
TupleList DeleteRecordByList(Table table,string attr_name,IndexPairList pairs);

Index:
int CreateIndex(Table table,string attr_name);
int InsertIndex(Table table,string attr_name,IndexPair pair);
IndexPairList SelectIndex(Table table,string attr_name,Filter filter);
int DeleteIndex(Table table,string attr_name,IndexPair pair);
int DropIndex(Table table,string attr_name);
int RecreateIndex(Table table,string attr_name);

```