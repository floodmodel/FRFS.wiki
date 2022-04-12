## FRFS  소개
* [**FRFS(Flood Risk Forcast System, 행정구역 홍수위험전망시스템)**](http://210.92.123.198:8080/golden1a/index_v2020.html?lensfile_kst=2016-10-03%2009:00:00.000)은 "골든타임 확보를 위한 유역 시공간 상세홍수예보기술 개발(환경부, 17.04 - 22.06)"을 통해 개발중이다.
* 참여연구기관 : 한국건설기술연구원, 아주대, 인하대, 경북대, (주)헤르메시스  
* FRFS는 현행 홍수특보 및 호우특보의 한계를 개선하여 **효율적인 재난 대비**에 도움을 주기 위해 개발되었다.
  - 주요 한계점 : 기초지자체 내에 홍수특보 지점이 없는 지자체가 다수 있으며, 호우특보는 각 지자체의 지역특성(Risk)를 반영하지 못하고 전국에 대해 동일한 기준으로 설정되어있다.
    ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure1.PNG)

## Risk Marix를 이용한 예보란?
  - FRFS는 RISK Analysis 방법중의 하나인 **RISK Matrix**를 이용한 위험 발생 가능성에 대한 예측 방법론을 사용한다.(노란색).
  ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure2_1.PNG)
  - Risk Matrix에서 사용되는 Risk의 정의는 "Risk = Probability X Consequence" 로 표현된다.
  - Consequence는 피해 결과(피해 현상)를 의미하며, Probability는 이 피해 현상을 유발하는 Hazard 즉, Disaster의 발생 가능성(확률)을 의미한다.
  - Risk Matrix 접근법은 Hazard 강도와 매칭된 피해 현상(Consequence)자료의 수집이 까다로워 정성적 위험도분석방법으로 분류된다.
  - 그러나 Risk Matix 접근법은 Hazard에 의해 유발되는 피해의 정도를 나타내는 영향수준(impact levels)을 지역별 예보 기준에 반영할 수 있는 장점이 있다.
    * 예를 들어 A 지역은 하수도 정비가 잘되어 있고, B 지역은 그렇지 못한 지역이라 하자. B 지역은 60 mm/3r의 강우가 오면 도로가 침수되고 주변 주택들이 침수되는 피해를 보지만, A 지역은 전혀 피해를 보지 않는다. 이때 우리는 A 와 B 지역은 동일한 Hazard 강도에 대해 피해를 입는 영향수준이 다르다고 할 수 있다.
  - 정량적인 강우량의 예측은 매우 어려운 분야이다. 따라서, 기상청에서는 단일 예측 값으로 제공되는 수치 예보의 단점을 보완할 수 있는 앙상블 수치 예보(LENS) 자료를 제공하고 있다.
  - LENS 자료를 이용하면 Risk Matrix 접근법에서 필요로 하는 지역별 영향수준과 매칭되는 재난의 발생 가능성(확률)을 추정할 수 있다.
  - Risk Matix 접근법은 72시간 LENS 예측강우자료를 활용함으로써 재난 대비에 필요한 예보 선행시간(lead time)과 정보를 함께 확보할 수 있는 효과적인 예보 방법론이다. 
    ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure2.PNG)

