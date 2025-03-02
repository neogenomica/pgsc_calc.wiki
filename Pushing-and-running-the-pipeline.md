# Create the pipeline
```bash
$ neotools create-workflow {path}/nf-cnv-dna-germline/nf-cnv-target-dna-germline nf-cnv-target-dna-germline --omics-parameters-definition {path}/nf-cnv-dna-germline/parameters.json --version 0.0.0 --description "WES CNV germline vcf test"

# Example
$ neotools create-workflow /Users/gcarvalhoneto/Documents/neogenomica/pipelines/nf-cnv-dna-germline/nf-cnv-target-dna-germline nf-cnv-target-dna-germline --omics-parameters-definition /Users/gcarvalhoneto/Documents/neogenomica/pipelines/nf-cnv-dna-germline/parameters.json --version 0.0.0 --description "WES CNV germline vcf test"
```

# Start the pipeline
```bash
$ neotools start-run 7446418 s3://healthomics-simple-test-healthomicstestckaoutput76-kojrhjfch9hb/ nf-risk-pgs_NA12878 --parameters {path}/nf-risk-pgs/run_parameters.json --role-arn arn:aws:iam::767397884316:role/neogenomica.omics

# Example
$ neotools start-run 7446418 s3://healthomics-simple-test-healthomicstestckaoutput76-kojrhjfch9hb/ nf-risk-pgs_NA12878 --parameters /Users/gcarvalhoneto/Documents/neogenomica/pipelines/nf-risk-pgs/run_parameters.json --role-arn arn:aws:iam::767397884316:role/neogenomica.omics
```