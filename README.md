# <a href="https://docs.bikenetkit.org/GrowBikeNet/"><img src="https://github.com/BikeNetKit/GrowBikeNet/raw/main/docs/source/_static/logo_growbikenet.svg" alt="GrowBikeNet" width="292.63" height="59"></a>

[![Conda Version](https://img.shields.io/conda/vn/conda-forge/growbikenet?color=10d249)](https://anaconda.org/conda-forge/growbikenet)
[![PyPI Version](https://img.shields.io/pypi/v/growbikenet?color=10d249)](https://pypi.org/project/growbikenet/)
[![Docs](https://github.com/BikeNetKit/GrowBikeNet/actions/workflows/docs.yml/badge.svg)](https://docs.bikenetkit.org/GrowBikeNet/)
[![Test](https://github.com/BikeNetKit/GrowBikeNet/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/BikeNetKit/GrowBikeNet/actions/workflows/test.yml)
[![Code coverage](https://codecov.io/gh/BikeNetKit/GrowBikeNet/graph/badge.svg)](https://codecov.io/gh/BikeNetKit/GrowBikeNet)
[![Human created](https://raw.githubusercontent.com/BikeNetKit/.github/refs/heads/main/profile/_static/badge_humancreated.svg)](https://github.com/BikeNetKit/.github/blob/main/CONTRIBUTING.md#ai-usage-policy)
[![Mastodon Follow](https://img.shields.io/mastodon/follow/116693348622375119?domain=https%3A%2F%2Ffosstodon.org)](https://fosstodon.org/@BikeNetKit)
[![status](https://joss.theoj.org/papers/dc8d121f3fa2380e905f610708e097d5/status.svg)](https://joss.theoj.org/papers/dc8d121f3fa2380e905f610708e097d5)

The Python package `growbikenet` grows an urban bicycle network from scratch or from an existing bicycle network. You can download street and bike network data with a single line of code, simulate different bicycle network growth scenarios, and export and plot the resulting prioritized growth steps.

[![Example Rome](https://github.com/BikeNetKit/GrowBikeNet/raw/main/docs/source/_static/growbikenet_animated.gif)](https://bikenetkit.org/growbikenet/rome_it)

GrowBikeNet is a decision support tool for urban planners inspired by the Dutch CROW Design manual for bicycle traffic. It is also useful for proactive citizens to create a compelling vision for urban cycling in their city, and it aims to foster research on bicycle networks. 

GrowBikeNet is customizable and data-driven allowing to explore different scenarios - for example, you can import and make use of your own custom data sets like points of interest or traffic flows, or limit network development to specific streets to adapt the software to your local needs.

## When to use
GrowBikeNet works well for most cities on the planet. It can grow a bicycle network from scratch which makes most sense for cities that have only negligible bicycle infrastructure, like Athens, Kyiv, Naples. It can also extend an existing bicycle network, which works best if it is not too developed already, like Berlin, Prague, Rome.

For alternative approaches, or for cities with more developed bicycle networks, consider using [LinkBikeNet](https://github.com/BikeNetKit/LinkBikeNet) or [FixBikeNet](https://github.com/BikeNetKit/FixBikeNet).

## Installation

### The easy way

The recommended way to install GrowBikeNet is using [`conda`](https://docs.conda.io/projects/conda/en/latest/index.html):

```
conda install growbikenet -c conda-forge
```

### Advanced and development installations
For more installation options, see our [Installation docs](https://docs.bikenetkit.org/GrowBikeNet/installation/).

## Usage
We provide a minimum working example in two formats:

- Python script ([examples/mwe.py](examples/mwe.py))
- Jupyter notebook ([examples/mwe.ipynb](examples/mwe.ipynb))

For a walkthrough with illustrative examples, see our [Usage docs](https://docs.bikenetkit.org/GrowBikeNet/usage/). For a hands-on tutorial, see our [Python tutorials](https://github.com/BikeNetKit/tutorials#python-tutorials).

## Documentation
Find more information in our docs: [https://docs.bikenetkit.org/GrowBikeNet/](https://docs.bikenetkit.org/GrowBikeNet/)  
See also our [Frequently Asked Questions](https://faq.bikenetkit.org).

## Origin
The source code builds on [the code from the research paper](https://github.com/mszell/bikenwgrowth) _Growing Urban Bicycle Networks_ and on [the code from the research paper](https://github.com/pietrofolco/Data-driven_bicycle_network_planning_for_demand_and_safety) _Data-driven micromobility network planning for demand and safety_.

## How to cite
When using GrowBikeNet, cite it as follows:

> M. Szell, M. Knepper, A. Vybornova, M. Pessoa. GrowBikeNet: A Python package to grow urban bicycle networks. Journal of Open Source Software 11(128), 11446 (2026).  
> DOI: [10.21105/joss.11446](https://doi.org/10.21105/joss.11446)

<details>
<summary>BibTeX</summary>

```bibtex
@article{szell2026gpp,
  title = {{GrowBikeNet: A Python package to grow urban bicycle networks}},
  author = {Szell, Michael and Knepper, Manuel and Vybornova, Anastassia and Pessoa, Mariana},
  journal = {Journal of Open Source Software},
  year = {2026},
  volume = {11},
  number = {128},
  pages = {11446},
  doi = {10.21105/joss.11446}
}
```
</details>

## Supported by
Development of BikeNetKit/GrowBikeNet is supported by the [Innovation Fund Denmark](https://innovationsfonden.dk/en), the EU HORIZON project [JUST STREETS](https://www.just-streets.eu), and the [Data Science Section](https://en.itu.dk/Research/Sections-and-research-groups/Data-Science) of IT University of Copenhagen.


[![Innovation Fund Denmark](https://raw.githubusercontent.com/BikeNetKit/.github/refs/heads/main/profile/_static/logo_innovationfund.png)](https://innovationsfonden.dk/en) &emsp;&emsp; [![European Union](https://raw.githubusercontent.com/BikeNetKit/.github/refs/heads/main/profile/_static/logo_eu.png)](https://commission.europa.eu/index_en) &ensp; [![JUST STREETS](https://raw.githubusercontent.com/BikeNetKit/.github/refs/heads/main/profile/_static/logo_juststreets.png)](https://www.just-streets.eu/) 

Developed by  
<a href="https://nerds.itu.dk"><img src="https://raw.githubusercontent.com/BikeNetKit/.github/refs/heads/main/profile/_static/logo_nerds.png" alt="Networks, Data, and Society" width="280"></a>
