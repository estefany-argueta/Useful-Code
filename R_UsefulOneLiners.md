## Delete Multiple Files at once
How to delete files that follow a certain structure (deleting multiple files at once)
`dir_path <- "C:/Users/labadmin/Documents/projects/BSB_ThermalPhysiology/07-respirometry-3pops-2temps/data/raw"`

**1. Get all files in all subfolders**
`all_files <- list.files(dir_path, recursive = TRUE, full.names = TRUE)`

**2. Keep only the ones that do NOT have "_raw_" in the filename**
`to_delete <- all_files[!grepl("_raw_", basename(all_files))]`

**3. Check the list first to make sure it looks right**
`print(to_delete)`

**4. Delete them**
`file.remove(to_delete)`

## List files within a folder 
Seeing what files you have: 
**List all files in the folder with forward slashes**

`files <- list.files("data/interim", full.names = TRUE)`

**Print cleanly (no quotes or [1] prefixes) so you can copy-paste**

`cat(files, sep = "\n")`

## Reading in Files
Reading in files:
```
##File Path
PAT <- file.path("../COLONY_2026", "BZFull_20260825.Paternity")
## Read in file
pat <- read.delim(PAT, sep = ",", header = TRUE) #commas used to seperate values
```

How find list the files in a specific folder: `> list.files(path = "data/cleannames")`
### Setting up code chunks
If you want a code chunk to not show any of the warnings, message when rending rMarkdowns:
`{R, message=FALSE, warning=FALSE, echo=FALSE}`

## Writing files to output directories
```
# Set the directory
output_dir <- "data/outputexploration"
# create the directory if it doesn't exist
dir.create(
  output_dir,
  recursive = TRUE,
  showWarnings = FALSE
)
# Write the file to that out directory
write_csv(
  selected_hatchlings,
  file = file.path(output_dir,"FDN_M008_FDN_M009_hatchlings.csv"),
  na = ""
)
```

## How to write multiple files at once:

```
library(purrr)
# Create an output directory
output_dir <- "data/cleannames"

dir.create(
  output_dir,
  recursive = TRUE,
  showWarnings = FALSE
)

# Put cleaned outputs in a named list
clean_colony_outputs <- list(
  BestConfig    = bestconfig_clean,
  Paternity     = pat_clean,
  FullSibDyad   = fullsib_clean,
  HalfSibDyad   = halfsib_clean,
  ParentPair    = parentpair_clean
)

# Write each data frame to a CSV
purrr::iwalk(
  clean_colony_outputs,
  \(dat, output_name) {
    readr::write_csv(
      dat,
      file = file.path(
        output_dir,
        paste0(output_name, "_clean.csv")
      ),
      na = ""
    )
  }
)
```
### Tables for markdowns: 
```
knitr::kable(
  head(maternity_review_display, 25),
  col.names = c(
    "Offspring",
    "Best mother",
    "Best probability",
    "Candidate rank",
    "Candidate mother",
    "Candidate probability"
  ),
  align = c("l", "l", "r", "r", "l", "r")
) |>  
  kable_styling() %>%
  scroll_box(height = "400px")
```
