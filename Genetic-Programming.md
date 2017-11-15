# Welcome to the sanjeev wiki!
1.	Abstract:
Genetic programming is the requirement of today where we have large amount of data but don’t know how to design our problem so as to find the best solution. Genetic programming helps in this direction by enabling automatically generating solutions or doing programming. It is based on evolutionary approach where with some random inputs genetic programming tries to evolve better and better results in successive steps.
2.	Introduction: 
Usually we do program by keeping in mind what has to be done and we try to solve the problem. The problem is solved using certain sequence of steps in certain programming language. These instructions also have sequential dependencies as well. Let us take example of brute force search if we have to search a password of 10 digit alphanumeric combination then we need to billions of trial to find the match. But genetic programming helps us to find best match (Not exactly always) to an approximation level by just giving some random input of password. It is based on the survival of fittest approach having underlying concept of Darwinian Theory. Similarly in machine learning we have various machine learning models to work on and but we need to consider various hyper parameters. Which model would best serve for our problem could be found by using the approach of machine learning.   In genetic programming the computer programs are programmed as genes and further modified using genetic programming.
3.	History:
Initially the concept of genetic programming was used in Finite state automation by Lawrence J.Fogel in 1964. After sometime it started being used in the area of machine learning where it was employed in learning classifier systems.  Later in 1981 tree structured rules were defined to solve the classification problems. Here the genetic program consists of genes and functions. Genes usually becomes leaf nodes of tree and functions works as operators to manipulate the leaf nodes. In 1985 the work of genetic programming was applied in search problems for optimized results by John R.Koza. Now a day almost every problem can solve using the genetic programming provided we have sufficient data with random population.

**4.	Algorithm with mathematical notations and diagrams:** 
To evolve the solution out of genetic programming main components of any implementation are
a.	Population: Initial subset of the whole search space i.e. random population is selected. While selecting the initial population it should be sufficient in number and should possess the following properties.
i)	Heredity
ii)	Variation
b.	Selecting the fittest
c.	Recreate next generation
1.	Pick two parents(population elements) based on fitness
2.	Make a new element( By crossover and mutation)
d.	Evaluate again to get optimal solution else regenerate from step c.	
Outcome will depend on the population selected. Process used to create the next generation and the process of finding the fittest survivor.
5.	Example problem with the solution
As a simple example let’s assume that we need to find the occurrence of word “diet” in any possible text of any number of words of length 4 (May be in billion) So our job is to match the occurrence of diet in given generic text. 
To apply generic programming to this problem we need to first take some elements of population with property of heredity and sufficient variation. Let’s assume 4 elements of 4 character each {piet, poet, kite, dang}.  
The words are selected from possible population with sufficient heredity effect (i.e. having some characters in common) and some variation between words.

After the random population is selected we evaluate each selection on basis some calculation for finding the fittest survivors and then these survivors are combined in one or other way to generate the new population and so on till we get sufficiently optimal solution. 
6.	Applications
There are wide varieties of applications for genetic programming such as 
a.	Machine learning model selection based on various hyper parameters.
b.	Finalizing a design of any product/tool
c.	Solving symbolic regression
d.	Image matching and encoding
e.	Solving various optimization problems like traveling salesman problem, Stochastic searching problems
f.	To generate filters for removing noise from data. 
g.	Classification problems can be solved using genetic programming.
h.	Vehicular network routing implementation
i.	Applications in implementing fuzzy systems.
7.	Landmark research papers in the topic
A. “One-dimensional multi-material cutting based on hybrid approximation-genetic algorithm”Society of Instrument and Control Engineers of Japan (SICE), 2017 56th Annual Conference of the,IEEE

B. “An enhanced genetic algorithm with a new crossover operator for the traveling tournament problem” ,Meriem Khelifa; Dalila Boughaci; Esma Aïmeur  2017 4th International Conference on Control, Decision and Information Technologies (CoDIT),IEEE Conference

8.	Resources links to video lectures:
https://www.youtube.com/watch?v=9zfeTw-uFCw https://www.youtube.com/watch?v=XP8R0yzAbdo 
References:
Genetic Programming FAQ, 2002. http://www.cs.ucl.ac.uk/research/genprog/gp2faq/gp2faq.html
Akbarzadeh, M.R., Kumbla, K., Tunstel, E., Jarnshidi, M., “Soft Comuting for Autonomous Robotic Systems”, Computers and Electrivcal Engineering, 2002: 26, pp. 5-32.

Howley, B., “Genetic Programming of Near-Minimum-Time Spacecraft Attitude Maneuvers”, Proceedings of Genetic Programming 1996, Koza, J.R. et al. (Eds), MIT Press, 1996, pp. 98-109.

Koza, J., “Genetic Programming as a Means for Programming Computers by Natural Selection“, 1994.
Poli, R., “Genetic Programming for Image Analysis”, Proceedings of Genetic Programming 1996, Koza, J.R. et al. (Eds), MIT Press, 1996, pp. 363-368.

Poli, R., “Parallel Distributed Genetic Programming”, Technical report, The University of Birmingham, School of Computer Science, 1996.

Pujol, J.C.F., Poli, R., “Efficient Evolution of Asymetric Recurrent Neural Networks Using a Two-dimensional Representation”, 1997.
Thompson, A., “Artificial Evolution in the Physical World”, Evolutionary Robotics: From Intelligent Robots to Artificial Life, Gomi, T. (Ed.), AAI Books, 1997, pp. 101-125.

Zhang, B.T., Mühlenbein, H.,  “Genetic Programming of Minimal Neural Nets Using Occam’s Razor”, Proc. Of 5th Int. Conf. On Genetic Algorithms, 1993, pp. 342-349.




