Author: Hannes Schulz <schulz@ais.uni-bonn.de>

__NVCC__ is a CUDA Compiler from nVidia.  See [the project's page][0]
for details.

## Checker options:

In order to check header files add this to your .vimrc (this creates an empty
`.syntastic_dummy.cu` file in your source directory):
```vim
let g:syntastic_cuda_check_header = 1
```
By default, __nvcc__ and thus syntastic, defaults to the most basic
architecture.  This can produce false errors if the developer intends to
compile for newer hardware and use newer features, e.g. double precision
numbers. To pass a specific target arch to __nvcc__, e.g. add the following
to your .vimrc:
```vim
let g:syntastic_cuda_arch = "sm_20"
```

[0]: https://developer.nvidia.com/cuda-llvm-compiler
