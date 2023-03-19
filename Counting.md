카운팅 및 채번 기능을 담당한다.

### Numbering on Cassandra

|구분| 컬럼명 | 타입 | 기타 |
|:---:|:---:|:---:|:---:|
|Partition Key|domain| enum | 대상 도메인 |
|| service | enum | 대상 서비스 |
|| object | varchar | 채번 대상 |
|counter|number|counter | seed |

### Counting on Cassandra
#### `TBD`