== Objectives ==

1.Use this list of genes:genelist.txt as your query set and run a g:profiler enrichment analysis

Time estimated: 1 h ; taken 1 h; date started: 2021-03-08; date completed: 2021-03-08

== Process ==

1. Run the Query using genelist.txt
2. Setup g:profile parameters: data sources as Reactome, Go biologoical process, and Wiki pathways. 

== Result ==

Use this list of genes:genelist.txt as your query set and run a g:profiler enrichment analysis with the following parameters:

Data sources : Reactome, Go biologoical process, and Wiki pathways
Multiple hypothesis testing - Benjamini hochberg
Answer the questions below:
1. What is the top term returned in each data source?

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

3. How many genes from our query are found in the above genesets?

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?