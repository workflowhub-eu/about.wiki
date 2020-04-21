


This option allows you to upload a workflow along with optionally a diagram and an abstract CWL. 

## Uploading the files

[[images/workflow_diagram_CWLabstract.PNG|alt:upload screen]]

### 1. The main workflow file

This is the main workflow file that has to be uploaded. Note that in this option it is not possible to reference towards a workflow, this feature is only available at this moment in the [Registering just a workflow](./Registering-just-a-workflow) option. 

### 2. The CWL abstract (optional)

The CWL abstract is used as a summary of the workflow to parse Inputs, Steps, Outputs and the description (doc) if provided.
If you have a Galaxy workflow you can generate the CWL abstract with 
[galaxy2cwl](https://github.com/workflowhub-eu/galaxy2cwl). This can be advantageous if you want to automatically generate a diagram for your workflow. Other workflow types will be supported soon. If your main workflow is a CWL workflow,  you can skip this step.

### 3. The diagram (optional)

The diagram can be generated out of the CWL abstract by the Workflow Hub website if provided, or can be an .svg (preferred) or most other image filetypes (.jpeg/.png).


### 4. Upload the files

## Filling in the metadata

The next page is basically a form to gather the necessary meta data that will be inclosed in the RO-crate.

### The fields:
- **Title\***: This field is mandatory 

- **Description**: If a CWL abstract file is given, the description will be parsed automatically out of the `doc` attribute. 

- **Projects\***: Every workflow upload is linked to a project. If you can not select 

- **License**

- **Sharing** 

- **Tags** 

- **Creators** 

This is an important section where all the people that where involved in making/publishing this workflow are listed. 
[[images/creators_metadata.PNG]]


##  Check the uploaded workflow

[[images/uploaded-galaxy-workflow.PNG]]