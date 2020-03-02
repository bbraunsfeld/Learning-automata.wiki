This is a group project of dscheepens, jstangl and bbraunsfeld. The purpose of it is the demonstration of the usefulness of a learning automaton approach to function optimization. This project is part of the lecture ["Machine learning for molecules and materials"](https://ufind.univie.ac.at/de/course.html?lv=270078&semester=2019W) at the University of Vienna.

## **Content**
* [1. What is a learning automaton?](#1-what-is-a-learning-automaton) 
* [2. What problem do we solve in our project?](#2-what-problem-do-we-solve-in-our-project)
* [3. How do we solve the problem?](#3-how-do-we-solve-the-problem)
* [4. Results and Conclusion](#4-results-and-conclusion)
* [5. Setup and running](#5-setup-and-running)
* [6. Literature](#6-literature)

## 1. **What is a learning automaton?**

In general a learning automaton (LA) is a machine learning algorithm falling in the realm of reinforcement learning [1]. A LA takes actions based on the experience it makes in interaction with its environment. In each step of the LA algorithm the most probable action is chosen according to a probability distribution over all possible actions. This probability distribution is updated based on the reward the algorithm receives from the environment for the action it has taken. 

## 2. **What problem do we solve in our project?**
With our project we demonstrate that a LA algorithm is able to find the global maximum or minimum of a continuous univariate real function. This endeavour was motivated by our initial idea to optimize force field parameters for Molecular Dynamics.  Our work is mainly based on the algorithm proposed by Xianyi Zeng and Zeyi Liu in their paper "A learning automata based algorithm for optimization of continuous complex functions" published in Information Sciences 174 (2005) 165–175 [2]. The authors go beyond the univariate function and demonstrate the viability and superiority of their devised LA algorithm also for the multidimensional case. This may be promising for addressing our original problem: How to find the optimal input parameters for force fields in Molecular Dynamics? After extensive research into literature about function optimization using reinforcement/machine learning we decided to focus in this project on understanding the Learning Automata optimization approach by rebuilding the algorithm described in the paper [2].

## 3. **How do we solve the problem?**
The algorithm proposed in pseudocode in [2] is implemented in Python3. An interface is built to feed the algorithm a function for which the global maximum or minimum should be found along with the interval boundaries and the remaining parameters needed to perform the LA algorithm. [BENEDIKT KANNST DU HIER NOCH ETWAS DETAILLIERTER SCHREIBEN?]

## 4. **Results and Conclusion**
We were successful in implementing the Learning Automaton algorithm proposed in [2] and also deployed it successfully for several univariate real functions. We tried to keep our program as flexible and general as possible. Therefore the user is requested to declare the function to optimize, whether the minimum or the maximum should be found and also put in all the parameters necessary for the LA algorithm. With our work we hope to provide an easy-to-use program for finding global optima of univariate real functions and to demonstrate the usefulness of learning automate for this approach. Future work could deal with extending the existing algorithm to the optimization of multidimensional functions which are of even more interest to the computation chemistry community. 

## 5. **Setup and running**
<p>Installation:<br>

$ git clone https://github.com/bbraunsfeld/Learning-automata.git <br>
$ cd Learning-automata/ <br>
$ pip install . </p>

<p>Parameter, Flags and what they do:<br>

Mode: single or multiple (function depends on 1 or multiple parameters) [single, multi]<br>
Optim boolean: searching minimum, maximum or both respectively [min, max, minmax]<br>
Function: [custom] (right now only the function in opt.utils.utils_script.function.py possible)<br>
Interval:   function on interval a to b [intervall a b; --i a b]<br>
Number of subintervals r: [--subint r; --si r] (default: 5)<br>
Error band: [--error; --e] (default: 0.05)<br>
Threshold of action probabilities (0 < delta < 1/r): [--delta; --d] (default: 0.01)<br>
Speed of convergence (0 < lambda < 1): [--lamb; --l] (default: 0.4)<br>
Load data from Json file: [from_json]<br>
Path: path to target directory</p>

<p> General example: <br>

$ opt_run.py mode optim custom --intervall a b <--subint --error --delta --lamb> path </p>

<p>example run:<br>

$ opt_run.py single max custom --interval -30 30 --r 10 /Example/path > something.log</p>

## 6. **Literature**

[1] "Wikipedia: Learning Automaton; visited on Feb 28th, 2020;https://en.wikipedia.org/wiki/Learning_automaton <br/>
[2] "A learning automata based algorithm for optimization of continuous complex functions";
Xianyi Zeng and Zeyi Liu; Information Sciences 174 (2005) 165–175
