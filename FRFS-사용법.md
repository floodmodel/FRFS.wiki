 
> [**행정구역 홍수위험전망시스템 (FRFS : Flood Risk Forecasting System)**](http://210.92.123.198:8080/golden1a/index_v2020.html?lensfile_kst=2016-10-03%2009:00:00.000)

## 메인화면

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure5_1.PNG)


* 메인화면은 지도창, 날짜선정, 예보일자, 예보상황표 등으로 구성된다.
* 현 화면은 KST기준으로 2016년 10월 5일 오전 (04:00)에 발령된 상황을 나타낸다.
 
1. 예보일 선택 : 날짜 선택 창 popup - 2016, 2017, 2019, 2020년  여름철 분석 가능 (검은색/회색 : 자료 유/무 의미)
2. 보조메뉴 : 보조 기능에 대한 메뉴 제공
3. 현재 선택된 예보 시점
4. 예보 시점 변경 키 : 오전, 오후로 한 단계씩 변경
5. 예보 상황표 헤더 : 화살표는 정렬 기능, 행정구역명, 날짜별 예보 단계 표출
6. 예보 단계 표시 의미 : 10/6일 "관심(유출)"은 포항시내 하천지점에서의 유출량이 관심단계, 10/7일 "관심"은 포항시내 강우량이 관심단계 
    - 호우위험 매트릭스와 지자체내 지점별  홍수위험 매트릭스의 위기경보단계의 판단 결과가 같을 경우 홍수위험 매트릭스의 판단결과로 표출됨
    - "(유출)"이 명시된 것은 해당 지자체내의 홍수위험 판단 지점에서의 예보 등급이 위기경보단계 판단에서 최고 등급으로 나타남을 의미          
7. 지도창 : 예보 시점이후 3일간의 일별 최고 위기경보단계 표출 </br>
    - 지도창 중 우측 창  : 마우스 이용하여 지도창의 줌인/아웃, 이동 기능(3개 지도창 연동) </br>
8. 지자체 선택 : 클릭 - 해당 지자체 세부 예보 페이지로 이동 (예: 울주군 상세 분석 화면으로 이동) </br>
    - CTRL+ 지자체 선택 - 지도창을 해당 지자체을 중심으로 줌인 </br>
    - CTRL+4번 화살표 클릭 : 지도창 지자체 범위가 고정된 상태에서 예보 날짜 변경, 해당 지자체별 예보 변동 상황 파악 가능 
9. 지도창의 바탕 화면 지도 변경
10. 제공되는 예보 기간 중 예보 일의 위치 및 변경    


## 지자체별 줌인화면

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure5_2.PNG)

* CTRL+지자체명 선택하면 해당지자체 영역으로 줌인 

1. 선택된 지자체내의 홍수위험 예보지점의 예보 상황 표출
    - 지점내 색(예보된 위기경보단계)
    - 흰색은 홍수량에 의해 예보된 위기경보단계 없음을 의미
2. CTRL+ 4 화상표 클릭 : 지도창 지자체 범위가 고정된 상태에서 예보 날짜 변경, 해당 지자체별 예보 변동 상황 파악 가능 


## 지자체별 세부 예보화면

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6.PNG)

1. 선택된 지자체 명
2. 메인화면의 위기경보단계 (강우부분, 유출부분중 큰 값으로 표출)
3. 지자체별 호우위험 메트릭스에 의해 결정된 위기경보단계
4. 지자체내 예보지점의 홍수위험 메트릭스(울주군 2개 지점)에 의해 결정된 위기경보단계 <br/>
5. 예보시점 정보 및 향후 지자체별 위험지역, 주요 위험 정보 등을 포함하여 제공 가능 


![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_1.PNG)

1. 호우위험 메트릭스, 홍수위험 메트릭스 설명화면
2. 호우위험 메트릭스의 IMPACT LEVEL
3. 지자체내 예보지점별 홍수위험 메트릭스의 IMPACT LEVEL


![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_2.PNG)

