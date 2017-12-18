# What is Bobtail?

Bobtail is an alternative process for proof-of-work based block discovery proposed in "Bobtail: A Proof-of-Work Target that Minimizes Blockchain Mining Variance" by George Bissias and Brian Levine. The paper describes a modification to the mining process that results in significantly decreased variance in block publication times. In the current setup, miners must provide a hash of a possible block header that must be below a target value to result in a published block. Bobtail generalizes the process by using the k smallest header hashes provided by miners in the network, as opposed to just one value. If this algorithm is introduced into the Bitcoin mining process, inter-block variance would become inversely proportional to k and the average inter-block time would still be 10 minutes. For example, approximately 80% of the blocks would be found within 7-12 minutes using k=40.

Here's a video of Brian Levine explaining Bobtail at the 2017 Scaling Bitcoin Conference at Stanford:

[![https://www.youtube.com/watch?v=LDF8bOEqXt4#t=04h18m51s](https://img.youtube.com/vi/LDF8bOEqXt4/0.jpg)](https://www.youtube.com/watch?v=LDF8bOEqXt4#t=04h18m51s)