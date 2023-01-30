# 1. Introduction

## 1.1 Purpose

This project will be a utility library. The purpose of the library will be to process a linear programming problem definition, and produce Latex output. Latex output will be of a dialect that is [Mathjax](https://www.mathjax.org/)-compatible.

[Tex (commonly Latex) is used for mathematical formulae in scientific papers.
Many technologies surrounding Latex that are used to render math content, such as mathjax, which takes Latex formulated formulas and renders them for the internet. 
Linear programming is an optimization technique, to choose the best numbers (ie: determining the best allocation of resources in a budget)
In computer science, Linear programming is implemented by many different libraries. We will need to decide which Linear programming libraries to support. This project will be a utility library, not a program. The purpose of the library will be to process a linear programming problem definition, and produce (probably) Latex output. Latex output will be of a dialect that is Mathjax compatible. ]: #

## 1.2 Intended Audience
[Development for design spec
 1 developer project in theory
for open-source developers to learn as well]: #
This document will best serve developers. This will likely be a single-developer project, but open-source developers can benefit from the document as well.

## 1.3 Intended Use
[for data scientist, researchers, academics, software developers who already have a linear programming optimization, that this program can help them document, especially if writing a formal paper]: #
This software will best serve professionals, such as scientists, researchers, academics, and software developers, who already have a linear programming optimization problem that needs to be documented, especially if writing a formal paper.

## 1.4 Product Scope
[In scope - take a code rep of a linear programming system and going to generate latex output. will be a console app. Out of scope - a full post script content. PDF generation. user interface. LP validation. Direct mathjax integration. The program will not evaluate or solve LP problems. The problem will not call into supported LP libraries.]: #
In scope:
* Product will take a code representation of an LP system and generate Latex output.
* Product will be a console application.

Out of scope:
* Full post script content.
* PDF generation.
* Graphical user interface.
* LP validation.
* Direct Mathjax integration.
* Evaluation and solving of LP problems.
* Calls into supported LP libraries.


## 1.5 Definitions and Acronyms
[LP - linear programming: a class of optimization algorithm used to solve linear algebra problems. MILP - mixed integer linear programming: linear programming where some or all elements are integral instead of continuous. GLPK - GNU linear prgramming kit - an open source LP library. SWIG - simplified wrapper and interface generator - the FFI library used by SWIGLPK. FFI - Foreign Function Interface - a way to bind a library from one language to another]: #
* [LP - Linear Programming](https://en.wikipedia.org/wiki/Linear_programming): a class of optimization algorithm used to solve linear algebra problems.
* [MILP - Mixed Integer Linear Programming](https://en.wikipedia.org/wiki/Integer_programming): linear programming wherein some or all elements are integral instead of continuous.
* [GLPK - GNU Linear Programming Kit](https://www.gnu.org/software/glpk/): An open-source LP library.
* [FFI - Foreign Function Interface](https://en.wikipedia.org/wiki/Foreign_function_interface): a way to bind a library from one language to another.
* [SWIG - Simplified Wrapper and Interface Generator](https://swig.org/): the FFI library used by [swiglpk](https://pypi.org/project/swiglpk/).

 
# 2. Overall Description 

## 2.1 User Needs
[Take an existing LP definition, modifying it as little as possible, and producing math content to paper quality, that can be edited later on.]: #
The ability to take an existing LP definition, modifying it as little as possible, and producing math content to academic paper quality, that can be edited as required.

## 2.2 Assumptions and Dependencies
[Assumptions - LP problem definition syntactically correct that the LP problem definition already makes correct use of the targeted library. Dependencies - modern version of python3]: #
Assumptions: 
* LP problem definition is syntactically correct in that the LP problem definition already makes correct use of the targeted library. 

Dependencies:
* A modern version of [Python 3](https://www.python.org/).

# 3. System Features and Requirements

## 3.1 Functional Requirements
[The program will use monkey patching to intercept library function calls to supported LP libraries. The program will generate math content for: constraints, bounds, variable integrality, variable names (where they exist), optimization objectives, optimization direction, and matrix dimensions.]: #
The program will use monkey patching to intercept library function calls to supported LP libraries. The program will generate math content for the following: 
* constraints 
* bounds 
* variable integrality 
* variable names (where they exist) 
* optimization objectives 
* optimization direction
* matrix dimensions

## 3.2 External Interface Requirements
[TO BE NUMBERED program must support the SCIPY.optimize.linprog function signature. The program must support the linprog.milp function signature. The program must support the glpk library signatures. The binding library used for GLPK to python will be SWIGLPK. Input perameters will be in the form of command line arguments. Command line arguments must include: path to source file to parse. Output will be to STDOUT.]: #
1. The program must support the [`scipy.optimize.linprog`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) function signature. 
2. The program must support the [`scipy.optimize.milp`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html) function signature. 
3. The program must support the GLPK library signatures. 
4. The binding library used for GLPK to python will be swiglpk. 
5. Input parameters will be in the form of command line arguments. 
6. Command line arguments must include path to source file to parse. 
7. Output will be to `stdout`.

## 3.3 System Features
Not applicable. No intra or inter system dependencies.

## 3.4 Nonfunctional Requirements
Not applicable. Performance concerns are expected to be trivial.
