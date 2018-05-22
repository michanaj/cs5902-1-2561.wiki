An Introduction to R - A Brief Tutorial for R
Dataset: US health data NHIS_2007_data.csv
--header
--rows or observations
1. Getting Started with R
  - Starting R, the R console, and R editor
  - Try to do some command like 2+3
  - Create new script and rearrange windows
2. Loading Data into R
  - Inputting a vector
    vec<-c(1,2,3,4,5,6,7) >>สร้างข้อมูล vector ให้ตัวแปร vec
    mean(vec)
    var(vec)
    sd(vec)
  - read.csv(...) >>loading a CSV file to R
    Drag and drop to R to see the file path
    NHIS<-read.csv("C:\\Big_Data\\NHIS_2007_data.csv"", header=T)
    NHIS >>to see the data
    CTR+L to clear the screen
  - Setting up a working directory
    Click on the R Console and click File->Change Directory เพื่อแก้ไขที่เก็บ folder โดยไม่ต้องพิมพ์ยาวๆ
    NHIS<-read.csv("NHIS_2007_data.csv"", header=T)
    Double check if you load the data correctly
    str(...) >>data frame structure, #observations, variables etc.
    str(NHIS)
    summary(...) >>summary, mean etc.
    summary(NHIS)
    fix(...) >> R objects max at 5000 rows
    fix(NHIS)
    notice row 6 is wired so need to be removed
Interpretting the "read.csv()" function
  - ?(read.csv)
  - help(read.csv) >>>a lot has defaults and example how to use
3. Installing packages >>> when need to use other library or package
  - Click Packages >> CRAN mirror >> select mirror site
  - Click Install Packages >> select a package to install
  - library(...) >>to use the installed library