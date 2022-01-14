## FRFS  소개

* [**FRFS(Flood Risk Forcast System, 행정구역 홍수위험전망시스템)**](http://52.231.26.16:8080/golden1a/index_v2020.html?lensfile_kst=2016-10-02%2021:00:00.000)은 "골든타임 확보를 위한 유역 시공간 상세홍수예보기술 개발(환경부, 17.04-22.06)"을 통해 개발중이다.

* FRFS는 현행 홍수특보 및 호우특보의 한계를 개선하여 **효율적인 재난 대비**에 도움을 주기 위해 개발되었다.

    ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure1.PNG)

* FRFS는 영국의 홍수예보에서도 사용되고 있는 RISK분석 방법중의 하나인 **RISK Matrix**를 이용한 방법론을 사용하고 있다. 

    ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure2.PNG)

## FRFS 특징    
* 재해의 발생 가능성을 예측하기 위해 12시간 간격으로 생성되는 기상청의 LENS(Limited area ENsemble prediction System; 국지확률예측시스템)의 강수자료 이용
* 호우위험 매트릭스와 홍수위험 매트릭스를 동시에 사용하여 발령 수준를 결정
* 호우위험 매트릭스(Heavy Rainfall Risk Matrix) 개발
  - 228개 지자체별(제주도 1개 기준) 호우에 대한 위기경보단계기준(impact level) 설정
  - 강우량을 기준 Hazard 강도로 채택
  - LENS자료에서 제공되는 강우자료를 이용하여 지속기간 3시간 앙상블 누적강우량을 기준으로 발생 가능성 평가
* 홍수위험 매트릭스(Flood Risk Matrix) 개발
  - 전국 300여개 하천 지점(가능하면 지자체별 1개 이상의 지점을 선정)에 대해 홍수에 대한 위기경보단계기준(impact level) 설정 
  - 홍수량을 기준 Hazard 강도로 채택
  - LENS자료를 전국을 대상으로 구축된 강우-유출모형(GRM)의 입력자료로 사용한 앙상블 분포형 강우-유출시스템의 분석결과를 기준으로 발생 가능성 평가

* 발령 방법
  - LENS자료의 생성 및 공급 주기를 고려하여 12시간 간격으로 발령
  - 호우위험매트릭스와 홍수위험매트릭스의 설정된 재난대응기준(관심, 주의, 경계, 심각)중 큰 값을 기준으로 지자체별로 표출
  - 예측 상황은 지자체별 상세화면에서 원인 확인 가능
    

  


