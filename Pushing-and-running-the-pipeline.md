# Create the pipeline
```bash
$ neotools create-workflow {path}/pgsc_calc pgsc_calc_wf --omics-parameters-definition {path}/pgsc_calc/parameters.json --version 0.0.0 --description "Description"

# Example
$ neotools create-workflow /Users/gcarvalhoneto/Documents/neogenomica/pgsc_calc pgsc_calc_wf --omics-parameters-definition /Users/gcarvalhoneto/Documents/neogenomica/pgsc_calc/parameter-description-simple.json --version 1.0.1 --description "https://github.com/PGScatalog/pgsc_calc"
```

# Start the pipeline
```bash
$ neotools start-run 7849305 s3://path/to/bucket/ pgsc_calc_wf-test --parameters {path}/pgsc_calc/parameter-input.json --role-arn arn:aws:iam::767397884316:role/neogenomica.omics

# Example
$ neotools start-run 7849305 s3://healthomics-simple-test-healthomicstestckaoutput76-kojrhjfch9hb/ pgsc_calc_wf-test --parameters /Users/gcarvalhoneto/Documents/neogenomica/pgsc_calc/parameter-input.json --role-arn arn:aws:iam::767397884316:role/neogenomica.omics
```
- An example of RunID finished: [2965943](https://us-east-1.console.aws.amazon.com/omics/home#/runs/2965943)
- An example of JSON for PGSC_CALC run is `s3://bioinfo-resources/prs-resources/assets/pgscalc_input_NA12878.json`, also present in the repository root directory.
```json
[
    {
        "pheno": "s3://bioinfo-resources/prs-resources/assets/pgs_input_NA12878.fam",
        "vcf_import_dosage": false,
        "variants": "s3://bioinfo-resources/prs-resources/assets/pgs_input_NA12878.bim",
        "geno": "s3://bioinfo-resources/prs-resources/assets/pgs_input_NA12878.bed",
        "sampleset": "NA12878",
        "chrom": null,
        "format": "bfile"
    }
]
```