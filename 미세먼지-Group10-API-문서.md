# Dust-10 API

| URL                                       | 설명                                              | 반환 객체  |
| ----------------------------------------- | ------------------------------------------------- | ---------- |
| api/location?longitude=경도&latitude=위도 | 해당 좌표 기준 가장 가까운 측정소 출력            | Station    |
| api/dust-status?stationName=측정소        | 특정 측정소에서 측정한 최근 24시간 측정 결과 반환 | DustStatus |
| /api/dust/forecast                        | 미세먼지 예보                                     | Forecast   |

# 

# API 예시

GET api/location?longitude=126.9784147&latitude=37.5666805

```json
{
    "status": "OK",
    "statusCode": 200,
    "stationName": "중구",
    "objects": null,
    "forecast": null
}
```

GET api/dust-status?stationName=종로구

```json
{
    "status": "OK",
    "statusCode": 200,
    "stationName": null,
    "objects": [
        {
            "pm10Value": "70",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 11:00"
        },
        {
            "pm10Value": "75",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 10:00"
        },
        {
            "pm10Value": "69",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 09:00"
        },
        {
            "pm10Value": "71",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 08:00"
        },
        {
            "pm10Value": "61",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 07:00"
        },
        {
            "pm10Value": "48",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 06:00"
        },
        {
            "pm10Value": "44",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 05:00"
        },
        {
            "pm10Value": "37",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 04:00"
        },
        {
            "pm10Value": "38",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 03:00"
        },
        {
            "pm10Value": "38",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 02:00"
        },
        {
            "pm10Value": "42",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-03 01:00"
        },
        {
            "pm10Value": "38",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 24:00"
        },
        {
            "pm10Value": "39",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 23:00"
        },
        {
            "pm10Value": "40",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 22:00"
        },
        {
            "pm10Value": "48",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 21:00"
        },
        {
            "pm10Value": "43",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 20:00"
        },
        {
            "pm10Value": "41",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 19:00"
        },
        {
            "pm10Value": "44",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 18:00"
        },
        {
            "pm10Value": "44",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 17:00"
        },
        {
            "pm10Value": "42",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 16:00"
        },
        {
            "pm10Value": "55",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 15:00"
        },
        {
            "pm10Value": "64",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 14:00"
        },
        {
            "pm10Value": "56",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 13:00"
        },
        {
            "pm10Value": "47",
            "pm10Grade1h": "2",
            "dataTime": "2020-04-02 12:00"
        }
    ],
    "forecast": null
}
```

GET api/forecast

```json
{
    "status": "OK",
    "statusCode": 200,
    "stationName": null,
    "objects": null,
    "forecast": {
        "imageUrl1": "http://www.airkorea.or.kr/file/viewImage/?atch_id=139069",
        "imageUrl2": "http://www.airkorea.or.kr/file/viewImage/?atch_id=139070",
        "imageUrl3": "http://www.airkorea.or.kr/file/viewImage/?atch_id=139071",
        "informGrade": "서울 : 보통,제주 : 보통,전남 : 보통,전북 : 보통,광주 : 보통,경남 : 보통,경북 : 보통,울산 : 보통,대구 : 보통,부산 : 보통,충남 : 보통,충북 : 보통,세종 : 보통,대전 : 보통,영동 : 보통,영서 : 보통,경기남부 : 보통,경기북부 : 보통,인천 : 보통",
        "informOverall": "○ [미세먼지] 전 권역이 '보통'으로 예상됨. 다만, 경기남부는 이른 오후에, 수도권·충청권·광주·전북은 밤에 일시적으로 '나쁨' 수준일 것으로 예상됨."
    }
}
```

# Data Information

## Location

| 속성        | 설명        |
| ----------- | ----------- |
| stationName | 측정소 이름 |

## DustStatus

| 속성        | 설명                      |
| ----------- | ------------------------- |
| dataTime    | 측정일                    |
| pm10Value   | 미세먼지(PM10) 농도       |
| pm10Grade1h | 미세먼지(PM10) 1시간 등급 |

## Forecast

| 속성          | 설명                                      |
| ------------- | ----------------------------------------- |
| imageUrl1     | 미세먼지(PM10) 한반도 대기질 예측모델결과 |
| imageUrl2     | 미세먼지(PM10) 한반도 대기질 예측모델결과 |
| imageUrl3     | 미세먼지(PM10) 한반도 대기질 예측모델결과 |
| informGrade   | 예보등급                                  |
| informOverall | 예보개황                                  |


