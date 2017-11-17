Welcome to the 759--eyepatchParrot wiki!

Timeline
=========
Ankur
-----
11/10 : Setup
11/24 : Toom 3
12/8 : Remaining Toom algorithms.
12/15 : Finish up + SSA?

Peter
------
I think that we should lower our goals on algorithmic achievements and focus on getting the constant factors down.
May also need to re-design benchmark to be able to operate in place to hide overhead of allocation. I'd like to focus on base case multiplication and associated factors, maybe Ankur can focus on algorithmic improvements?

11/10 : Addition + Naive Gradeschool
11/24 : Toom 2 + Carries.
12/8 : Grade school.
12/15 : Finish up + SSA?

Multiplication
==============
*171107*
Consider nails for carries.

Could it be advantageous to put an operand into constant memory, compute all outputs, and then iterate on that? Do a grid-level iteration?
64/96KB shared memory / MP. 48KB shared memory / block

With large numbers of concurrent grids, I might not need to worry about how to "vectorize" multiplication.

Vary block size of multiplication based on where the algorithm boundary lies. Maximum occupancy at 2 warps / block, but to do more of Karatsuba's, you can simply schedule smaller and smaller kernels on the GPU. Incurs overhead due to switching from one kernel to another.
https://stackoverflow.com/questions/27038162/how-bad-is-it-to-launch-many-small-kernels-in-cuda
*171031*
It's worth noting that even if we end up doing a base-case multiplication on the GPU, it may be worthwhile to 'vectorize' it. You can schedule multiple simultaneous base-case multiplications.

Residual Arithmetic
------------------
*171027*
As far as using residual arithmetic for each digit in the larger number, consider that carrying is much more expensive because you have to detect how much carry there is. So, what you can do is you can over-provision each digit, using additional space so that even after you have gone beyond the bounds of the digit itself, you can continue to add. With this overlap of digits, you should be able to exponentially decrease the number of carries needed. By this I mean that for a single multiplication, the number of digits in each limb doubles, because the bits needed are the sum. But for multiplying with another compliant operand within bounds, it’s simply additive. However, in general, we expect both to have overflowed since they are symmetric. However, with some over provisioning, we might be able to amortize the cost of overflow.


Jieru
======
1
----

Specifically speaking, I think the most basic deliverable would be an optimized Schonhage-Strassen multiplication implemented using cuFFT, and to compare that against the GMP equivalent. We could scale the integer to different sizes and see how performance differs. If feasible, we could also scale to multiple GPUs and see how well it scales there as well.

2
----
I didn't want to get too detailed in my first description of the project, but I can give a quick explanation of where my head is at. I've included an overview of what I expect to be our end-goal algorithm, but, I think that a great aspect of our project could be to provide an analysis of how each improvement impacts performance. For example, showing how using SSA impacts overall runtime, or showing how structures threads in the n-outputs way improves balance and thereby performance. This means that we can start slow, just grade school multiplication, and slowly add layers of complexity.

I'm hoping to get a version of compiler explorer up and running for nvcc + PTX so that we can actually see what our kernels are doing.

Approach 1. Traditional Multiplication Algorithms
1. Start with SSA. In Step 3.3, corresponding elements of X and Y need to be multiplied together. If X and Y are still large, go back to using SSA. (>= 100MB?)
2. Since X and Y are not large at this point, use Toom-Cook. In section 1.3 of the algorithm, pointwise multiplication is used. If X and Y are still medium sized, continue to use a variant of Toom-Cook. If X and Y are small, use grade school multiplication. (100KB-100MB?)
3. From here on, it's all grade school multiplication. First, break into block size chunks. Multiply the blocks together to get each output. (12-100KB?)
4. To do a single block multiplication, divide into warp-size chunks, and multiply warps together. (12KB = # warps / SM * # thds / warp * # bytes / thread)
5. To do warp multiplication, each thread does multiplication. At this point, each multiplication fits into a single, 8B word, which is called a limb. With CUDA intrinsics, we can get the high bits of the multiplication efficiently. (256B)
I am thinking about two ways to structure grade school multiplication, you can have each unit (block, warp, thread, etc) compute a single part of the output by combining around n^2 inputs, or you can have each unit responsible for one part of a single operand, and combine it with n parts of the other operand to get n outputs. I think that we will end up using both kinds depending on the situation, but I don't want to overdo the details.

An issue with Toom-Cook and the other algorithms that might come up is an explosion in space usage. If our kernel turns out to be insufficiently computationally intensive to cover for the memory bandwidth of copying into and out of device memory, and we start dealing with integers that are a few GB in size, then we may need to consider ordering the algorithm in a way to be more space efficient or else using different ones.

Approach 2. Residual Number Arithmetic
After digging into the algorithm given in Modern Computer Arithmetic [Brent, Zimmerman], I'm not convinced that my previous thoughts about using it for a single multiplication make any sense, but for something where a number of multiplications are done in sequence, it may make sense to convert into a mixed radix system x = (x_1 mod m_1, x_2 mod m_2) for co-prime m_1, m_2, do many multiplications, and then convert back. Let's not worry about this.