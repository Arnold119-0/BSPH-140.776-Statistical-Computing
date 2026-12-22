# BSPH 140.776 · Statistical Computing

Ruhe Li · Johns Hopkins Bloomberg School of Public Health · 2026

| Project | Analysis | Files |
| --- | --- | --- |
| 01 | Chocolate ratings, ingredients and flavor profiles | [Source](project-01/project1.Rmd) · [HTML](project-01/project1.html) |
| 02 | Australian temperatures, rainfall and confidence intervals | [Source](project-02/Project%202.Rmd) · [HTML](project-02/project2.html) |
| 03 | Album sales and lyric sentiment | [Source](project-03/project3.Rmd) · [HTML](project-03/project3.html) |

## Reproduce the reports

Download the repository and open R at its root. To view a report without running R, open the downloaded HTML file in a browser.

Install the packages once.

```r
install.packages(c("rmarkdown", "tidyverse", "here", "gapminder", "lubridate",
                   "tidytext", "textdata", "wordcloud", "sessioninfo"))
```

Render each report in a fresh R session with Pandoc available.

```r
rmarkdown::render("project-01/project1.Rmd")
rmarkdown::render("project-02/Project 2.Rmd")
rmarkdown::render("project-03/project3.Rmd")
```

Project 3 fetches the lyric datasets from TidyTuesday on first use. The AFINN lexicon may require a separate interactive download through `tidytext::get_sentiments("afinn")`. The years since release depend on the date the report runs.

## Data sources

- [Chocolate ratings](https://github.com/rfordatascience/tidytuesday/tree/main/data/2022/2022-01-18)
- [Australian weather](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-01-07)
- [Album sales and lyrics](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-09-29)
