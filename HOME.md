# UoM COMP90054 Contest Project
This Wiki is an introduction to the Pacman contest project conducted by the team ONE PUNCH. There are two strategies and two main computational approaches in our solutions:

- [ApproximateQ method](https://en.wikipedia.org/wiki/Q-learning)

To introduce the *ApproximateQ* method, it is necessary to understand the mechanism of the Q learning formula as *ApproximateQ* is the derived version.The main actions of the pacman agent are computed by the Q-learning values, and the best action is chosen by referencing the highest values. And the detailed original formula is given below for the purpose of comparison with *approximateQ*:
<div align=center><img width="380" height="70" src="https://qualityandinnovation.files.wordpress.com/2017/12/qlearning-eqn-feuerriegel.jpg?w=829&h=142"/></div>

Now, it is the time to talk about the reason why we are using in this project. The advantage of adapting this particular method is due to the following points:
1. It effectively avoid exponential increase in the number of state space and no need to have a **Q-table** to store the values for each state and action. 
2. It takes less time to backpropagation and will not be time-out when put it in the test.
3. It inherits the characteristics of Q-learning.
<div align=center><img width="380" height="70" src="/uploads/0b0d5d7ccb87d9762722240462f27749/Screen_Shot_2018-10-13_at_17.06.46_PM.png"/></div>
![Screen_Shot_2018-10-13_at_17.06.46_PM](/uploads/0b0d5d7ccb87d9762722240462f27749/Screen_Shot_2018-10-13_at_17.06.46_PM.png)


- [A Star method]

- [Offense](Offense)

- [Defense](Defense)



# Youtube presentation


![One Punch's Video](https://www.youtube.com/embed/enMumwvLAug)



## Team Members

One Punch is the team who conducts this project. There are three members in this team:

- Jinnan Li - jinnan.li@student.unimelb.edu.au - 975506

- Shiqi Wang - shiqiw4@student.unimelb.edu.au - 878547

- Yizhou Wang - yizhouw1@student.unimelb.edu.au - 669026

