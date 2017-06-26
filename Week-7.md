# Week 7
# Support Vector Machine

## Programming Exercise 6 Support Vector Machine

> Informally, the C parameter is a positive value that controls the penalty for misclassified training examples. A large C tells the SVM to try to classify all the examples correctly. C plays a role similar to 1/入, where 入 is the regularization parameter for logistic regression.

                        source: Week 7 | Programming Exercise 6 | 1.1 Example Dataset 1

* C++ -> 入-- -> theta++ -> high variance, low bias -> low training error, high cross validation error.
* C-- -> 入++ -> theta-- -> high bias, low variance -> high training error, high cross validation error.

                                                                          by: Kevin Liu

> Implementation Note:
> Most SVM software packages (including svmTrain.m) automatically add the extra feature X0=1 for you and automatically take care of learning the intercept term Theta0. So when passing your training data to the SVM software, there is no need to add this extra feature X0=1 yourself. In particular, in Octave/MATLAB your code should be working with training examples x<R(n) (rather than x<R(n+1) ).

                        source: Week 7 | Programming Exercise 6 | 1.1 Example Dataset 1

> To find non-linear decision boundaries with the SVM, we need to first implement a Gaussian kernel. You can think of the Gaussian kernel as a similarity function that measures the "distance" between a pair of examples, (Xi, Xj). The Gaussian kernel is also parameterized by a bandwidth parameter, sigma, which determines how fast the similarity metric decreases (to 0) as the examples are further apart.

                        source: Week 7 | Programming Exercise 6 | 1.2.1 Gaussian Kernel





