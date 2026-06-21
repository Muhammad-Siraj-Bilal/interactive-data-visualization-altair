# Interactive Data Visualisation with Altair

A practical collection of Jupyter notebooks demonstrating how to create expressive, interactive and composable data visualisations using Python and Altair.

The repository progresses from fundamental chart construction to interactive selections, dynamic filters, linked visualisations, statistical transformations and advanced multi-chart composition.

## Project Overview

Altair is a declarative statistical visualisation library for Python built around the principles of Vega-Lite.

Instead of manually controlling every graphical element, Altair allows users to describe:

* The dataset
* The visual mark
* The variables being encoded
* The interaction behaviour
* The transformations to apply

This repository demonstrates these concepts through practical exercises using datasets from the `vega_datasets` package.

## Topics Covered

* Altair chart fundamentals
* Quantitative, nominal, ordinal and temporal encodings
* Scatter plots
* Bar charts
* Line charts
* Area charts
* Pie and arc charts
* Heatmaps
* Histograms
* Density plots
* Box plots
* Error bars and error bands
* Interactive sliders
* Dropdown menus
* Radio-button filters
* Text-input filtering
* Interval and point selections
* Linked brushing
* Conditional formatting
* Cross-filtering
* Regression lines
* Faceting and repeating charts
* Layered and concatenated visualisations
* Independent chart scales
* Chart annotations
* Exporting and saving charts

## Repository Structure

```text
interactive-data-visualization-altair/
├── 01_altair_visualisation_fundamentals.ipynb
├── 02_interactive_altair_charts.ipynb
├── 03_advanced_chart_composition.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Notebook Guide

### 1. Altair Visualisation Fundamentals

`01_altair_visualisation_fundamentals.ipynb`

Introduces the core principles of declarative data visualisation with Altair.

The notebook explores:

* Loading datasets from `vega_datasets`
* Inspecting data with Pandas
* Creating charts with `alt.Chart()`
* Selecting graphical marks
* Encoding variables on visual channels
* Setting quantitative, nominal, ordinal and temporal data types
* Customising axes, legends, titles and chart dimensions
* Creating scatter, line, bar, area, arc and heatmap charts
* Constructing histograms and density plots
* Filtering data inside Altair
* Faceting charts into multiple panels
* Repeating the same chart across different variables
* Combining visualisations horizontally

Example datasets include:

* Cars
* Barley
* Stocks
* Airports
* Seattle weather
* Movies
* Iris

### 2. Interactive Altair Charts

`02_interactive_altair_charts.ipynb`

Focuses on adding user interaction and dynamic behaviour to visualisations.

The notebook demonstrates:

* Defining Altair parameters
* Connecting parameters to chart properties
* Adding opacity sliders
* Creating interval selections
* Selecting chart regions by clicking and dragging
* Restricting selections to a single axis
* Highlighting selected data points
* Greying out unselected values
* Linking multiple scatter plots
* Filtering one chart based on another
* Adding dropdown menus
* Adding radio-button controls
* Adding text-search inputs
* Creating interactive legends
* Applying dynamic conditional formatting
* Adding regression lines
* Displaying regression statistics
* Resolving independent colour and axis scales

These techniques are useful for creating interactive analytical dashboards and exploratory visualisations.

### 3. Advanced Chart Composition

`03_advanced_chart_composition.ipynb`

Explores methods for combining multiple Altair charts into more complex analytical views.

The notebook covers:

* Horizontal chart concatenation
* Layered visualisations
* Independent colour scales
* Independent vertical axes
* Dual-measure comparisons
* Statistical error bars
* Rule-based reference lines
* Text annotations
* Density transformations
* Calendar-style heatmaps
* Linked charts using interval selections
* Saving visualisations for external use

This notebook demonstrates how smaller chart components can be combined into coordinated and presentation-ready analytical views.

## Technologies Used

* Python
* Altair
* Vega-Lite
* Pandas
* Vega Datasets
* Jupyter Notebook

## Datasets

The notebooks primarily use sample datasets provided by the `vega_datasets` package.

Examples include:

| Dataset              | Example use                                            |
| -------------------- | ------------------------------------------------------ |
| Cars                 | Scatter plots, regression, selections and linked views |
| Stocks               | Time-series and layered line charts                    |
| Barley               | Comparative and faceted visualisations                 |
| Movies               | Histograms, density plots and heatmaps                 |
| Seattle Weather      | Calendar heatmaps and weather patterns                 |
| Iris                 | Multi-variable and repeated charts                     |
| Airports             | Location and categorical exploration                   |
| Seattle Temperatures | Error bands and uncertainty visualisation              |

These datasets are downloaded through Python and do not need to be stored manually in the repository.

## Installation

Clone the repository:

```bash
git clone https://github.com/Muhammad-Siraj-Bilal/interactive-data-visualization-altair.git
cd interactive-data-visualization-altair
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS or Linux:

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Requirements

Create a `requirements.txt` file containing:

```text
altair
pandas
vega_datasets
jupyter
```

For version-specific reproducibility, package versions can also be pinned:

```text
altair>=5.0
pandas>=2.0
vega_datasets
jupyter
```

## Running the Notebooks

Start Jupyter Notebook:

```bash
jupyter notebook
```

A browser window will open with the repository files.

Open the notebooks in the recommended order:

```text
01_altair_visualisation_fundamentals.ipynb
02_interactive_altair_charts.ipynb
03_advanced_chart_composition.ipynb
```

