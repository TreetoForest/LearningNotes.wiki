

# compareCluster --组间差异基因功能分析

示例1 https://mp.weixin.qq.com/s/1_Jp8YwrNzok5nzc_EkuEg

`library(clusterProfiler)
load('data1.Rdata')
library(org.Hs.eg.db)
en_sym<-select(org.Hs.eg.db,keys = keys(org.Hs.eg.db),columns = c('ENSEMBL','SYMBOL','ENTREZID'))
data1[,11:13]<- en_sym[match(rownames(data1),en_sym$ENSEMBL),]
BC_LP<- data1$ENTREZID[!data1$BCvsLP=='']
BS_LC<- data1$ENTREZID[!data1$BCvsLC=='']
LC_LP<- data1$ENTREZID[!data1$LCvsLP=='']
gc<- list(all=union(union(BC_LP,BS_LC),LC_LP),BC_LP=BC_LP,BS_LC=BS_LC,LC_LP=LC_LP)
xx <- compareCluster(gc,
                     fun="enrichGO", 
                     OrgDb="org.Hs.eg.db", 
                     ont= "BP")
dotplot(xx, showCategory=5, includeAll=FALSE)`

![3e83f64e0dc1da2073ea15043ee39f78](https://user-images.githubusercontent.com/92903064/198008296-b1910cf5-2d27-445d-82cf-a6859a5d13e3.png)


## compareCluster结果继续挑选特定的go term展示
https://mp.weixin.qq.com/s/ChjUQq2GyK1D0hrHuuC_tg



