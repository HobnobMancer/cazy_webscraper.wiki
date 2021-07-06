`cazy_webscraper` can be used to download specific data from CAZy, providing either command-line arguments or a [YAML](https://yaml.org/) configuration file.

For the basic invoking of the `cazy_webscraper` use:  
`python3 cazy_webscraper.py`
This will result in `cazy_webscraper` scraping CAZymes from all CAZy families and species, and write the database to the memory.

## Command line arguments and operation

- `-c` `--config` Path to configuration yaml file
- `--classes` Define classes to be scraped. Separate classes with a single comma and **no spaces**
- `-d` `--database` Path to an existing database to add data to
- `--cazy_synonyms` Path to JSON file containing accepted CAZy class name synonyms
- `-f` `--force` Force writing out in output directory that already exists
- `--families` Define families to be scraped. Separate families with a single comma (e.g. GH1,GH2) and **no spaces**
- `--genera` Genera to restrict the scrape to. Pass a string of generas separated by a comman and **no spaces**, e.g. `--genera "Trichoderma,Acidianus"`
- `--kingdoms` Taxonomy Kingdoms to be scraped. Separate Kingdoms with a single comma and **no spaces**
- `-h` `--help` Print option descriptions
- `-l` `--log` Write a log file, pass file to output log file
- `-n` `--nodelete` Do not delete content present in already existent output directory
- `-o` `--output` Specify output directory for CAZy dataframes
- `-r` `--retries` Number of times to attempt rescraping CAZy families if an error is raised. Default is 10.
- `-s` `--subfamilies` Enable retrieval of subfamilies
- `--species` Species to restrict the scrape to, this will scrape CAZymes from all strains under the specified species. Pass as a string of species separated by a comma and **no spaces**
- `--strains` Specific strains of species to limit the scrape to.Pass as a string of species separated by a comma and **no spaces**
- `-v` `--verbose` Enable verbose logging


## Configuration files

For shareable documentation of the scraping CAZy a configuration file can by used to specify CAZy classes and families to be scraped.

Under the **classes** heading list any classes to be scrapped. For classes listed under 'classes', all proteins catalogued under that class will be retrieved, unless specific families have been listed under the respective classes heading in the configuration file. Then scraping only the specific classes takes precident and the entire class is not scraped. _If you believe this should be changed please raise an issue. It is invisioned that very few users would want to scrape an entire class an also scrape only specific families from that class simultanious._

A `cazy_dictionary.json` has been created and packaged within the `cazy_webscraper`. This allows users to use a variety of synonoms for the CAZy classes, for example both "GH" and "Glycoside-Hydrolases" are accepted as synonoms for "Glycoside Hydrolases (GHs)". This dictionary is packaged within the `scraper/file_io` directory. If you having issues with the scraper retrieving the list of CAZy classes that are written under 'classes' in the configuration file please check the dictionary first to see the full list of accepted synonoms. If you are comfortable modifying json files then feel free to add your own synonoms to the dictionary. The Python scripts contain the content of this file, if you wish to add your own CAZy class synonyms, then create a modified version of `cazy_dictionary.json` and using the flag `--cazy_synonyms` followed by the path to your modified version of the `cazy_dictionary.json`.

Under the each of the specific class names listed in the configuration file list the names of specific **families** to be scraped from that class. You do not have to list the class of the families to be scraped under 'classes' as well, this is handled by the web scraper.

Write the true name of the family not only it's number, for example **GH1** is excepted by **1** is not. Additionally, use the standard CAZy notation for subfamilies (**GH3_1**). If subfamilies are specified in the configuration file `--subfamilies` **must be enabled when invoking the cazy_webscraper.**

If the parent family, e.g GH3, is listed in the configuration file and `--subfamilies` is enabled, all proteins catalogued under GH3 and its subfamilies will be retrieved. This is to
save time having to write out all the subfamilies for a given CAZy family.

Each family must be listed on a separate line and the name surrounded by double or single quotation marks. For example:

```
Glycoside Hydrolases (GHs):
    - "GH1"
    - "GH2"
```

Please find more information on writing lists in Yaml files [here](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).
BB
A blank configuration file is packaged within `cazy_webscraper`, within the `scraper` directory, called `scraper_config.yaml`. This configuration file contains comments to assit filling in the file correctly. If a new configuration file is created it **must** be a Yaml file and it **must** use the same headings as used in the configuration file `scraper_config.yaml`.

To specify taxonomy filters (Kingdoms, genera, species and strains), list the respective filter under the appropriate keys (kingdoms, genera, species and strains) in the yaml file.