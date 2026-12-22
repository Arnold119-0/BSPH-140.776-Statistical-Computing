# Statistical Computing

**BSPH 140.776** · Ruhe Li · Johns Hopkins Bloomberg School of Public Health · 2026

Three R Markdown reports use public TidyTuesday datasets to explore how analysis choices affect a result. Each project pairs the source code with a rendered HTML report and locally saved data.

[Download all three projects](https://github.com/Arnold119-0/BSPH-140.776-Statistical-Computing/archive/refs/heads/main.zip) and unzip the archive to open the HTML reports in a browser. Reading them requires no R installation.

## 01 · Chocolate ratings

[Report](project-01/project1.html) · [R Markdown](project-01/project1.Rmd) · [Data source](https://github.com/rfordatascience/tidytuesday/tree/main/data/2022/2022-01-18)

**How much does the number of reviews matter when ranking bean origins?** Among 2,530 reviews, Tobago has the highest mean rating at 3.625, based on just two reviews. Requiring at least ten reviews puts the Solomon Islands first at 3.45. The report also compares cocoa percentages and traces changes in ratings by ingredient and flavor.

## 02 · Rainfall and temperature in Australia

[Report](project-02/project2.html) · [R Markdown](project-02/Project%202.Rmd) · [Data source](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-01-07)

**What does one row represent after joining two weather datasets?** Matching rainfall and temperature by city and date yields 14,112 rows for 7,005 distinct city–date pairs from 2014 through May 2019. The report uses custom R functions to calculate means, standard deviations and 95% *t* intervals. Because the join repeats rainfall values, treating every row as an independent day can make the intervals too narrow.

## 03 · Album sales and lyric sentiment

[Report](project-03/project3.html) · [R Markdown](project-03/project3.Rmd) · [Data source](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-09-29)

**How should repeated words count in an album's sentiment score?** The report compares sales and recurring words in songs by Beyoncé and Taylor Swift. The final chart pairs U.S. album sales with Taylor Swift's average AFINN sentiment scores. Each distinct matched word contributes once per album, so a repeated chorus has no extra weight.

## Reproduce the reports

Use R 4.1 or later with Pandoc available. Install the packages once.

```r
install.packages(c(
  "rmarkdown", "tidyverse", "here", "gapminder", "lubridate",
  "tidytext", "textdata", "wordcloud", "sessioninfo"
))
```

Start a fresh R session at the repository root for the report you want to render. Each command writes the HTML file beside its source.

```r
rmarkdown::render("project-01/project1.Rmd", output_file = "project1.html")
rmarkdown::render("project-02/Project 2.Rmd", output_file = "project2.html",
                  output_dir = "project-02")
rmarkdown::render("project-03/project3.Rmd", output_file = "project3.html")
```

Project 03 downloads the lyric files on its first run. Run `tidytext::get_sentiments("afinn")` interactively once if prompted to download the lexicon. The years since release depend on the date of rendering.
