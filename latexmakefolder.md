# latexmakefolder
The latexmakefolder script sets up a basic file structure for a LaTeX document. This structure consists of the main top-level directory, five subdirectories, and a main document file. The subdirectories hold additional latex files that are included in the main file. For more information on the directory structure, refer to [this page](https://github.com/tdpage/latex_tools/wiki/Directory-Structure).

The options for latexmakefolder provide a way to entire information into the template structure from the command line. These options and their arguments are:

* -o, --output [new_document.tex]: Output filename
* -d, --directory [new_document/]: Output directory name.
* -t, --title [title]: document title.
* -s, --subtitle [subtitle]: document subtitle.
* -a, --author [author]: document author.
* -D, --date [mm/dd/yyy]: document date.
* -T, --type [default]: document template type. 
* -c, --compile : flag to compile the output document after creation.
* -h, --help : display help and exit.

Each of these options, with the exception of `--compile` and `--help`, take an argument that is inserted into the main body of the LaTeX file according to the [template](https://github.com//tdpage/latex_tools/wiki/Using-Templates) being used. The options can be listed in any order. 

## -o, --output [new_document.tex]
## -d, --directory [new_document/]
## -t, --title [title] 
## -s, --subtitle [subtitle]
## -a, --author [author]
## -D, --date [mm/dd/yyy]
## -T, --type [default]
## -c, --compile 
## -h, --help 


## Examples

### Lab Report
Invoking this script with these options

`latexmakefolder -o tdpage_lab-report.tex -a "Thomas Page" -t "Lab Report 1" -s EE4750' --type report`

will create a base structure and document for a lab report, shown below. Please note that the report template is not included in this toolset by default.

```
tdpage-lab-report/
+-- img/
+-- circuit/
+-- table/
+-- tex/
+-- tdpage_lab-report.tex
```

The main LaTeX document will look like 

```

```

### Homework
Invoking this script with these options

`latexmakefolder -o tdpage_lab-report.tex -d "hw0/" -a "Thomas Page" -t "Homework 1" -s EE4750 -d "7/19/2021" --compile` 

will create a base structure and document for a homework submission, shown below. This will also compile the document. Note that this uses the default template which is included in this toolset.

```
hw01/
+-- img/
+-- circuit/
+-- table/
+-- tex/
+-- tdpage_homework.aux
+-- tdpage_homework.log
+-- tdpage_homework.pdf
+-- tdpage_homework.tex
```






