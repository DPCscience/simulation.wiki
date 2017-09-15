_Welcome to the simulation wiki!_

Documentation Selection Index module

# selection index

The objective of a selection index is to predict the net genetic merit which is generally calculated through a combination of weights and true breeding values:

[[images/image1.png]]

Where a is a vector of true breeding values    [[images/image2.png]]  and economic weights   [[images/image3.png]]

## the phenotypic selection index -PSI- 

When we use phenotypic data selection response can be expressed as a function of:

[[images/image4.png]]

Where  [[images/image5.png]]  is the vector of phenotypic trait values and  [[images/image6.png]]  is an optimized selection index  :

[[images/image7.png]]

[[images/image8.png]]   where P and G are additive genetic covariances ;and 

### the Smith-Hazel index [[images/image9.png]] :

[[images/image10.png]]

## Correlated response to selection

Further output of the selection index module is to provide an output that summarizes the predicted genetic superiorities of selected parents-expected genetic gain-,or  expected response per generation. 

### In a standard regression
[[images/image11.png]]

### Prediction of y given x

[[images/image12.png]]

[[images/image13.png]]    

Where the slope: 

[[images/image14.png]]      and         [[images/image15.png]]   

Further [[images/image16.png]]  is a value that represents the genetic superiority of the selected parents : difference between the mean genetic value of the selected individuals from the mean of the groups they are selected is defined as:

[[images/image17.png]]

To predict the genetic value of an individual given a estimated index value _I_ , from the regression equation, hence we can derive a similar equation where:

[[images/image18.png]]  and  [[images/image19.png]]        is the slope

Following the formula for _S_ above then:

[[images/image20.png]]

Where the intensity of selection [[images/image21.png]] is:

[[images/image22.png]]      [[images/image23.png]]       [[images/image24.png]]

### We can define _S_ for each trait as

[[images/image25.png]] 

where if the slope 

[[images/image26.png]]                              [[images/image27.png]]       

[[images/image28.png]]

Overall response considering all traits expressed as : 

[[images/image29.png]]

[[images/image30.png]]

Variance of the Index
[[images/image31.png]]

Variance of the breeding objective
[[images/image32.png]]


## Some additional notes 

R selection response B. Walsh and M. Lynch chapter 24

[[images/image33.png]]

[[images/image34.png]]  

Heritability of _I_

[[images/image35.png]] 

phenotypic variance of = [[images/image36.png]]		

 	 	 						
additive genetic variance  = [[images/image37.png]]


Response 

[[images/image38.png]] 
 
= [[images/image39.png]] 

= [[images/image40.png]]


References

Optimizing animal genetic improvement, Wilton and Quinton et al

Theory of index selection Draft Version 4 August 1997,  Dec. 2000, B. Walsh and M. Lynch Chapters 23 and 24