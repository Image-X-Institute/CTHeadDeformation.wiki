# Installation

## During installation the Platipy module failed to install
You may need to install the platipy module separately. This can be done using pip: ```pip install platipy``` . Detailed installation instructions are found here: https://pyplati.github.io/platipy/getting_started.html 

# Running the Code

## Is there a code for modifying the elastix parameter files or do I have to do it manually? 
In [deformation.py](https://github.com/ACRF-Image-X-Institute/CTHeadDeformation/blob/main/DeformHeadCT/deformation.py) there is a function ModifyElastixParameterFile which allows you to change parameters in the elastix file. 

## When running the main deformation script I get an error "JSONDecodeError: Invalid \escape"
This means that the json file is not formatted properly. Ensure all file paths have a forward slash '/' instead of a backward slash '\'. All json items should have a comma after them, with the exception of the final item.  

# Code output

## The output deformation is different to what I thought it should be
Assuming that the code has run correctly, the deformation is controlled by the elastix parameter file. Try experimenting with the parameters in this file. If the bony anatomy structure is not preserved you may need to increase the 'Metric1Weight' value or the 'LinearConditionWeight', 'OrthonormalityConditionWeight' or 'PropernessConditionWeight' values. If the deformation, particularly the structure deformation, is less than what it expected you may need to decrease the FinalGridSpacing or MaximumStepLength parameters. 


