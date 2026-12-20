# r-study

멀티캠퍼스 빅데이터 과정의 R 수업(2019.08~09) 실습 코드입니다.
R 기초 문법부터 웹 크롤링, 데이터 가공(dplyr), 시각화(ggplot2·지도·워드 클라우드), Oracle 연동까지 다룹니다.

그날그날 정리한 내용은 [TIL-2019](https://github.com/hsyun89/TIL-2019)에, Spring에서 R을 불러 쓰는 실습은 [java-spring-edu-2019-2](https://github.com/hsyun89/java-spring-edu-2019-2)의 `redu`에 있습니다.

## 배운 순서

| 파일 | 내용 |
|---|---|
| `day1.R` ~ `day3.R` | 벡터, 배열, 팩터, 제어문, 함수 |
| `day4.R`, `day5.R` | 웹 크롤링: rvest로 영화 평점, Selenium으로 호텔 리뷰 |
| `day6.R` | 정규 표현식 |
| `day7.R`, `day8.R` | dplyr로 정렬·파생 변수·집단별 요약, 날짜 다루기 |
| `day9.R` | 히스토그램, 추세선, 박스플롯 |
| `day10.R` | 데이터 재구조화(melt), KoNLP 한글 형태소 분석 |
| `day11.R`, `day12.R` | ggplot2, Google 지도(ggmap)와 주소 → 좌표 변환 |
| `day13.R` | 트리맵(서대문구 동별 치킨집 분포) |
| `day14.R`, `day15.R` | R에서 Oracle 연동, Java에서 R 스크립트 실행 |

## 실습

| 파일 | 내용 |
|---|---|
| `navercomic.R`, `daumnews.R`, `movie1.R`, `yes24.R`, `saramin.R`, `jobwithjava.R`, `starbucks.R`, `hotel.R` | 사이트별 크롤링 실습(rvest, RSelenium) |
| `dplyr_lab1.R`, `dplyr_lab2.R` | dplyr 실습 문제 |
| `ggplot2_lab.R`, `graph_lab.R`, `chartExam.R` | 그래프 실습 문제 |
| `map1.R`, `map2.R` | 지도 시각화(장애인 도서관 위치, Leaflet) |
| `lab.R`, `wctest.R` | KoNLP 텍스트 분석, 워드 클라우드 |
| `lab_01.R` ~ `lab_05.R` | 기초 문법 연습 문제(벡터, 배열, 리스트, 함수) |

`book/`과 루트의 `.csv`·`.xlsx` 파일은 실습에 쓴 데이터입니다(한국복지패널 코드북, 2017년 범죄 통계, 아파트 실거래가 등).

## 실행하려면

RStudio에서 `Rstudy.Rproj`를 엽니다.

- Google 지도 예제는 `YOUR_GOOGLE_API_KEY`를 내 키로 바꿔야 합니다.
- 네이버 API 예제는 환경 변수 `NAVER_ID`, `NAVER_SECRET`을 읽습니다.
