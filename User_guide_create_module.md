# How to create a new module ?


A MP3 module is a .m matlab file that meets certain requirements.
In order to facilitate the conception of a new module, we wrote a template module.
This file, furnished on the MP3 source code (`/MP3/MP3_pipeline/Modules_Furnished/Other/Module_Template.m`), can be is easily filled up / modified in order to compute any operation on the files in the MP3 database.


## Parameters
First, one need to define the parameters of the module. There are 3 types of parameters:
* the ones specific to the module operation
 Those are the parameters to modify. Add a parameter to the cell array with the convention : `module_parameters(:,index)   = {Name,Default value};`
* the ones specific to the automatic generation of jobs (links between inputs)
 Those parameters affect the behavior of the inputs between themselves, which are particularly important in the Registration modules. If the module to create is independant of the timepoints or patients, as the majority of modules, you don't have to modify them.
* the ones related to the initialization of the module.
 As far, nobody might have to modify them.

