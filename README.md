# Industry Datasets Repository

## Overview

This repository contains datasets organized by **industry domains** to
support data analysis, experimentation, and development activities.

Datasets are categorized by industry using a **branch-based structure**,
allowing each industry domain to maintain its datasets independently
while keeping the main repository clean and well documented.

------------------------------------------------------------------------

## Repository Structure

The repository follows a **branch-per-industry model**.

-   The **main branch** contains documentation and repository
    guidelines.
-   Each **industry has its own branch** where relevant datasets are
    stored.

Example structure:

main │ ├── banking ├── healthcare ├── retail ├── telecom ├── insurance
├── manufacturing

Each branch contains datasets specific to that industry.

------------------------------------------------------------------------

## Dataset Organization

Within each industry branch, datasets should follow a consistent
structure.

dataset-name/ │ ├── data/ │ ├── raw │ └── processed │ ├── metadata │ └──
README.md

### Components

**data/raw**\
Original dataset files as obtained from the source.

**data/processed**\
Cleaned or transformed datasets used for analysis.

**metadata**\
Information describing the dataset such as schema, source, and
collection details.

**README.md**\
Description of the dataset including purpose, structure, and usage
instructions.

------------------------------------------------------------------------

## Branch Naming Convention

Branches should follow the format:

industry-name

Examples:

-   banking
-   healthcare
-   retail
-   telecom
-   insurance

Use lowercase names with hyphens if needed.

Examples:

-   financial-services
-   energy-sector

------------------------------------------------------------------------

## Contribution Guidelines

To add a new dataset:

1.  Checkout the appropriate industry branch

git checkout `<industry-branch>`{=html}

2.  Add the dataset in the recommended folder structure.

3.  Include dataset documentation.

4.  Commit and push changes

git add . git commit -m "Added `<dataset-name>`{=html} dataset" git push
origin `<industry-branch>`{=html}

------------------------------------------------------------------------

## Dataset Documentation Requirements

Each dataset should include:

-   Dataset name
-   Industry category
-   Data source
-   Data format (CSV, JSON, Parquet, etc.)
-   Schema or field descriptions
-   Usage notes or limitations

------------------------------------------------------------------------

## Best Practices

-   Maintain a clear folder structure for datasets.
-   Avoid uploading unnecessary intermediate files.
-   Ensure datasets are properly documented.
-   Use meaningful commit messages.

------------------------------------------------------------------------

## License

Specify dataset usage terms here if applicable.

Example:

This repository is intended for internal use or research purposes unless
otherwise stated.
