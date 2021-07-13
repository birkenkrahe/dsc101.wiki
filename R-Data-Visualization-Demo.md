Spent an afternoon rekindling some skills. Mean to show this during
the introduction to datascience lecture but I probably won't get
to. All of this started with this [infographic](https://trends.google.com/trends/explore?date=all&q=data%20science,machine%20learning) from Google's trend
graph generator. I wanted to reproduce it using R, which took a
couple of hours because I was quite out of shape.


# The original from `trends.google.com`

![img](https://github.com/birkenkrahe/dsc101/blob/main/wiki/trends_google.png)


# Trends from raw data

![img](https://github.com/birkenkrahe/dsc101/blob/main/wiki/trends.png)

![img](https://github.com/birkenkrahe/dsc101/blob/main/wiki/avg.png)


## Download dataset as `csv` file

Look at dataset: first two lines are spurious. Delete by hand so
that the header line (column names) is the first line of the
table:

    Category: All categories
    
    Month,Data science: (Worldwide),Machine learning: (Worldwide)
    2004-01,12,13
    2004-02,15,24
    2004-03,7,21
    2004-04,5,16
    2004-05,9,22


## Upload as data frame using `read.table`

To use the `Month` column as dates for a time series, turn
`trends$Month` into date format Date conversion: this can be done
with the `anytime` package which must be installed and loaded. I
found out about this via [stack.overflow](https://stackoverflow.com/questions/44488439/format-year-month-to-posixct).


## Create line plot

Here is a [short tutorial](https://www.statology.org/how-to-plot-multiple-lines-data-series-in-one-chart-in-r/) on how to do this using the functions
`points()`, `lines()` and `plot()`. The code is below. 

    ## read data from CSV file
    trends <- read.table(
      file="./data/multiTimeline.csv",
      header=TRUE,
      sep=",")
    
    ## convert Month column to Date format
    library(anytime)
    Month <- anydate(trends$Month)
    trends <- cbind(trends[,-1],Month)
    
    month <- trends$Month
    ds <- trends$Data.science
    ml <- trends$Machine.learning
    
    ## plot Data science search values
    plot(x=month,
         y=ds,
         xlab="years",
         ylab="Interest",
         ylim=c(0,max(c(ds,ml))),
         type="l",
         lty=1,
         col="blue")
    
    ## plot Machine learning search values
    lines(x=month,
          y=ml,
          lty=2,
          col="red")
    
    ## add a legend
    legend(x=month[1],
           y=85,
           legend=c("Data science","Machine learning"),
           lty=c(1,2),
           col=c("blue","red"))


## Code summary

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<tbody>
<tr>
<td class="org-left">`read.table`</td>
<td class="org-left">upload data as `data.frame`</td>
</tr>


<tr>
<td class="org-left">`library()`</td>
<td class="org-left">load R package</td>
</tr>


<tr>
<td class="org-left">`anytime::anydate()`</td>
<td class="org-left">convert vector to `Date` format</td>
</tr>


<tr>
<td class="org-left">`cbind()`</td>
<td class="org-left">attach column to `data.frame`</td>
</tr>


<tr>
<td class="org-left">`$`</td>
<td class="org-left">extract vector from `data.frame`</td>
</tr>


<tr>
<td class="org-left">`<-`</td>
<td class="org-left">assign right hand to left hand side</td>
</tr>


<tr>
<td class="org-left">`plot()`</td>
<td class="org-left">draw scatter plot</td>
</tr>


<tr>
<td class="org-left">`lines()`</td>
<td class="org-left">draw line graph</td>
</tr>


<tr>
<td class="org-left">`barplot()`</td>
<td class="org-left">draw barplot</td>
</tr>
</tbody>
</table>


# Barplot   code

For some simple examples, see this [short tutorial](http://www.sthda.com/english/wiki/bar-plots-r-base-graphs#basic-bar-plots).

    ## read data from CSV file
    trends <- read.table(
      file="./data/multiTimeline.csv",
      header=TRUE,
      sep=",")
    
    ## convert Month column to Date format
    library(anytime)
    Month <- anydate(trends$Month)
    trends <- cbind(trends[,-1],Month)
    
    month <- trends$Month
    ds <- trends$Data.science
    ml <- trends$Machine.learning
    
    ## create the barplot from averages
    barplot(height=c(mean(ds),mean(ml)),
    	names.arg=c("Data science","Machine learning"),
    	ylab="Average interest (2004-2021)",
    	col=c("blue","red"))

