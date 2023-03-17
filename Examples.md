After running through the Shiny app, the discrete GAMLSS and LMS can be compared to given reference intervals. So help you can use the following code:

```bash
# Example for ALP, please run the Shiny App und make GAMLSS und LMS for ALP (sperated by gender)
# Deviation as max zlog value for the discrete Percentiles: = 2.25
# Edit lis_m and lis_f

plot(value~age_days, data=data_analyte, pch = 20, cex = 1, col = "grey", xlab = "Age [Days]",
     ylab = ylab_, cex.lab = 1.25, cex.axis = 1.25, xaxs = "i",  
     ylim = c(min(deviation_gamlss$`2.5% Percentil`, na.rm = TRUE), max(deviation_gamlss$`97.5% Percentil`, na.rm = TRUE)))

x_lower <- c(deviation_gamlss$`Age-range from`, tail(deviation_gamlss$`to [Days]`, 1))
y_lower <- c(deviation_gamlss$`2.5% Percentil`, tail(deviation_gamlss$`2.5% Percentil`, 1))

segments(x_lower[-length(x_lower)],y_lower[-length(x_lower)],x_lower[-1],y_lower[-length(x_lower)])
lowerlimit <- data.frame(x = x_lower, y = y_lower)

x_upper <- c(deviation_gamlss$`Age-range from`, tail(deviation_gamlss$`to [Days]`, 1))
y_upper <- c(deviation_gamlss$`97.5% Percentil`, tail(deviation_gamlss$`97.5% Percentil`, 1))

segments(x_upper[-length(x_upper)],y_upper[-length(x_upper)],x_upper[-1],y_upper[-length(x_upper)])
upperlimit <- data.frame(x = x_upper, y = y_upper)

for (i in 1: (nrow(lowerlimit)-1)){
  
  age <- c(lowerlimit$x[i+1], lowerlimit$x[i], lowerlimit$x[i], lowerlimit$x[i+1])
  
  lowerlimit_polygon <- c(lowerlimit$y[i], lowerlimit$y[i])
  upperlimit_polygon <- c(upperlimit$y[i], upperlimit$y[i])
  if(length(lowerlimit_polygon > 1)){
    polygon(age, c(upperlimit_polygon[2], upperlimit_polygon[1], lowerlimit_polygon[1], lowerlimit_polygon[2]), 
            col = rgb(red = 0 , green = 0, blue = 0, alpha = 0.25), border = NA)
  }
}


lis_m <- data.frame("Age-range from" = c(0, 15, 365, 10*365, 13*365, 15*365, 17*365), 
                    "to [Days]" = c(14, 365, 10*365, 13*365, 15*365, 17*365, 19*365), 
                    "Age from" = c(0, 15/365, 1, 10, 13, 15, 17), 
                    "to [Years]" = c(14/365, 1, 10, 13, 15, 17, 19),
                    "2.5% Percentil" = c(90, 134, 156, 141, 127, 89, 59), 
                    "97.5% Percentil" = c(273, 518, 369, 460, 517, 365, 164), check.names = FALSE)


x_lower <- c(lis_m$`Age-range from`, tail(lis_m$`to [Days]`, 1))
y_lower <- c(lis_m$`2.5% Percentil`, tail(lis_m$`2.5% Percentil`, 1))

segments(x_lower[-length(x_lower)],y_lower[-length(x_lower)],x_lower[-1],y_lower[-length(x_lower)], col = "blue")
lowerlimit <- data.frame(x = x_lower, y = y_lower)

x_upper <- c(lis_m$`Age-range from`, tail(lis_m$`to [Days]`, 1))
y_upper <- c(lis_m$`97.5% Percentil`, tail(lis_m$`97.5% Percentil`, 1))

segments(x_upper[-length(x_upper)],y_upper[-length(x_upper)],x_upper[-1],y_upper[-length(x_upper)], col = "blue")
upperlimit <- data.frame(x = x_upper, y = y_upper)

for (i in 1: (nrow(lowerlimit)-1)){
  
  age <- c(lowerlimit$x[i+1], lowerlimit$x[i], lowerlimit$x[i], lowerlimit$x[i+1])
  
  lowerlimit_polygon <- c(lowerlimit$y[i], lowerlimit$y[i])
  upperlimit_polygon <- c(upperlimit$y[i], upperlimit$y[i])
  if(length(lowerlimit_polygon > 1)){
    polygon(age, c(upperlimit_polygon[2], upperlimit_polygon[1], lowerlimit_polygon[1], lowerlimit_polygon[2]), 
            col = rgb(red = 0 , green = 0, blue = 1, alpha = 0.25), border = NA)
  }
}

```
<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_zlog_example_m.png" align="center"/>

```bash
lis_f <- data.frame("Age-range from" = c(0, 15, 365, 10*365, 13*365, 15*365, 17*365), 
                    "to [Days]" = c(14, 365, 10*365, 13*365, 15*365, 17*365, 19*365), 
                    "Age from" = c(0, 15/365, 1, 10, 13, 15, 17), 
                    "to [Years]" = c(14/365, 1, 10, 13, 15, 17, 19),
                    "2.5% Percentil" = c(90, 134, 156, 141, 62, 54, 48), 
                    "97.5% Percentil" = c(273, 518, 369, 460, 280, 128, 95), check.names = FALSE)


x_lower <- c(lis_f$`Age-range from`, tail(lis_f$`to [Days]`, 1))
y_lower <- c(lis_f$`2.5% Percentil`, tail(lis_f$`2.5% Percentil`, 1))

segments(x_lower[-length(x_lower)],y_lower[-length(x_lower)],x_lower[-1],y_lower[-length(x_lower)], col = "red")
lowerlimit <- data.frame(x = x_lower, y = y_lower)

x_upper <- c(lis_f$`Age-range from`, tail(lis_f$`to [Days]`, 1))
y_upper <- c(lis_f$`97.5% Percentil`, tail(lis_f$`97.5% Percentil`, 1))

segments(x_upper[-length(x_upper)],y_upper[-length(x_upper)],x_upper[-1],y_upper[-length(x_upper)], col = "red")
upperlimit <- data.frame(x = x_upper, y = y_upper)

for (i in 1: (nrow(lowerlimit)-1)){
  
  age <- c(lowerlimit$x[i+1], lowerlimit$x[i], lowerlimit$x[i], lowerlimit$x[i+1])
  
  lowerlimit_polygon <- c(lowerlimit$y[i], lowerlimit$y[i])
  upperlimit_polygon <- c(upperlimit$y[i], upperlimit$y[i])
  if(length(lowerlimit_polygon > 1)){
    polygon(age, c(upperlimit_polygon[2], upperlimit_polygon[1], lowerlimit_polygon[1], lowerlimit_polygon[2]), 
            col = rgb(red = 1 , green = 0, blue = 0, alpha = 0.25), border = NA)
  }
}
```

<img src="https://github.com/SandraKla/AdRI/blob/master/www/shiny_zlog_example_f.png" align="center"/>