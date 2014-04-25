# The JavaScriptingPR Processing Resource

## Overview

This PR allows you to easily write and re-compile Java code from within GATE and use that program as a processing resource in a corpus pipeline or in a non-corpus pipeline. The JavaScriptingPR will make an attempt to compile and load the program when it is initialized. If the compilation fails, a subsequent attempt to run the PR will fail with a GateRuntimeException. The program can be edited in the GUI at any time. Pressing the "Save & Use" button will save the code to the program file and make an attempt to re-compile ande load the code. For more details about how to write the code see the section "Coding" below.

## Initialization Parameters

* **javaProgramUrl**: specify or choose from the filepicker the URL of the file that contains the Java program. Intially, that file can be empty. The file name should end with the extension ".java".

## Runtime Parameters

* **inputAS**: the name of the input annotation set this PR should process. This will make the variables "inputASName" (String) and "inputAS" (AnnotationSet) available within the program. (TODO: defaults, what if not run on a document)
* **outputAS**: the name of the output annotation set this PR should process. This will make the variables "outputASName" (String) and "ouputAS" (AnnotatioNSet) available within the program. 
* **resource1** to **resource3**: three runtime parameters which allow to pass arbitrary GATE resources to the program (processing resources, language resources ...)
* **scriptParams**: a feature map for passing arbitrary parameters. (TODO: which value types usable from the GUI?)

## Coding

The most frequent way to write a program will be similar to the following:

``` 
import gate.Utils;  // import classes from GATE core or from the libs in GATE core
import som.other.ClassName;  // import from a plugin which is loaded already

String someField = "something";  // define arbitrary fields for storing data 

@Override 
public void execute() {   // implement this method to do something for each execute() of the PR
  AnnotationSet tokens = inputAS.get("Tokens");  // access pre-defined variables like inputAS
  String name = doc.getName();                   
}
@Override
public void initPr() {   // implement this method to do per-PR initialization
}

@Override
public void initAll() { // implement this method to do global initialization
}

private void doThis(String parm) {  // implement your own methods
}
```

## Sharing data

## Multithreading support
