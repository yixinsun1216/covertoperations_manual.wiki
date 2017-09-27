We follow the general guidelines in Hadley Wickham's [Style Guide](http://adv-r.had.co.nz/Style.html). We also try not to use base R if there is a Wickham alternative. About 99% of what we do can be found in one of these packages:
* dplyr
* lubridate
* readr
* readxl 
* sf
* tibble
* purrr
* stringr
* tidyr
* ggplot2

### Style Highlights

* Keep code to 80 characters per line. You can add an 80 character margin in your source pane by going to Tools > Code > Display > Show Margin
* add carriage return for code that is longer than one line 

```{.R}
animals <-
  intersect(c(1, 1, 2), c(0, 1, 2)) %>%
  as_tibble
```
rather than

```{.R}
animals <- (c(1, 1, 2), c(0, 1, 2)) %>%
  as_tibble
```

* We want to use the piping style as much as we can. Pipes take the output from one function and feed it to the first argument of the next function. In R, you pipe using the ``` %>% ``` symbol. 