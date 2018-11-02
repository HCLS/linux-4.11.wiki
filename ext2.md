# ext2

## 기본 개념
* block
  * 디스크 공간을 연속된 logical block으로 나눈 것
* block group
  * 블록은 블록 그룹으로 나뉨
  * 각각의 블록 그룹은 블록 그룹 서술자 테이블과 슈퍼블록의 복사본을 포함하고 있으며, 모든 블록 그룹은 블록 비트맵, 아이노드 비트맵, 아이노드 테이블을 포함하고 있고, 마지막으로 실제 데이터 블록을 포함함. 가능한 하나의 파일 데이터는 하나의 블록 그룹에 맵핑됨
 
  ![ext2 disk layout](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/httpatomoreillycomsourceoreillyimages9320.png)
* inode
  * 파일, 디렉토리, 심볼릭 링크 등을 표현하는 자료구조
  * 각 블록그룹은 자신의 그룹에 속한 아이노드의 정보를 가지고 있음