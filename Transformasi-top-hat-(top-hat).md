Morphological processing is introduced before it is used in graphs after polarization. In fact, morphology can also be used in grayscale graphs. This method is the same as polarization charts, except that the input graph is changed to a grayscale graph.

Assuming there are spherical structural elements, an open operation is equivalent to pushing the ball to roll along the underside of a curved surface, from left to right until the entire surface is complete, and closed operation is equivalent to rolling the ball on the top surface, the following picture is gray open and closed operations from the step graph, in practice, we select structural elements of the appropriate size according to the drawing. Here we introduce the top-hat transformation, which is one of the applications of gray-scale morphology, as the difference between open operations of images and images. This is one solution to non-uniform lighting problems.

The picture below is a pattern of rice grains. High gray rice grains spread over the overall dark background. We can find that the background of the center of the image is brighter than the background of the bottom. This is caused by uneven lighting. Separate the rice grains from the background, and then confirm the amount or position of the rice grains. However, due to the overall light unevenness, the following image shows the results using  () from OpenCV, and it is not possible to get a very satisfying effect. Because the size of the rice grains in the drawing is not much different, you can choose structural elements that are slightly larger than the short axis of the rice grains to carry out operations on the image. Walk through the underside, or erase the high points of the area as shown in the image below. At this time, according to the position of the drawing, the basic strength at that position can be obtained. At this time, we reduce the basic intensity of this position from each pixel of the original image, and we can get a map of rice grains with relatively uniform brightness. These rice grains are basically the same. At this time, polarization can be used to get more results well.

## Fourier transform

Fourier transform is a one-to-one function, which can be a continuous function or a discrete sequence. The forward Fourier transform is to disassemble complex waves into N sin and cos waves with frequencies from 0 times to N-1 times. The Fourier inverse transform is a wave consisting of N sin and cos with frequencies from 0 times to N-1 times, each multiplied by intensity, added to the phase, and then superimposed into complex waves. Basically, each function can be expressed with an infinite number of weights of the sin and cos functions. In image processing, images are converted from the spatial domain to the frequency domain through Fourier transforms. After some processing, the frequency is reversed with an inverse Fourier transformation. The domain is redirected back to the spatial domain.

The time complexity of the Fourier transform is O (N 2). In practice, Fast Fourier Transform (FFT) is usually used to separate even and odd equations from formulas and reduce time complexity to O (NlogN), because that must be exactly half measures, so the length and width of the image must be a force of 2. When long or width is not a strength of 2, zero can be added at the end of the input pixel so that the length and width of both are strength 2.

### Introduction to Git (branch concept)

Branching
When developing software, many people can develop the same functionality or fix errors at the same time, or there may be several releases. This is required to maintain each version. I hope to be able to add or debug several functions at the same time. Individual records of processes are functions of branches. Each branch is not affected by other branches, so several different modifications can be done simultaneously in the same database without confusion.

To allow developers to focus on their tasks, they can set up their own special branches in the main branch, so that they cannot be influenced by each other, and developers who complete the task of importing changes to their branches into the main branch, and every commit will be recorded. When problems occur, it's easier to find the problem.

The master branch
After the initial commit in the database, Git will create a branch called master. Unless the branch is activated, all subsequent commits will be added to the master branch.

Branch type
Branches can be divided into two main categories: 1. integration branches 2. topic branches.

Because new branches will be built in the integration branch, and the integration branch must be able to create a release version branch at any time, it is important to maintain stability, so it usually does not directly change the code in the integration branch.

Topic branches are branches that are made to change or add functions. If several tasks are carried out at the same time, it is customary to create multiple topic branches, and topic branches are made from stable integration branches. After completing a task, topic branches must branch off. Merge back into the integration branch.

Branch switch
On Git, the head represents the latest commit from the current branch. When creating a new database, Git sets the head to point to the master branch. We can move the head to another branch. After switching branches, files in the working directory will be transferred according to the switch. The branch that arrived, presents the contents of the branch that was last sent. If you send at this time, the note belongs to the branch after switching.

Branch join
The topic branches that complete the task will eventually be merged into the integration branch. Using merging, you can combine multiple historical records. When you join, you may face the following two situations:

1. When the topic branch will be merged into the integration branch, the integration branch has never been changed before, so the merge is very simple, as long as the topic branch is moved to the integration branch, you can import content from the topic branch, the merger is called Merged for fast forward.

2. When the topic branch will be merged into the integration branch, it is likely [Tektokbet](https://tektokbet.com/) that the integration branch has been changed before. At this time, content modified from the integration branch and modified content from the topic branch are combined. At this time, a combined commitment will be generated. The location will be updated to the newly created merge commit.