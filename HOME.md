# UoM COMP90054 Contest Project
This Wiki is an introduction to the Pacman contest project conducted by the team ONE PUNCH. There are two strategies and two main computational approaches in our solutions:

## Algorithm
- [ApproximateQ method](https://en.wikipedia.org/wiki/Q-learning)

To introduce the *ApproximateQ* method, it is necessary to understand the mechanism of the Q learning formula as *ApproximateQ* is the derived version.The main actions of the pacman agent are computed by the Q-learning values, and the best action is chosen by referencing the highest values. And the detailed original formula is given below for the purpose of comparison with *approximateQ*:
<div align=center><img width="320" height="50" src="/uploads/6026d45464dc7ca84d91c80392ab85fd/Screen_Shot_2018-10-13_at_17.13.21_PM.png"/></div>
Now, it is the time to talk about the reason why we are using in this project. The advantage of adapting this particular method is due to the following points:
1. It effectively avoid exponential increase in the number of state space and no need to have a **Q-table** to store the values for each state and action. 
2. It takes less time to backpropagation and will not be time-out when put it in the test.
3. It inherits the characteristics of Q-learning.
The formula is appended below:
<div align=center><img width="400" height="45" src="/uploads/0b0d5d7ccb87d9762722240462f27749/Screen_Shot_2018-10-13_at_17.06.46_PM.png"/></div>
The Q is replaced by the weight vector *w* and feature vector *f*, for example, in our project, `chaseEnemyValue`, `capsuleValue`, `successorScore` and so on are the features we decide to choose after several trials. The weight will be updated for each state and the best action will be selected for the pacman agent. 

- [A\* method](https://en.wikipedia.org/wiki/A*_search_algorithm)

The A\* search algorithm is used for the agent to run back to home when there is a potential enemy nearby. The heuristic function of A\* takes the negative minimum distance between our agent and enemies. And we set the trigger distance as -- maze distance. In normal cases, it can run away from the dangerous state. The goal is to return to my own territory when sensing an enemy.

## Challenge
ApproximateQ is only implemented in the first place, it easily causes the pacman agent to stuck in the corner when the enemy is approaching as pacman senses the situation and it is not willing to get out of the corner. The intuition is simple as if pacman gets out of the corner, the distance between it and enemy is getting much closer than in the corner's. Therefore, to avoid the similar the dilemma, A\* is used to enhance its ability to run away from the enemy. By setting a reasonable trigger distance, pacman agent is able to use the path back to home directly rather than the difficult choices made for pacman by the ApproximateQ method.
The situation is illustrated in the top left portion of the picture and the relevant video link is attached as well:
<div align=center><img width="800" height="450" src="/uploads/e9de6d6430383ad48fd82e6bece261ad/Screen_Shot_2018-10-13_at_17.54.40_PM.png"/></div>
[ApproximateQ method without A\*](https://youtu.be/Ue83QkbRlZk)

## Improvement
As we have already mentioned that dilemma is solvable with the help of A\* heuristic search algorithm. The ApproximateQ is no longer playing a dominant role to control the pacman to run back, the `runaway` action is trigger by the distance of the enemy, once pacman senses the clue of enemies, A\* steps in and would find out an optimal path for our agents. 

Furthermore, we implement `inCorner`features to discourage pacman to go to the corner. It will be prefer to go other places other than corners to eat beans.

The video link below indicates the action made by the combination of ApproximateQ and A\*.
[ApproximateQ method with A\*](https://youtu.be/7Rkp4j6deHs)

## Experiment
| Ranking | Score | Win | Lost | Use Heuristic | Basic | Medium | Top |
| :-----: | :---: | :--:| :--: | :-----------: |   :-: |  :-:   | :-: |
|   78    |  160  |  51 |  63  |      No       |   Yes |  No    |  No |
|   97    |  158  |  46 |  75  |      No       |   Yes |  No    |  No |
|   96    |  254  |  70 |  49  |      Yes      |   Yes |  Yes   |  No |

The statistics above demonstrates the result get enhanced as long as the heuristic A\* is applied additionally.The score increases along with the win times. The improved performance is proofed, which means by applying A\* method, the runaway action is planned optimally and will not be interrupted and hesitated any more. Therefore, in normal cases, it can bring the beans back to its home safely. It is also shown when it competes with baseline team, when our agents get chased by the enemies, it will return to our territory immediately. In terms of corner's situation, our pacman agent is becoming more conscious in order not to be caught in the corner. 

## Presentation
[One Punch's Presentation](/uploads/548258fa8fb4600c2689555e6f941498/Presentation1.pptx)

# Youtube presentation
[One Punch's Video](https://youtu.be/qHHyN6LZ4iI)

## Team Members

One Punch is the team who conducts this project. There are three members in this team:

- Jinnan Li - jinnan.li@student.unimelb.edu.au - 975506

- Shiqi Wang - shiqiw4@student.unimelb.edu.au - 878547

- Yizhou Wang - yizhouw1@student.unimelb.edu.au - 669026