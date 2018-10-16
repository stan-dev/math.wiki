This is where you'll find information on the non-trivial OpenCL kernels. This documentation serves as a complement to the code documentation and holds the images that are linked in the code comments.

This wiki is a work in progress. If you have suggestions or feel that any of the other OpenCL kernels need additional explanation, please mention it on our forums on.

-----------------

# Contents

- [Lower triangular inverse](#low)

-----------------

# Lower Triangular Inverse
This document serves as a guide for explaining the batch algorithms for lower triangular matrix inversion on the GPU. See [this paper](https://arxiv.org/pdf/1602.07527.pdf) for more details than what is explained below. The kernels are required for efficient computation of Cholesky decompositions on the GPU, which are used in a variety of Stan models (especially Gaussian Processes). The most efficient algorithm for Cholesky decomposition (with gradients) on the GPU involves breaking the target matrix up into several lower triangular blocks, all of which need have the inverses calculated for them.

This is what the recursive structure looks like:

![](https://raw.githubusercontent.com/wiki/stan-dev/math/gpu/images/lower_tri_inv_overview.png)

Several kernels are used to break the subdivision into “parts” (as written in the code) easier, and allows us to take the inverses. There are 3 steps and a helper kernel called “batch_identity,” up first. 

### `batch_identity(__global double* A, unsigned int batch_rows, unsigned int size)`

This kernel operates inplace on the matrix A, filling it with smaller identity matrices with a size of `batch_rows x batch_rows`.

This kernel expects a 3D organization of threads: 
- 1st dim:  the number of matrices in the batch 
- 2nd dim:  the number of cols/rows in batch matrices
- 3rd dim:  the number of cols/rows in batch matrices

Each thread in the organization assigns a single value in the batch. In order to create a batch of 3 matrices the size of NxN you need to run the kernel `batch_identity(A, N, 3*N*N)` with `(3, N, N)` threads.

The special case of `batch_identity(A, N, N*N)` executed on `(1, N, N)`threads creates a single identity matrix the size of `NxN` and is therefore equal to the basic identity kernel.

The kernels code is straightforward. We first calculate which matrix is in the batch and which element in the matrix is assigned to the thread. batch_id is the ID of the matrix in the batch the thread is assigned to. batch_row and batch_col represent the row and column of the matrix in the batch.
```
// id of the matrix in the batch the thread is assigned to
 
int batch_id = get_global_id(0);
// The row and column of the matrix in the batch
int batch_row = get_global_id(1);
int batch_col = get_global_id(2);
int index = batch_id * batch_rows * batch_rows + batch_col * batch_rows + batch_row;

// We check for potential overflows of A.
if (index < size) {
    // Ones belong to the diagonal, the rest is filled with zeros.
   if (batch_row == batch_col) {
        A[index] = 1.0;
   } else {
        A[index] = 0.0;
   }
}
```

### `diagonal_inverse_lower_triangular(__global double* A, __global double* tmp_inv, int rows)`

A is the input matrix and tmp_inv is the output of the batch_identity kernel. After the kernel is executed the input matrix A has lower triangular inverses calculated on submatrices on the diagonal: `[0:TB, 0:TB], [TB:2*TB, TB:2*TB], [2*TB:3*TB, 2*TB:3*TB], ...` where `TB` is the size of the thread block. 

If TB is equal or larger than the input matrix `A`, the result of this kernel is the complete lower triangular inverse of `A`. 
More often, `TB` is smaller than `A`. In that case this kernel calculates the inverse on the smaller blocks of A across the diagonal. An example of such an instance is given in the image below. `diagonal_inverse_lower_triangular` calculates the inverse in the blue colored triangles on the diagonal.

![](https://raw.githubusercontent.com/wiki/stan-dev/math/gpu/images/diagonal_inverse_lower_triangular.png)

This kernel is run with threads organized in a single dimension. If we want to calculate `N` blocks of size `TB` across the diagonal we spawn `N x TB` threads with `TB` used as the thread block size. We therefore have `N` blocks of threads.

`int index = get_local_id(0);`

`group` identifies which block a thread is assigned to. Index is used to split the work inside a single thread block.
```
// group id for which block a thread is assigned to
int group = get_group_id(0);
int block_size = get_local_size(0);
```
`offset` is the offset used to access assigned elements in A, while `tmp_offset` denotes the offset inside the matrix with batched identities.
```
// used for assigning elements in A for thread
int offset = group * block_size;
// offset inside the matrix with batched identities
int tmp_offset = group * block_size * block_size + index * block_size;
```

The following code is the sequential version of the forward substitution with the identity matrix as RHS. Only the innermost loops are parallelized. The rows are processed sequentially.

This loop process all the rows
```
for (int k = 0; k < block_size; k++) {
// The diagonal element is retrieved to factor
double factor = A(offset + k, offset + k);
/**
 * Each element under the diagonal of the RHS is divided by factor.
 * Each thread in a thread block does 1 division.
 * Threads that are assigned elements above the diagonal
 * skip this division.
 */
if (index <= k) {
     		tmp_inv[tmp_offset + k] /= factor;
     }
     // Wait for all threads to execute before proceeding.
     barrier(CLK_LOCAL_MEM_FENCE);
     
 	// Each thread updates one column in the RHS matrix
      // (ignores values above the diagonal).
for (int i = max(k + 1, index); i < block_size; i++) {
     		factor = A(offset + i, offset + k);
     		tmp_inv[tmp_offset + i] -= tmp_inv[tmp_offset + k] * factor;
     }
	// Again wait for all the threads to finish processing.
 	barrier(CLK_LOCAL_MEM_FENCE);
 }
 // Copy the results to the input matrix. Each thread copies one column.
 for (int j = 0; j < block_size; j++) {
 	A(offset + j, offset + index) = tmp_inv[tmp_offset + j];
 }
```

### `inverse_lower_tri_multiply(__global double* A, __global double* temp, const int A_rows, const int rows)`
### `negative_rect_lower_tri_multiply(__global double* A, __global double* temp, const int A_rows, const int rows)`

`inverse_lower_tri_multiply` and `negative_rect_lower_tri_multiply` are special cases of matrix multiplication. The differences of these 2 kernels compared to the multiply() kernel: 
- multiplying submatrices in the input matrix A
- multiple matrix multiplications in parallel
- optimizations due to lower triangular input (sub)matrices

The basic idea that is also explained briefly [here](https://github.com/SteveBronder/stancon2018/blob/master/_Slides/StanCon.pdf), is shown in the image below.
If we calculate lower triangular inverses of `A1` and `A2` to get `C1` and `C2`, we can calculate the remaining `C3` submatrix by calculating `C3 = -C2*A3*C1`. In Short:

- `diagonal_inverse_lower_triangular`: Calculate `C1` and `C2`. 
- `inverse_lower_tri_multiply`: Calculates `temp = C2*A3` and 
- `negative_rect_lower_tri_multiply` Calculates `-temp*C1`.

![](https://raw.githubusercontent.com/wiki/stan-dev/math/gpu/images/diagonal_inverse_lower_triangular_small.png)

This is the simplest case for these steps. Generally, `diagonal_inverse_lower_triangular` computes more a larger number of inverses. For the example below, `inverse_lower_tri_multiply` and `negative_rect_lower_tri_multiply` are repeated 3 times. First to calculate the four submatrices labeled with 2 in parallel, then the two submatrices labeled with 3 and finally calculate the submatrix labeled with 4.

![](https://raw.githubusercontent.com/wiki/stan-dev/math/gpu/images/lower_tri_inv_overview.png)

Both kernels are executed using `(N, N, m)` threads, where `N` is the size of the input matrices (size of submatrices labeled 1 when calculating submatrices labeled with 2; size of submatrices 1 and 2 when calculating submatrices labeled with 3;...). m is the number of results that we need to calculate (4, 2 and 1 in the above case).

Step 2 code ( code that is the same as in the multiply() kernel is omitted): 

The code is explained in the below case, where we want to calculate 2 blue submatrices.

![](https://raw.githubusercontent.com/wiki/stan-dev/math/gpu/images/lower_triangular_inverse_indices.png)


```
// The ID of the resulting matrix. 
int result_matrix_id = get_global_id(2);

// Calculate offset, which is ID* rows *2 (see image above).
int offset = result_matrix_id * rows * 2;

const int thread_block_row = get_local_id(0);
const int thread_block_col = get_local_id(1);
```

`result_matrix_id` and the global thread row and column are used to assign the matrix element the thread will calculate. The first assigns which of the blue submatrices is selected, while row and column determine which element inside the submatrix will be calculated in the thread.
```
const int global_thread_row
          = THREAD_BLOCK_SIZE * get_group_id(0) + thread_block_row;
const int global_thread_col
          = THREAD_BLOCK_SIZE * get_group_id(1) + thread_block_col;
```

When transferring data to the local memory, each thread transfers 1 element. Threads that are assigned elements above the diagonal assign zeros to avoid unnecessary global memory accesses. The `C2_global_col` and row determines the element in the red triangle that the thread will transfer to the local memory. The same is
```
const int C2_global_col
              = offset + rows + tiled_j + w * THREAD_BLOCK_SIZE_COL;
const int C2_global_row = offset + global_thread_row + rows;
const int A3_global_col
      = offset + global_thread_col + w * THREAD_BLOCK_SIZE_COL;
const int A3_global_row = tiled_i + rows + offset;
```

The local ids determine which memory location in the local memory the threads transfer the values from the global memory for both submatrices.

```
const int local_col = thread_block_col + w * THREAD_BLOCK_SIZE_COL;
const int local_row = thread_block_row;


// Element above the diagonal will not be transferred.
if (C2_global_col <= C2_global_row) {
	C2_local[local_col][local_row]
       = A[C2_global_col * A_rows + C2_global_row];
} else {
      C2_local[local_col][local_row] = 0;
}


A3_local[local_col][local_row]
	= A[A3_global_col * A_rows + A3_global_row];
```


Finally, the result is stored in a temporary matrix that stores all resulting submatrices in a contiguous memory space.
`batch_offset` is the global offset for each resulting submatrix. the `temp_global_row` and `temp_global_col` determine the element inside the submatrix
```
const int batch_offset = result_matrix_id * rows * rows;
const int temp_global_row = global_thread_row;


for (int w = 0; w < WORK_PER_THREAD; w++) {
 // each thread saves WORK_PER_THREAD values
 const int temp_global_col
     = global_thread_col + w * THREAD_BLOCK_SIZE_COL;
 temp[batch_offset + temp_global_col * rows + temp_global_row] =
acc[w];
}
```
In the step 3 kernel, the ideas are the same. The only difference is that one of the input submatrices is retrieved from temp and the results are stored in the matrix A.
