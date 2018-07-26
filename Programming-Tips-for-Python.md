# Table of contents

* Pay attention to your filesystem
* Use virtual environment
* Reuse your code
* Use Python Loops smartly 
* Make your input parameters more user friendly
* Code styling and paradigm

## Pay attention to your filesystem
Use os.path.join() for path concatenation

<
import os
# this is a good practice
filename = "my_file.txt"
foldername = "/Users/Documents"
path = os.path.join(foldername, filename)
>

Always check if folder exists when you're writing content to that folder

<import os
# check before you write anything to directory
if not os.path.exists(directory):
    os.makedirs(directory)
>

## Use virtual environment

Virtual environment in python has the benefit of being lightweight and self-contained. They are designed to be set up with a minimum of fuss, and to "just work" without requiring extensive configuration or specialized knowledge. Popular virtual environment libraries in python includes: Pipenv, virtualenv, virtualenvwrapper, virtualenv-burrito, and autoenv. Personally, I like to use virtualenv. Here's a step by step how I use virtualenv. You can also read this documentation: http://docs.python-guide.org/en/latest/dev/virtualenvs/

<
****install virtualenv
$ pip install virtualenv
$ virtualenv --version
>
<
****create your virtual environment
$ cd my_project_folder
$ virtualenv my_project
>
<
****add python to your virtualenv
$ virtualenv -p /your/local/path/to/python my_project
> 
 
# for example
$ virtualenv -p /usr/bin/python2.7 my_project
$ virtualenv -p /usr/bin/python2.7 my_project
$ virtualenv -p python my_project
$ virtualenv -p /Library/Frameworks/Python.framework/Versions/3.6/bin/python3.6 my project
activate and deactivate virtualenv
# activate
$ source my_project/bin/activate
 
 
# do your normal python stuff here!
$ pip install ....
$ python xxxxxx.py
 
 
# after you're done, deactivate
$ deactivate


Functionality of the library may change in different versions

Take NetworkX library for example. Networkx 1.x use graph.edge to represent the edges in a graph; however, in the newest Networkx 2.x change this attribute to graph.adj. 

To avoid confusion, generate a requirement.txt file and include it in your submitted code if you can. In your virtualenv, do
pip freeze > requirements.txt


A requirement.txt file will look like this:


    BeautifulSoup==3.2.0
    Django==1.3
    Fabric==1.2.0
    Jinja2==2.5.5
    PyYAML==3.09
    Pygments==1.4
    SQLAlchemy==0.7.1
    South==0.7.3
    amqplib==0.6.1
    anyjson==0.3
    ...

To install from requirement.txt, do
pip install -r /path/to/requirements.txt


Parallel whenever you can, it's not as hard and scary as you thought (smile)

If you code has a lot of loops and the calculation within each loop is independent of each other, you should consider parallel you code to improve the speed. Popular python parallel library includes: concurrent futures, multiprocessing, and multithreading
parallel
# interdependent loops are perfect for parallel
for i in range(10):
    print(i)
 
 
# multiprocessing example
from multiprocessing import Pool
def f(x):
    print(x)
 
 
# assign 5 workers (CPUs)
with Pool(5) as p:
    p.map(f, range(10))


## Reuse your code
If you notice you're typing similar code over and over again, consider putting them in to a utility function. For example:
helper.py
def write_output(output, path):
    ...
 
 
def construct_networks(node, edge, weight):
    ...
 
 
def get_water_damage(id, category):
    ...


## Use Python Loops smartly (tongue)
Combine your loops to increase performance, because loops are expensive!
# Loop over the same thing twice
for i in range(10000):
    if damageState[i][SS] == 'slight':
        bridge_damage_status[i] = 1
    elif damageState[i][SS] == 'moderate':
        bridge_damage_status[i] = 2
    else damageState[i][SS] == 'extensive':
        bridge_damage_status[i] = 3
 
for i in range(10000):
    unrepaired_bridge.append(i)
 
# This will be faster!
for i in range(10000):
    if damageState[i][SS] == 'slight':
        bridge_damage_status[i] = 1
    elif damageState[i][SS] == 'moderate':
        bridge_damage_status[i] = 2
    else damageState[i][SS] == 'extensive':
        bridge_damage_status[i] = 3
     
    unrepaired_bridge.append(i)
Matrix manipulation is always faster than loops

