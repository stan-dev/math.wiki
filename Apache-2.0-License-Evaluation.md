Currently, the Intel Threading Building Blocks (Intel TBB) is evaluated for its inclusion into Stan-math. For this purpose the project asked for advise from NumFOCUS lawyers on potential implications for Stan-math and their down-stream dependencies wrt to licensing questions.

The Stan-math library is licensed under the BSD-3. All developers of the Stan-math library own the copyright to their code and contribute it under the BSD-3. Thus it is easiest if the Intel TBB (Apache 2.0) can be distributed and used with with Stan-math (BSD-3) library.

To this point we have very extensive and helpful legal advise. Yet there have been some open questions which haven't been answered directly yet from NumFOCUS, but this overview document may help to address these potentially.

# Questions and Answers from NumFOCUS

(the original questions went far beyond the main scope of including the Intel TBB with the Apache 2.0 license so that we focus on these first, but also address concerns around downstream licenses secondary)

These are the answers from NumFOCUS in Q&A format (names have been taken out of this):

A few responses to the questions below and what I have observed on the associated issue tracker. As I said, it should be fine to use the Apache dependency and as a practical matter it won't change much.  I'll do this in Q&A format.

1. Q: **What is the main difference between the Apache (v2) license and the BSD license?**  
  A: Both the Apache and BSD licenses are "permissive" licenses - you can do almost anything you want with the code, including use it in proprietary applications. The primary substantive differences are that the Apache license includes both a clause that terminates any patent grants if there is litigation against a competitor, and that it explicitly disclaims any trademark license. These terms are unlikely to cause you any issues.

2.  Q: **If we use an Apache-licensed dependency, does that mean our code has to be Apache-licensed?**.  
   A: No. The Apache license is a permissive license, and you can combine it with other code that has other licenses. That means that you can distribute code that is BSD-licensed that bundles with it Apache-licensed code. You just have to make sure that your documentation and notices that you provide a) note the Apache-licensed dependency, and b) also provide a copy of the Apache license.

3. Q: **Why do we need to provide a copy of the Apache License? Our code is under BSD.**  
   A: Yes, *your* code is under BSD. However, you don't have the rights to change the license on the dependency, and you will still need to comply with the Apache License. Thankfully, that is easy to do. Just provide attribution and a copy of the license with the code.

4. Q: **We may not bundle the code - it is only a dependency.**  
   A: Even better! Then just note the dependency, and that it is Apache licensed, in your docs. That's all you need to do (and even that is probably even more than the actual minimum).

5. Q: **What about the GPL?**   
   A: This is the "wrinkle" I mentioned. If somebody wants to take your code (under BSD), and the Apache dependency, *and* GPLv2-licensed code, and bundle them all together, then that person will not be able to distribute that particular mix of code together. Apache v2 and GPL v2 are incompatible, so you can't bundle those two in the same application due to the conflicting requirements. However, that restriction is for GPLv2 only; the GPLv3 is compatible with Apache.

6. Q: **But we don't want to put anything under the GPL, we just want to stay GPL compatible.**  
   A: You won't have to put anything under the GPL, and you will be GPLv3 compatible. Just not GPLv2. *This is the primary side-effect of including the Apache v2 dependency - and it will only apply to a theoretical user of your code that also wants to use GPLv2-licensed code to create an application. This means that your code will have a slightly smaller theoretical scope of use, but it isn't really your problem.*

7. Q: **We have trademarks on the Stan name and logo.  Will that be an issue? We absolutely do not want to disclaim these trademarks or be prevented from enforcing them.**   
   A: There will be no effect on the Stan name and logo. (The Apache license is actually slightly more protective of your marks than the BSD license that you currently use.)

8. Q: **What about ggplot2, the main graphics package in R, which is licensed under the GPLv2? Will this cause an issue with our R packages that include Stan code and ggplot2 code, like RStan and all its derivatives like rstanarm and brms?**  
  A: This depends on the structure of your packages. Specifically, a person cannot distribute a single work that includes both Apache2 and GPL2 code.

There is a lot in that - specifically note the "single work" restriction.

9. Q: **Can you create a set of packages that work together, and one of them is Apache licensed and one is GPLv2 licensed?**  
   A: Yes.

10. Q: **Can users bring code from the two together for their personal use?**  
    A: Yes. You just can't link together the Apache-licensed and GPLv2-licensed libraries into a unitary binary and distribute that unitary binary.

I am not sure how significant this restriction is for your particular use case.

