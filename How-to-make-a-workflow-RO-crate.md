<--DRAFT-->

## Using the Workflow Hub website

### General structure of the generated RO-crate
A zip file containing:
#### JSONLD
JSONLD with machine readable metadata

#### HTML 
HTML with human readable metadata

#### Workflow file
The workflow file itself if uploaded

#### Diagram (optional)
Diagram

#### CWL abstract (optional)
CWL abstract

## Making one offline yourself

We are working on a python package at this moment to wrap your own RO-crates. This will allow you to not be bounded by the file limitations of the Workflow Hub website, and will make it possible to automate the RO crate generation.
The python package can be found in this [repo](https://github.com/ResearchObject/ro-crate-py).