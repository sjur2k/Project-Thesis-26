## Thesis preface

This thesis concludes my specialisation project at the Department of Engineering Cybernetics, NTNU, in the autumn of 2026. The work was carried out in collaboration with the Automatic Control and Safety section of the Industrial Control Systems group (BE-ICS) at CERN. It is contributing to the Full Remote Alignment System (FRAS) for the High-Luminosity LHC. It serves as preliminary work for my master's thesis, which will extend the framework presented here.

... Continue reading in the most recent ```thesis.pdf``` render.

## Running the notebooks
Create a virtual environment and install the dependencies. A Linux example:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name motor-analysis
```

#### Running code
Run each notebook in your IDE of choice, or with `jupyter lab` from the command line. Use the python executable from the virtual environment as your kernel (ipykernel in jupyterlab).

#### Saving figures
All plotting functions in `tools.ipynb` return `figure` and `axes` objects, but are ignored by default. Saving high-resolution figures can therefore be done like:
```python
fig, axes = plot_function()
fig.savefig("filename.fileextension")
```
`pdf`, `svg` and `eps` are all good for vector graphics.

#### Generating the pdf report
The PDF report is rendered from the notebooks with Quarto. Labels such as `{#sec-…}` and `{#fig-…}`, and the `#|` options at the top of code cells, are Quarto syntax for cross-references and figure settings. They have no effect when running the notebooks and can be ignored. The notebooks are meant to run while the PDF is meant to be read.

To render the pdf report, you need some additions to the setup. On Linux, run
```bash
quarto install tinytex
sudo apt install librsvg2-bin
quarto render --to pdf
```
in the ```project_thesis```-folder with the virtual environment active. If you have not executed the code yet, you need to set the `--execute` flag when rendering (this will take a few minutes). The output pdf will end up in the gitignored ```_book```-folder.


#### On using the functions in `tools.ipynb`
Not all data series have glitches in the LGC fit or in the resolver values. Those do not need despiking. A full pipeline from nxcals query to finished coupling estimate has not yet been gathered in one repo, but with data files like the ones in the `data`-folder, the chain is fully reusable.