Run each cell using:

```text
Shift + Enter
```

Alternatively, open the notebooks through:

* JupyterLab
* Visual Studio Code
* Google Colab

## Basic Altair Example

```python
import altair as alt
from vega_datasets import data

cars = data.cars()

chart = (
    alt.Chart(cars)
    .mark_point()
    .encode(
        x=alt.X("Horsepower:Q"),
        y=alt.Y("Miles_per_Gallon:Q"),
        color=alt.Color("Origin:N"),
        tooltip=[
            "Name:N",
            "Horsepower:Q",
            "Miles_per_Gallon:Q",
            "Origin:N"
        ]
    )
    .properties(
        title="Horsepower vs Miles per Gallon",
        width=600,
        height=400
    )
    .interactive()
)

chart
```

## Interactive Selection Example

```python
import altair as alt
from vega_datasets import data

cars = data.cars()
brush = alt.selection_interval()

scatter = (
    alt.Chart(cars)
    .mark_point()
    .encode(
        x="Horsepower:Q",
        y="Miles_per_Gallon:Q",
        color=alt.condition(
            brush,
            "Origin:N",
            alt.value("lightgray")
        )
    )
    .add_params(brush)
)

bars = (
    alt.Chart(cars)
    .mark_bar()
    .encode(
        x="count():Q",
        y="Origin:N",
        color="Origin:N"
    )
    .transform_filter(brush)
)

scatter | bars
```

In this example, selecting an area of the scatter plot dynamically filters the adjacent bar chart.

## Altair Grammar

An Altair visualisation is generally constructed from four main elements.

### Data

The dataset used to create the visualisation:

```python
alt.Chart(cars)
```

### Mark

The graphical object used to represent each observation:

```python
.mark_point()
.mark_bar()
.mark_line()
.mark_area()
.mark_rect()
```

### Encoding

The mapping between data fields and visual properties:

```python
.encode(
    x="Horsepower:Q",
    y="Miles_per_Gallon:Q",
    color="Origin:N"
)
```

### Interaction and Transformation

The logic used to filter, calculate, select or transform data:

```python
.add_params(brush)
.transform_filter(brush)
.transform_density(...)
.transform_regression(...)
```

## Altair Data Types

Altair uses short codes to specify how variables should be interpreted:

| Code | Type         | Example                           |
| ---- | ------------ | --------------------------------- |
| `Q`  | Quantitative | Price, horsepower or temperature  |
| `N`  | Nominal      | Country, category or manufacturer |
| `O`  | Ordinal      | Rating level or ordered category  |
| `T`  | Temporal     | Date and time                     |
| `G`  | Geographic   | Longitude or latitude             |

Example:

```python
alt.X("Horsepower:Q")
alt.Y("Miles_per_Gallon:Q")
alt.Color("Origin:N")
```

Correct data typing is important because it influences scales, axes, aggregation and chart behaviour.

## Chart Composition

Altair supports several ways to combine visualisations.

### Horizontal Concatenation

```python
chart1 | chart2
```

### Vertical Concatenation

```python
chart1 & chart2
```

### Layering

```python
points + regression_line
```

### Explicit Composition

```python
alt.hconcat(chart1, chart2)
alt.vconcat(chart1, chart2)
alt.layer(chart1, chart2)
```

### Independent Scales

```python
alt.layer(chart1, chart2).resolve_scale(
    y="independent"
)
```

These approaches make it possible to create coordinated multi-view visualisations and dashboard-style analytical layouts.

## Learning Outcomes

Through this repository, users can learn how to:

* Create statistical visualisations using Python
* Select appropriate chart types for different data
* Encode variables using visual channels
* Work with multiple variable types
* Build interactive filters and controls
* Connect selections across multiple charts
* Apply transformations directly within Altair
* Create statistical summaries and regression views
* Combine charts using layering and concatenation
* Construct exploratory visual analytics workflows
* Present data through clear and interactive visualisations

## Current Limitations

* The repository contains learning exercises rather than a single production application
* Some notebook cells may depend on the order in which they are executed
* Internet access may be required to load certain Vega datasets
* Large notebook outputs can increase repository size
* Visualisations have not yet been combined into a standalone dashboard
* Some chart examples may require minor adjustments across different Altair versions

## Future Improvements

* Add a Streamlit visualisation dashboard
* Add real-world business datasets
* Include data-cleaning examples
* Add geographic visualisations
* Add interactive time-series filtering
* Add cross-filtered dashboard layouts
* Export example charts as HTML
* Add screenshots and GIF demonstrations
* Add explanatory Markdown before each exercise
* Add automated notebook testing
* Deploy selected visualisations online

## Repository Cleanup

For a professional structure, make sure each notebook has only one `.ipynb` extension:

```text
01_altair_visualisation_fundamentals.ipynb
02_interactive_altair_charts.ipynb
03_advanced_chart_composition.ipynb
```

Avoid filenames such as:

```text
01_altair_visualisation_fundamentals.ipynb.ipynb
```

## Educational Purpose

This repository was developed for educational and portfolio purposes to demonstrate interactive data visualisation techniques using Python and Altair.

It is suitable for learners interested in:

* Data analytics
* Data science
* Business intelligence
* Exploratory data analysis
* Interactive visualisation
* Visual storytelling

## Author

**Muhammad Siraj Bilal**

## Licence

This repository is intended for educational and research use.

Add an open-source licence, such as the MIT Licence, if you plan to allow others to reuse, modify or distribute the code.
