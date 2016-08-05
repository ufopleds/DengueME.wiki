Here the basic instructions about DengueME usage are provided. Basic stuff like, how to create new projects, build and run what-if scenarios from models of its library will be featured here.

## DengueME Visual Development Environment (VDE) overview

An overview of DengueME Visual Development Environment is presented below. In the Project Explorer view you can see the projects and models available in your workspace directory. The parameters of each model can be set using the Model Editor view, and the Console View presents the outputs from model's execution (simulation).

![DengueME VDE overview](https://github.com/ufopleds/DengueME/blob/master/images/dengueme_vde_interface_design_v1.png)

It is important to understand some basic concepts before using DengueME VDE. 
* **WORKSPACE** is the directory (folder) where all your projects and models will be saved.
* **PROJECT** is a folder inside your _workspace_ where your models (what-if scenarios) will be saved.
* **MODEL** is a representation of a spatio-temporal dynamics related to dengue (e.g. disease transmission, vector ecology). Models were previously developed by project collaborators and are available in DengueME library. Each model has its own assumptions, capabilities and limitations.
* **SCENARIO** is an specific configuration of a model, describing a particular situation for which the model will be executed.

### Using DengueME VDE

The process to build what-if scenarios is illustrated below. Before everything, you must create a new project (folder), or use an existing project folder. The second step is to create a new scenario (model) from models available in the library. Then, the scenario will be defined by the data inserted on the Model Editor view. Thereby, the scenario can be simulated (execution of the model) and the results visualized. This process can happen interactively, as needed, and finally the final results can be analyzed and reported.

![DengueME VDE usage process](https://github.com/ufopleds/DengueME/blob/master/images/dengueme_process_v1.png)
 
The main features of VDE are available throught the main menu and toolbar. Using them you can create new projects, models and scenarios. 

### Main Features
![Dashboard](http://i.imgur.com/sjK23Xi.png)

1 Basic menu toolbar. 

2 New Project. New Model. Save. Rename. Delete. Run. Run Step by Step.

3 Your files tree. Here you can select, create, rename, delete and close models/projects.

4 The model parameters, you may click in each options that appear here to change a different set of parameters of your model.

5 Restore (Reloads the model with default values). Model Help. Close.

6 Run view.