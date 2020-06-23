# Installation
1. First, install __Eclipse Modeling IDE__ with Eclipse installer: https://www.eclipse.org/downloads/packages/installer
1. Within Eclipse, install __Xtext IDE__ and __Xtend IDE__ (_Help->Install new software_ and search bar).
1. Install Maven into Eclipse (M2E).
1. Clone this repository: ```git clone https://github.com/kyberszittya/simple-ros-code-generator.git```
1. Import projects from this repository (ensure you are importing Maven projects!).
1. Generate the following metamodels (generate model command):
    1. Project _hu.sze.jkk.middleware.statepubsub.model_: _model/statepubsubmodel.genmodel_
    1. Project _hu.sze.aut.ros.network.model_: _model/rosnetworkmodel.genmodel_
1. Generate project artifacts (_hu.sze.aut.ros.middleware.statepubsub.hybriddsl_)
1. Start a new Eclipse instance