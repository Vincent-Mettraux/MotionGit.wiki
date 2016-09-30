# Introduction

Motion Git is a student project, proposed by the Immersive Interaction Group (IIG) at the EPFL.

Creating a 3D character animation is an iterative process. Tracking modification, merging 3D animations together or looking at differences between two 3D animations is a tedious task.

Although the result of a animation is a text file, current vcs cannot be used as is for this sort of problem. The reason being that what constitutes a merge and merge-conflicts (for example) are not the same as in a regular text file. 

# Goal

The goal of this project is the creation of a tool to alleviate these problems by allowing animators to use a git-like application for version control. 

This means that the main challenge of this project will be identifying the merge problems of an animation, and solve these for the git-like application.

Therefore the project will be defined as:
* Study and analyse Git to decide which core features should be replicated into the 3D character animation field
* Create use-cases suitable for using Git-like system for artists. Indeed, Git is a powerful tool dedicated to programmers. It is thus not reasonable to ask artists to learn it and use it
*  Implement the features identified in 1) with the use-cases defined in 2)
*  Make experiments in a real production environment to validate the created tools

#Tools

Rather than recreate a git like framework from scratch, we will be using libgit2 as the backbone of the application.
Libgit2 is a portable, pure C implementation of the Git core methods provided as a re-entrant linkable library with a solid API. 

Since we will be working on animation files, our application, to be effective, must understand the context of how animation is done to sort out conflicts and other problems. (TODO add stuff for Eigen)
...

The application will also feature a GUI for ease of use, for this we will be using the Qt library, notably Qt Widgets.

#Application

Git is a very powerful tool, and the libgit2 library allows full use of the full git power. However due to time constraints, we will only focus on the more popular uses of git. Namely we wish for animators to be able to:
* initialize and clone repositories
* generate branches
* add, diff, stash and commit files
* pull and push files to git repositories
* merge and handle merge conflicts
* if time allows, git rebase is also of interest


The resulting application being destined to animators, an easy to use, yet complete, GUI will also be developed. This GUI will allow the user to visualize the animations being treated as well as help with merge conflicts, most importantly when they must be solved by hand.





