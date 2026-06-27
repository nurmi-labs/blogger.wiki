## Install

Start Emacs and type <kbd>M-x list-packages RET</kbd> and <kbd>M-x package-install RET ess RET</kbd>.

## Usage

Type <kbd>C-x C-f myfile.R RET</kbd>.

The **&ast;ESS&ast;** buffer should at this point indicate the editor has finished setting up `ESS-mode`.

In the **&ast;myfile.R&ast;** buffer paste the following line and type <kbd>C-c C-b RET</kbd> or <kbd>C-c M-b RET</kbd>.

```
head(iris, n=5)
```
In the echo buffer you'll be prompted for your R starting project directory.

The **&ast;ESS&ast;** buffer should indicate an `ess-request-for-process` has succeeded.

The **&ast;R&ast;** buffer now runs a session and the line was submitted to the REPL.

```

R version 4.0.0 (2020-04-24) -- "Arbor Day"
Copyright (C) 2020 The R Foundation for Statistical Computing
Platform: i586-slackware-linux-gnu (32-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

> setwd('/home/eric/')
> head(iris, n=5)

  Sepal.Length Sepal.Width Petal.Length Petal.Width Species
1          5.1         3.5          1.4         0.2  setosa
2          4.9         3.0          1.4         0.2  setosa
3          4.7         3.2          1.3         0.2  setosa
4          4.6         3.1          1.5         0.2  setosa
5          5.0         3.6          1.4         0.2  setosa
> 
```
Type <kbd>M-x list-processes RET</kbd> to open the **&ast;Process List&ast;** buffer.

```
Process ▼       PID     Status  Buffer          TTY          Command
R               6518    run     *R*             /dev/pts/1   R --no-readline
```

As of 30 Sept. 2022, ess is available as a snapshot on ess-devel.

To access the package archive add to your Emacs customisation file the following.

```elisp
(add-to-list 'package-archives '("elpa-devel" . "https://elpa.gnu.org/devel/"))
```