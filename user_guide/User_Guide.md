# JDec User Guide

This provides a step-by-step guide for using JDec.

## Main Menu

![main_menu](https://github.com/Summer2023SHY/JDec/assets/55358516/b570129b-9947-4406-a8df-7f48682ea147)

Depending on your OS, you will be greeted with a window that looks something like this.

## Loading an Existing Data File

In the menutab, go to `File → Open`, then select the data file of your choice.
You may need to change the file type in the popup to select the input file of your choice.
Opening the file will generate a graphical representation of the input.

![loaded_file](https://github.com/Summer2023SHY/JDec/assets/55358516/7e785490-cdc0-4288-b2f9-da2a87ea00ef)  
Input file used: [fig-1.json](https://github.com/Summer2023SHY/JDec/blob/main/aut/fig-1.json)

## Generating $\mathcal{U}$ Structure

Once an automaton is loaded (or created with user input), its $\mathcal{U}$ Structure can
be calculated. To do so, go to `Special Operations → Synchronized Composition` in the menutab.

![synchronizedcomposition](https://github.com/Summer2023SHY/JDec/assets/55358516/75dd5d3e-6883-4350-96f8-6c505c337374)

Once the calculation is complete, the resulting $\mathcal{U}$ Structure will be opened in
a new tab.

![ustructure_out](https://github.com/Summer2023SHY/JDec/assets/55358516/421fc886-987c-4851-b3d9-8384ff726fde)

You may have to press the "Generate Image" button to trigger image generation
for the calculated $\mathcal{U}$ Structure.

## Determining Inference Observability

To determine inference observability of a system, select the tab
with your automaton open, then go to `Properties → Test Inference Observability`.

![infobs_menu](https://github.com/Summer2023SHY/JDec/assets/55358516/182e2c27-b01b-4362-a19d-a2d2740ae35c)

If you want the inference level to be calculated and displayed, then
press "Yes" in the popup. If not, select "No" instead. _If the system_
_is determined to be not inference observable, your response will be ignored._

![inflevel_popup](https://github.com/Summer2023SHY/JDec/assets/55358516/ca37b651-dee4-4225-9e9e-ca3b920907f2)

Depending on the result, a new popup will be displayed telling
whether the system is inference observable or not.
