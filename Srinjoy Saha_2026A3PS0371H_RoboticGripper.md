# Robotic Gripper — ARC Inductions 2026

## Submission

Google Drive: https://drive.google.com/drive/folders/1RBuTFfkFEa8oS-Rt0Tclpd5B96IU_b9n?usp=sharing

## Deliverables

The Google Drive folder contains:

* Fusion 360 source file (`.f3d`)
* Screenshot of the completed robotic gripper
* Screen recording demonstrating the mechanism in motion

## Approach

I followed the provided Fusion 360 mechanism tutorial to reproduce the linkage-driven robotic gripper. I first focused on recreating the original geometry accurately before defining the joints and testing the mechanism's range of motion.

I used appropriate joints and motion constraints to allow the gripper links to move together while keeping the required components fixed.

## Challenges

One of the main challenges was getting the mechanism to move correctly without over-constraining the assembly. Some joints initially prevented the mechanism from moving because unnecessary constraints removed the required degrees of freedom.

I also had to adjust the joint definitions and linkage relationships so that the two gripper fingers moved together as intended.

## What I Learned

Through this task, I learned how to:

* Create and organize components in Fusion 360 assemblies
* Define revolute and other assembly joints
* Understand degrees of freedom in mechanisms
* Identify and resolve over-constrained assemblies
* Test the motion of a linkage mechanism
* Build a functional mechanism rather than only modelling its individual parts.


## Status

The completed mechanism has been tested through its range of motion and the demonstration video shows the gripper actuating.
