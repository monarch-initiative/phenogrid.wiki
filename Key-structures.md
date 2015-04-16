## Introduction

This document will describe some key structures in the Phenogrid code, hopefully providing guidance and context for anyone who wants to get involved in the coding.

## Key Concepts

Removing specific mentions of Phenotypes and Genotypes is a key goal of ongoing phenogrid refactoring. Eventually, all references to phenotypes and genotypes will be replaced with source and target, respectively:
* source - those items that are input to the comparisons displayed in Phenogrid
* target - those things that we are comparing against. 

## AxisGroup

The Phenogrid has two axes that are rendered with labels, scores, etc., and associated with appropriate content for tooltips and other support.  Since the grid can be flipped to exchange the rows and columns, AxisGroup entries contain methods needed to isolate out the various pieces of functionality needed to manage the grids. 

When data is loaded into Phenogrid, the _createAxisRenderingGroup()_ call creates two objects - the sourceAxis and the targetAxis. These are assigned to the variables _self.state.xAxisRender_ and _self.state.yAxisRender_ for x and y axes, respectively, and can be switched as needed to reorient. 

This particular piece of refactoring is a work in progress.

## cellDataHash 

A <A HREF="./JSHashtable-Functions">hashtable</a> containing data for all of the cells in the phenogrid. 

