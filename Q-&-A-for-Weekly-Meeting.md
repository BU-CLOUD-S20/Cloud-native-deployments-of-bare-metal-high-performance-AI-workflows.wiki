> Meeting date: 02/21/2020

---

> Meeting date: 02/14/2020
1. If Singularity is used on Satori for current AI workflows, how can we say the AI workflows are running on the bare-metal system? And what's the meaning of comparing the performance metrics for AI workflows between Satori and OpenShift if we use Singularity?
    - **Answered** by **Chris**: The deliverable may not include Singularity, current workflows run on Satori are all bare-metal, but if we still get extra time after finish the deliverable, it is also valuable to compare Singularity on Satori and OpenShift.
2. About the evaluation to compare two systems, what metrics will be our evaluation requirement? For example, power usage, cost and training speed, anything else?
    - **Answered** - The students figure out a list of metrics, prepare a document, and share the doc with mentors for review.
3. How to get access to the cost (be it; power, commercial deployment relation, etc.) from MIT Satori?
4. How can we limit the resources (e.g. CPU MIPS, CPU cores, memory size, memory frequency, GPU resources, etc.) for an AI program on Satori?
    - **Answered** by **Chris**
    - In the bare-metal environment of Satori, it is not easy to do that.
    - Ask for exclusive nodes on Satori to measure MIPS, etc. -- to create a universal baseline
    - Might have to (on case-by-case) ask for GPU cycling metrics (sudo)
5. Can not figure out why no logs generated after finishing the BigGAN workflow on Satori. (Jing & Shubham)
    - **Answered** by **Chris**: He will contact the guy who can help with this issue.
6. Can we use the GPU resources for AI workflows on OpenShift containers? If we can, is there any documentation for it?
    - **Answered** by **Ravi**: Yes, we can, there is some documentation about it on the OpenShift website.
7. Is it possible to start an interactive instance on MoC or OpenShift for testing?
    - **Answered** by **Mike**: Yes.