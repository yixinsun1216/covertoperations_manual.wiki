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


### Piping

We want to use the piping style as much as can because it organizes code in a very readable fashion. Pipes take the output from one function and feed it to the first argument of the next function. In R, you pipe using the `%>%` symbol. A simple example for finding the maximum of a vector (instead of of `max(c(1, 2, 3))`) is `c(1, 2, 3) %>% max`. 

The cool part of piping with `dplyr` is creating piping chains, which basically allows us to order the data manipulation steps in an easily understandable fashion and avoid creating temporary variables in between steps. The example data frame below are weights for different animals, and the piping example will show how we would find the species with the greatest mean weight.

```
df <-
  tibble(
    ID = c(1, 2, 3, 4, 5), 
    Animal = c("Dog", "Cat", "Dog", "Bird", "Cat"), 
    Weight = c(100, 40, 80, 16, 50)
  )

df %>%
  group_by(Animal) %>%
  summarise(MeanWeight = mean(Weight)) %>%
  arrange(desc(MeanWeight))
``` 

Without piping, the operation would look like 
`arrange(summarise(group_by(df, Animal), MeanWeight = mean(Weight)))`

For further ease of reading, we want to have one function per line when piping. Bad piping style would look like 
```
df %>% group_by(Animal) %>%  summarise(MeanWeight = mean(Weight)) %>%
  arrange(desc(MeanWeight))
```

rather than what we have above. 

### Style Highlights

* Keep code to 80 characters per line. You can add an 80 character margin in your source pane by going to Tools > Code > Display > Show Margin
* Use <-, not =, for assignment.
* add carriage return for code that is longer than one line 

```
animals <-
  intersect(c(1, 1, 2), c(0, 1, 2)) %>%
  as_tibble
```
rather than

```
animals <- (c(1, 1, 2), c(0, 1, 2)) %>%
  as_tibble
```

