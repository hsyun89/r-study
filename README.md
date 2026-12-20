# r-study

Practice code from the R classes (2019.08–09) of the Multicampus big data course.
It covers R basics, web crawling, data wrangling (dplyr), visualization (ggplot2, maps, word clouds) and connecting to Oracle.

Daily notes are in [TIL-2019](https://github.com/hsyun89/TIL-2019), and practice calling R from Spring is in `redu` in [java-spring-edu-2019-2](https://github.com/hsyun89/java-spring-edu-2019-2).

## What I learned, in order

| File | Contents |
|---|---|
| `day1.R` – `day3.R` | Vectors, arrays, factors, control flow, functions |
| `day4.R`, `day5.R` | Web crawling: movie ratings with rvest, hotel reviews with Selenium |
| `day6.R` | Regular expressions |
| `day7.R`, `day8.R` | Sorting, derived variables and group summaries with dplyr; working with dates |
| `day9.R` | Histograms, trend lines, box plots |
| `day10.R` | Reshaping data (melt), Korean morphological analysis with KoNLP |
| `day11.R`, `day12.R` | ggplot2, Google Maps (ggmap) and address → coordinate conversion |
| `day13.R` | Treemap (fried chicken shops by neighborhood in Seodaemun-gu) |
| `day14.R`, `day15.R` | Connecting to Oracle from R, running R scripts from Java |

## Exercises

| File | Contents |
|---|---|
| `navercomic.R`, `daumnews.R`, `movie1.R`, `yes24.R`, `saramin.R`, `jobwithjava.R`, `starbucks.R`, `hotel.R` | Crawling practice on different sites (rvest, RSelenium) |
| `dplyr_lab1.R`, `dplyr_lab2.R` | dplyr exercises |
| `ggplot2_lab.R`, `graph_lab.R`, `chartExam.R` | Charting exercises |
| `map1.R`, `map2.R` | Map visualization (libraries for people with disabilities, Leaflet) |
| `lab.R`, `wctest.R` | Text analysis with KoNLP, word clouds |
| `lab_01.R` – `lab_05.R` | Basic syntax exercises (vectors, arrays, lists, functions) |

`book/` and the `.csv` and `.xlsx` files in the root are the data used in class (Korea Welfare Panel codebook, 2017 crime statistics, apartment sale prices and more).

## Running it

Open `Rstudy.Rproj` in RStudio.

- The Google Maps examples need `YOUR_GOOGLE_API_KEY` replaced with your own key.
- The Naver API examples read the environment variables `NAVER_ID` and `NAVER_SECRET`.
