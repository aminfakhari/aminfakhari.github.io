---
title: "Dexterous Manipulation and Grasping"
permalink: /research/ManipulationGrasping
author_profile: true
---

[← Back to Research Areas](/research/)

{% include research-image-table.html %}


## Admittance Control for Path-Constrained Physical Human-Robot Interaction
There are many tasks (e.g., in manufacturing and surgery) that require precise interaction control for the end-effector of a robot arm along a prescribed path in SE(3). Existing Cartesian-space admittance and impedance control approaches decouple the translational and rotational motions, therefore, fail to capture the intrinsic coupling between position and orientation in these tasks. This ongoing research presents an admittance control framework utilizing screw theory to achieve desired mass-damper behaviour about/along any screw axis during human-robot interaction. By representing any path in SE(3) as a single or a sequence of screw motions, the framework ensures impedance along the path without separating translational and rotational components.

**Collaborators: <a href="https://www.linkedin.com/in/maede-boroji-558ba51a5/" target="_blank" rel="noopener noreferrer">Maede Boroji</a>, <a href="https://www.linkedin.com/in/vahid-danesh/" target="_blank" rel="noopener noreferrer">Vahid Danesh</a>, <a href="https://me.stonybrook.edu/people/faculty/Chakraborty_Nilanjan.php" target="_blank" rel="noopener noreferrer">Dr. Nilanjan Chakraborty</a>**

Preliminary Results:
<img class="research-image-single" src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Admittance_pHRI.gif">

<hr>

## Motion Planning for Object Manipulation by Edge-Rolling
A common way to manipulate heavy objects is to maintain at least one point of the object in contact with the environment during the manipulation. When the object has a cylindrical shape or, in general, a curved edge, not only sliding and pivoting motions but also rolling the object along the edge can effectively satisfy this condition. Edge-rolling offers several advantages in terms of efficiency and maneuverability. This paper aims to develop a novel approach for approximating the prehensile edge-rolling motion on any path by a sequence of constant screw displacements, leveraging the principles of screw theory. Based on this approach, we proposed an algorithmic method for task-space-based path generation of object manipulation between two given configurations using a sequence of rolling and pivoting motions. The method is based on an optimization algorithm that takes into account the joint limitations of the robot. To validate our approach, we conducted experiments to manipulate a cylinder along linear and curved paths using the Franka Emika Panda manipulator.

**Collaborators: <a href="https://www.linkedin.com/in/maede-boroji-558ba51a5/" target="_blank" rel="noopener noreferrer">Maede Boroji</a>, <a href="https://www.linkedin.com/in/vahid-danesh/" target="_blank" rel="noopener noreferrer">Vahid Danesh</a>**

<table class="research-image-table" cellspacing="0" cellpadding="0">
  <tr>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/EdgeRolling.png" alt="Diagram of a Franka Emika Panda arm rolling and pivoting a cylindrical object along a path using screw displacements"></td>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/EdgeRolling_BackAndForthPath.gif" alt="Franka Emika Panda robot rolling a cylinder back and forth along a linear path"></td>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/EdgeRolling_FullCirclePath.gif" alt="Franka Emika Panda robot rolling a cylinder along a full circular path"></td>
	<!---
	<td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/EdgeRolling_HalfCirclePath.gif" width=auto height=auto alt=""></td>
	--->
  </tr>
</table>

**Publication:**
- M. Boroji, V. Danesh, I. Kao, A. Fakhari, "<a href="https://ieeexplore.ieee.org/document/10802581" target="_blank" rel="noopener noreferrer">Motion Planning for Object Manipulation by Edge-Rolling</a>," *2024 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2024.

<hr>

## Motion and Force Planning for Manipulating Objects by Pivoting
Manipulation of objects by exploiting their contact with the environment can enhance both the dexterity and payload capability of robotic manipulators. A common way to manipulate heavy objects beyond the payload capability of a robot is to use a sequence of pivoting motions, wherein, an object is moved while some contact points between the object and a support surface are kept fixed. In this research, we developed an algorithmic approach for automated plan generation for object manipulation with a sequence of pivoting motions. A plan for manipulating a heavy object consists of a sequence of joint angles of the manipulator, the corresponding object poses, as well as the joint torques required to move the object. The constraint of maintaining object contact with the ground during manipulation results in nonlinear constraints in the configuration space of the robot, which is challenging for motion planning algorithms. Exploiting the fact that pivoting motion corresponds to movements in a subgroup of the group of rigid body motions, SE(3), we presented a novel task-space based planning approach for computing a motion plan for both the manipulator and the object while satisfying contact constraints.

