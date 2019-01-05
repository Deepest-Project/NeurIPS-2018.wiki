## Abstract
이 페이퍼의 경우 abstract가 좋으므로 abstract를 꼼꼼히 읽어보면, 

We introduce a new family of deep neural network models. Instead of specifying a
discrete sequence of hidden layers, we parameterize the derivative of the hidden
state using a neural network.  
> input 혹은 hidden state의 변화를 parameter로 나타내었다고 합니다.

The output of the network is computed using a blackbox differential equation solver.
> 즉, 위에서 input의 도함수를 모델링하고 특정 시간이 흘렀을 때의 값을 기존의 ODE solver를 통해 계산하였다.

These continuous-depth models have constant memory cost, adapt their evaluation strategy to each input, and can explicitly trade numerical precision for speed.
> 메모리를 아낄 수 있다고 합니다. (이게 가능한 이유는 **고정된** 파라미터를 통해 **임의의** time step에서의 상태의 변화량을 모델링하기 때문입니다. 근데 이것은 기존의 neural network에서도 모든 layer의 parameter를 sharing 함으로서도 가능합니다.)

We demonstrate these properties in continuous-depth residual networks and continuous-time latent variable models. We also construct continuous normalizing flows, a generative model that can train by maximumlikelihood, without partitioning or ordering the data dimensions. 
> 기존의 network를 대체할 수 있다고 합니다. 

For training, we
show how to scalably backpropagate through any ODE solver, without access to its
internal operations. This allows end-to-end training of ODEs within larger models

## Target


## Problem 


## Method


## Results 


## Discussion