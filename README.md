# jax-atac-code

Code and a reproducible article for _Evolutionary transfer learning enables organism-wide inference of mammalian enhancer landscapes_ (Qiu, Daza, Welsh et al.), published at [shendure.curve.space](https://shendure.curve.space/articles/evolutionary-transfer-learning) ([doi:10.62329/hxkk6249](https://doi.org/10.62329/hxkk6249)).

- `article.md`, `supplementary.md`, `data.md` and `interactive.md`: the article's pages.
- `reproducing_figures/`: an R notebook for each main and supplementary figure. Each reads its data from the lab's server.
- `widgets/`: the interactive STEAM-v1 explorer (Figure 6e).
- `section_*`, `bin/`, `help_code/`: the analysis code.
- `curvenote.yml`: the project's configuration.

## Setup

You need Node.js 18 or later, R, and Jupyter with the R kernel.

1. **Curvenote**

   ```bash
   npm install -g curvenote
   ```

2. **R and its Jupyter kernel**

   ```bash
   brew install r
   pip install jupyter
   R -e 'install.packages("IRkernel", repos="https://cloud.r-project.org"); IRkernel::installspec()'
   ```

   `jupyter kernelspec list` should now show `ir`.

3. **The R packages the notebooks use**

   ```bash
   R -e 'install.packages(c("RColorBrewer","dplyr","ggplot2","ggridges","gplots","htmlwidgets","magrittr","patchwork","plotly","reshape2","scales","viridis"), repos="https://cloud.r-project.org")'
   ```

## Preview the article

```bash
CURVENOTE_FIGURE=1 curvenote start
```

Open http://localhost:3000. `CURVENOTE_FIGURE=1` turns on Curvenote Figure, which this article's figures use: panels on each figure's print image, Code buttons and the interactive panels. It is in Early Access.

## Run the notebooks

The figures in `reproducing_figures/` show their outputs once the notebooks have run. Run them while building:

1. Start a Jupyter server in this folder and leave it running:

   ```bash
   jupyter server --no-browser --port 8890 --ServerApp.token=local
   ```

2. In another terminal, build with the notebooks run one at a time:

   ```bash
   CURVENOTE_FIGURE=1 JUPYTER_BASE_URL=http://localhost:8890 JUPYTER_TOKEN=local \
     curvenote build --execute --execute-parallel 1
   ```

The outputs are saved in `_build/execute`, and later builds reuse them until a notebook's code changes. To run them all again, run `curvenote clean --execute` first. The notebooks download their data, so you need to be online; Figure 3 reads a 511 MB file.

`curvenote start --execute` runs them in the same way, with the same variables.

If a build stops with a kernel that "did not become ready", R kernels from an earlier run may still be busy. Restart the Jupyter server and build again.
