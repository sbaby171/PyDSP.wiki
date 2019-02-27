# Statement

Let this page be a _think-space_. A place to put ideas and thoughts; and elaborate on them time goes on. 
This space is reserved for the design and architecture of PyDSP in regards to object-oriented programming (OOP) and Python. 

***

Specifically, we want to think in terms of what we are trying to accomplish with PyDSP: Create a simple, light-weight, module to facilitate interacting with fundamental digital signal processing ideas, while also maintaining the hooks need for seasoned engineers to experiment with the more rigorous ideas of digital signal processing. 

Python is useful in that it allows for both an OOP- and procedural- approach to programming. 

Due to the this, we aim to implement PyDSP to the best of our abilities. By making efficient and logical use of the many programming paradigms offered by Python. 

We don't want to over design or over complicate the implementation. At the same, we want to ensure the code is scalable, robust, and properly maps the necessities of DSP into the implementation. 


#  General OOP remark(s)
Plainly stated, objects are met to associate data-types and functions.


***

**_Question_**: If objects are meant to couple data-types and functions, which functions should be left out of the coupling? For example, functions such as the _FFT_ or _plot_ should be associated with the signal object. However, functions like _multiplying_ or _adding_ should not be associated. Those are straight-forward examples, but what about functions that may arise during implementation? Functions we hadn't thought of? What is the criteria for the placement of them? 


# Tmp