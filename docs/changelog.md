---
title: "NHS Respiratory Metagenomics Platform changelog"
subtitle: "Network release (Agnes)"
author: "Author: Daniel Ward"
date: today
format:
  html: default
  docx: default
  pdf:
    listings: true
    include-in-header:
      text: |
        \usepackage{fancyhdr}
        \usepackage{lastpage}
        \usepackage{xcolor}
        \usepackage{colortbl}
        \usepackage{fontspec}
        \usepackage{titling}
        \usepackage{tikz}
        \usepackage{enumitem}
        \usepackage{menukeys}
        \usepackage{listings}
        \usepackage{float}
        
        % Configure listings for better code blocks
        \definecolor{codebg}{HTML}{F5F5F5}
        \definecolor{codeframe}{HTML}{DDDDDD}
        \definecolor{codestring}{HTML}{BA2121}
        \definecolor{codekeyword}{HTML}{008000}
        \definecolor{codecomment}{HTML}{408080}
        \lstset{
          basicstyle=\ttfamily\small,
          breaklines=true,
          breakatwhitespace=false,
          frame=single,
          framesep=5pt,
          backgroundcolor=\color{codebg},
          rulecolor=\color{codeframe},
          keywordstyle=\color{codekeyword}\bfseries,
          stringstyle=\color{codestring},
          commentstyle=\color{codecomment}\itshape,
          showstringspaces=false,
          numbers=none,
          xleftmargin=5pt,
          xrightmargin=5pt,
          aboveskip=10pt,
          belowskip=10pt
        }
        
        % Style inline code with background
        \let\oldtexttt\texttt
        \renewcommand{\texttt}[1]{%
          \colorbox{codebg}{\textcolor{black}{\oldtexttt{#1}}}%
        }
      
      
        % Set Frutiger font
        \setmainfont{Frutiger LT 45 Light Regular.ttf}[
          Path = ./fonts/,
          ItalicFont = Frutiger LT 45 Light Italic.ttf,
          BoldFont = Frutiger LT 45 Light Bold.ttf,
          BoldItalicFont = Frutiger LT 45 Light Bold Italic.ttf
        ]
        
        % Define colors
        \definecolor{nhsblue}{HTML}{201452}
        \definecolor{minknowblue}{HTML}{005EB8}
        \definecolor{gouramiorange}{HTML}{FF6600}
        
        % Define inline tags using simpler approach
        \DeclareRobustCommand{\MinKNOW}[1]{%
          \tikz[baseline=(text.base)]\node[
            draw=minknowblue,
            fill=minknowblue!10,
            rounded corners=2pt,
            inner sep=2pt,
            font=\small\bfseries
          ](text){#1};%
        }
        \DeclareRobustCommand{\Gourami}[1]{%
          \tikz[baseline=(text.base)]\node[
            draw=gouramiorange,
            fill=gouramiorange!10,
            rounded corners=2pt,
            inner sep=2pt,
            font=\small\bfseries
          ](text){#1};%
        }
        
        % Configure headers with colored background
        \pagestyle{fancy}
        \fancyhf{}
        \renewcommand{\headrule}{}
        \renewcommand{\footrulewidth}{0.4pt}

        % Add space below header
        \setlength{\headheight}{1.5cm}
        \setlength{\headsep}{1cm}
        
        % Create colored header box
        \fancyhead[L]{%
          \colorbox{nhsblue}{%
            \parbox[c][1.0cm][c]{0.80\textwidth}{%
              \color{white}\textbf{\large NHS Respiratory Metagenomics Platform}%
            }%
          }%
        }
        \fancyhead[R]{%
          \colorbox{nhsblue}{%
            \parbox[c][1.0cm][c]{0.30\textwidth}{%
              \centering\includegraphics[height=1.1cm]{img/nhs_rmg_logo.jpg}%
            }%
          }%
        }
        
        % Footer styling
        \fancyfoot[L]{\small Document ID: rmg-bioinf-agnes | Version: 1.0}
        \fancyfoot[C]{\small Page \thepage\ of \pageref{LastPage}}
        \fancyfoot[R]{\small Date: \today}
        
        % Title page with logos
        \pretitle{%
          \begin{center}
          \includegraphics[width=0.3\textwidth]{img/nhs_rmg_logo_bright.png}
          \hspace{2cm}
          \includegraphics[width=0.3\textwidth]{img/CIDR_logo.jpeg}
          \vskip 2em
          \LARGE
        }
        \posttitle{\end{center}\vskip 2em}
---

# Introduction

This document describes the changes between the 2024-2025 releases of the CIDR Metagenomics Workflow and the NHS Respiratory Metagenomics Platform 'Agnes' release.

See the table below for the versions compared in this document:

|Tool|Previous version|New release (Agnes)|
|--|--|--|
|CIDR Metagenomics workflow| v3.4.0 - v3.8.0| v3.8.3|
|Organism Query| v1.0 - v1.6.0| v1.7.1|
|Summary Report| v1.0 - v1.3 | v1.4 |

# Metagenomics workflow performance characteristics

The update brings about a number of improvements to the pipeline, this includes an expanded database to identify more organisms and reduce false-positive detections, a secondary classification method (using Organism Query (BLAST)) to analyse subsets of reads identified by the pipeline automatically, some ease-of-use improvements to the software GUI. It also allows the older version of the pipeline to work with the rollout by ONT of the new version of their GridION Q-line machines. 


**Key enhancements:**

1. Improved frontend functionality for continuous service operation, with improved error recovery mechanisms to handle system crashes and user errors more gracefully.
2. Automated secondary analysis of taxonomic classification results with Auto Query.
3. Enhanced classification database with up-to-date taxonomy parsing, with additional virus, parasite, bacterial and fungal taxa.

**Key limitations**

1. Changes in the classification database result in both increases and decreases in scoring and resulting readcounts compared to previous version.
2. The workflow requires greater compute resource to run. GridION users are limited to two concurrent analysis instances. (See 'Metagenomics workflow compute performance' section)
3. Metagenomics 'report' directories must me bundled to retain full functionality. (See 'NHS Respiratory Metagenomics Platform SOP and Technical Information -> Limitations -> Report transmission' for more information)

The table below describes an _in-silico_ analysis featuring reads collected from GSTT clinical service which were taxonomically classified and confirmed through alignment and BLAST analyses. 

| # | Organism | True reads | Current version reads | New version reads | % change |
|---|---|---|---|---|---|
| 1 | Enterobacter cloacae | 10664 | 8836 | 8830 | 0% |
| 2 | Pseudomonas aeruginosa | 10245 | 8714 | 8709 | 0% |
| 3 | Candida albicans | 10000 | 9963 | 9955 | 0% |
| 4 | Pneumocystis jirovecii | 10000 | 9856 | 9856 | 0% |
| 5 | Staphylococcus aureus | 9434 | 9299 | 9294 | 0% |
| 6 | Moraxella catarrhalis | 7707 | 7362 | 7362 | 0% |
| 7 | Haemophilus influenzae | 3845 | 2544 | 2875 | 12% |
| 8 | Streptococcus pneumoniae | 2421 | 2349 | 2245 | -5% |
| 9 | Mycoplasma pneumoniae | 2038 | 2017 | 2019 | 0% |
| 10 | Aspergillus fumigatus | 287 | 281 | 281 | 0% |
| 11 | Coronavirus OC43 | 218 | 218 | 218 | 0% |
| 12 | SARS-CoV-2 | 150 | 149 | 150 | 1% |
| 13 | Influenza A | 113 | 59 | 108 | 45% |
| 14 | Human parainfluenza 1 | 102 | 102 | 102 | 0% |
| 15 | Human adenovirus C | 89 | 87 | 87 | 0% |
| 16 | RSV | 88 | 88 | 88 | 0% |
| 17 | Influenza B | 71 | 65 | 67 | 3% |
| 18 | Metapneumovirus | 67 | 22 | 19 | -16% |
| 19 | Rhinovirus A | 66 | 66 | 66 | 0% |
| 20 | Homo sapiens | 0 | 0 | 23 | 100% |
| 21 | Unclassified | 0 | 167 | 100 | -67% |
| 22 | Below threshold | 0 | 1796 | 1621 | -11% |

“True Reads” represent the number true representation of reads each organism in the sample. The current version represents 3.7.5 and the new version reads represent 3.8.3. The percentage change in reads is v3.8.3 compared to v3.7.5. 

The majority of organisms saw a small increase in organism reads. There were significant increases in the number of reads identified for H. influenzae and influenza A, and modest increases for SARS-CoV-2 and Influenza B.

There was a small decrease in the number of S. pneumoniae reads identified, but this was within thresholds. There was a relatively large decrease in the number metapneumovirus reads detected, but this was only 3 reads in total so still within threshold. However, there are 67 metapneumovirus reads in the control sample and now only 19 are identified by the pipeline and this poor sensitivity for metapneumovirus should be documented. 

In addition, the current version of pipeline currently identified that there were no human reads in the sample, whereas this pipeline misclassifies 23 reads as human. This is extra misclassification needs to be monitored going forward. 

The increase in organism reads is reflected in the reduction of the overall number of unclassified reads and reads below threshold. 

# Metagenomics workflow compute performance

The addition of secondary classification processes (Auto Query) adds significant compute burden when generating HTML reports. We have optimised the workflow to run on GridION devices with resource for two concurrent analyses, exceding this without appropriate configuration will result in system instability. The figure below illustrates the turn-around time for single and dual instance scenarios each with 8 sample analses on each. The timespan covers the period between the sequencing acquisition timepoint elapsing and the generation of the eigth and final HTML report.

![Metagenomics workflow turn around time](img/turn_around_time.png)

Legacy PDF publication, lacking Auto Query outputs have been retained and is staged before HTML reports and Auto Query processes are run. The turn around time for PDF reporting exceeds previous versions.

# CIDR Metagenomics Workflow - Version control logs

## CIDR Metagenomics Workflow  v3.8.3 - 20/01/2026

- Addition of new genomes and release of CIDR v16 classification database

## CIDR Metagenomics Workflow  v3.8.2 - 25/09/2025

### New Features

- Implementation of new anonymisation routine: 
    - Encryption yields study number
    - Data saved in secure lookup table for later queries
    - User password support
- Metagenomics Launcher:
    - Toggle force encryption prompts
    - Credits
    - Legacy data ingest for controls
- Added support for Auto Query resource handling in snakemake
- Harmonised NCBI taxdmp across all taxonomy processes across all tools
- Auto Query BLAST parameterisation
- Move summary report to new container

### Bug Fixes
- Recycle bin existence support check
- Updated ```taxonomy``` on pip to fix new NCBI taxonomy root bug - required rust - significant changes to container definition made to facilitate

### Breaking Changes
- 3.8.1 anonymisation not compatible


### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security

- Added user password database protection:
    - Best practice encryption, authentication, storage and memory handling
    - Automatic IV generation for each encryption

### Notes
- Encrypted anonymised database had no backup solution. If password/salt is lost or database corrupted then the data is lost.
- The 'Agnes' label marks the winter 2025 major release of the CIDR workflow. She was the matron of St Thomas' Hospital 1580-1583. Names for subsequent release will be sourced similarly. 

## CIDR Metagenomics Workflow  v3.8.1 - 12/07/2025

### New Features
- Config file now under version control
- New compressed ```centrifuge_raw_filtered.tsv``` yielding a threshold filtered output for downstream applications
- Robust handling for QC, parsing and reporting.
- Added database version to reports
- HTML reporting feature with bootstrap grid layout, accordions
- Auto query BLAST analysis added to backend and reporting
- Tabulated Auto Query data dumped to ```files``` directory  
- Italic taxa on reports
- Anonymisation and deanonymisation tools added
- Summary report upgrades:
    - Missing data handling
    - Auto Query columns
- Launcher column configuration moved to YAML file
- Summary report launcher:
    - Complete UI rebuild with more intuitive design
    - 0.0 default threshold
    - Search functionality
    - Configure input results
    - Paste box replacing sample list import
    - Status indicator
    - Improved error handling
    - Missing sample detection
- Moved mSCAPE launcher to separate container


### Bug Fixes
- 100% human datasets generate reports instead of crashing
- All int metrics shown as such
- configurable timezone to fix 0.5 hr issue
- Improved threading in summary report to prevent unresponsive activity

### Breaking Changes
- Metagenomics config renamed for version control
- mSCAPE links

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- Anonymisation functions added using encryption functions with constant IV. 
- Encryption keys stored in plaintext

### Notes
- Backwards compatibility for summary report added 

## CIDR Metagenomics Workflow  v3.8.0 -  06/01/2025

### New Features
- SQL ingest features for loading run data from Gourami on Q-line V1.1 devices

### Bug Fixes
- None

### Breaking Changes
- Q-line v 1.1 can not use the _in-silico_ control dataset for workflow validation.

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes
- None



## CIDR Metagenomics Workflow  v3.7.6 - 09/12/2024

### New Features
Overhaul of mSCAPE uploader to improve UX:

- Better table loading and updating
- Improved threading in app. Less freezing during operations/loading.
- Configuration path updates


### Bug Fixes
- FASTQ runID is no longer positional

### Breaking Changes
- None

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes
- None

## CIDR Metagenomics Workflow  v3.7.5 - 01/09/2024

### New Features
- UX improvements to the Metagenomics Launcher
- Added workflow version to report
- Templates, dependencies and configs are not sourced from outside of the container. 
- Summary Report moved inside the main container.
- mSCAPE uploader added to the main container.
- Added barcode 12/12a fix
- 'Notes' function added to reports.


### Bug Fixes
- Fixed date format on reports
- Strengthened read transfer against 0.5 hr bug

### Breaking Changes
- None

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes
- None

## CIDR Metagenomics Workflow v3.7.0 - 10/07/2024

### New Features
- Updated CIDR Centrifuge database to ```centrifuge_DW_v8```

### Bug Fixes
- None

### Breaking Changes
- None

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes
- None

## CIDR Metagenomics Workflow v3.6.0 - 01/07/2024

### New Features
- Updated CIDR Centrifuge database to ```centrifuge_DW_v7```

### Bug Fixes
- None

### Breaking Changes
- None

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes
- None


## CIDR Metagenomics Workflow v3.5.0 - 05/05/2024

### New Features
- Updated environment paths with the new ```./metagenomics/db``` root directory.
- Added a 'force' checkbox in the launcher to pass -force to Snakemake. Overwrites existing outputs for aborted runs.
- Updated report headers for clarity
- Implemented seqkit to parse human read ids

### Bug Fixes
- Assorted pandas slice error fixes
- Fixing total readcount to include viral

### Breaking Changes

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes

None


## CIDR Metagenomics Workflow v3.4.0 - 04/04/2024

### New Features
- GUI Launcher - tkinter interface. Provides sample sheet and config variables to the snakemake workflow.
The launcher can be configured through the ```./metagenomics/configs/metagenomics_config.yaml```. Currently works on a single thread, meaning operation freezes after snakemake is spawned. 
- Implementation of a dynamic centrifuge score filtering system. Configured in the ```./metagenomics/db/ref/thresholds``` directory. The priority of lineages is defined in ```ranking.txt```
- mSCAPE upload specification compatibility added.
- Name Replacement: a simple lookup table to replace taxon names for report rendering. ```metagenomics1/db/ref/reporting_name_replacement_list.csv```
- Human read proportion reported on the QC section of the report.
- New human read removal method. Deprecating minimap2 method for all-in-one taxonomic classification.
- Output compression for ```centrifuge_raw.tsv``` and ```microbial.fastq.gz```.

### Bug Fixes
- assorted pandas slice error fixes
- abricate quiet mode - stderr dumping
- dev debug printing toggled

### Breaking Changes
- Name replacement interferes with Organism Query lookups.

### Dependencies
- 'cmg' conda environemnt
- 'ref' directory structure
- metagenomics_config.yaml 

### Security
- None

### Notes
- Internal development build


# References

For a full list of dependencies, visit our GitHub: https://github.com/GSTT-CIDR

Kim D, Song L, Breitwieser FP, Salzberg SL. Centrifuge: rapid and sensitive classification of metagenomic sequences. Genome Res. 2016;26(12):1721-1729. doi:10.1101/gr.210641.116

Madden, T. (2013). The BLAST sequence analysis tool. The NCBI handbook, 2(5), 425-436

Scagaire, Andrew J Page, Thanh Le Viet, Justin O'Grady https://github.com/quadram-institute-bioscience/scagaire

Seemann T, Abricate, Github https://github.com/tseemann/abricate

CARD - doi:10.1093/nar/gkac920

VFDB - doi:10.1093/nar/gkv1239
