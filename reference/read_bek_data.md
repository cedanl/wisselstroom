# Read in a bek file

`read_bek_data` reads in a bek type of file (bekostigingsbestand),
containing data about funding.

## Usage

``` r
read_bek_data(locationname_bek)
```

## Arguments

- locationname_bek:

  location of the bek type of file (bekostigingsbestand)

## Value

a dataframe containing the raw bek file, with attribute regarding type
(vlp, def, his)