11. Q: **Will there be any problem with RStan? It is licensed under the GPL (>= 3). It links against Stan's C++ code, which is where the Apache module would be.  Will that be a problem?**.  
    A: *No, there is no incompatibility with GPL >=3. You can continue to do this.*

# Open Considerations

The questions here have been raised by stan developers and are not yet directly answered from NumFOCUS (some of these are refinements of above points). 

It is unclear what terms like "link" and "unitary" and "binary" mean in this context.  

* Does linking include the technical C++ notions of static and dynamic
  linking or is it another usage?  

* Is a Docker container with binary Apache2 and GPLv2 components included considered
  a unitary binary and is it considered linked?   How about an AWS container?

* Can we distribute a script that downloads Apache2 licensed code and downloads
  GPLv2 code from the same site, then scripts their static linking into an executable?
  [Ben does not see the relevance of this question because we have no GPLv2 only code.]

The last pattern is how CRAN seems to get around the incompatibilty of Apache2 and GPL.
The FSF lawyers gave them the go-ahead on that strategy.

# Background & Starting Questions

- Math 
  * Does not depend on any other Stan subprojects
  * Is currently licensed under BSD 3-clause
  * Has external dependencies:
     * Boost, most of it is covered under the Boost Software License https://www.boost.org/users/license.html; we have made modifications to the source
     * Eigen, licensed under MPL2 http://eigen.tuxfamily.org/index.php?title=Main_Page#License; we have made modifications to the source
     * Sundials, licensed under BSD 3-clause https://computing.llnl.gov/projects/sundials/license; we have made modifications to the source
     * OpenCL, licensed under MIT https://github.com/KhronosGroup/OpenCL-Headers/blob/master/LICENSE (for testing only, Google Test, licensed under BSD 3-clause https://github.com/google/googletest/blob/master/LICENSE)
    * (for linting only, not used inside code, CppLint, licensed under BSD 3-clause https://github.com/google/styleguide/tree/gh-pages/cpplint)

- Stan
  * Depends on Math
  * Is currently licensed under BSD 3-clause
  * Has no additional external dependencies

- CmdStan
  * Depends on Stan
  * Is currently licensed under BSD 3-clause
  * Has no additional external dependencies

- RStan
  * Depends on Stan
  * Is currently licensed under GPLv3
  * Has external dependencies: https://github.com/stan-dev/rstan/blob/develop/rstan/rstan/DESCRIPTION
     * R (>= 3.4.0), looks like mostly GPL-2, some GPL-3, some LGPL-2.1 https://www.r-project.org/Licenses/
     * StanHeaders (> 2.18.1), licensed under BSD 3-clause (controlled by RStan) https://cran.r-project.org/web/packages/StanHeaders/
     * ggplot2 (>= 2.0.0), licensed under GPL-2 https://cran.r-project.org/web/packages/ggplot2/
  * Links against: https://github.com/stan-dev/rstan/blob/develop/rstan/rstan/DESCRIPTION
     * Rcpp (>= 0.12.0), GPL-2, GPL-3 https://cran.r-project.org/web/packages/Rcpp/
     * RcppEigen (>= 0.3.3.3.0), GPL-2, GPL-3 https://cran.r-project.org/web/packages/RcppEigen/
     * BH (>= 1.69.0), BSL-1.0 https://cran.r-project.org/web/packages/BH/index.html
     * StanHeaders (> 2.18.1), BSD 3-clause https://cran.r-project.org/web/packages/StanHeaders/


Starting Questions:
1. Have we licensed Math correctly as BSD 3-clause? If it is not correct, what is the most permissive license we can use given the current external dependencies?
   1. Since we've modified Boost, did we do the right thing?
   2. Since we've modified Eigen, did we do the right thing?
2. One of our immediate goals is to include Intel TBB which is licensed under the Apache 2.0 license https://www.threadingbuildingblocks.org/faq/10. If we were to add the Intel TBB as an external dependency to Math, can we continue to license Math as BSD 3-clause? If not, what is the most permissive license we can use?
3. If we had to modify the Intel TBB source code, does that change any of the above?
4. If we added a link dependency to an LGPL library, can we continue to license Math as BSD 3-clause? If not, is there a workaround? e.g. distribute without the LGPL code / binaries and allow users to download and use on their own?
5. If we change Math to be less permissive than BSD 3-clause, does Stan and CmdStan have to change to match?
Under what conditions would RStan need to change licenses from GPLv3?