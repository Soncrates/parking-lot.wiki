https://www.octavian.ai/machine-learning-on-graphs-course
https://blog.acolyer.org/2019/06/28/machine-learning-systems-are-stuck-in-a-rut/

How might we break out of the rut?

Embrace language design including automatic differentiation, using purely named dimensions and kernels expressed within the language syntax
Support a back-end IR defining a graph of layout-agnostic general purpose loop nests
Use transformation passes over the IR to lower it to a concrete common sub-expression elimination strategy, with layouts for each materialised intermediate
Compilation passes that generate accelerator code given the lowered IR, with adequate code produced quickly and close to peak performance achievable after searching
At a high level, this reminds me a little of the approach taken by Musketeer.

https://blog.acolyer.org/2015/04/28/musketeer-part-ii-one-for-all-and-all-for-one/