1. LENS 자료 원 시점(00, 12UTC --> 09, 21KST)
2. 예측 시점
3. LENS 12개 멤버로 계산된 예측 누가 강우량(mm/3hr)이 설정된 IMPACT LEVEL에 포함되는 확률 값
4. 계산된 확률 값에 매칭되는 호우위험 매트릭스 CELL No.
5. 시점별 선택된 위기경보단계
    - 예 : 10/5일중 최고 위기경보단계인 "심각" 단계가 해당일자의 대표 위기경보단계로 선택됨
    - 시간별 위기경보단계를 토대로 해당 지자체의 강우 집중 시간 추정할 수 있음 


![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_3.PNG)

* 호우위험 매트릭스에 의해 선택된 일자별 대표 위기경보단계(최고 값을 표출)


![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_4.PNG)

* 선택된 지자체 홍수량 예보지점 수와 앙상블 강우-유출모델링 결과 표출
1. 지점 Code 및 위치 설명
2. 지점별 홍수위험 매트릭스의 영향수준(impact level)로 사용되는 위기경보단계
3. 예측 앙상블 Hydrograph - 마우스 위치하면 멤버, 유량, 시점 정보가 팝업됨
4. "변화비교" : 해당 지점의 예측 앙상블 Hydrogroph의 변화 확인 가능

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_5.PNG)

1. 예보 지점 및 시점
    - "변화비교" 를 클릭하면 팝업되는 화면
    - 아래부터 12시간 간격으로 이전에 예보된 상황을 3개 Hydrograph를 함께 표출
    - 이전 12시간 간격으로 예보된 앙상블 Hydrograph의 변화를 보고 다가올 위기에 대비
    - 예보 시점이 현 시점과 접근할 수록 Hydrograph(첨두 값, 발생시간 등)형태가 유사해 지는 경향을 보임
    - 위기 발생 시점 및 해제 시점을 추정 가능


![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_6.PNG)

* 해당일자의 부산광역시 강서구 분석 결과 화면
1. 앙상블 Hydrograph 각각의 해당 일자의 최고 위기경보단계
    - 이들을 아래에 표시한 홍수유출 매트릭스에 확률 값으로 이용 


![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_7.PNG)

*  일자별 지점별 앙상블 강우-유출모형의 결과를 이용한 대표 위기경보단계 선정
1. 앙상블 Hydrograph 각각의 영향수준(impact level)에 포함되는 위기경보단계 확률 계산
2. 각 영향수준(impact level)별 홍수위험 매트릭스의 Cell No.
3. 지점별 최고 위기경보단계 선정
    - Level2에서는 No.6 "관심" , Level3에서는 No.11 "경계", Level4에서는 No.14 "경계"
    - 따라서, 해당 지점의 일 최고 위기경보단계는 "경계"로 선정됨
4. 해당 지자체의 일자별 홍수위험 매트릭스를 이용하여 그 중에 최고 위기경보단계를 표출한다.
    - 위 3에서 선택된 "경계"와 "관심" 중 큰 값인 "경계"를 표출되는 대표 위기경보단계로 선택


## 보조기능

### 알람종합화면
* 메인화면에서 ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_9.PNG) 선택 후 알람종합 ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_8.PNG) 클릭

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_10.PNG)

1. 메인화면에 표출된 종합알람 화면 (호우위험 매트릭스+ 홍수위험 매트릭스에서 계산된 최고 위기경보단계 표출)
2. 호우위험 매트릭스에서 선정된 최고 위기경보단계 표출
3. 지자체별로 포함된 예보 지점 각각의 홍수위험 매트릭스에서 계산된 최고 위기 경보단계 표출
4. 마우스로 알람종합화면의 줌인/아웃, 위치 이동 등 가능 (전체 화면 연동)



### 강우기준
* 메인화면에서 ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_9.PNG) 선택 후 강우기준 ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_12.PNG) 클릭

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_11.PNG)

* 시스템에서 사용중인 지자체별 호우위험 매트릭스에서 설정된 영향수준(impact level)


### 홍수기준
* 메인화면에서 ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_9.PNG) 선택 후 홍수기준 ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_14.PNG) 클릭

![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure6_13.PNG)

* 시스템에서 사용중인 지점별 홍수위험 매트릭스에서 설정된 영향수준(impact level)


 