**Collaborators: <a href="https://me.stonybrook.edu/people/faculty/Chakraborty_Nilanjan.php" target="_blank" rel="noopener noreferrer">Dr. Nilanjan Chakraborty</a>, <a href="https://www.linkedin.com/in/adityapatankar/" target="_blank" rel="noopener noreferrer">Aditya Patankar</a>**

<table class="research-image-table" cellspacing="0" cellpadding="0">
  <tr>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Manipulation_Pivoting.gif" alt="Robot pivoting a heavy object on the ground while keeping some contact points fixed"></td>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Cuboid.gif" alt="Simulated pivoting motion plan for manipulating a cuboid object"></td>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Cylinder.gif" alt="Simulated pivoting motion plan for manipulating a cylindrical object"></td>
  </tr>
</table>

<table class="research-image-table" cellspacing="0" cellpadding="0">
  <tr>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Panda_Cuboid.gif" alt="Franka Emika Panda robot executing a pivoting motion plan on a cuboid object"></td>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Panda_Cylinder.gif" alt="Simulated Franka Emika Panda robot executing a pivoting motion plan on a cylindrical object"></td>
    <td><img src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Animation_G1.gif" alt="Animation of a generated pivoting motion plan for object manipulation"></td>
  </tr>
</table>

**Publications:**
- A. Fakhari, A. Patankar and N. Chakraborty, "<a href="https://ieeexplore.ieee.org/document/9636103" target="_blank" rel="noopener noreferrer">Motion and Force Planning for Manipulating Heavy Objects by Pivoting</a>," *2021 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2021, pp. 9393-9400, doi: 10.1109/IROS51168.2021.9636103.
- A. Patankar, A. Fakhari and N. Chakraborty, "<a href="https://ieeexplore.ieee.org/document/9341316" target="_blank" rel="noopener noreferrer">Hand-Object Contact Force Synthesis for Manipulating Objects by Exploiting Environment</a>," *2020 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2020, pp. 9182-9189, doi: 10.1109/IROS45743.2020.9341316.

<hr>


## Computing a Task-Dependent Grasp Metric Using Second-Order Cone Programs
Evaluating a grasp generated by a set of hand-object contact locations is a key component of many grasp planning algorithms. In this research, we presented a novel second-order cone program (SOCP) based optimization formulation for evaluating a grasps’ ability to apply wrenches to generate a linear motion along a given direction and/or an angular motion about the given direction. Our quality measure can be computed efficiently since the SOCP is a convex optimization problem, which can be solved optimally with interior point methods. A key feature of our approach is that we can consider the effect of contact wrenches from any contact of the object with the environment. This is different from the extant literature where only the effect of finger-object contacts is considered. Exploiting the environmental contact is useful in many manipulation scenarios either to enhance the dexterity of simple hands or improve the payload capability of the manipulator. In contrast to most existing approaches, our approach also takes into account the practical constraint that the maximum contact force that can be applied at a finger-object contact can be different for each contact. We can also include the effect of external forces like gravity, as well as the joint torque constraints of the fingers/manipulators. Furthermore, for a given motion path as a constant screw motion or a sequence of constant screw motions, we can discretize the path and compute a global grasp metric to accomplish the whole task with a chosen set of finger-object contact locations.

**Collaborators: <a href="https://me.stonybrook.edu/people/faculty/Chakraborty_Nilanjan.php" target="_blank" rel="noopener noreferrer">Dr. Nilanjan Chakraborty</a>, <a href="https://www.linkedin.com/in/adityapatankar/" target="_blank" rel="noopener noreferrer">Aditya Patankar</a>**

<img class="research-image-single" src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/Examples.png" alt="Everyday manipulation tasks — sliding a drawer, turning a doorknob, tipping a box, opening a door, driving a screw, and uncorking a bottle — modeled as motion along a screw axis S">

**Publication:**
- A. Fakhari, A. Patankar, J. Xie and N. Chakraborty, "<a href="https://ieeexplore.ieee.org/document/9636197" target="_blank" rel="noopener noreferrer">Computing a Task-Dependent Grasp Metric Using Second-Order Cone Programs</a>," *2021 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2021, pp. 4009-4016, doi: 10.1109/IROS51168.2021.9636197.

<hr>


