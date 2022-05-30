# Praktikum Probstat 2
### Vania Rizky Juliana Wachid
### 5025201215

# Nomor 1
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

# 1a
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


# 1b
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


# 1c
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

# Nomor 2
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

# 2a
Terima Hipotesis 0 yaitu mobil rata-rata dikemudikan lebih dari 20.000 km pertahun

# 2b dan 2c
Tidak diberikan siginificant level. Namun pvalue yang bernilai 1.425032e-19 sudah cukup kecil.  
Maka keputusannya adalah terima Hipotesis 0 yaitu mobil rata-rata dikemudikan lebih dari 20.000 km pertahun

# Nomor 3
# 3a
Uji mean pake rumus nomer 8 (cek dibuku)  
H0 : mean Bandung = mean Bali maka mean Bandung - mean Bali = 0  
H1 : mean Bandung != mean Bali maka mean Bandung - mean Bali != 0

# 3b
Hitung sample statistik
```r
nBandung = 19
nBali = 27
meanBandung = 3.64
meanBali = 2.79
sdBandung = 1.67
sdBali = 1.32
significantlevel = 0.05

#Cari SP2 dulu
SP2 = ((nBandung-1)*sdBandung*sdBandung + (nBali-1)*sdBali*sdBali)/ (nBandung+nBali-2)

#Hitung t statistik pakai rumus nomer 8 (cek dibuku)
tstatistik = (meanBandung-meanBali - 0)/(sqrt(SP2*(1/nBandung + 1/nBali)))
#-0 karena hipotesis 0 nya rata-rata Bandung = rata-rata Bali
```
# 3c
Lakukan uji statistik dengan df = 2
tentukan batas atas dan bawah dari meanBandung-meanBali
```r
t = qt(p=significantlevel, df=2)
batasAtas = (meanBandung - meanBali) - t*(sqrt(SP2*(1/nBandung + 1/nBali)))
batasBawah = (meanBandung - meanBali) + t*(sqrt(SP2*(1/nBandung + 1/nBali)))
#batasAtas = 2.138197
#batasBawah = -0.4381968
```

# 3d
Nilai kritikal
Sudah di 3c, 
```r
t = qt(p=significantlevel, df=2)
#t = -2.919986
```

# 3e
Keputusan  
Diperoleh ```batasAtas = 2.138197``` dan ```batasBawah = -0.4381968```  
batas tersebut merupakan mean Bandung - mean Bali maka  
``` -0.4381968 < mean Bandung - mean Bali < 2.138197 ```

# 3f
Kesimpulan
Hipotesis 0 diterima, mean Bandung = mean Bali

# Nomor 4
# 4a
Saya bagi ke 3 data sesuai groupnya.
Saya gambar qq plotnya saja untuk tiap grupnya
```r
library(BSDA)
my_data <- read.delim('https://rstatisticsandresearch.weebly.com/uploads/1/0/2/6/1026585/onewayanova.txt')
df = data.frame(my_data)

data1 = df[df$Group == "1",]
data1

qqnorm(data1$Length, pch = 1, frame = FALSE)
qqline(data1$Length, col = "steelblue", lwd = 2)

data2 = df[df$Group == "2",]

qqnorm(data2$Length, pch = 1, frame = FALSE)
qqline(data2$Length, col = "steelblue", lwd = 2)

data3 = df[df$Group == "3",]

qqnorm(data3$Length, pch = 1, frame = FALSE)
qqline(data3$Length, col = "steelblue", lwd = 2)

```
berikut gambarnya
![image](https://cdn.discordapp.com/attachments/869563207658913802/980704027312545872/Screen_Shot_2022-05-30_at_9.31.25_AM.png)  
![image](https://cdn.discordapp.com/attachments/869563207658913802/980704027593555988/Screen_Shot_2022-05-30_at_9.31.00_AM.png)
![image](https://cdn.discordapp.com/attachments/869563207658913802/980704027895533598/Screen_Shot_2022-05-30_at_9.30.40_AM.png)















