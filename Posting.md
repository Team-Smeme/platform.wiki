글 작성 행위를 플랫폼화한다.

### 설계
#### metadata on MySQL
|컬럼 명| 타입 | 기타 |
|:---:|:---:|:---:|
| id | varchar | pk (auto_increment) |
| service | enum | pk |
| kind | enum | pk |
| writerId | varchar | userId |
| createdAt | bigint | |
| updatedAt | bigint | |

#### real data on cassandra
|구분| 컬럼명 | 타입 | 기타 |
|:---:|:---:|:---:|:---:|
|Partition Key|service| varchar |대상 service|
||partition_id| varchar |파티션 구분자 <br> `slot`-`writerId`-`writingId`|
|Clustering Key|kind| varchar |글 종류 |
|columns|data|varchar |글 데이터|
||content|varchar |미디어 (확장)|

- kind asc
- id desc

#### Partitioning
- 사용 Service 를 기준으로 파티셔닝되어진다.
  - ex. snim
- 글쓴이 (writer) 를 기준으로 파티셔닝되어진다.
  
#### Clustering
- 글쓴이 (writer) 가 작성한 글의 종류에 맞춰 군집화된다.
- id 는 desc 로 최신 순으로 정렬되어진다.

#### data
``` 
{
  "title" : String,
  "body" : String
}
```