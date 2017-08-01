****Welcome to Shanmuga's Wiki Page****

 **Algorithms & Data Structures - [Particle swarm optimization](https://en.wikipedia.org/wiki/Particle_swarm_optimization)**
***
**Objective:** To devise a supervised Learning Model that would aid in Pattern Classifications and Hyper Text Documents Classification generally used as [Support Vector Machines](https://en.wikipedia.org/wiki/Support_vector_machine#Applications)

**Steps involved in PSO:**
1. Initialize the swarm:
We create a swarm of particles each representing a ArrayList of Characters in our case, along with velocity and fitness value.
2. Initiate PSO:
We start our algorithm with every object located at different positions at start time. As the time progresses, we update the position of particle by updating the velocity of each particle.
		Velocity of each particle is updated by identifying the global best location, current location of the particle. 
3. Terminate PSO:
Once a particle reaches the desired position as marked in the beginning the PSO algorithm is terminated. In our case, we utilize the pattern target as the desired output.

**Working:**
* We initialize the particle with an ArrayList of characters. We compare the characters to our desired output and make the minimum updates to the characters so that we get the desired output.
* We use Liechtenstein Distance as a function to compute the distance between two strings (desired and actual) to figure out the perfect solution.

**PSO Parameters:**
1.	Target – Desired ArrayList of characters in the same order.
2.	Char Set- Input ArrayList consisting of Alphabets in English
3.	Epochs- Iterations that help determine the value at which a particle of PSO arrived at solution.
4.	Swarm Size- Maximum Number of Particles involved in the process
5.	Velocity Minimum – Minimum Velocity at which a particle travels in our space towards the output
6.	Velocity Maximum- Maximum Velocity at which the particle can travel towards the target
7.	Minimum Length – Least number of characters from Char set considered for a particle operation
8.	Maximum Length – Maximum number of characters from Char set that can be used by particle during the process.

**JFree chart:**
	I plot the JFree chart of Epoch (The number of iterations ) vs PBest value( local best of particle at that time) to derive the results.

**PSO Flow Chart:**

![PSO_Flowchart](https://user-images.githubusercontent.com/22867853/28842857-4268ddae-76cd-11e7-9f2f-0f58a48d2f88.png)


**PSO Chart:**
![**PSO Chart**](https://user-images.githubusercontent.com/22867853/28842026-176a9384-76ca-11e7-885c-222e5afa786d.png)


**PSO Sample Output:**
![**PSO Sample Output**](https://user-images.githubusercontent.com/22867853/28842042-285e31f0-76ca-11e7-9e52-9a84dfd3ceec.png)