If you're a matlab user, you might taking the fast performance of loops for granted. Python loops are intrinsically slow. If you can use Numpy library to perform matrix manipulation, it will greatly increase the performance. See example Loop vs Matrix
loop vs matrix
import numpy as np
lambda_node = np.zeros((nn,1))
phi_node = np.zeros((nn, 1))
 
 
# this is slow (0.002 seconds)
for lon_i in range(0, nn):
    lambda_node[lon_i] = xo_data[lon_i]*np.pi/180
    phi_node[lon_i] = yo_data[lon_i]*np.pi/180
 
 
# this will be faster (1*10^-5 seconds
lambda_node = xo_data*np.pi/180
phi_node = yo_data*np.pi/180

Reading materials for this topic:

    https://www.labri.fr/perso/nrougier/teaching/numpy/numpy.html
    https://softwareengineering.stackexchange.com/questions/254475/how-do-i-move-away-from-the-for-loop-school-of-thought?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

## Make your input parameters more user friendly
It will be easier for people to understand your code if you can put parameters into variables with meaningful names before passing them into functions
variable name
# What are 2, 0.1, 1.0? Very confusing, right?
nsga2 = NSGAII(2, 0.1, 1.0) 
 
 
# Two ways to make it better
# you can name your variables
num_objectives = 2
crossover_rate = 0.1
mutation_rate = 1.0
nsga2 = NSGAII(num_objectives, crossover_rate, mutation_rate)
 
 
# or define it in the function
def NSGAII(num_objectives, crossover_rate, mutation_rate)
    ...
 
 
nsga2 = NSGAII(num_objectives=2, crossover_rate=0.1, mutation_rate=1.0)

Use docstring to describe parameters better
docstring
def nw_reconstruct(node_df, arc_df, adt_data):
    """
    :param node_df: node in _node_.csv
    :param arc_df:  edge in _edge_.csv
    :param adt_data: Average daily traffic flow
    :return: network
    """
    ...


Use argparse to pass in command line parameters
example.py
import argparse
 
 
# input adjustable parameters by users
parser = argparse.ArgumentParser(description='Input parameters')
parser.add_argument("-pm", type=int, default=1,
                    help="0: WIPW,  1:Free flow travel time")
parser.add_argument("-ini_num_population", type=int, default=5,
                    help="5 or 50")
parser.add_argument("-population_size", type=int, default=3,
                    help="3 or 30")
parser.add_argument("-num_generation", type=int, default=2,
                    help="2 or 250")
parser.add_argument("-mutation_rate", type=float, default=0.1)
parser.add_argument("-crossover_rate", type=float, default=1.0)
args = parser.parse_args()
 
 
print(args.pm, args.ini_num_population, args.num_generation, args.mutation_rate, args.crossover_rate)

You can now pass in the parameters through command line:
python example.py -pm 1 -ini_num_population 5 -population_size 3 -mutation_rate 0.1 -crossover_rate 1.0


Put a Main check in your script
calc_exp.py
def squareit(n):
    return n * n
 
def cubeit(n):
    return n*n*n
 
if __name__ == "__main__":
    # this WILL be execute if your run "python calc_exp.py"
    # this WILL NOT be execute if you do "from calc_exp import squareit"
    print(squareit(n))

Before the Python interpreter executes your program, it defines a few special variables. One of those variables is called __name__ and it is automatically set to the string value "__main__" when the program is being executed by itself in a standalone fashion. On the other hand, if the program is being imported by another program, then the __name__ variable is set to the name of that module. This means that we can know whether the program is being run by itself or whether it is being used by another program and based on that observation, we may or may not choose to execute some of the code that we have written.

## Code styling and paradigm

It's generally a good practice to follow python PEP8 Styling guide. Here I just want to re-emphasize a few points:

    Imports are always put at the top of the file, just after any module comments, and before module globals and constants. Inline imports are big NO NOs.
    Limit all lines to a maximum of 79 characters. Set the IDE you're using to add a line at 79 characters will make your life so much easier. 
    Write docstrings for all public modules, functions, classes, and methods. Docstrings are not necessary for non-public methods, but you should have a comment that describes what the method does. This comment should appear after the def line. I have moved a few of your comments inside the functions to construct a docstrings, please edit them and add more. 
    Output File naming convention: use underscore instead of space

    Class names normally use the CapWords convention

    Variable name should be lower_case

    2 empty lines in front of class; 1 empty line in front of function; 1 empty line at the end of the script

    Don't excessively print (to standard output) intermediate results. If the print is for debugging purpose, please use debug mode; if the results are something you want to capture, save them to files on disk

