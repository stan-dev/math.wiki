We want to answer the following questions:

* What is the dependency used for?

    Enable thread based parallelism with load-balancing. The TBB provides a very rich feature set for this and is wildly used in scientific projects.

   **Can you be more specific about the features needed from TBB? More specifically, what do we not get out of C++ threads?**

* Why do we need or want this dependency?

    Avoid having to reinvent the wheel for high-performance thread-based parallelism.

    **The first answer didn't mention anything about high-performance. So, what do you mean here? What features are we leveraging?**

* Is the license compatible with BSD? Does it allow us to distribute its source and binaries?

    Apache 2.0 open-source license. That is OK to my knowledge.

* How mature is the dependency? Very mature...it's around for >10y
  * Are there alternatives? 
    
    Maybe this: http://stellar-group.org/libraries/hpx/ but I never got it to build

  * How often will we need to update the dependency? (How often has it changed over the last year?)
    
    3x Updates last year, but no need to update with every release.

* How does this affect Math maintainers? 

  * Will we need to change any of the source before we include it into the Math library?

    We need to take care of thread initialization / management / think about how to put those pieces together.

    **Is this different than how we currently use threading?**

  * Is this dependency header-only? Static library? Shared library?
    
    Headers + Shared library.

  * Do we need to change the build to get this to work?

    Yes. Will be handled like the MPI shared libraries with rpath coding.

* How does this affect:
  * Math developers? 
    
    For those working with threading stuff they need to pick up the framework. Everything else stays the same. The library will be a requirement to work with. Ideally it is not optional, but a must have.

    **Can you put up a simple example of how threading is different under C++ threads and TBB? Once we decide to go TBB, does that mean we can not use C++ threads directly (are they mutually exclusive)?**

  * Math users? 
     
    Not affected, I think.

  * Stan? 

    Not at all.

  * Stan interface users? 
    
    Nope.

  * Stan interface maintainers? 

    Integrate the library just like CVODES. Actually, RStan would just use RcppParallel, so it is more like BH and RcppEigen except that there is a shared library that has to be linked to.

    **Please update with current information**

* Can we still support all the same compilers we support now?
    * Test on Windows gcc 4.9.3 RcppParallel can build the TBB on Windows using RTools.
    * Test current default Mac XCode clang, Works, yes.
    * Test on current default Linux compiler; Works, yes.

* How much time does this add to compiling the first model with:

   35s compile time without build paralellization; 11s with 4 cores

    * RStan? Not applicable (Windows & Mac use binaries)
    * CmdStan? Same story. 
    * What about subsequent compile times? It adds an additional shared linking step. Don't know how much (not a lot is my guess). **can you update this with more than a guess?**

* Where do we want to use this? Does any other source code need to change? 

    The math library needs changes and the interfaces need build system changes.

* How difficult would it be to write our own version of just the functionality we require?

    Impossible! That's way too much clever code there. We can allow for nested parallelism and even have the chance to parallelize NUTS itself using the dynamic graph building scheme from the TBB. Lot's of very useful building blocks for parallelism are just there.

  **Could you rewrite this answer? It's not impossible. Could you be clearer about the technical claim? What is the functionality we require? Once that's in place, we can actually have a discussion about whether that functionality is difficult.**

https://www.threadingbuildingblocks.org

https://github.com/01org/tbb
