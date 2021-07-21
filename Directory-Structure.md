# LaTeX Directory Structure

The directory structure of a single LaTeX document using this toolset contains everything that document needs to be self-contained.

When run for the first time with no options, the directory structure created will have four empty subdirectories and one LaTeX document. After working with the document for some time, it will include more user-added files such as tables and images or LaTeX generated images as output and build files. 

```
new_document/
+-- img/
+-- circuit/
+-- table/
+-- tex/
+-- new_document.tex
````

## `document/`
The `document/` directory holds every file and subdirectory necessary for the document. The name of `document/` should be the same as the main LaTeX file contained within it, and will change for each individual document.

This directory is assumed to be the working directory for all of the tools in this toolset. All build and output files will be added to the root of this directory. 

## `img/`
The `img/` subdirectory holds every source image file (in any format) and the LaTeX file specifying captions, labels, and other information for that image. There will likely be two files per image in this subdirectory assuming every image has a separate source file. If using Tikz or some other drawing package, then there may only be one file associated with that graphic. Additional subdirectories within `img/` can be created for further organization. 

The script [latexnewimg](https://github.com/tdpage/latex_tools/wiki/latexnewimg) places its output files here by default.

## `circuit/`
The `circuit/` subdirectory holds the LaTeX files specifying a circuit graphic and any captions, labels, and other information associated with that graphic. Circuit files are assumed to be created using circuitikz. 

The script [latexnewcircuit](https://github.com/tdpage/latex_tools/wiki/latexnewcircuit) places its output files here by default.

## `table/`
The `table/` subdirectory holds the LaTeX files specifying a table and any captions, labels, and other information associated with that table. 

The script [latexnewtable](https://github.com/tdpage/latex_tools/wiki/latexnewtable) places its output files here by default.

## `tex/`
The `tex/` subdirectory holds any other LaTeX files not suitable for the other subdirectories. Such files may be cover pages, individual body sections, homework problems, or any other excerpts that are too lengthy to be appropriate for the main document body. 

No script place output files here by default.

## Examples 

### Lab report
A short lab report with a cover page, two images, a circuit drawing, and a table could look like this.
```
tdpage-lab-report/
+-- img/
|   +-- plots/
|   |   +--data.tex
|   |   +--data.png
|   +-- graphic.tex
|   +-- graphic.png
+-- circuit/
|   +-- op_amp.tex
+-- table/
|   +-- results.tex
+-- tex/
|   +-- cover.tex
+-- tdpage_lab-report.aux
+-- tdpage_lab-report.log
+-- tdpage_lab-report.pdf
+-- tdpage_lab-report.tex
````

### Homework submission
A four-problem homework submission with an image for every problem could look like this.
```
tdpage_homework/
+-- img/
|   +-- q1_graph.tex
|   +-- q1_graph.png
|   +-- q2_graph.tex
|   +-- q2_graph.png
|   +-- q3_graph.tex
|   +-- q3_graph.png
|   +-- q4_graph.tex
|   +-- q4_graph.png
+-- circuit/
|   +-- q1_transistor.tex
+-- table/
+-- tex/
|   +-- q1.tex
|   +-- q2.tex
|   +-- q3.tex
|   +-- q4.tex
+-- tdpage_homework.aux
+-- tdpage_homework.log
+-- tdpage_homework.pdf
+-- tdpage_homework.tex
````