## 국내외 사례
* RISK Matrix를 이용한 홍수 예보에 대한 국내외 대표 적용 사례 비교 
### 1) 영국 5일 홍수예보
* Check for flooding (홍수예보상황)
    - [**Check for flooding in England**](https://check-for-flooding.service.gov.uk/)
    - [**Check for flooding in Scotland**](https://check-for-flooding.service.gov.uk/location?location=scotland)
    - [**Check for flooding in Wales**](https://check-for-flooding.service.gov.uk/location?location=+Wales)  
    - [**Example of flood alert**](https://check-for-flooding.service.gov.uk/target-area/031WAF116)
    - [**Example of flood alert(Flood warning, Severe flood warning) Map**](https://check-for-flooding.service.gov.uk/target-area/031WAF116?v=map&lyr=mv,ts,tw,ta&fid=flood.031WAF116&ext=-2.878821,52.022458,-2.522132,52.239826)
    ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure7_1.PNG)
* Check the long term flood risk (홍수위험지도 등)
    - [**Check the long term flood risk for an area in England**](https://www.gov.uk/check-long-term-flood-risk)
    - [**Check the long term flood risk for an area in Scotland**](https://map.sepa.org.uk/floodmaps)
    - [**Check the long term flood risk for an area in Wales**](https://naturalresources.wales/flooding/check-your-flood-risk-by-postcode/?lang=en)
    - [**Check the long term flood risk for an area in Northern Ireland**](https://www.nidirect.gov.uk/articles/check-risk-flooding-your-area)
    - [**Example of flood risk map**](https://check-long-term-flood-risk.service.gov.uk/map?easting=360948.42&northing=387764.37&map=RiversOrSea)  

### 2) 기상청 영향예보
* [**기상청 날씨누리 - 영향예보**](https://www.weather.go.kr/w/weather/warning/impact.do)
* 호우 영향예보는 "자연재해 대응 영향예보 생산기술 개발(2018-2022)"을 통해 개발 중이다.
* 참조자료 : [**기상재해영향예보(2019)**](https://github.com/floodmodel/FRFS/blob/main/Reference/KISTEP%EA%B8%B0%EC%88%A0%EB%8F%99%ED%96%A5%EB%B8%8C%EB%A6%AC%ED%94%84_%EA%B8%B0%EC%83%81%EC%9E%AC%ED%95%B4%EC%98%81%ED%96%A5%EC%98%88%EB%B3%B4(2019).pdf), [**영향예보의 현황 및 응용(2016)**](https://github.com/floodmodel/FRFS/blob/main/Reference/%EA%B8%B0%EC%83%81%EA%B8%B0%EC%88%A0%EC%A0%95%EC%B1%85_V9N1(23%ED%98%B8)_%EC%98%81%ED%96%A5%EC%98%88%EB%B3%B4%EC%9D%98%ED%98%84%ED%99%A9%EB%B0%8F%EC%9D%91%EC%9A%A9_2016.pdf), [**영향예보 서비스 확대(2017)**](https://github.com/floodmodel/FRFS/blob/main/Reference/%EA%B8%B0%EC%83%81%EA%B8%B0%EC%88%A0%EC%A0%95%EC%B1%85_201706_%EC%98%81%ED%96%A5%EC%97%90%EB%B3%B4%EC%84%9C%EB%B9%84%EC%8A%A4%ED%99%95%EB%8C%80.pdf) 

### 3) FRFS의 주요 차이점
  - FRFS에서는 지역별, 사상(event)별 실제 피해현상자료를 반영하여 영향수준(impact levels)을 등급화, 차별화 하였다.
  - FRFS는 홍수위험 매트릭스를 적용하기 위해 전국 실시간 분포형 강우유출시스템(GRM Core 이용, 500x500m)을 구축하여 12시간 간격으로 모의 결과를 제공하고 있다.    
  - FRFS에서는 Multi-Trigger를 적용하고 있다.
      - 홍수 발생의 근본 Source 는 강우로 볼 수 있다.
      - 그러나 시간과 공간을 동시에 고려할 경우 짧은 지속기간에 대해서는 호우가 피해 발생의 격발(Trigger)역할을 하지만, 긴 지속기간에 대해서는 하도의 유출량도 홍수 피해 발생의 격발(Trigger)역할을 하게 되므로 이를 시공간적으로 동시에 고려하여야 한다.
      - FRFS에서는 호우위험 매트릭스와 홍수위험 매트릭스를 개발하여 동시에 전망정보 생성에 적용하고 있다.

## FRFS 특징    
* 지자체별로 3일전부터 12시간 간격으로 **재난발생 시점/강도의 예측 정보 변화**(호우의 집중 시간 및 강도, 하천 유량의 증가,감소 시간 및 강도)를 지속적으로 모니터링할 수 있어 **재난대비에 효율적으로 활용 가능**할 것으로 판단된다.
* 호우위험 매트릭스와 홍수위험 매트릭스를 동시에 사용하여 예보 발령 수준를 결정하고 있다.
* 재해의 발생 가능성을 예측하기 위해 12시간 간격으로 생성되는 기상청의 LENS(Limited area ENsemble prediction System; 국지확률예측시스템)의 강수자료를 이용하여 발생 확률을 결정한다.
* 호우위험 매트릭스(Heavy Rainfall Risk Matrix) 개발
  - Risk Matrix X축 : 228개 지자체별(제주도는 1개 기준으로 설정) 호우에 의한 피해의 정도를 나타내는 영향수준(impact levels) 설정 - 강우량(mm)을 영향수준에 대한 Hazard 강도로 사용
  - Risk Matrix Y 축 : 발생 가능성의 구간 기준은 20%, 40%, 60% 로 설정
  - 예보 : LENS에서 제공되는 12개 멤버(member)의 강우 자료를 이용하여 지속기간 3시간 앙상블 누적 강우량을 산정하고 이 값이 해당 지자체에 대해 설정된 영향수준(impact levels)에 포함되는 멤버의 수를 이용한 각각의 영향수준별 발생 확률을 계산한 후 하루(0시 ~ 24시) 중 매트릭스에서 설정한 위기경보단계(관심 < 주의 < 경계 < 심각) 중에서 최고 단계를 예보 등급으로 선택
* 홍수위험 매트릭스(Flood Risk Matrix) 개발
  - Risk Matix  X 축: 전국 300여개 하천 지점(가능하면 지자체별 1개 이상의 지점을 선정)에 대해 홍수에 의한 피해 정도를 나타내는 영향수준(impact levels) 설정 - 홍수량(㎥/s)을 영향수준에 대한 Hazard 강도로 사용
  - Risk Matrix Y 축 : 발생 가능성의 구간 기준은 20%, 40%, 60% 로 설정 
  - 예보 : LENS 강우 자료의 12개 멤버를 강우-유출모형(GRM)의 입력 자료로 사용하는 앙상블 강우-유출 시스템의 분석된 유출량의 최대 값이 해당 지점에 대해 설정된 영향수준(impact levels)에 포함되는 멤버의 수를 이용한 각각의 영향수준별 발생 확률을 계산한 후 하루(0시~24시) 중 매트릭스에서 설정한 위기경보단계(관심 < 주의 <  경계 < 심각) 중에서 최고 단계를 예보 등급으로 선택 
* 최종 발령 방법
  - LENS자료의 생성 및 공급 주기를 고려하여 12시간 간격으로 발령
  - 지자체 또는 해당 지자체 내의 하천 지점에서 분석 결과로 선정된 모든 호우 및 홍수위험 매트릭스의 위기경보단계 즉, 재난대응단계(관심 < 주의 < 경계 < 심각)중 가장 큰 단계를 지자체별로 표출 
  - [**지자체별 세보 예보**](https://github.com/floodmodel/FRFS/wiki/FRFS-%EC%82%AC%EC%9A%A9%EB%B2%95#%EC%A7%80%EC%9E%90%EC%B2%B4%EB%B3%84-%EC%84%B8%EB%B6%80-%EC%98%88%EB%B3%B4%ED%99%94%EB%A9%B4) 화면에서 상세한 분석 내용 및 결과 확인 가능
* 시사점 
   1) 지역별 사상별로 실제 피해현상 자료를 반영하여 영향수준(impact levels)을 등급화, 차별화 하였다.
   2) 기존 홍수예보 실무에서 불확실성때문에 사용하지 못하던 수치예보 자료의 활용 가능성을 확인하였다.
       - 앙상블 수치예보자료(LENS)를 RISK Matrix에서 등급화(Classification)된 발생 가능성 판단 도구로 활용
   3) 3일 이전 예보(최소 60시간 Lead Time의 확보)가 가능하다.
        - 12시간 간격의 앙상블 강우-유출 모형 구동시 하도 초기 유량을 실시간 관측 유량 이용
        - 12시간 간격으로 지자체별 위험 발생 가능 시간, 강도 등의 변화를 모니터링하여 재난에 대비 가능
   4) 호우위험/ 홍수위험을 결합한 위험전망 정보를 제공하고 있다.(Multi-Trigger 사용)

## FRFS 구축 정보(2022년 현재)
* LENS 강우자료 : 2016년, 2017년, 2019년, 2020년 여름철 기간 동안의 자료를 이용하고 있다.
* 전국 500m X 500m 격자로 구성된 분포형 강우-유출(GRM; Grid based Rainfall-runoff Model) 시스템을 구축하였다. 
* 과거 자료를 활용한 [**연구 목적의 시범 시스템**](http://210.92.123.198:8080/golden1a/index_v2020.html?lensfile_kst=2016-10-03%2009:00:00.000)이다.
* 향후 환경부 한강홍수통제소의 실시간 시스템으로 전환 예정이다.    
* 예보 발령 시간
  - 기상청 LENS 구동 시작시간(00UTC, 12UTC), 자료 생성 시간, 기상청에서 자료 제공 준비 시간 및 전송 시간, 홍수통제소에서의 GRM 구동 등 모형 적용 시간 등을 고려하여 한국시간(KST)으로 오전 4시, 오후 4시 2회 발령하도록 설정하였다.  
    ![](https://github.com/floodmodel/FRFS/blob/main/image/FRFS_figure4.PNG) 
* 향후 과제
   - 재난 피해조사의 고도화를 통한 위험 기준의 Update 필요
        - 현행 공공시설물 복구/보상 위주의 피해 조사에서 사유 시설을 포함한 실제 피해액/피해현상 조사 필요
        - 피해정도, 사진, 위치, 피해액(추산), 하천유량, 강우량 등을 정리한 표준 피해현상표의 개발 및 적용 필요
   - 피해현상표의 주기적인 Update 필요
   - 자료동화(Data Assimilation)기법를 활용한 고도화 필요
   - AI 홍수 예보와의 연계 기법 개발 등

## 감사의 글
* 본 연구는 환경부의 재원으로 한국환경산업기술원의 물관리연구사업의 지원을 받아 연구되었습니다.(201700264001)