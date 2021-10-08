
# 집계함수 - FirstSortedValue 함수  
특정 집계 차원의 지표 중 최대값/최소값에 해당하는 데이터 추출   
https://help.qlik.com/ko-KR/sense/August2021/Subsystems/Hub/Content/Sense_Hub/Scripting/AggregationFunctions/firstsorted.htm  
### trouble shooting   
둘 이상의 결과 값이 지정된 rank에 대해 동일한 sort_weight를 공유하는 경우, 해당 함수는 NULL을 반환   
ex : //BW는 Status 가 배치시간에 중복되어 Null 값이 표시됨.
```
[temp]:
Load
[배치명],
FirstSortedValue([상태값],-[배치시간]) as 최근상태값
Resident [Mart] 
Group by [배치명];
```