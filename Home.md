# Praktikum Probstat 2
### Vania Rizky Juliana Wachid
### 5025201215

# 1
Ya, install library biasa. Masukkan datanya. Saya hitung manual ada 9 jadi ```n=9```  
```r
install.packages("BSDA")

library(BSDA)

orang.ke = c(seq(1:9))
oksigen.sebelum = c(78, 75, 67, 77, 70, 72, 78, 74, 77)
oksigen.sesudah = c(100, 95, 70, 90, 90, 90, 89, 90, 100)
data = data.frame(orang.ke,oksigen.sebelum, oksigen.sesudah)
n = 9
```

# a
```r
selisih = data$oksigen.sesudah - data$oksigen.sebelum
cat("Standar deviasi selisih pasangan pengamatan : ")
standardev = sd(selisih)
standardev
```

### OUTPUT
```r
# Standar deviasi selisih pasangan pengamatan :
# [1] 6.359595
```


# b
Menggunakan t karena hanya 9 objek  
Hipotesis 0 : Tidak ada pengaruh signifikan, maka mu = 0  
Hipotesis 1 : Ada pengaruh signifikan, maka mu != 0  
mu = 0   
  
Cari rata rata selisihnya dahulu (x bar)
```r
xbar = mean(selisih)
xbar
#xbar = 16.22222
```

Cari nilai t statistik terlebih dahulu menggunaan rumus ```(xbar - mu / sd/sqrt(n)) ``` 
```r
tstastistik =( (xbar - mu) / (standardev / sqrt(n)))
tstastistik
#tstastistik = 7.652479
#Cari pvalue, karena merupakan uji 2 arah "two sided" maka dikali 2
pvalue = 2 * pt(-abs(tstastistik), df=n-1)
pvalue
#pvalue = 6.003179e-05
```


# c
Hipotesis 0 : Tidak ada pengaruh signifikan, maka mu = 0
Hipotesis 1 : Ada pengaruh signifikan, maka mu != 0
Digunakan uji 2 arah sehingga alternative nya adalah "two.sided"
Signifikannya 5% maka CI nya 95%
```r
t.test(x=data$oksigen.sesudah, y=data$oksigen.sebelum,
       alternative = "two.sided",
       mu = 0, paired = TRUE, var.equal = TRUE,
       conf.level = 0.95)
```
### OUTPUT
```r
t = 7.6525, df = 8, p-value = 6.003e-05
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
  11.33381 21.11064
sample estimates:
   mean of the differences 
 16.22222 
```

Keputusan : Tolak Hipotesis 0  
Dengan CI 95%, mu berada diantara 11.33381 dan 21.11064  

# 2
Saya tidak pakai library karena menurut saya tidak perlu.  
Masukkan saja data data yang diberikan
```r
standardev = 3900
n = 100
xbar = 23500
mu = 20000
```

Hipotesis 0 : mu >= 20000
Hipotesis 1 : mu < 20000

Cari p-value untuk mengambil keputusan. Pakai distribusi normal karena ```n>30```
```r
zstastistik =( (xbar - mu) / (standardev / sqrt(n)))
pvalue = pnorm(-abs(zstastistik))
pvalue
#pvalue = [1] 1.425032e-19
```

# a
Terima Hipotesis 0 yaitu mobil rata-rata dikemudikan lebih dari 20.000 km pertahun

# b dan c
Tidak diberikan siginificant level. Namun pvalue yang bernilai 1.425032e-19 sudah cukup kecil.  
Maka keputusannya adalah terima Hipotesis 0 yaitu mobil rata-rata dikemudikan lebih dari 20.000 km pertahun













