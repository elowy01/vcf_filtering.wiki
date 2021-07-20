This page shows how to use this method to filter a VCF generated using the [GATK](https://gatk.broadinstitute.org/hc/en-us). Below you can see where the files used in this document can be obtained:



# Step 1. Running [rfe.nf]()
This step is optional and is used to select the variant annotations that contribute the most to the filtering. It makes sense to use it if for example the caller you use decorate each variant with a lot of annotations. The higher the number of annotations you use for training the Machine-Learning (ML) model, the more resources you will need.

## Getting the INFO field variant annotations from the VCF
The first step will consist in getting from  lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz, all the INFO field annotations that GATK uses for annotating each variant type. So in the case of SNPs you can use [bcftools](http://samtools.github.io/bcftools/bcftools.html) view to select a few snps to get their annotations:
```
bcftools view -H -v snps lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz |head -n 2
chr20   60326   .       C       T       2500.15 .       AC=1;AF=0.06;AN=2;BaseQRankSum=36.33;DP=150160;Dels=0;ExcessHet=51.3251;FS=0;HaplotypeScore=22.4238;InbreedingCoeff=-0.0743;MLEAC=186;MLEAF=0.035;MQ=24.62;MQ0=64807;MQRankSum=-34.028;QD=0.17;ReadPosRankSum=19.868;SOR=1.075  GT:AD:DP:GQ:PL  0/1:24,3:27:12:12,0,116
chr20   60341   .       C       A       5150.78 .       AC=1;AF=0.064;AN=2;BaseQRankSum=20.544;DP=128978;Dels=0.02;ExcessHet=44.0111;FS=2.302;HaplotypeScore=22.5048;InbreedingCoeff=-0.0764;MLEAC=238;MLEAF=0.045;MQ=26.51;MQ0=51694;MQRankSum=-0.595;QD=0.32;ReadPosRankSum=34.121;SOR=2.96   GT:AD:DP:GQ:PL  0/1:20,1:23:14:14,0,115
```

We see a column containing the semicolon separated SNP annotations. We will need them with rfe.nf 


For the indels we use bcftools view to see a few indels:
```
bcftools view -H -v indels lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz |head -n 2
chr20   60975   .       A       ACGTGG  33128.3 .       AC=1;AF=0.107;AN=2;BaseQRankSum=3.98;DP=86500;ExcessHet=122.51;FS=0;InbreedingCoeff=-0.1197;MLEAC=553;MLEAF=0.104;MQ=35.64;MQ0=0;MQRankSum=-27.139;QD=6.32;ReadPosRankSum=-1.267;SOR=0.697  GT:AD:DP:GQ:PL  0/1:12,1:16:43:43,0,876
chr20   61162   .       T       TCCATG  65793   .       AC=1;AF=0.144;AN=2;BaseQRankSum=-11.082;DP=58200;ExcessHet=2.14748e+09;FS=25.189;InbreedingCoeff=-0.1751;MLEAC=769;MLEAF=0.145;MQ=42.52;MQ0=0;MQRankSum=-63.962;QD=6.16;ReadPosRankSum=-26.781;SOR=4.449    GT:AD:DP:GQ:PL  0/1:6,1:7:59:59,0,357
```
We see a column containing the semicolon separated INDEL annotations. We will need them with rfe.nf

## Running rfe.nf with SNPs

Execute the following command:
```
nextflow run rfe.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --vt snps --annotations '
%CHROM\t%POS\t%INFO/AC\t%INFO/AF\t%INFO/AN\t%INFO/BaseQRankSum\t%INFO/DP\t%INFO/Dels\t%INFO/ExcessHet\t%INFO/FS\t%INFO/HaplotypeScore\t%INFO/InbreedingCoeff\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQ0\t%INFO/MQRankSum\t%INFO/QD\t%INFO/ReadPosRankSum\t%INFO/SOR\t%INFO/DB\n' --true_cs NA12878.giab.SNP.chr20.non_valid.reheaded.vcf.gz --no_feats 10 --outfile selected_feats.txt 
```

Where you can see that the `--annotations` parameter contains the annotations obtained for snps in the previous section and `--no_feats` set the number of features (variant annotations) that will be selected. 

You will see a folder named `results/` containing a file named `selected_feats.txt` with the following contents:
```
Number of features: 10
Selected Features: [False  True False False False False  True False  True  True  True  True
  True  True False  True False  True False]
Feature Ranking: [ 7  1  9  8  4  6  1  3  1  1  1  1  1  1  2  1  5  1 10]
The selected features are:Index(['[4]AF', '[9]ExcessHet', '[11]HaplotypeScore', '[12]InbreedingCoeff',
       '[13]MLEAC', '[14]MLEAF', '[15]MQ', '[16]MQ0', '[18]QD', '[20]SOR'],
      dtype='object')
All features are:Index(['[3]AC', '[4]AF', '[5]AN', '[6]BaseQRankSum', '[7]DP', '[8]Dels',
       '[9]ExcessHet', '[10]FS', '[11]HaplotypeScore', '[12]InbreedingCoeff',
       '[13]MLEAC', '[14]MLEAF', '[15]MQ', '[16]MQ0', '[17]MQRankSum',
       '[18]QD', '[19]ReadPosRankSum', '[20]SOR', '[21]DB'],
      dtype='object')
```
The important bit here is the line with the selected features, which will be used with the nextflow pipeline to train the ML model used for filtering.

## Running rfe.nf with INDELs
This step is quite similar to the one followed with SNPs.

Execute the following command:
```
nextflow -C rfe.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --vt indels --true_cs NA12878.giab.INDEL.chr20.non_valid.reheaded.vcf.gz --annotations '%CHROM\t%POS\t%INFO/AC\t%INFO/AF\t%INFO/AN\t%INFO/BaseQRankSum\t%INFO/DP\t%INFO/ExcessHet\t%INFO/FS\t%INFO/InbreedingCoeff\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQ0\t%INFO/MQRankSum\t%INFO/QD\t%INFO/ReadPosRankSum\t%INFO/SOR\n'
 --no_feats 10 --outfile chr20_selected_feats.txt 
```

The output can be found in the folder named `results/`
```
$ cat selected_feats.txt
Number of features: 10
Selected Features: [False  True False False  True  True  True False  True  True  True False
  True  True False  True]
Feature Ranking: [5 1 7 3 1 1 1 4 1 1 1 6 1 1 2 1]
The selected features are:Index(['[4]AF', '[7]DP', '[8]ExcessHet', '[9]FS', '[11]MLEAC', '[12]MLEAF',
       '[13]MQ', '[15]MQRankSum', '[16]QD', '[18]SOR'],
      dtype='object')
All features are:Index(['[3]AC', '[4]AF', '[5]AN', '[6]BaseQRankSum', '[7]DP', '[8]ExcessHet',
       '[9]FS', '[10]InbreedingCoeff', '[11]MLEAC', '[12]MLEAF', '[13]MQ',
       '[14]MQ0', '[15]MQRankSum', '[16]QD', '[17]ReadPosRankSum', '[18]SOR'],
      dtype='object')
```
Again, the important line here contains the selected features, which will be used for training the model.

# Step 2. Running [train.nf]()
This step needs to run independently with SNPs and INDELs, to generated two different fitted models, one for snps and the other for INDELs, that will be used in the filtering.

## Training the model for filtering SNPs
We need the selected variant annotations obtained in the RFE step run before. The RFE step can be skipped if you already know the set of annotations to use to train the model.

Enter the following command:
```
nextflow train.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --vt snps --true_cs NA12878.giab.SNP.chr20.non_valid.reheaded.vcf.gz --annotations '%CHROM\t%POS\t%INFO/AF\t%INFO/ExcessHet\t%INFO/HaplotypeScore\t%INFO/InbreedingCoeff\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQ0\t%INFO/QD\t%INFO/SOR\n' --outprefix lc_bams.gatk.20170320.NA12878.chr20.snps
```

You will see a folder named results/ containing two files:
```
lc_bams.gatk.20170320.NA12878.chr20.snps.sav
lc_bams.gatk.20170320.NA12878.chr20.snps.score
```

The `lc_bams.gatk.20170320.NA12878.chr20.snps.sav` file contains the fitted model to be used in the filtering step and `lc_bams.gatk.20170320.NA12878.chr20.snps.score` contains an estimated score of the model.
```
$ cat lc_bams.gatk.20170320.NA12878.chr20.snps.score
Score for the logistic regression fitted model is: 0.9079904099359353
```
## Training the model for filtering INDELs
We need to run the train.nf pipeline with INDELs by executing the following command:
```
nextflow -C run train.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --vt indels --true_cs NA12878.giab.INDEL.chr20.non_valid.reheaded.vcf.gz --annotations '%CHROM\t%POS\t%INFO/AF\t%INFO/DP\t%INFO/\
ExcessHet\t%INFO/FS\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQRankSum\t%INFO/QD\t%INFO/SOR\n' --outprefix lc_bams.gatk.20170320.NA12878.chr20.indels
```
Again, we see a folder named `results/` with the output files:
```
lc_bams.gatk.20170320.NA12878.chr20.indels.sav 
lc_bams.gatk.20170320.NA12878.chr20.indels.score
```
With the serialized fitted model that can be used for filtering the indels and a file named `lc_bams.gatk.20170320.NA12878.chr20.indels.score`
with its associated score.
```
$ cat lc_bams.gatk.20170320.NA12878.chr20.indels.score
Score for the logistic regression fitted model is: 0.907823055131837
```
# Step 3. Apply the fitted model on the VCF
This step uses the apply.nf workflow and will apply the model obtained using train.nf on the VCF that will be filtered. The apply.nf pipeline needs to be run twice, one with the fitted model obtained using the snps and the other with the model derived from the indels.
It will generated two VCF files, one with the filtered SNPs and the other with the filtered indels.

## Filtering the SNPs
Enter following command:
```
nextflow run apply.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --chr chr20 --vt snps --annotations '%CHROM\t%POS\t%INFO/AF\t%INFO/ExcessHet\t%INFO/HaplotypeScore\t%INFO/InbreedingCoeff\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQ0\t%INFO/QD\t%INFO/SOR\n' --model lc_bams.gatk.20170320.NA12878.chr20.snps.sav --cutoff 0.10 --outprefix lc_bams.gatk.20170320.NA12878.chr20.filt.snps
```
Where the `--model` parameter points to the model obtained using the train.nf pipeline with the SNPs, `--chr` specifies the chromosome that will be analysed. `--annotations` is a string containing the same variant annotations that were used to train the model, the --model parameter will point to the file containing the model generated using train.nf and finally, the `--cutoff` parameter is used to set the threshold value for the filtering. The higher the value, the more variants will be filtered out.

After running the apply.nf workflow, you will see a folder named `results/` containing the filtered VCF along its index file.

If you have a look to this file using bcftools:
```
$ bcftools view -H lc_bams.gatk.20170320.NA12878.chr20.filt0.1.snps.vcf.gz |head -n 2
chr20   60326   .       C       T       2500.15 MLFILT  AC=1;AF=0.06;AN=2;BaseQRankSum=36.33;DP=150160;Dels=0;ExcessHet=51.3251;FS=0;HaplotypeScore=22.4238;InbreedingCoeff=-0.0743;MLEAC=186;MLEAF=0.035;MQ=24.62;MQ0=64807;MQRankSum=-34.028;QD=0.17;ReadPosRankSum=19.868;SOR=1.075;prob_TP=0       GT:AD:DP:GQ:PL  0/1:24,3:27:12:12,0,116
chr20   60341   .       C       A       5150.78 MLFILT  AC=1;AF=0.064;AN=2;BaseQRankSum=20.544;DP=128978;Dels=0.02;ExcessHet=44.0111;FS=2.302;HaplotypeScore=22.5048;InbreedingCoeff=-0.0764;MLEAC=238;MLEAF=0.045;MQ=26.51;MQ0=51694;MQRankSum=-0.595;QD=0.32;ReadPosRankSum=34.121;SOR=2.96;prob_TP=0        GT:AD:DP:GQ:PL  0/1:20,1:23:14:14,0,115
```
In this example, we see two SNPs that have been filtered as the 7th column, the `FILTER` column, shows.
We can also have a look to the SNPs that should be retained by doing:
```
$ bcftools view -H -f 'PASS' lc_bams.gatk.20170320.NA12878.chr20.filt0.1.snps.vcf.gz | head -n 2
chr20   64013   .       G       C       10610.5 PASS    AC=1;AF=0.118;AN=2;BaseQRankSum=-4.179;DP=27076;Dels=0;ExcessHet=156.1;FS=1.093;HaplotypeScore=0.5371;InbreedingCoeff=-0.1406;MLEAC=518;MLEAF=0.098;MQ=57.59;MQ0=325;MQRankSum=-59.806;QD=2.49;ReadPosRankSum=-18.481;SOR=0.546;prob_TP=0.32   GT:AD:DP:GQ:PL  0/1:5,1:6:8:8,0,162
chr20   64071   .       C       G       8947.51 PASS    AC=1;AF=0.114;AN=2;BaseQRankSum=18.408;DP=31936;Dels=0;ExcessHet=159.501;FS=2.807;HaplotypeScore=1.3691;InbreedingCoeff=-0.139;MLEAC=501;MLEAF=0.094;MQ=52.45;MQ0=2900;MQRankSum=-43.338;QD=2.16;ReadPosRankSum=9.796;SOR=0.534;prob_TP=0.1289 GT:AD:DP:GQ:PL  0/1:6,1:7:5:5,0,190
I
```
Now, we can see the `PASS` label on the `FILTER` column meaning that these two variants should be retained according to the desired sensitivity cut-of value.
## Filtering the INDELs
To filter indels you need to use, as in the case of the SNPs, the apply.nf pipeline. Now it has to be run with the model trained for the INDELs and with the following command:
```
nextflow run apply.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --chr chr20 --vt indels --annotations '%CHROM\t%POS\t%INFO/AF\t%INFO/DP\t%INFO/ExcessHet\t%INFO/FS\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQRankSum\t%INFO/QD\t%INFO/SOR\n' --model lc_bams.gatk.20170320.NA12878.chr20.indels.sav --cutoff 0.10 --outprefix lc_bams.gatk.20170320.NA12878.chr20.filt.indels
```
The filtered VCF will be put in the `results/` folder

# Filtering results using different --cutoff values
In this section we are going to use the apply.nf workflow with different `--cutoff` values to see how this parameter affect the output of the filtering process. Running this analysis with different cutoff values is recommended to select the optimal cutoff value that will balance the sensetivity/specificity levels. For this benchmarking analysis we have again used the biallelic VCF for chromosome 20 generated using GATK for sample NA12878 and we have compared the SNP and INDEL sites passing the filtering in our VCF with the sites generated by Genome-In-A-Bottle [GIAB](https://www.nist.gov/programs-projects/genome-bottle) for the NA12878 sample.The GIAB NA12878 call set is widely used in variation studies for benchmarking as it is considered a reference call set.

## Benchmarking SNPs 
Wr have benchmarked our filtered SNP VCF in two types of genomic regions as defined by GIAB:
* The [high-confidence regions](https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh38/HG001_GRCh38_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_nosomaticdel_noCENorHET7.bed)
* All regions

### High-confidence regions
```
+--------+-------+--------+------+--------+------+--------+--------------+--------------+
| cutoff |    TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| unfilt | 53353 |  79.69 | 13599|  20.31 | 7988 |   13.02|        66950 |        61341 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.10   | 59384 |   88.7 | 7566 |  11.3  | 1377 |   2.27 |        66950 |        60761 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.15   | 59303 |  88.58 | 7647 |  11.42 | 1311 |   2.16 |        66950 |        60614 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.20   | 59198 |  88.42 | 7752 |  11.58 | 1238 |   2.05 |        66950 |        60436 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.25   | 59095 |  88.27 | 7855 |  11.73 | 1176 |   1.95 |        66950 |        60271 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.30   | 58999 |  88.12 | 7951 |  11.88 | 1121 |   1.86 |        66950 |        60120 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.35   | 58907 |  87.99 | 8043 |  12.01 | 1026 |   1.71 |        66950 |        59933 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------+
| 0.40   | 58813 |  87.85 | 8137 |  12.15 |  948 |   1.59 |        66950 |        59761 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.45   | 58698 |  87.67 | 8252 |  12.33 |  879 |   1.48 |        66950 |        59577 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.50   | 58561 |  87.47 | 8389 |  12.53 |  804 |   1.35 |        66950 |        59365 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.55   | 58367 |  87.18 | 8583 |  12.82 |  728 |   1.23 |        66950 |        59095 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.60   | 58107 |  86.79 | 8843 |  13.21 |  630 |   1.07 |        66950 |        58737 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.65   | 57776 |   86.3 | 9174 |  13.7  |  535 |   0.92 |        66950 |        58311 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.70   | 57185 |  85.41 | 9765 |  14.59 |  422 |   0.73 |        66950 |        57607 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.75   | 56086 |  83.77 | 10864|  16.23 |  285 |   0.51 |        66950 |        56371 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.80   | 53585 |  80.04 | 13365|  19.96 |  151 |   0.28 |        66950 |        53736 |
|--------+-------+--------+------+--------+------+--------+--------------+--------------|
| 0.85   | 46060 |  68.8  | 20890|  31.2  |   68 |   0.15 |        66950 |        46128 |
|--------+------+--------+-------+--------+------+--------+--------------+--------------|
| 0.90   | 7095 |   10.6 | 59855 |   89.4 |    2 |   0.03 |        66950 |         7097 |
|--------+------+--------+-------+--------+------+--------+--------------+--------------|
| 0.95   | 7095 |   10.6 | 59855 |   89.4 |    2 |   0.03 |        66950 |         7097 |
+--------+------+--------+-------+--------+------+--------+--------------+--------------+
```
### All regions
```
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| cutoff |    TP |   %_TP |   FN |   %_FN |    FP |   %_FP |   total_cat1 |   total_cat2 |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| unfilt | 53874 |  79.28 | 14078|  20.72 | 32791 |  37.84 |     67952    |     86665    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.1    | 60111 |  88.46 | 7841 |  11.54 | 11462 |  16.01 |     67952    |     71573    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.15   | 60019 |  88.33 | 7933 |  11.67 | 10862 |  15.32 |     67952    |     70881    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.20   | 59902 |  88.15 | 8050 |  11.85 | 10331 |  14.71 |     67952    |     70233    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.25   | 59785 |  87.98 | 8167 |  12.02 | 9930  |  14.24 |     67952    |     69715    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.30   | 59682 |  87.83 | 8270 |  12.17 | 9564  |  13.81 |     67952    |     69246    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.35   | 59581 |  87.68 | 8371 |  12.32 | 9169  |  13.34 |     67952    |     68750    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.40   | 59480 |  87.53 | 8472 |  12.47 | 8864  |  12.97 |     67952    |     68344    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.45   | 59351 |  87.34 | 8601 |  12.66 | 8546  |  12.59 |     67952    |     67897    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.50   | 59205 |  87.13 | 8747 |  12.87 | 8227  |   12.2 |     67952    |     67432    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.55   | 58997 |  86.82 | 8955 |  13.18 | 7900  |  11.81 |     67952    |     66897    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.60   | 58726 |  86.42 | 9226 |  13.58 | 7547  |  11.39 |     67952    |     66273    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.65   | 58379 |  85.91 | 9573 |  14.09 | 7167  |  10.93 |     67952    |     65546    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.70   | 57756 |  85    |10196 |  15    | 6699  |  10.39 |     67952    |     64455    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.75   | 56609 |  83.31 |11343 |  16.69 | 6091  |  9.71  |     67952    |     62700    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.80   | 54032 |  79.51 |13920 |  20.49 | 5297  |  8.93  |     67952    |     59329    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.85   | 46387 |  68.26 |21565 |  31.74 | 4104  |  8.13  |     67952    |     50491    |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.90   | 7128  |  10.49 |60824 |  89.51 |  354  |  4.73  |     67952    |     7482     |
|--------+-------+--------+------+--------+-------+--------+--------------+--------------|
| 0.95   | 7128  |  10.49 |60824 |  89.51 |  354  |  4.73  |     67952    |     7482     |
+--------+-------+--------+------+--------+-------+--------+--------------+--------------+~
```

## Benchmarking INDELs
These are the results we have obtained for INDELs

### High-confidence regions
+---------+------+--------+------+--------+------+--------+--------------+--------------+
| cutoff  |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|---------+------+--------+------+--------+------+--------+--------------+--------------|
| unfilt  | 4225 |  38.64 | 6710 |  61.36 | 4089 |  49.18 |        10935 |         8314 |
+---------+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_1
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.1 | 4149 |  37.94 | 6786 |  62.06 |  789 |  15.98 |        10935 |         4938 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_15
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.15 | 4121 |  37.69 | 6814 |  62.31 |  584 |  12.41 |        10935 |         4705 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_20
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.20 | 4096 |  37.46 | 6839 |  62.54 |  473 |  10.35 |        10935 |         4569 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_25
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.25 | 4068 |   37.2 | 6867 |   62.8 |  381 |   8.56 |        10935 |         4449 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_30
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.30 | 4039 |  36.94 | 6896 |  63.06 |  303 |   6.98 |        10935 |         4342 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_35
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.35 | 3966 |  36.27 | 6969 |  63.73 |  229 |   5.46 |        10935 |         4195 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_40
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.40 | 3903 |  35.69 | 7032 |  64.31 |  171 |    4.2 |        10935 |         4074 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_45
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.45 | 3791 |  34.67 | 7144 |  65.33 |  140 |   3.56 |        10935 |         3931 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_50
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.50 | 3650 |  33.38 | 7285 |  66.62 |  110 |   2.93 |        10935 |         3760 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_55
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.55 | 3470 |  31.73 | 7465 |  68.27 |   93 |   2.61 |        10935 |         3563 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_60
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.60 | 3256 |  29.78 | 7679 |  70.22 |   77 |   2.31 |        10935 |         3333 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_65
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.65 | 3018 |   27.6 | 7917 |   72.4 |   62 |   2.01 |        10935 |         3080 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_70
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.70 | 2729 |  24.96 | 8206 |  75.04 |   51 |   1.83 |        10935 |         2780 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_75
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.75 | 2360 |  21.58 | 8575 |  78.42 |   41 |   1.71 |        10935 |         2401 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_80
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.80 | 1924 |  17.59 | 9011 |  82.41 |   27 |   1.38 |        10935 |         1951 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_85
+----+------+--------+------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |   FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+------+--------+------+--------+--------------+--------------|
| 0.85 | 1353 |  12.37 | 9582 |  87.63 |   17 |   1.24 |        10935 |         1370 |
+----+------+--------+------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_90
+----+------+--------+-------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |    FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+-------+--------+------+--------+--------------+--------------|
| 0.90 |  685 |   6.26 | 10250 |  93.74 |   10 |   1.44 |        10935 |          695 |
+----+------+--------+-------+--------+------+--------+--------------+--------------+
Stats for dir: /hps/nobackup/production/reseq-info/ernesto/VCF_MLFILT/CHR20/GATK/APPLY/INDELS/results/filt_0_95
+----+------+--------+-------+--------+------+--------+--------------+--------------+
|    |   TP |   %_TP |    FN |   %_FN |   FP |   %_FP |   total_cat1 |   total_cat2 |
|----+------+--------+-------+--------+------+--------+--------------+--------------|
| 0.95 |  112 |   1.02 | 10823 |  98.98 |    3 |   2.61 |        10935 |          115 |
+----+------+--------+-------+--------+------+--------+--------------+--------------+


### All regions