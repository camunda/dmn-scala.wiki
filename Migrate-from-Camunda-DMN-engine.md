There are a few things which work differently from the Camunda DMN engine. The following list gives you an overview of the changes.

## The Result of a Required Decision

The result of a required decision can be accessed by the id of this decision. In case the required decision is a decision table and has

* a single output and a single hit policy, then the result is a single value
* a single output and a multi hit policy, then the result is a list of values
* multiple outputs and a single hit policy, then the result is a map with one entry per output  
* multiple outputs and a multi hit policy, then the result is a list of maps

## Expression Language

Currently, no other expression languages except FEEL is supported. You should try to rewrite the expression in FEEL.

## Input Variable Name

The name of the input variable can't be changed. However, the input value can be accessed by the special variable `?`.