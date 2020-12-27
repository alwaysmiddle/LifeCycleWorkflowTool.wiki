## Work in progress(WIP) template
***
<!-- TABLE OF CONTENTS -->
## Table of Contents

* [Template Overview](#template-overview)
* [Workflow Summary Chart](#workflow-summary-chart)
* [Details Product](#details-product)
* [Inactive UPC](#inactive-upc)
* [Inventory Value (Ttl inv)](#inventory-value)
* [Not on site and Color Combined](#not-on-site-combined)


***
### Template Overview

[![WIP Template Overview][WIP-template]][WIP-template]

##### [Template Link - Google drive](https://drive.google.com/drive/u/1/folders/1oBvzNBnUMoAudkQT08etvjZzfeWjcrGx) 
   > <sub>* BAY_DailyWorkflow_template is the WIP template.</sub>

   > <sub>* MM.DD.YY_Daily Workflow Report_Bay is the Final template.</sub>

The work in progress or WIP template is the intermediate step to generate the clean output file.

The WIP template which gets filled by the automation first. This template is where the main data calculations are done and processed. The changes on this particular template will be fully reflected to the Final template. 
[Settings](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Banner-%23TheBay) can be tweaked to guide the calculations the automation uses.

The bay operations are split into four main operations include:
* Details-Product Operation ([Data Source Operation](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Common-Structure-%23Data-Source-Type-operation))
* Inventory Value Evaluation Operation ([Basic Operation](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Common-Structure-%23Basic-Type-operation))
* Inactive Upc Operation ([Data Source Operation](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Common-Structure-%23Data-Source-Type-operation))
* Not-on-site Combined Operation ([Data Source Operation](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Common-Structure-%23Data-Source-Type-operation))

These four operations are named respectively after the four input files. The following sections will be diving into each worksheet and their settings in detail.

*** 
<!--Summary Chart-->

### Workflow Summary Chart
[![WF WIP Summary Chart][workflow-summary-chart]][workflow-summary-chart]

The purpose of summary chart worksheet is relatively simple. 

The summary chart includes a data table that consolidate all the relevant information regarding the bay workflow. The formulas embedded are calculated during the automation calculations. The data stored will be **converted to values only** upon finishing the calculations in the program. These conversions will also include the hidden ranges present. The calculations are only calculated **Last** after all other operations are completed.

To tweak the reporting area, and output locations, please follow the direction [here](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Common-Structure-%23Report-Type-operation#ReportSettings) for all report operations.

***
<!--Details_Product-->

### Details Product
[![Details Product][details-product]][details-product]

This is the main operation needed to generate the Summary Chart. More details can be found on the [Dedicated Page](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/Template-Details-%23TheBayWip-%23DetailsProduct).

***
<!--Inactive_UPC-->

### Inactive Upc
[![Inactive upc operation][inactive-upc]][inactive-upc]

Not on site is a data source type operation worksheet. This operation will follow general steps of any [Data Source Operation](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/User-Settings-%23Common-Structure-%23Data-Source-Type-operation).

The worksheet "UPC_Looker" is the data storage, after the data are loaded into the main operation worksheet "Inactive_UPC", calculation will take into account of the formula row which should be default to **row 2**.

"Inactive UPC" worksheet does not contain complex formulas rows, most of the operations are straight forward.

During the copy operation to the final template, only the reading address are copied. Please adjust the desired copy area if the formats are changed.

The values will not be converted to values only unless the [WipWbValuesOnly](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/Banner-Settings#WipWbValuesOnly) setting is set to "true".

***
<!--Ttl_inv-->

### Inventory Value
[![Inventory Value][inventory-value]][inventory-value]

Inventory value is the basic type operation, therefore it does not require any data from inside the template. The data are read into the WIP template from the input file at the beginning of automation. The input file is then converted into a data table and joined together with data on the template via C# LINQ. 

The format for this worksheet can not be changed inside **the reading address**, otherwise the data table will not be read correctly. The "Total" row with "SUM" as keyword indicate which column total $ amount is calculated when output file is generated. The row for SUM keyword is not adjustable, nor can the "Total" keyword be deleted.

The inventory value worksheet uses the category number to match the correct rows together. The names inside "Metrics" column will not be accounted in the output calculations.

***
<!--NOS Combined-->

### Not On Site Combined
[![Not on site and colour worksheet][nos-combined]][nos-combined]

Not on site is a data source type operation worksheet. 

However, this worksheet is special in the sense that it's data source are located on its own worksheet without a separate worksheet to load its data. The formulas are embedded in the first row as default. The automated script will load input data into this worksheet, then do required calculations. 

The values will not be converted to values only unless the [WipWbValuesOnly](https://github.com/alwaysmiddle/LifeCycleWorkflowTool/wiki/Banner-Settings#WipWbValuesOnly) setting is set to "true".


<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[WIP-template]: https://i.imgur.com/Je5BtlE.png
[workflow-summary-chart]: https://i.imgur.com/eoEw4Ls.png
[details-product]: https://i.imgur.com/6QbwvfX.png
[inactive-upc]: https://i.imgur.com/cqaLRWR.png
[additional-color-size]: https://i.imgur.com/Hg81K3S.png
[inventory-value]: https://i.imgur.com/bL1xmpo.png
[nos-combined]: https://i.imgur.com/qB3BSdl.png