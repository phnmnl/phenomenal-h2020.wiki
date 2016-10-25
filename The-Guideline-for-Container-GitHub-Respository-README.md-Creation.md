# The Guideline for Container GitHub Respository README.md Creation
##  Objectives
- to make sure each container Github repository has its own README.md
- to make sure each container Github repository follows the structure and same style
- to be able to reuse README.md for [PhenoMeNal App Library] (http://portal.phenomenal-h2020.eu/app-library) without extra inputs

## Guideline
- please create README.md in your container GitHub Repository
- strictly follow the specification in the next section
- for quick start, you can use Example Template in the end of this document

## Specification

- Logo: The logo needs have the text "Logo" inside the square bracket place holder to be recognized at the App Library.

```
    ![Logo](rNMR_logo.gif)
```

- Tool name: First single hashtag (#) will be taken as tool name.

```
    # rNMR
```

Version: Should always go after the first hastag and before the second hastag. The line needs to respond to the regexp "^Version: (.+)" being the first group the actual version.

```
    Version: 1.0.0
```

Fields: for the App Library, the following fields will be parsed:

```
## Short Description
This should only be 20 words or less, hopefully a single sentence.

## Description
You can put paper abstract, or any other description into this section, there is no word limit.

## Key features
This section lists a list of features about this app. 
Please add "-" at the front of each feature. 
Otherwise, README.md will not be parsed properly.

- NMR Processing
- MS

## Functionality
Please select suitable category from https://docs.google.com/document/d/1TRhBu_APl1BI1sp5fsAnwkKt39877PBsrLOUlm_UsxY
Please add "-" at the front of each item. 
"/" is as the indication for a child node in a tree.

- Annotation / NMR
- Post-processing


## Approaches
Please select suitable category from https://docs.google.com/document/d/1TRhBu_APl1BI1sp5fsAnwkKt39877PBsrLOUlm_UsxY
Please add "-" at the front of each item. 
"/" is as the indication for a child node in a tree.

- Metabolomics / Targeted
  
## Instrument Data Types
Please select suitable category from https://docs.google.com/document/d/1TRhBu_APl1BI1sp5fsAnwkKt39877PBsrLOUlm_UsxY
Please add "-" at the front of each item. 
"/" is as the indication for a child node in a tree.

- NMR / 1D NMR
- NMR / 2D NMR / 2D TOCSY
- NMR / 1H NMR
```

- Screenshots: 
The screenshot needs have the text "screenshot" inside the square bracket place holder to be recognized at the App Library.

```
## Screenshots
![screenshot](screenshots/s1.gif)
![screenshot](screenshots/s2.gif)
```

- Tool Authors: 
Please add "-" at the front of each item. 

```
## Tool Authors 
- Ian A. Lewis (University of Calgary)
- Seth C. Schommer (Wisconsin-Madison University and Sunquest Information Systems)
- [Author 2](link_to_author_2) (affiliation)
```

- Container Contributors: 
Please add "-" at the front of each item. 

```
## Container Contributors
- [Kristian Peters](https://github.com/korseby) (IPB Halle)
- [Contributor 2](link_to_contributior_2) (affiliation)
```

- Website: 
Please add "-" at the front of each item.

```
## Website
- http://rnmr.nmrfam.wisc.edu/
```

- Git Repository: 
Please add "-" at the front of each item. 

```
## Git Repository
- https://github.com/phnmnl/container-rnmr.git
```

- Installation: 
Free text with triple tick code blocks, comprising docker, ipython and galaxy usage

```
## Installation 
```

- Usage Instruction: 
Free text with triple tick code blocks, comprising docker, ipython and galaxy usage

```
## Usage Instructions
```

- Publications: 
Use AMA style publications as a list (you can export AMA from PubMed, on the Formats: Citation link when looking at the entry).
IMPORTANT! Publication section must be at the end and cannot be emptied.

```
## Publications
- Lewis IA, Schommer SC, Markley JL. rNMR: open source software for identifying and quantifying metabolites in NMR spectra. Magnetic Resonance in Chemistry . 2009;47(S1):S123-S126. doi:10.1002/mrc.2526.
```


## Point of Contact
- Upon the completion of your container README.md, please send the URL of your container GitHub Repository to [Sijin He] (sijin@ebi.ac.uk)
- Please feel free to contact [Sijin He] (sijin@ebi.ac.uk) if you have any question regarding the creation of README.md.

## Example Template
- An example template can be found from the README.md of rNMR (https://github.com/phnmnl/container-rnmr/blob/master/README.md)
