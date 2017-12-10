I imagine that allocation and copying is a big part of the benchmark. To solve that, I should use a buffer manager to re-use sections of global memory. On the one hand, I could allocate to fixed sizes and put it into a pool where it's then subdivided like malloc. However, I could also just put everything into pages, and require kernels to handle the level of indirection, and then have small, custom-allocated indexes of pages.

With the way that carry calculation stands right now, it has to read in and write data out to global memory many times. This means that performance may be heavily affected by the rate of reading in from GPU memory, while cheaper than copying to the GPU, isn't free.

For the reduction from a large integer to its component blocks, that's probably worth it to leverage greater parallelism. Even if we had a single block handle all of the propagates and generates, that would only work so long as they all fit within shared memory of that block. Once we exceeded that, then there's no point since it has to be offloaded to global memory anyway. We can parameterize how much work each block should do in the reduction, and consider the tradeoff between a lighter load allowing for more parallel computation, but a heavier load allowing for fewer reads and writes to global memory. I really need data on performance.

The important thing about addition is appropriate propagation of propagates and generates given input propagates and generates. The initial use of the input operands of A and B are simply ways of getting the initial propagate and generate values, and will not be needed until the final calculation of the sum bits.

This comes down to a propagate and generate prefix sum across the whole integer to calculate the carry-in for each block. Once the carry-in is calculated, the addition can be carried out given the carry in using the carry-in information. Since the cross-block carries have already been calculated no more steps are needed.

Because cross-block synchronization is expensive, a final algorithm may look very much like the prefix sum reductions we've seen so far. However, I'll start with a simpler algorithm that is less efficient than that.

I describe 3 different kinds of dependencies. 1. Serial where each computation depends on the last and no parallelization is possible. Ex. Ripple Carry. 2. Parallel-Serial where each stage depends on the full completion of the last stage and some parallelization is possible. 3. Parallel where a sub-tree can be computed independent of the other sub-tree meaning no communication is needed until the sub-trees are merged. Ex. Reduction.

http://www.aoki.ecei.tohoku.ac.jp/arith/mg/algorithm.html#fsa_bcl

I think that Brent-Kung might actually end up being the most-efficient algorithm given my constraints since each in the reduction phase, all sub-trees are computed independently allowing for full parallel computation of each sub-tree for a logarithmic number of kernel calls / communication.

Observe that warps, which have no overhead for synchronization lend themselves well to Kogge-Stone addition, and maybe even blocks which have less overhead for synchronization, but synchonization for each kernel is different. It would be interesting to do Kogge-Stone at the grid level to see grid-level synchronization overhead, but I don't have time.

1. Reduce limb-level propagate + generate to block-level propagate + generate.
2. Recursively use Brent-Kung at growing offsets to calculate block-level carry-in
3. Use block-level carry in and Brent-Kung to calculate thread-level sum bits.

Consider lookup table for some propagate and generate bits to get sum and carry bits.
Given an initial condition of propagate and generate bits, I think that they may very well define an output for each unique inputs since the output is a function of the inputs. This should also be independent of the stage. As such, it may be worthwhile to define a lookup table that is indexed by the concatenation of propagate and generate bits. On this GPU, this lookup table could be put into constant memory.

Also consider using Kogge-Stone to accelerate some level of the calculation of the sum bits.

Not willing to pay for space overhead of doing Brent-Kung on the entire addition which would require preserving limb-level propagate and generate, only willing to pay for block-level propagate and generate, so lose a little efficiency.

https://web.stanford.edu/class/archive/ee/ee371/ee371.1066/lectures/lect_04.2up.pdf
Use mixed-radix for Brent-Kung? It seems to me that the limb-wise reduction should work in the general case although I don't have a good intuition for why. If so, massive bitwise parallelism in the reduction. I'm not sure that actually works though. May need to simply do something like a carry-save in each step.

For each stage of the sweep tree, the density of the outputs doubles. We can only double the density of the elements log(blockDim.x) times. I think that each input element should be determined by k which is a parameter, and the reduction should start out at log(blockDim.x) and decrease exponentially. This means that the sweep device function doesn't need information about how it was loaded in.