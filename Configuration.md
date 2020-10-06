# How to enable user configuration?

Not all users will want to scrape the entire CAZy website, some will only want a specific class or maybe a specific family. To avoid feature-creeping, enabling scraping of only specific CAZy classes will be introduced at this time into the program.

There are two more straight forward approaches for enabling a user to configure the program.
1. writing an input configuration file
2. parsing arguments at the command line

The latter is used for most circumstances but for passing over multiple CAZy classes would require a lot of parsing of args, and may take up a lot of the useful short command options (such as -g, -p, -c, -a, etc.) . To reduce this a yaml configuration file will be used, where the user need only write in the standard abbreviations of the CAZy classes under the `class` tag. Abbreviations will be used to minimise the probability of typos in the configuration file causing errors. This will be an optional argument, with the default being None and causing the scraper to scrape the entire CAZy database.

The ability to enable/disable subfamily retrieval will be configured at the command-line. The default will be `False`, and the user will need to enable it to be `True`. This optional argument will be `-s, --subfamily`.

The type of output the user wants (one dataframe and FASTA file containing all data, a dataframe and FASTA file per class or a dataframe and FASTA file per family) will be specified by the user at the command-line as an optional argument. The default will be one dataframe for all data, and the optional argument will `???` with subsequent options `class` (for a dataframe and FASTA file per class) and `family` (for a dataframe and FASTA file per family).
