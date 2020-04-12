## Contents
1. <a href="#programminglanguages">Languages and frameworks</a>
1. <a href="#section1">Installation Instructions</a>
1. <a href="#section2">How to execute the program</a>
1. <a href="#section3">How to execute the tests</a>

<a name="programminglanguages" />

## Languages and frameworks 
The app is built overall using the following:
* [Java](https://www.java.com/en/download/), is a programming language that is used to produce this software.
* [Maven](https://maven.apache.org/), is a software project management and comprehension tool used in this software.
* [JavaFX](https://github.com/openjdk/jfx), is a software platform used to create and deliver this desktop application.
* [ControlsFX (version 8.40)](https://github.com/controlsfx/controlsfx),  is an open source project for JavaFX that aims to provide really high quality UI controls and other tools to complement the core JavaFX distribution used in this project. 
* [Junit (version 4.12)](https://junit.org/junit4/), is a unit testing framework for the Java programming language used to build this application. 
* [TestFX](https://github.com/TestFX/TestFX), is a library for simple and clean testing of JavaFX components used in this project. 
* [Hamcrest](http://hamcrest.org/JavaHamcrest/), is a library of matchers, which can be combined in to create flexible expressions of intent for the tests used in this project. 
  

<a name="section1" />

## Installation instructions

### Prerequisites
You will need to have the following installed on your machine
* [Java](https://www.java.com/en/download/)
* [Maven](https://maven.apache.org/)

### WARNING

Please note if any of the modules in the current stable version of the programme have become deprecated, the application may fail to execute. The owner of this repository will remedy this in the next stable version. If you wish to remedy this yourself, you will have to install a version of the module that isn't yet deprecated and adjust this current repository source code to meet the implementations of the non-deprecated module.

<a name="section2" />

## How to execute the program

`Disclaimer`: We assume you have followed the installation document

### Run the program 

`mvn exec:java -Dexec.mainClass="app.presenter.MainStagePresenter"`

### Create the JAR 

`mvn clean compile assembly:single`

## How to execute tests

`Disclaimer`: We assume you have followed the installation document

<a name="section3" />

### Run the test for the program 
 
`mvn test`
