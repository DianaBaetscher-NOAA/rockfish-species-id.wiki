18 January 2024


Add dusky rockfish to the species id panel.


Known dusky individuals (light and dark) that were genotyped with the spp id panel:

POPmix plate (run by Claire Tobin) included duskies that were verified by Nicola's WGS work.

The analysis of that plate is in `05-unknown-species-id-template.Rmd`

Let's go ahead with the 190 samples from the POPMix collection that includes northerns and duskies.

directory:
`/home/dbaetscher/workdir/sebastesGTseq/20230111_mixedPlates/map`

### Need to make an individual VCF and then merge samples.

filename structure:
`sebastes_mixedPlates_s100_sorted.bam`


Use bamlist and generate vcf script.
`(base) [dbaetscher@node10 scripts]$ sbatch ./vcf_freebayes.sh`


### Merge new VCF file with existing baseline VCF

new VCF: `sebastes_mixedPlates_filtered.vcf`

old VCF: `sebastes_sppID_combined_filtered.recode.vcf`


Leaning on some of the VCF manipulation tools here: https://eriqande.github.io/eca-bioinf-handbook/handle-vcf.html

and specifically, the section about combining VCF files in various ways.

   ```(base) [dbaetscher@node10 sebastesGTseq]$ module unload
   (base) [dbaetscher@node10 sebastesGTseq]$ module load bio/bcftools/1.11 lib64/htslib/1.11
   (base) [dbaetscher@node10 sebastesGTseq]$ bgzip sebastes_mixedPlates_filtered.vcf
   (base) [dbaetscher@node10 sebastesGTseq]$ bgzip sebastes_sppID_combined_filtered.recode.vcf
   (base) [dbaetscher@node10 sebastesGTseq]$ bcftools sort -O z --output-file dusky.vcf.gz sebastes_mixedPlates_filtered.vcf.gz 
   Writing to /tmp/bcftools-sort.UhhUqD
   Merging 1 temporary files
   Cleaning
   Done
   (base) [dbaetscher@node10 sebastesGTseq]$ bcftools sort -O z --output-file rockfishID.vcf.gz 
   sebastes_sppID_combined_filtered.recode.vcf.gz 
   Writing to /tmp/bcftools-sort.HtB610
   Merging 1 temporary files
   Cleaning
   Done
   (base) [dbaetscher@node10 sebastesGTseq]$ bcftools index dusky.vcf.gz 
   (base) [dbaetscher@node10 sebastesGTseq]$ bcftools index rockfishID.vcf.gz 
   (base) [dbaetscher@node10 sebastesGTseq]$ bcftools merge -Oz dusky.vcf.gz rockfishID.vcf.gz > rockfish_id_w_dusky.vcf.gz
   [W::bcf_hdr_merge] Trying to combine "AC" tag definitions of different lengths
   Error at Plate_1_A01_Sat_GW603857_consensus:66: wrong number of fields in CIGAR?
```

##### Maybe the thing to do is purge some of the kelp rockfish from the VCF file and create it new a better distribution of our desired species?



### Use samplesheet and metadata information to match s-id numbers up with dark and dusky rockfishes.

Samplesheet: 

`20230110_POPMix_POP_PCOD_BFAL.csv`

Metadata with correct species assignments: 

`git-repos/rockfish-species-id/data_AFSC/POP_northerns_duskies_to_gtseq_FIXEDmetadata20230327.csv`





Needs:
1. rougheye
2. quillback
3. alutus
4. northern
5. copper
6. blackspotted
7. light dusky
8. dark (dusky)