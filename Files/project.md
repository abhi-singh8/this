# Example 1: Bar Graph
Title:
Bar Graph showing number of students in different courses

Data Used:

             -Courses: BA, BCom, BSc, BMM

             -Students: 42, 50, 38, 33

R Code:

        courses <- c("BA", "BCom", "BSc", "BMM")

        students <- c(42, 50, 38, 33)

        barplot(students,

        names.arg = courses,

        col = "skyblue",

        main = "Students in Different Courses")
# Graph:
![graph1](images/ex1.png)


# Example 2: Multiple Bar Diagram

Title:
Multiple Bar Diagram showing boys and girls in different courses

Data Used:
           
        Courses: BA, BCom, BSc, BMM

        Boys: 22, 24, 18, 20

        Girls: 20, 26, 20, 13

R Code:

       boys <- c(22, 24, 18, 20)

       girls <- c(20, 26, 20, 13)

       data <- rbind(boys, girls)

       barplot(data,

       beside = TRUE,

       names.arg = c("BA","BCom","BSc","BMM"),

       col = c("blue","pink"),

       legend = c("Boys","Girls"))
# Graph:
![graph2](images/ex2.png)


# Example 3: Pie Chart

Title:
Pie Chart showing social media usage

Data Used:

        Instagram: 35

        YouTube: 30

        Facebook: 20

        Others: 15



R Code:

       apps <- c("Instagram","YouTube","Facebook","Others")

       usage <- c(35,30,20,15)

       pie(usage,

       labels = apps,

       col = c("red","yellow","blue","green"))
# Graph:
![graph3](images/ex3.png)



# Example 4: Histogram

Title:
Histogram showing distribution of marks

Data Used:
          
          Marks: 45, 50, 55, 60, 65, 70, 75, 80, 85, 90

R Code:

       marks <- c(45,50,55,60,65,70,75,80,85,90)

       hist(marks,

       col = "lightgreen",

       main = "Marks Distribution")
# Graph:
![graph4](images/ex4.png)





# Example 5: Frequency Polygon

Title:
Frequency Polygon of marks

Data Used:

          Same marks data as above

R Code:

       marks <- c(45,50,55,60,65,70,75,80,85,90)

       h <- hist(marks, plot=FALSE)

       plot(h$mids, h$counts,

       type="o",

       col="blue")
# Graph:
![graph5](images/ex5.png)




# Example 6: Ogive Curve

Title:
Ogive Curve for marks

Data Used:

          Same marks data

R Code:

        marks <- c(45,50,55,60,65,70,75,80,85,90)

        h <- hist(marks, plot=FALSE)

        cf <- cumsum(h$counts)

        plot(h$breaks[-1], cf,

        type="o",

        col="red")
# Graph:
![graph6](images/ex6.png)



# Example 7: Chi-Square Test

Title:
Chi-Square Test

Data Used:

         30 20
         25 25

R Code:

        data <- matrix(c(30,20,25,25), nrow=2)

        chisq.test(data)
# Graph:
![graph7](images/ex7.png)



# Example 8: One Sample T-Test

Title:
One Sample T-Test

Data Used:

          Marks: 60, 65, 70, 75, 80

R Code:

       marks <- c(60,65,70,75,80)

       t.test(marks, mu=70)
# Graph:
![graph8](images/ex8.png)




# Example 9: Two Sample T-Test

Title:
Two Sample T-Test

Data Used:

         Group 1: 60, 65, 70, 75, 80
         Group 2: 55, 60, 65, 70, 75

R Code:

      g1 <- c(60,65,70,75,80)
      g2 <- c(55,60,65,70,75)

      t.test(g1, g2)
# Graph:
![graph9](images/ex9.png)