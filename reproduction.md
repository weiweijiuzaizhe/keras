# Reproducing PDF generation from arXiv source

This document details the steps to generate a PDF from the source files of the arXiv paper 2508.09636.

## 1. Download the source code

The source code can be downloaded from the arXiv website.

```bash
wget https://arxiv.org/src/2508.09636
```

## 2. Unpack the source files

The downloaded file is a gzipped tarball. It can be extracted using the `tar` command.

```bash
mkdir paper_source
mv 2508.09636 paper_source/
cd paper_source
tar -xzvf 2508.09636
```

This will extract the contents into the `paper_source` directory. The main LaTeX file is `search.tex`.

## 3. Install LaTeX and dependencies

To compile the LaTeX source, a LaTeX distribution needs to be installed. We will use `texlive`.

### 3.1 Install base packages

First, install the basic TeX Live packages.

```bash
sudo apt-get update
sudo apt-get install -y texlive-latex-base
```

### 3.2 Install extra packages

The paper requires additional packages that are not in `texlive-latex-base`. We can find the required packages and install them. The compilation requires `adjustbox.sty`, which is in `texlive-latex-extra`.

To find which package contains a file, you can use `apt-file`:
```bash
sudo apt-get install -y apt-file
sudo apt-file update
apt-file search adjustbox.sty
```

Then install the required package:
```bash
sudo apt-get install -y texlive-latex-extra
```

## 4. Compile the LaTeX source

With all dependencies installed, the PDF can be generated. Run the following commands in the `paper_source` directory:

```bash
pdflatex search.tex
bibtex search
pdflatex search.tex
pdflatex search.tex
```

This will generate the final PDF file named `search.pdf`.
