# Citations

See the [Distill documentation](https://rstudio.github.io/distill/citations.html).

## Citing sources

Sources can be included in the References section of an article appendix using standard R Markdown notation, or by using the `nocite` YAML parameter.

```yaml
bibliography: sources.bib
csl: ../../inst/csl/mla.csl
nocite: | 
  @omni_projectile_nodate, @lumen_projectile_nodate, @khan_projectile_nodate
```

## Citation style language

## Creating bibliography files

[ZoteroBib](https://zbib.org) can be used to create BibTeX `.bib` files from a list of URLs.