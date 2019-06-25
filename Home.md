### What is Hypertime ?

The Wrapped Hypertime (WHyTe) is an enabling technology for long-term mobile robot autonomy in changing environments [[1](#references)], but is applicable to problems outside the robotics domain.
It allows to introduce the notion of dynamics into most spatial models used in the mobile robotics domain, improving ability of robots to cope with naturally-occuring environment changes. Hypertime is based on an assumption that from a mid- to long-term perspective, some of the environment dynamics are periodic. To reflect that, Hypertime models extend spatial models with a set of wrapped time dimensions that represent the periodicities of the observed variations. By performing clustering over this extended representation, the obtained model allows the prediction of probabilistic distributions of future states and events in both discrete and continuous spatial representations.

The idea builds on the success of the Frequency Map Enhancement ([FreMEn](http://fremen.uk)), which also models periodic changes and was shown to improve efficiency of mobile robots as they learned the dynamics of their operational environments.

### How does it work ?

Let us explain on an example: Let's say that you measured the number of people present in a certain area. Let's say that every time _t<sub>i</sub>_ you do the measurement, you obtain a number _a<sub>i</sub>_. After two days of measurements, you will get data that might look like the following picture. Now say that you want to predict the number of people for day 3 at 5pm. Application of the hypertime method would do the following steps:

#### Initialization
Then, we store all measurements _a<sub>i</sub>_ as _<sup>0</sup>x<sub>i</sub>_.
This means that we neglect the time domain, 

#### Clustering

Then, we run clustering over the _<sup>0</sup>x<sub>i</sub>_. Let's say that we chose to use Gaussian mixtures with two clusters. We should get an estimate of the probabilistic distribution of _a_ as displayed on the picture. 

#### Model Error Estimation

Using the model from the previous step, we predict the value for every point _a<sub>i</sub>_ and 

For details, please refer to the papers published so far:

### References
1. T.Krajnik, T.Vintr, S.Molina, J.P.Fentanes, G.Cielniak, T.Duckett: <b>[Warped Hypertime Representations for Long-term Autonomy of Mobile Robots](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/hypertime.pdf)</b> Arxiv, 2018. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/hypertime.bib)]

2. T.Vintr, Z.Yan, T.Duckett, T.Krajník: <b>[Spatio-temporal representation for long-term anticipation of human presence in service robotics.](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/pedestrians_ICRA_2019.pdf)</b> In proceedings of the IEEE International Conference on Robotics and Automation (ICRA), 2019. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/hypertime/papers/pedestrians_ICRA_2019.bib)]

