# Activity Report June
## Project background: 
OCCAM is a code optimizer aiming to debloat the code by using LLVM to perform function specialization, function inlining and function devirtualization. OCCAM works by trying to invoke one of those transformations at each call site in a module, and iterate until a fixed point is reached. For the scope of my project, I stay focus on function specialization. As of right now, the choice to invoke function specialization or not is done through an aggressive heuristic, in which we try to specialize as many call sites as possible. This heuristic sometimes leads to “code bloating”, in which the size of the final binary file is bigger than invoking no specialization at all. For my project, I will try to replace this aggressive heuristic with a Machine Learning model.
## Architecture: 
Almost all well supported machine learning frameworks (Tensorflow, Pytorch, etc.) use a Python API for ease of development. However, OCCAM’s code base is mainly in c++. So before actually do experiment, we need to have a framework to bridge the c++ code base with the python code base. The framework of choice is PyTorch, due to its simpler c++ api.

The architecture is as follow:

-	In OCCAM, we have a new policy, called MLPolicy, in which it will load a pytorch model and do inferencing directly inside the C++ code. This MLPolicy will also dump all inputs it receives and its prediction using the loaded pytorch model.
-	Using Python, we process dumps from OCCAM, extract relevant data, and use that data to train the model.
The main work for this architecture was done in about 3 weeks. The biggest source of problem is to compile everything together: officially Pytorch requires using CMake, while our code base is pure Makefile. Also, the provided binary for Pytorch use old CXX ABI, while our code base use new CXX ABI, hence we had to compile Pytorch from source.
## Methods: 
The method consists of the problem setting, the algorithm to learn from that setting, and tuning hyperparameters.
### Problem setting: 
The direction I am taking is to view the problem as a Reinforcement learning problem, in which an agent (our model) will see a state s, and choose an action a, to minimize our predetermined reward r. Our action space A is very straight forward: only Yes or No. Our reward is the number of instructions in the final binary file. Our state space S, however, is still an open question. The only constant factor so far in s is features that we calculate at each call site: the number of basic blocks, the number of loops, the number of instructions, the number of load, store, branch and call instructions, for both the caller and the callee (we will use the term local_features to refer to this vector of size 14 from this point onward).
```C
std::vector<float> MLPolicy::getInstructionCount(llvm::Function *f) const {
    std::vector<float> counts;
    ...
    counts.push_back(total_bb_count == 0 ? 0 : log10(total_bb_count));
    counts.push_back(total_int_count== 0 ? 0 : log10(total_int_count));
    counts.push_back(load_int_count == 0 ? 0 : log10(load_int_count));
    counts.push_back(store_int_count== 0 ? 0 : log10(store_int_count));
    counts.push_back(call_int_count  ==0 ? 0 : log10(call_int_count));
    counts.push_back(branch_int_count==0 ? 0 : log10(branch_int_count));

    counts.push_back(getLoopCount(f)==0  ? 0 : log10((float)getLoopCount(f)));

    return counts;
}
``` 
For simplicity, let say our module has 21 callsites, S_i is the state at call site i^th. In addition to the local_features, I have tried:

* S_i = {local_features, trace_i}, in which trace_i is a vector of length 21, and trace_cs[k]=2 if the call site k^th (k<i) is specialized, trace_cs[k] = 1 if the call site k^th is not specialized, and = 0 for k >=i

* S_i = {all local_features, trace_i}, in which trace is defined as above, all local_features is a list of size 14*21, concatenate all individual local_features

* S_i =  {local_features, one hot encoding of trace_i}, in which instead of using 1 and 2 to represent call site k^th being specialized, we use vector [1, 0] and [0,1] instead, and use vector [0, 0] for all k>=i.
* S_i = {all local_features, one hot encoding of trace i}
* S_i = {local_features, number of arguments, number of constant arguments, one hot encoding of trace i}

More precisely, I commented in and out one of the following lines to use different settings

```C
      std::vector<float> features;
      std::vector<float> callee_features = getInstructionCount(callee);
      std::vector<float> caller_features = getInstructionCount(caller);

      features.insert( features.end(), callee_features.begin(), callee_features.end() );
      features.insert( features.end(), caller_features.begin(), caller_features.end() );
      features.push_back(no_of_const);
      features.push_back(no_of_arg);
      features.insert( features.end(), (*trace).begin(), (*trace).end());
      std::vector<float> trace_mask = std::vector<float>(42-(*trace).size(), 0);
      features.insert( features.end(), trace_mask.begin(), trace_mask.end());
```
### Model:
* Policy gradient: the model that I have tried the most so far is policy gradient using fully connected network. For the sake of simplicity, let say we consider S_i = {local_features, trace_i}. For different view of the state, I added more component and concatenated all of them before the last layer in the same fashion 
![](https://github.com/nhamlv-55/OCCAM/blob/mlpolicy/Screen%20Shot%202019-07-01%20at%207.17.44%20PM.png)
* Recurrent neural net: Assuming there is an underlying function F, such that
h_i = F(h_{i-1}, S_i)
We want to learn that F, knowing S_i, and h_21 = total number of instructions in the final binary. Recurrent neural net is the model to learn that function. So far, I have tried LSTM.
* Training loop:
The pseudocode is as follow
```
policy := new policy
for i in 0..no_of_iterations:
  for j in 0..no_of_samplings:
    sampling a run using policy
  dataset = collect_data()
  policy:=train(dataset)
```
### Parameters
Beside normal hyper parameters like number of layers, number of node, learning rate, choice of optimizer, in this problem, we also need to normalize features across the board. The reason is: the features we are using have different order of magnitudes, number of instructions is an order more than number of basic blocks, etc. As of right now I take log10 for all the features.
## Experiments: So far, all experiments has been done on `tree`. For tree, what I observed is running `opt` without specialization returns the smallest binary. So far, training Policy gradient for 200 iterations, each iteration do 200 samplings seems to move the model to the direction of saying "No" all the time (value of vector [yes, no] gradually moves from nearly [0.5, 0.5] to [0.99, 0.01]), but it is hard to say if it is good enough.  


