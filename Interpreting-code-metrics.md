# Code Metrics

Springlint compares your classes to a benchmark of thousands of classes from 120 Spring MVC systems. 
The tool produces a treemap. Red dark squares mean your class is within the 10% worst classes (classes with highest values) in the benchmark. Light red squares (10-20%), yellow (20-30%), green (30%-100%) are the other categories. Also, the size of the square is proportional to the metric value: the bigger the square the higher the metric value. In practice, you should be worried about red classes.

Different from other tools, SpringLint uses different thresholds for each architectural role, e.g., if a class is a Controller, it uses [26,29,34] as thresholds for coupling, while it uses [16,20,25] for coupling in Entities. 

We use the following metrics from the CK suite:

- **Weighted Methods Per Class (WMC)**. In a simple way,
it is the sum of each method's complexity in a class. It is usually represented
by the Number of McCabe, which is the number of different possible paths of execution in a method. 

- **Number of Methods (NOM)**. The number of methods in a class
is also another common metric to explain the complexity of a class. Some tools
even use NOM instead of McCabe's Number to represent WMC. 

- **Coupling Between Object Classes (CBO)**. The number of 
classes a class depends upon. It counts classes used from both external
libraries as well as classes from the project.

- **Response for a Class (RFC)**. It is the count of 
all method invocations that happen in a class. 

- **Lack of Cohesion of Methods (LCOM)**. As the name suggests,
it measures the lack of cohesion in a class. The idea behind the metric is to count
the number of intersections between methods and attributes. The higher
the number, the less cohesive is the class.