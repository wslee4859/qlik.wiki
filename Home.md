Welcome to the mis wiki!

[목차](https://github.com/wslee4859/mis/wiki/%23%EB%AA%A9%EC%B0%A8-%EB%A7%8C%EB%93%A4%EA%B8%B0)
[01.스크립트 문법](#01.스크립트-문법)

***

## 01. 스크립트 문법

1. [pick match 로 if, else if, else 문 구현하기](https://github.com/wslee4859/mis/wiki/pick-match-%EB%A1%9C-if,-else-if,-else-%EB%AC%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0.) 
2. [pick match 로 if, else if, else 문 구현하기](mis 업무관련) 

### 기준년월 구하기
```
Calendar:
LOAD Distinct Num#(Date(YMD,'YYYYMM')) As 기준년월
;
LOAD
    $(varMinDate) + Iterno()-1 As Num,
    Date($(varMinDate) + IterNo() - 1) as YMD
    AutoGenerate 1 While $(varMinDate) + IterNo() -1 <= $(varMaxDate)
;

Let CNT = NoOfRows('Calendar');
```


