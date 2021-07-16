This page shows how to use this method to filter a VCF generated using the [GATK](https://gatk.broadinstitute.org/hc/en-us). Below you can see where the files used in this document can be obtained:



# Step 1. Running [rfe.nf]()
This step is optional and is used to select the variant annotations that contribute the most to the filtering. It makes sense to use it if for example the caller you use decorate each variant with a lot of annotations. The higher the number of annotations you use for training the Machine-Learning (ML) model, the more resources you will need.

## Getting the INFO field variant annotations from the VCF
The first step will consist in getting from  lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz, all the INFO field annotations that GATK uses for annotating each variant type. So in the case of SNPs you can use [bcftools]() view to select a few snps to get their annotations:

bcftools view -H -v snps lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz |head -n 2
chr20   60326   .       C       T       2500.15 .       AC=1;AF=0.06;AN=2;BaseQRankSum=36.33;DP=150160;Dels=0;ExcessHet=51.3251;FS=0;HaplotypeScore=22.4238;InbreedingCoeff=-0.0743;MLEAC=186;MLEAF=0.035;MQ=24.62;MQ0=64807;MQRankSum=-34.028;QD=0.17;ReadPosRankSum=19.868;SOR=1.075  GT:AD:DP:GQ:PL  0/1:24,3:27:12:12,0,116
chr20   60341   .       C       A       5150.78 .       AC=1;AF=0.064;AN=2;BaseQRankSum=20.544;DP=128978;Dels=0.02;ExcessHet=44.0111;FS=2.302;HaplotypeScore=22.5048;InbreedingCoeff=-0.0764;MLEAC=238;MLEAF=0.045;MQ=26.51;MQ0=51694;MQRankSum=-0.595;QD=0.32;ReadPosRankSum=34.121;SOR=2.96   GT:AD:DP:GQ:PL  0/1:20,1:23:14:14,0,115

We see a column containing the semicolon separated SNP annotations. We will need them with rfe.nf 


For the indels we use bcftools view to see a few indels:
bcftools view -H -v indels lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz |head -n 2
chr20   60975   .       A       ACGTGG  33128.3 .       AC=1;AF=0.107;AN=2;BaseQRankSum=3.98;DP=86500;ExcessHet=122.51;FS=0;InbreedingCoeff=-0.1197;MLEAC=553;MLEAF=0.104;MQ=35.64;MQ0=0;MQRankSum=-27.139;QD=6.32;ReadPosRankSum=-1.267;SOR=0.697  GT:AD:DP:GQ:PL  0/1:12,1:16:43:43,0,876
chr20   61162   .       T       TCCATG  65793   .       AC=1;AF=0.144;AN=2;BaseQRankSum=-11.082;DP=58200;ExcessHet=2.14748e+09;FS=25.189;InbreedingCoeff=-0.1751;MLEAC=769;MLEAF=0.145;MQ=42.52;MQ0=0;MQRankSum=-63.962;QD=6.16;ReadPosRankSum=-26.781;SOR=4.449    GT:AD:DP:GQ:PL  0/1:6,1:7:59:59,0,357

We see a column containing the semicolon separated INDEL annotations. We will need them with rfe.nf

## Running rfe.nf with SNPs

Execute the following command:
nextflow run rfe.nf --vcf lc_bams.gatk.20170320.NA12878.chr20.ready.vcf.gz --vt snps --annotations '%CHROM\t%POS\t%INFO/BaseQRankSum\t%INFO/DP\t%INFO/Dels\t%INFO/ExcessHet\t%INFO/FS\t%INFO/HaplotypeScore\t%INFO/InbreedingCoeff\t%INFO/MLEAC\t%INFO/MLEAF\t%INFO/MQ\t%INFO/MQ0\t%INFO/MQRankSum\t%INFO/QD\t%INFO/ReadPosRankSum\t%INFO/SOR\t%INFO/DB\n' --true_cs NA12878.giab.SNP.chr20.non_valid.reheaded.vcf.gz --no_feats 10 --outfile selected_feats.txt 

Where you can see that the --annotations parameter contains the annotations obtained for snps in the previous section and --no_feats set the number of features (variant annotations) that will be selected. 

You will see a folder named results/ containing a file named selected_feats.txt with the following contents:
Number of features: 10
Selected Features: [False False False  True  True  True  True  True  True  True  True False
  True False  True False]
Feature Ranking: [6 4 5 1 1 1 1 1 1 1 1 2 1 3 1 7]
The selected features are:Index(['[6]ExcessHet', '[7]FS', '[8]HaplotypeScore', '[9]InbreedingCoeff',
       '[10]MLEAC', '[11]MLEAF', '[12]MQ', '[13]MQ0', '[15]QD', '[17]SOR'],
      dtype='object')
All features are:Index(['[3]BaseQRankSum', '[4]DP', '[5]Dels', '[6]ExcessHet', '[7]FS',
       '[8]HaplotypeScore', '[9]InbreedingCoeff', '[10]MLEAC', '[11]MLEAF',
       '[12]MQ', '[13]MQ0', '[14]MQRankSum', '[15]QD', '[16]ReadPosRankSum',
       '[17]SOR', '[18]DB'],
      dtype='object')
The important bit here is the line with the selected features, 



