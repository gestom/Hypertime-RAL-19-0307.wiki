### What is Hypertime ?

The Wrapped Hypertime (WHyTe) is an enabling technology for long-term mobile robot autonomy in changing environments [[1](#references)], but is applicable to problems outside the robotics domain.
It allows to introduce the notion of dynamics into most spatial models used in the mobile robotics domain, improving ability of robots to cope with naturally-occuring environment changes. Hypertime is based on an assumption that from a mid- to long-term perspective, some of the environment dynamics are periodic. To reflect that, Hypertime models extend spatial models with a set of wrapped time dimensions that represent the periodicities of the observed variations. By performing clustering over this extended representation, the obtained model allows the prediction of probabilistic distributions of future states and events in both discrete and continuous spatial representations.

The idea builds on the success of the Frequency Map Enhancement ([FreMEn](http://fremen.uk)), which also models periodic changes and was shown to improve efficiency of mobile robots as they learned the dynamics of their operational environments.

### What is the core idea ?

Let's say that you measured the number of people present in a certain area and you want to use the learned data to predict how many people will be present in the future. Hypertime takes the data points _(a,t)_ observed over time (top, black) and processes them by frequency analysis~[FreMEn](http://fremen.uk) to determine a dominant periodicity _T_. Then, it projects the time _t_ onto a 2d space (called hypertime) and the vectors _(a,t)_ become _(a, cos(2π t/T), sin(2π t/T))$ (bottom, left). The projected data are then clustered (bottom, center, blue) to estimate the distribution of _a_ over the hypertime space (green). Projection of the distribution back to the uni-dimensional time domain allows to calculate the probabilistic distribution of _a_ for any past or future time.

![Example data](https://raw.githubusercontent.com/wiki/gestom/Hypertime-RAL-19-0307/fig/hypertime.png)


### Any detailed explanation ?

Let us explain using the same example again: Let's say that you measured the number of people present in a certain area. Let's say that every time _t<sub>i</sub>_ you do the measurement, you obtain a number _a<sub>i</sub>_. After two days of measurements, you will get data that might look like the ones in Figure 1.

![Example data](https://raw.githubusercontent.com/wiki/gestom/Hypertime-RAL-19-0307/fig/hyt0.png) 

Now say that you want to predict the number of people for day 3 at 5pm. Ideally, you would like to have some model, that could tell you how likely it is to measure a given _a_ at a given time _t_. In other words, you want to have a way to obtain a conditional probability density function _p(a|t)_.
The method presented here provides such a model by processing the data as follows:

#### Initialisation

First, we store all measurements _a<sub>i</sub>_ as _<sup>0</sup>x<sub>i</sub>_.
This means that we neglect the time domain for now and we only consider the values of _a_, which corresponds to the vertical axis of the graph, see Figure 2.

![Example data](https://raw.githubusercontent.com/wiki/gestom/Hypertime-RAL-19-0307/fig/hyt1.png) 

### Iteration 0
#### Clustering

To obtain _p(a)_, we run clustering over the _<sup>0</sup>x<sub>i</sub>_. Let's say that we chose to use Gaussian mixtures with two clusters. We should get an estimate of the probabilistic distribution of _a_ as displayed in green in Figure 3. After this step, we can estimate the probability of obtaining a given measurement _a_. Although we could estimate the probabilistic distribution of _a_ analytically, a practical solution to estimate it is calculating _p(a)_ over the domain of _a_ in a numerical way.

![Example data](https://raw.githubusercontent.com/wiki/gestom/Hypertime-RAL-19-0307/fig/hyt2.png)

#### Model Error Estimation

Using the model from the previous step, we predict the value of _a'<sub>i</sub>_ for every time _t<sub>i</sub>_ and we calculate an error _e<sub>i</sub>=_a'<sub>i</sub>-_a<sub>i</sub>. We sum the square of all the errors, obtaining the model error _<sup>0</sup>E_. Since our model neglects time, the predicted values for all _a<sub>i</sub> will be identical and equal to the mean of the GMM model build in the previous step. The errors we get will look like this:

![Example data](https://raw.githubusercontent.com/wiki/gestom/Hypertime-RAL-19-0307/fig/hyt3.png)

#### Identification of periodicities 

Now, we take the errors _e<sub>i</sub> and times _i<sub>i</sub> we check if they exhibit any periodical pattern. In practice, we use the [FreMEn](http://fremen.uk) tool, based on the Fourier Transform to find if there is any periodicity. The Fourier Transform will tell us that the error exhibits a strong daily periodicity _T<sub>1</sub>_. This basically corresponds to finding the best sine wave to fit the errors.

#### Hypertime space extension

Now, we take all values in _<sup>0</sup>x<sub>i</sub>_ and add the temporal information to them. This is done by extending each _<sup>0</sup>x<sub>i</sub>_ with two additional values  _sin( 2π t<sub>i</sub> /T<sub>1</sub> )_ and _cos( 2π t<sub>i</sub> /T<sub>1</sub> )_, obtaining a vector 
_<sup>1</sup>x<sub>i</sub> = ( a<sub>i</sub>, sin( 2π t<sub>i</sub> /T<sub>1</sub> ), cos( 2π t<sub>i</sub> /T<sub>1</sub> ) )_.
This causes the original timeline of _a<sub>i</sub>_ on Figure 1 to wrap around a unit circle, forming a cylinder as shown in Figure 3. In this space, measurements _a<sub>i</sub>_ from the similar time of the day will get close to each other, and form natural clusters characterising the number of people around at a given time of the day. Once the points are projected, we start with the next iteration.

### Iteration 1
#### Clustering
This time, we run clustering over the _<sup>1</sup>x<sub>i</sub>_. Let's say that we chose to use Gaussian mixtures with three clusters, and we can obtain clusters as on Figure 4. This model allows us to calculate the joint probability _p(a,t)_ be projecting it into the hypertime space, i.e. to _( a, sin( 2π t/T<sub>1</sub>), cos( 2π t/T<sub>1</sub>) )_ and calculating the membership function of the projected point to the aforementioned clusters. 

#### Model Error Estimation
Knowledge of the _p(a,t)_ allows to determine the most likely _a_ for a given time _t_. Thus, we calculate the training set datapoints errors _e<sub>i</sub>_ and overall model error _<sup>1</sup>E_ as during the first iteration. 

#### Identification of periodicities 
Again, we use the [FreMen](http://fremen.uk) to extract a dominant periodicity in the error _e<sub>i</sub>_, obtaining a second periodicity _T<sub>1</sub>_. However, the value of _T<sub>2</sub>_ is unlikely to reflect real periodicity in the data.

#### Hypertime space extension
Again we extend every _<sup>1</sup>x<sub>i</sub>_ with two additional values  _sin( 2π t<sub>i</sub> /T<sub>2</sub> )_ and _cos( 2π t<sub>i</sub> /T<sub>2</sub> )_, obtaining a set of vectors _<sup>2</sup>x<sub>i</sub> = ( a<sub>i</sub>, sin( 2π t<sub>i</sub> /T<sub>1</sub> ), cos( 2π t<sub>i</sub> /T<sub>1</sub> ), sin( 2π t<sub>i</sub> /T<sub>2</sub> ), cos( 2π t<sub>i</sub> /T<sub>2</sub> ) )_.
Then, we proceed with a next iteration.

### Iteration 2
#### Clustering
This time, we run clustering over the _<sup>2</sup>x<sub>i</sub>_ obtaining a model capable to represent _p(a,t)_ through projection of (_a_,_t_) into a 5D space from the previous step.

#### Model Error Estimation
Knowledge of the _p(a,t)_ allows to determine the most likely _a_ for a given time _t_. Thus, we calculate the training set datapoint errors _e<sub>i</sub>_ and overall model error _<sup>2</sup>E_ as during the first iteration. Since _T<sub>2</sub>_ is unlikely to represent a real periodicity, the model error _<sup>2</sup>E_ will be higher than the error _<sup>1</sup>E_ calculated during iteration 1. Thus, we will terminate the algorithm and use the model constructed during the clustering stage of iteration 1.


### How to make predictions

The model that we obtained calculates the joint probability _p(a,t)_ by projecting _(a,t)) into  _( a, sin( 2π t/T<sub>1</sub>), cos( 2π t/T<sub>1</sub>) )_ and calculating its membership function to the clusters formed in the clustering step. However, prediction for a given time means that you want to calculate the *conditional* probability _p(a|t)_. To do so, we first estimate the conditional probabilistic distribution _p(a|t)_ over the domain of _a_. This is performed in a practical manner - we fix the time _t_, for which we want to perform a prediction and we choose the values of _a<sub>c</sub>_, which represent _a_'s domain with sufficient granularity. Then, we project these values into the hypertime space, i.e. we form _( a<sub>c</sub>, sin( 2π t/T), cos( 2π t/T) )_ and calculate _p(a<sub>c</sub>,t) = p( a<sub>c</sub>, sin( 2π t/T), cos( 2π t/T) ) for all values of _a<sub>c</sub>_. Then, we normalize the results so that the sum of _p(a<sub>c</sub>,t)_ over all _a<sub>c</sub>_'s is 1.


For details, please refer to the papers published so far:

### References
1. T.Krajnik, T.Vintr, S.Molina, J.P.Fentanes, G.Cielniak, T.Duckett: <b>[Warped Hypertime Representations for Long-term Autonomy of Mobile Robots](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/hypertime.pdf)</b> Arxiv, 2018. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/hypertime.bib)]

2. T.Vintr, Z.Yan, T.Duckett, T.Krajník: <b>[Spatio-temporal representation for long-term anticipation of human presence in service robotics.](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/pedestrians_ICRA_2019.pdf)</b> In proceedings of the IEEE International Conference on Robotics and Automation (ICRA), 2019. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/pedestrians_ICRA_2019.bib)]

