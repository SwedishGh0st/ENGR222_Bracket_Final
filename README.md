# ENGR222_2026_Practice
This is a repository for my Engr222 class final, and this should be read before running this code.
## Files  
ENGR222_Bracket_Project<br>
|-- README.md &nbsp;&nbsp;#This is designed to explain what each thing provides toward this projects functionality<br>
|-- Final_Helper_Functions.py &nbsp;&nbsp;#This is designed to hold all the functions that I use, and make the main file smaller<br>
|-- final_file_utils.py &nbsp;&nbsp;#This is designed to help with loading CSV files and saveing CSV files through the file directory.<br>
|-- Gavin_S.W._ENGR222_Final.py &nbsp;&nbsp;#This is designed to be the main file, and is the one that should be run to get the desired outcome.<br>
|\\- Resources;<br>
|&nbsp;|-- bracket_designs.csv &nbsp;&nbsp;#This is designed to be the input file.<br>
|/-- Bread_image.csv &nbsp;&nbsp;#This is designed to make putting an image of bread on the console easier.<br>
|\\- results;<br>
|&nbsp;|-- analyzed_designs.csv &nbsp;&nbsp;#This is designed to be where the designs that were legitimate values are stored.<br>
|&nbsp;|-- feasible_designs.csv &nbsp;&nbsp;#This is designed to hold the ones that pass the requirements and is stored from highest to lowest.<br>
|/-- Summary.txt &nbsp;&nbsp;#This is designed to explain why the highest was so high, and to say what was the highest.<br>
|\\-- figures<br>
|&nbsp;|-- mass_vs_fos.png &nbsp;&nbsp;#This is designed to be an image file showing the correlation of Mass to Factor of safety.<br>
|/-- feasible_safety_per_kg.png &nbsp;&nbsp;#This is designed to an image of the top scorers, and the designs that were the best.<br>
 
# Author:
My name is Gavin Wesley Streets Wood. I wrote this code for my Engr222 final, but I am long gone from this program.<br>
If for any reason this code isn't behaving a good email to contact me with questions is: ghostsprintshop@gmail.com <br>
&nbsp;The email is my business email, so please be respectful.
## Bracket Design Analysis and Selection
&nbsp;&nbsp;Stress MPa is Force_N / Area in mm^2<br>
&nbsp;&nbsp;FoS  is Stress MPa / Yield MPa  <br>
&nbsp;&nbsp;Ranking Metric is the Factor of Safety / Mass in kg<br>
## Introduction
You can read the program file name, but it is the Bracket project calculator. This program is not desgined to replace critical judgement of people, and still should be double checked on occasions.<br>
This program was designed to intake a CSV containing the following infromation in order;<br>
&nbsp;&nbsp;Designs name peferably as a string, Material Composition also peferably a string, Area_mm2 of a bracket as a integer, The Mass in kg that design wieghs as a float,<br>
&nbsp;&nbsp;Force applied in Newtons as an integer, +Yield point in MPa as an integer, +and lastly the Maximum Cost_USD as an integer with no special characters.<br>

## Project overview
Inputs;<br>
&nbsp;bracket_designs.csv<br>
&nbsp;&nbsp;This is designed for aspecific style of inputs.<br>
&nbsp;Minimum Factor Of Safety<br>
&nbsp;&nbsp;This is a defining a bracket requirement, and it will default to the value 2.0 FoS.<br>
&nbsp;Maximum Cost<br>
&nbsp;&nbsp;This is a defining a bracket requirement, and it will default to the value 4.0 kg.<br>
&nbsp;Maximum Mass<br>
&nbsp;&nbsp;This is a defining a bracket requirement, and it will default to the value 4.0 kg. <br>
&nbsp;Bread Type<br>
&nbsp;&nbsp;This is a string that can be anything really, but if You wish to skip this part of the program enter "None" to not deal with this.<br>
&nbsp;Bread Amount<br>
&nbsp;&nbsp;This is just an integer asking how many times You want the bread type printed on the console. If Bread type is typed as "None" this is irrelevant.<br>

Outputs;<br>
&nbsp;analyzed_designs.csv is a CSV of all the data actually measured.<br>
&nbsp;feasible_designs.csv is the ranking of the feasible designs based on the requirements<br>
&nbsp;summary.txt is a text file of what scored the best and why<br>
&nbsp;mass_vs_foS.png a pltted graph the mass to the fos of each desgin<br>
&nbsp;feasible_safety_per_kg.png an plotted graph of the best scorers ranked best to worst<br>

Requirements;<br>
&nbsp;pathlib<br>
&nbsp;matplotlib<br>
&nbsp;pandas<br>
## How to Run
1. This repository only really needs the following changed to fit the circumstances.<br>
  a The bracket_design.CSV needs to be updated to match the situation.<br>
  b The bracket requirements if they need to be updated.<br>
2. The python file Gavin_S.W._ENGR222_Final.py must be run, and the following command prompts should be responded to:<br>
	a Bread Type (If You wanna skip it. When it asks for Your favorite type of bread input this string: "None")<br>
	b The restrictions of Your bracket designs, and if the defaults are fine Input No when it asks if You want to input different variables.
3. The outputs are in the results file.<br>