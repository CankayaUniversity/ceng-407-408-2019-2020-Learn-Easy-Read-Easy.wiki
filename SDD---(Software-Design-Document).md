# Software Design Document

## Table of Contents


1. [INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#1-introduction)

   1.1 [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#11-Purpose)

   1.2 [Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#12-Scope)

   1.3 [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#13-glossary)

   1.4 [Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#14-overview-of-document)

   1.5 [Motivation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#15-motivation)

2. [ARCHITECTURE DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#2-architecture-design)

   2.1 [Game Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#21-game-design-approach)

      * 2.1.1 [Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#211-class-diagram)

   2.2 [Architecture Design of Game](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#22-Architecture-Design-of-Game)

      * 2.2.1 [Options Menu](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#221-Options-Menu)

      * 2.2.2 [Parental Control Mode](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#222-Parental-Control-Mode)

      * 2.2.3 [Child Learning and Gaming Mode](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#222-Child-Learning-and-Gaming-Mode)

   2.3 [Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#23-activity-diagram)

3. [USE CASE REALIZATIONS](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#3-use-case-realizations)

   3.1 [Brief Description of Figure](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#31-brief-description-of-figure)

   3.1.1 [GUI Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#311-gui-design)

   3.1.2 [Education Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#312-education-design) 

   3.1.3 [Education Game Testing Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#313-education-game-testing-design)

   3.1.4 [Demo User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#314-demo-user-interface-design)

4. [REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Learn-Easy-Read-Easy/wiki/SDD---(Software-Design-Document)#4-references)


***


## 1. INTRODUCTION

###  1.1 Purpose

The purpose of this Software Design Document is providing the details of project titled as “LERE: Basic Education for Children with Autism”.

The target audience is Children with Autism. The game app is aimed at basic education for children. Letters, Numerals and Main colors are intended to teach.

The purpose of the project is to make this basic information permanent for children with autism disability who have learning difficulties and who need basic information. This basic information is divided into 3 main groups. These groups consist of alphabet information, basic number information, and basic color information. It also consists of 2 modes: child and parent. Parental mode has been added to keep parents informed of children's development. Our project aims to give these information by considering the psychological status and learning speed of special children. It is aimed to reach a successful point by carrying out joint studies with professional people who closely observe the special situations of children with autism and conduct academic studies on this subject. This document includes detailed of software functionalities. Moreover, explains how children with autism disability interact and learn with the educational games.


### 1.2 Scope 

This document contains a complete description of the design of the LERE game project: LERE developed for the education of children with autism.

Unity3D is a game engine which is used by many game and simulation developers for it is practical. There are various programming languages that can be used within Unity3D such as C# and JavaScript. It is a powerful cross-platform and it is easy to extract to build of the project for Windows, Mac OS X, Linux, Android, and IOS. In Unity 3D, script codes are compiled to native code and it is most likely to get a fast iteration time. One of Unity's other gaming engines is that it allows developers to write program code at the time of game development. Most of the other game engines have separated graphics and code, while Unity and graphics work together. This working logic gives the developer flexibility and shortens the development time. In addition to all these advantages, games written in Unity 3D can be played easily on low and mid-level computers (lowest 1.6 GHz processor, 500 MB ram). Because of these facts, we have chosen Unity3D as our development environment. 

Autism spectrum disorder is a complex neuro-developmental difference that is innate or occurs in the early years of life. Autism is thought to be caused by some nervous system problems that affect the structure or functioning of the brain. Autism, or autism spectrum disorder (ASD), refers to a broad range of conditions characterized by challenges with social skills, repetitive behaviors, speech and nonverbal communication. We know that there is not one autism but many subtypes, most influenced by a combination of genetic and environmental factors. Because autism is a spectrum disorder, each person with autism has a distinct set of strengths and challenges. The ways in which people with autism learn, think and problem-solve can range from highly skilled to severely challenged. Some people with ASD may require significant support in their daily lives, while others may need less support and, in some cases, live entirely independently. Several factors may influence the development of autism, and it is often accompanied by sensory sensitivities and medical issues such as gastrointestinal (GI) disorders, seizures or sleep disorders, as well as mental health challenges such as anxiety, depression and attention issues. Indicators of autism usually appear by age 2 or 3. Some associated development delays can appear even earlier, and often, it can be diagnosed as early as 18 months. Research shows that early intervention leads to positive outcomes later in life for people with autism.[1]

Formerly known as a 3D studio and 3D studio Max, 3ds Max is a 3D professional modeling, animation and rendering application build for making 3D animations, models, interactive games, visual effects for the entertainment industry. 3Ds Max plays a huge role in designing 2D cross-section shapes of 3D models. It can bring characters to life by using a special characteristic called the inverse kinematics which links different components of a character together. It has an amazing set of tools and commands and supports unique features that make it a user-friendly software. It has various unique built-in Primitive shapes such as teapots, cones, cubes, pyramids that are used as a foundation for model development. Working with this becomes more easy and fun when most of the tools and commands are right in front of the user and it doesn’t confuse them. This program is also used in the simulation of mechanical parts as it supports the NURBS feature that allows smooth modeling by using mathematical formulas. Character modeling is also made simpler as 3ds Max includes simulations for hair, skin, fur, and cloth. These inbuilt tools reduce the time taken for modeling and enhance the detailing. Some of the main advantages of using 3ds Max are; It supports a huge number of tools that are easily available for modeling, It is user-friendly in modeling and complex animation, It supports powerful and multiple tools for animation,  It supports the Material Editor that allows the user to create and edit materials and maps in their scenes. Because of all these features and advantages, we decided to use 3D Max in the modeling branch of our game development phase.

### 1.3 Glossary

|_Terminology_|_Description_|
| ------ | ------ |
| Unity 3D | Unity is a cross-platform game engine developed by Unity Technologies, primarily used to develop video games and simulations for computers, consoles and mobile devices. |
| Autism | Autism is a congenital neurobiological disorder that is accepted to be caused by the different structure or functioning of the brain and nervous system. [1] |
| Singleplayer | A game mode in which only one player plays the game. |
| 3ds Max | 3ds Max is a computer graphics program for creating 3D models, animations, and digital images. [2] |
| Class Diagram | In software engineering, a class diagram in the Unified Modeling Language (UML) is a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.[3] |
| Activity Diagram | Activity diagrams are graphical representations of workflows of stepwise activities and actions with support for choice, iteration and concurrency.[4] |
| GUI | The GUI(Graphical User Interface)  is a form of user interface that allows users to interact with electronic devices through graphical icons and audio indicator such as primary notation, instead of text-based user interfaces, typed command labels or text navigation.[5] |

### 1.4 Overview of Document

There are three main sections to this document. The first part, “Introduction", generally describes the main purpose, scope and glossary of this project. The second part, “Overall Description”, shows the system environment, materials used and usage status diagrams and functional requirements. In the third section, "Requirements Specification” contains a more detailed description of Portability, Performance, Usability, Adaptability, Security Requirements, Extensibility, and Efficiency.

### 1.5 Motivation

We are a group of senior students in computer engineering department who are interested gaming. We aimed to combine the fields of education and gaming in this project. We have chosen the game engine Unity 3D which all of the members of the group are already familiar to develop our project.  Aside from scripting, our project includes visual arts. It is our team members who will provide the necessary environment and 3d models for visual arts. 3ds Max is used for 3d modeling and environment.

## 2. ARCHITECTURE DESIGN
### 2.1 Game Design Approach
For developing the project, we have planned to use Scrum which is an agile software development methodology. In scrum, main work is divided into sprints which should be completed within a certain period of time which could be 30 days on average(In addition, we met each weekends and merged our departments and carried out joint works on our project). Iteration length of every sprint must be equal, because scrum is an agile development methodology. Every Sprint includes tasks which has own story points and risk points. Development team should have a daily meeting every morning which should be maximum 15 minutes(We have made them via skype). Scrum has three main roles which are product owner, scrum master and development team. Product owner is the person who delivers the requirements, scrum master is the person who manages the development team. Development team is the group of developers who work on the project according to schedule. There are some advantages of Scrum. First advantage is that it is easier to cope with changes because of short sprints and constant feedback. Another advantage is problems can be handled swiftly due to morning meetings. By taking into consideration of these facts, Scrum is the most suitable methodology for the project.

### 2.1.1 Class Diagram

![Class Diagram](https://user-images.githubusercontent.com/40864882/71326779-cef3a580-2510-11ea-92d9-754073bbbda3.jpeg)


## 2.2 Architecture Design of Game

When entering the application will face two options. These are the parent panel and the game panel. The parent panel will be able to view the statistics and settings from the repository within the application. The settings will have access to options where the parent can select the number of games to play and turn some in-game features on or off. The game panel includes educational and testing steps for children. Games are divided into 3 categories. The child will be able to see as many games on the screen as the parent allows and play them in order. Each category will contain its own type of games. In the games, there are educational, entertaining and test materials that deal with the subject of its kind. As the games are played, the next game will be passed and will close when the parent reaches the daily game limit. For completed items, a statistic based on the trial period will be issued and saved to be shown to the parent in the repository in the game.

### 2.2.1 Options Menu

_Summary:_ Participant can login to child mode, can enter parent mode. It can raise and lower the music in the game with the help of sound control.

**Basic Sequence:**

   **1.** The child can move to the play section by selecting options.

   **2.** The parent can switch to the control menu by selecting the parent mode from the options menu.

   **3.** The participant can change the volume level in the game by selecting Change volume settings from the options menu.

   **4.** The participant can exit the system by pressing the exit button.

**Exception:** None

**Post Conditions:** None

**Priority:** Low


### 2.2.2 Parental Control Mode

_Summary:_ This game can be used by kids and their parents. No registration is required for parents, but a simple encrypted login is requested from the parents in order to prevent children from accessing it.

**Actor:** Parents

**Precondition:** User must run the program.

**Basic Sequence:**

**1.** The user can log into parent mode with a simple encrypted login. The password is displayed randomly and is used as a verification code.

**2.** The user can view the statistical history by selecting the Parent Mode.

**3.** The user can set or remove restrictions from the game in Parent Mode.

**Exception:** None 

**Post Conditions:** None 

**Priority:** Low

### 2.2.3 Child Learning and Gaming Mode

_Summary:_ This game can be used by children. No registration is required for children. Children see the set of games their parents have set and can play designated games.

**Actor:** Child

**Precondition:** User must run the child game mode program.

**Basic Sequence:**

**1.** When the child enters, he / she is faced with 3 education and the game of that education. These are basic alphabets, colors and numbers.

**2.** When the child starts with the alphabet, other types of selected games come in a loop.

**3.** The child may leave without completing all the games determined daily.

**4.** The child can exit the game by completing all the games determined daily

**Exception:** None

**Post Conditions:** None

**Priority:** Low

### 2.3 Activity Diagram
![Activity Diagram](https://user-images.githubusercontent.com/40590296/69914290-956cd480-1453-11ea-94d8-6d15dae96b34.png)


## 3. USE CASE REALIZATIONS 

**LERE Project**

![Modular Diagram](https://user-images.githubusercontent.com/40864882/69915132-c6053c00-145c-11ea-963f-8e77c1ca5ea4.jpg)


### 3.1 Brief Description of Figure 

#### 3.1.1 GUI Design 

The main menu is the start page. From here the user can select the parent panel or the child panel. If the user selects the child panel, a menu of 3 game categories is displayed. These ; alphabet, colors and numbers. The game starts by selecting the desired game. Selecting the Parental panel displays 2 options. These ; options and statistics. Options include music on / off, volume on / off, and game restrictions. Voice, music and restrictions can be controlled at any time. If the statistics option is selected, the game history is displayed.

#### 3.1.2 Education Design

This is the part where the content is taught. Since more than one sensation is needed for the child to learn, sound and visuality will be utilized at the same time. The content will be associated with other objects, increasing the child's persistence in memory and facilitating learning. In particular, it is necessary to benefit from the concrete elements that it can see every day.
When time passes over an item, the tutorial items will come back to refresh the child's knowledge.

#### 3.1.3 Education Game Testing Design

Some mini-tests will be carried out to reinforce the contents we have taught and to test whether they have been learned. At the end of each game, the results of these tests will be sent to the parental panel as statistics. The tests should be such that they do not give negative feedback and reduce the motivation of the child when the child makes a mistake. When he does it right, he will benefit from visuals and sounds that will increase his motivation and show that he is doing it right. After a certain period of time, the content will be shown again after the training so that the content will not be forgotten and repeated. This will keep the information and statistics up to date.

#### 3.1.4 Demo User Interface Design

* Player mode selection : 

![Parent_or_Child](https://user-images.githubusercontent.com/40864882/71489787-68d09080-2838-11ea-96b0-0dc01e350341.png)

* Game Categories : 

![Parent_or_Child](https://user-images.githubusercontent.com/40864882/71489766-49d1fe80-2838-11ea-9c7f-1d744f5c9277.png)

* A Drawing Education :

![Drawing_A](https://user-images.githubusercontent.com/40864882/71489794-7423bc00-2838-11ea-9599-533ce61fe5f2.png)

* A - Game Education : 

![A_game](https://user-images.githubusercontent.com/40864882/71489777-5a827480-2838-11ea-8b88-fd4cb8e6803c.png)

* C - Drawing Education :

![Drawing_C](https://user-images.githubusercontent.com/40864882/71489798-7e45ba80-2838-11ea-8104-317faf90228f.png)


***


## 4. REFERENCES

[1] [What is autism?](https://otsimo.com/tr/otizm-nedir-otizmin-belirtileri-tedavisi/)

[2] [What is 3ds Max & What is it Used For?](https://conceptartempire.com/what-is-3ds-max/)

[3] [What is Class Diagram?](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-class-diagram/)

[4] [What is Activity Diagram?](https://www.wikizeroo.org/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvQWN0aXZpdHlfZGlhZ3JhbQ)

[5] [What is GUI?](https://www.wikizeroo.org/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvR3JhcGhpY2FsX3VzZXJfaW50ZXJmYWNlX2J1aWxkZXI)

[6] [Autism Spectrum Disorder](https://www.autismspeaks.org/what-autism#:~:targetText=Autism%2C%20or%20autism%20spectrum%20disorder,behaviors%2C%20speech%20and%20nonverbal%20communication.&targetText=We%20know%20that%20there%20is,of%20genetic%20and%20environmental%20factors.)   


