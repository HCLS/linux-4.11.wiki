# HCLS
HCLS는 리눅스 커널의 가상 파일 시스템과 일부 로컬 파일 시스템(FAT, EXT4, XFS, ...)에 대한 심도있는 이해를 위해 만들어진 조직이다.

## 활동
우리는 조직의 목적을 효율적으로 달성하기 위해 __파일시스템 자료구조__, __사용자 유즈케이스 상 의미있는 코드 루틴__ 을 기준으로 분석을 진행한다. 분석의 산출물은 본 wiki 페이지를 통해 정리되며 아래의 링크를 통해 접근할 수 있다.

## [[HCLS의 역사|HCLS의 역사]]


### 자료구조 정리
[파일시스템 자료구조 보기](https://github.com/HCLS/linux-4.11/blob/master/%E1%84%91%E1%85%A1%E1%84%8B%E1%85%B5%E1%86%AF%E1%84%89%E1%85%B5%E1%84%89%E1%85%B3%E1%84%90%E1%85%A6%E1%86%B7%20%E1%84%8C%E1%85%A1%E1%84%85%E1%85%AD%E1%84%80%E1%85%AE%E1%84%8C%E1%85%A9.pdf)

### VFS 루틴 별 정리
* [[Open|SYSCALL_DEFINE3(open, const char __user *, filename, int, flags, umode_t, mode)]]
* [[Read|SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf, size_t, count)]]
* Write

### 로컬파일시스템 정리
* [[ext2|ext2]]

## 스터디 프로토콜
* 한번에 한 함수(depth)씩 정리
  * 다음 depth의 주석까지만 확인 허용
  * 자료구조의 경우 확인 허용 
* 어떤 하위 depth를 선택할지는 구성원들의 협의하에 결정

## 벌금관리
[[벌금관리 페이지 보기|벌금관리]]