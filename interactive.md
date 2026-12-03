---
title: Interactive
numbering:
  'Interactive Figure':
    template: Interactive Figure %s
---

::::{figure}
:label: fig6e-interactive
:kind: Interactive Figure

```{anywidget css="./widgets/fig6e.css"} ./widgets/fig6e.js
{
"data_url": "https://cn-scms-datastore.s3.us-east-1.amazonaws.com/csev-steam-1/full",
"gene": "AFP",
"chrom": "chr4",
"pos": 73436220,
"cell_type": "Hepatocytes",
"window_kb": 100
}
```

Predicted hepatocyte chromatin accessibility from STEAM-v1 across 136 mammalian species within 200 kb of the _Afp_ TSS. Left: phylogenetic tree for the 136 species. Middle: 621 hepatocyte enhancers colored by synteny group (as in [](#fig6d)). Right: Predicted hepatocyte chromatin accessibility.
::::
