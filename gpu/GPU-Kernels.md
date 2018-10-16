This is where you'll find information on the non-trivial OpenCL kernels. This documentation serves as a complement to the code documentation and holds the images that are linked in the code comments.

This wiki is a work in progress. If you have suggestions or feel that any of the other OpenCL kernels need additional explanation, please mention it on our forums on.

-----------------

# Contents

- [Lower triangular inverse](#low)

-----------------

# Lower Triangular Inverse
This document serves as a guide for explaining the batch algorithms for lower triangular matrix inversion on the GPU. See [this paper](https://arxiv.org/pdf/1602.07527.pdf) for more details than what is explained below. The kernels are required for efficient computation of Cholesky decompositions on the GPU, which are used in a variety of Stan models (especially Gaussian Processes). The most efficient algorithm for Cholesky decomposition (with gradients) on the GPU involves breaking the target matrix up into several lower triangular blocks, all of which need have the inverses calculated for them.

 This is what the recursive structure looks like:
