`문제상황` : 

✔ 서울시 공공API 안내 문서와 다르게 원하는 데이터를 선택적으로 요청할 수 없었음 (전체 데이터 통째로 요청/응답 만 가능)

✔ 서비스 기획 상 5분마다 제공되는 데이터를 저장하여 통계 산출이 필요함에 따라 다량의 데이터 핸들링이 필요했음

`해결방안` : 원하는 데이터만 추출하여 저장하고 스케줄러를 통해 저장/삭제/관리 하였다. 

또한 변동 주기가 긴 데이터는 Redis에 저장하고 조회하여 DB병목을 줄이고자 하였다.

Scheduler를 활용하여 서울시 49개 스팟 마다 document 객체로 받아 원하는 데이터만 추출하여 db 저장 (약 13만건 / 일 1만 4천건 수집)
저장된 데이터를 바탕으로 원하는 통계를 낼수 있는 native query를 작성하여 결과값을 산출

통계 값 리턴 시 DB 병목현상을 해결하기 위해 연산 데이터 table을 분리하는 1안과 전체 데이터 table에서 바로 조회 하는 2안 중에 어느 것이 더 효율적인지 / 일주일 누적데이터가 약 10만 row정도의 볼륨으로, 대량 데이터를 어떻게 관리할 지 논의

1차 통계 산출 이후 일정 시간(일주일)동안 변동이 없는 통계는 Redis에 저장하여 호출하도록 하고, 실시간으로 변경 및 제공되는 데이터는 전체 데이터 table에 조회 요청 하는 방향으로 결정
Scheduler로 10일 이전 데이터는 삭제하여 무한정으로 데이터가 쌓이는 것을 방지

지난 평일 가장 혼잡했던 곳 Top 3
```sql
select week(now()) as ww, a.gu_nm, a.area_nm, sum(a.score1) as score_sum
from (
select area_nm, gu_nm,
case
when area_congest_lvl = '여유' then 1
when area_congest_lvl = '보통' then 3
when area_congest_lvl = '붐빔' then 6
when area_congest_lvl = '매우 붐빔' then 10
end as 'score1'
from spot_data sd
where ppltn_time between date_format(date_sub(now(), interval 5 day), '%Y-%m-$d 00:00:00') and date_format(date_sub(now(), interval 1 day), '%Y-%m-%d 23:59:59')
) as a
group by area_nm
order by score_sum desc
limit 3;
```

지난 주말 가장 혼잡했던 곳 Top3
```sql
select week(now()) as ww, a.gu_nm, a.area_nm, sum(a.score1) as score_sum
from (
select area_nm, gu_nm,
case
when area_congest_lvl = '여유' then 1
when area_congest_lvl = '보통' then 3
when area_congest_lvl = '붐빔' then 6
when area_congest_lvl = '매우 붐빔' then 10
end as 'score1'
from spot_data sd
where ppltn_time between date_format(date_sub(now(), interval 2 day), '%Y-%m-$d 00:00:00') and date_format(date_sub(now(), interval 1 day), '%Y-%m-%d 23:59:59')
) as a
group by area_nm
order by score_sum desc
limit 3;
```

최근 한시간동안 인구가 가장 많이 급증/급감한 곳 (실시간성을 반영한 데이터)
```sql
with table1 as (select gu_nm, area_nm, round(avg((area_ppltn_max + area_ppltn_min) / 2)) as ppltn_avg1 from spot_data
where ppltn_time between date_sub(now(), interval 155 minute) and date_sub(now(), interval 95 minute)
group by area_nm), table2 as (select area_congest_lvl ,area_nm, round(avg((area_ppltn_max + area_ppltn_min) / 2)) as ppltn_avg2 from spot_data
where ppltn_time between date_sub(now(), interval 95 minute) and date_sub(now(), interval 35 minute)
group by area_nm)
select row_number() over(order by round(abs((table2.ppltn_avg2 - ppltn_avg1) / ppltn_avg1) * 100, 2) desc) as row_num, table1.gu_nm, table2.area_congest_lvl, table1.area_nm, (table2.ppltn_avg2 - table1.ppltn_avg1) as plus_minus, round(abs((table2.ppltn_avg2 - ppltn_avg1) / ppltn_avg1) * 100, 2) as increase_rate
from table1
join table2 on table1.area_nm = table2.area_nm
order by increase_rate desc
limit 5
;
```