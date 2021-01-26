1. Perform oauth dance...
```
library(boxr)
box_auth()
```
2. Find the boxid for the directory. (use the box website for this)
![example showing box id](https://github.com/danielruss/documentation/blob/master/images/boxr_image1.png)

3. download files using box_dl
```
library(tidyverse)
files = as_tibble(box_ls(dir_id = 20))
files$id %>% map_chr(box_dl,overwrite=TRUE)
```