## Development of Realistic Pressure Distribution and FLS for Soft-Finger Contact Interface of Robotic Hands
Various models have been presented for pressure distribution in the contact interface of a soft finger and object in the literature. These models have been proposed without considering the effect of the tangential forces which are usually exerted in the contact interface of a soft finger and object during grasping and manipulation. Having an accurate pressure distribution model across the contact interface is important for designing tactile sensors and improving the modeling of the friction limit surface (FLS). In this project, a new and more accurate model was proposed to describe the asymmetry of the pressure distribution in the contact interface of a hemispherical soft finger under both normal and tangential forces. According to the proposed pressure distribution model in this study, an improved and more accurate FLS was presented. This new model can provide a more accurate tool for the analysis of grasping and manipulation involving soft contact interface.

**Collaborators: <a href="https://me.stonybrook.edu/people/faculty/Kao_Imin.php" target="_blank" rel="noopener noreferrer">Dr. Imin Kao</a>, <a href="https://keshmiri.iut.ac.ir/" target="_blank" rel="noopener noreferrer">Dr. Mehdi Keshmiri</a>**

<img class="research-image-single" src="https://raw.githubusercontent.com/aminfakhari/aminfakhari.github.io/master/_pages/research/ManipulationGrasping/PressureDistributionSVG.svg" alt="Illustration of the asymmetric pressure distribution model at a soft-finger contact interface under normal and tangential loading">

**Publication:**
- A. Fakhari, M. Keshmiri, and I. Kao, "<a href="https://link.springer.com/article/10.1007/s10846-015-0267-2" target="_blank" rel="noopener noreferrer">Development of Realistic Pressure Distribution and Friction Limit Surface for Soft-Finger Contact Interface of Robotic Hands</a>," *Journal of Intelligent and Robotic Systems*, vol. 82, iss. 1, pp. 39-50, 2016.


<hr>

## Dynamic Modeling and Control of Planar Slippage in Object Grasping and Manipulation Using Robotic Soft Fingers
Slippage occurrence has an important role in stable and robust object grasping and manipulation. However, in the majority of prior research on soft finger manipulation, the presence of the slippage between fingers and objects has been ignored. In this research, a general method for dynamic modeling of planar slippage was presented. In this method, different states of planar contact were replaced with a second-order differential equation. This kind of formulation of the system dynamics facilitates the design of model-based controllers to cancel the undesired slippage that occurs between the soft tip and object during the manipulation.

**Collaborators: <a href="https://me.stonybrook.edu/people/faculty/Kao_Imin.php" target="_blank" rel="noopener noreferrer">Dr. Imin Kao</a>, <a href="https://keshmiri.iut.ac.ir/" target="_blank" rel="noopener noreferrer">Dr. Mehdi Keshmiri</a>**

**Publications:**
- A. Fakhari, I. Kao, and M. Keshmiri, "<a href="https://robomechjournal.springeropen.com/articles/10.1186/s40648-019-0143-0" target="_blank" rel="noopener noreferrer">Modeling and Control of Planar Slippage in Object Manipulation Using Robotic Soft Fingers</a>," *ROBOMECH Journal*, vol. 6, iss. 15, 2019.
- A. Fakhari, M. Keshmiri, I. Kao, and S. Hadian Jazi, "<a href="https://www.tandfonline.com/doi/abs/10.1080/01691864.2015.1105149" target="_blank" rel="noopener noreferrer">Slippage Control in Soft Finger Grasping and Manipulation</a>," *Advanced Robotics*, vol. 30, iss. 2, pp. 97-108, 2016.
- A. Fakhari, M. Keshmiri, "<a href="https://mme.modares.ac.ir/article-15-5180-en.html" target="_blank" rel="noopener noreferrer">Slippage Dynamic Modeling in Object Grasping and Manipulation with Soft Fingers</a>," *Modares Mechanical Engineering*, vol. 15, no. 8, pp. 332-340, 2015.
- A. Fakhari, M. Keshmiri, M. Keshmiri, "<a href="https://asmedigitalcollection.asme.org/IMECE/proceedings-abstract/IMECE2014/46476/V04AT04A056/262923" target="_blank" rel="noopener noreferrer">Dynamic Modeling and Slippage Analysis in Object Manipulation by Soft Fingers</a>," *ASME International Mechanical Engineering Congress & Exposition (IMECE)*, Montreal, Quebec, Canada, Nov. 2014.

<hr>
