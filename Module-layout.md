# Repository and modular structure

For easy accessibility and understandability it is necessary to have a logical structure of directories/modules within the repository. This wiki page is for planning out and laying out guideline for the repository and webscraper modular structures.

## The repository structure

### Documentation

The README should provide a brief overview of the installation, use and application of the scrapper. More detailed information, such as on troubleshooting should be included in documentation hosted at ReadTheDocs. All documentation for ReadTheDocs will be included in the `docs` directory within the root of the repository.

### Webscraper

The actual Python package will be contained within the `scraper` directory, which in turn will be found in the root directory. This helps to keep the root of the repository clean and organised, and easier for users to find what they are looking for.

### Notebooks

If Jupyter notebooks are created to illustrate the use of the webscraper, they will be housed in the `notebooks` directory, including both the original notebook formats and copies in HTML format for easier viewing in browser. The notebooks will also be accessible via a GitPage, and the necessary data for this page will be contained in the `assessts` directory.

## Python package modular structure

Within the `scraper` directory will be the main Python script used to invoke the webscraper, called `cazy_webscraper`. This script will navigate the pages of the CAZy website and retrieve the links of all the required pages, thus acting more like a crawler rather than a scraper at this point.

Functions for parsing the data of the CAZy pages that contain protein data will be packaged into the module `parse`, for parsing CAZy webpages and protein data. These functions will also include the functions that formate the data into the desired dataframe and FASTA file formats. These functions will be called to by the main `cazy_webscraper` script.

Functions for writing the output will be contained in the `file_io` module. This will include functions for writing out the dataframe and FASTA files to output files, creating an output directory. It is likely a functionality to be able to configure the webscraper to limit the scraping to only certain CAZy classes (such as only polysaccharide lyases) will be added, and these functions will be packaged within the `file_io` module.

The `utilities` module will encompass functions for building the args parser (to parse command-line arguments) and a logger.