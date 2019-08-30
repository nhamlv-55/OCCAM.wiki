This month is filled with exciting discovers. 
## State aliasing and a new feature.
The biggest breakthrough comes from recognizing the state aliasing problem. Given two call sites `CS1` and `CS2`, in the same caller `foo`, calling to the same callee `bar`, with same arguments, specializing one or the other changes the final binary differently. Hence, an optimal policy has to be able to distinguish the 2 call-sites.

There are multiple ways to distinguish the 2: we can have a `window` of neighbouring LLVM IRs (e.g 5 IRs before and 5 after), or we can use line number, etc. To test out the hypothesis, and for the sake of simplicity, I use the size of the remaining worklist as a feature. Note that due to our implementation, all of our features will be normalized into a normal distribution with 0 mean and 1 std. That means the feature we use is not exactly an index (an integer indicating line number), but a float indicating how much work had been done before reaching that call site.

### Results (part 1)
All the results are from running on tree. The x-axis is the number of training iteration. The y-axis is the metric that we are measuring
![number of instructions](https://lh3.googleusercontent.com/BmMX_05bNT77Hhn0d0mtHifvqwWGRXpvitNSdud5xodNwTk87lWUvg5OMNUbs6-DAhyLPWVsh9JhCAXSG9XKzwTToPBlIOPloN4L6-w=s640)

Fig 0. Minimizing the number of instructions

Is it really working? At first glance, it looks promising. But upon closer inspection
```
Converged at:         7397 instructions

Never specialize:     7397 instructions

Always specialize:     8544 instructions

Random:

    - mean:         8055 instructions

    - std:             219
```
=> We have learnt to never specialize! An even closer look at the policy confirms it for us

![policy](https://lh3.googleusercontent.com/PBVAgqwJFzbfH3rW_gAsTRWx5PBzxppPug8ft5BUhBt7iBm-EY0iCEdKzShjPLl-xmWgAoL0ZsGu-4TH48r3W0EaikJk7zGpiRpsU7o=s323)

In the above table, the first 2 columns indicate the prediction of the policy: should we say no (first column), or yes (second column). As we can tell, after training, it drifts to saying no all the time.

## `print-after-all`
By using LLVM -print-after-all to look further, I have realized that `opt -o3`, the default optimizer that we call even before calling OCCAM, has already optimized the size of the binary as much as it could. `opt -o3` even has a special flag to optimize size even further. In short, competing on optimizing the size with `opt -o3`, by calling `opt -o3`, is an uphill battle.

Which leads to a question: could we try to optimize something else?

## Gadget Set Analyzer.
One of the use cases in the original OCCAM paper is security: a tighter control flow graph, achieved by specialization, should reduce the attacking surface. Concrete metrics that we can use is how many ROP gadgets could be found in the final binary.

However, Brown [(CSET 19)](https://www.usenix.org/conference/cset19/presentation/brown) pointed out that measuring the attacking surface is more complicated than that, and he introduced his tool Gadget Set Analyzer (GSA), to help to understand the problem. 

Our hope is that `opt` was not programmed to optimize those security metrics, hence we have a chance to beat them here. Also, we hope that we can provide a general mechanism, and ideally leave the concrete metrics to Security researchers: just plug in what metrics you want to optimize, we will optimize it.

Incorporating GSA into OCCAM is not really straightforward, due to the fact that it was not created to run in parallel, so I need to modify it a bit.
### Results (part 2)
Armed with GSA and a new feature that we think is useful, we now rerun the pipeline. 

![ROP gadgets](https://lh4.googleusercontent.com/xdvvV-1AKjQhRWxNkVNJCaBMFAwMXbzuEDSWLU-Xfv1IYbfSOKQkVgg9xCRntxVv3sXmYN_6exN3A8QnX6tMPqWzXeRJNobOKgHLB30=s432)

Fig 1. Minimizing the number of ROP gadgets
```
Converged at:         429 gadgets
Never specialize:     495 gadgets
Always specialize:     480 gadgets
Random:
    - mean:         487 gadgets
    - std:             31
```
=> We have learnt something better than trivial heuristics!

![JOP gadgets](https://lh6.googleusercontent.com/rcXXueA6GwZnvd2jLQPl_wAQgVaDR7z9Qd5gCjBDamcxTvBRZaX3M8RjDRwH3ngut_dNiUj7JKfLfgW9cFvPGlWyg_1_mQqV_Su-tNE=s640)

Fig 2. Minimizing the number of JOP gadgets
```

Converged at:         15 gadgets
Never specialize:     18 gadgets
Always specialize:     33 gadgets
Random:
    - mean:         26 gadgets
    - std:             7
```
=> We have learnt something better than trivial heuristics!

![COP gadgets](https://lh3.googleusercontent.com/BmMX_05bNT77Hhn0d0mtHifvqwWGRXpvitNSdud5xodNwTk87lWUvg5OMNUbs6-DAhyLPWVsh9JhCAXSG9XKzwTToPBlIOPloN4L6-w=s640)

Fig 3. Minimizing the number of COP gadgets

```

Converged at:         7 gadgets
Never specialize:     7 gadgets
Always specialize:     15 gadgets
Random:
    - mean:         12 gadgets
    - std:             5
```
=> We have learnt something … as good as the trivial heuristic.

## Future direction
As we can see, we are on the right track. However, I believe that if we use more semantic features of the code (using Control Flow Graph and Pointer Analysis), we can learn a much better policy.

Also, it is worth noting that our learning is currently online: a policy learnt in one program cannot be easily transferred to another. Tackling this problem is one of our main goals: can we learn a universal policy that can optimize many different programs without (or with a minimum amount of) retraining?