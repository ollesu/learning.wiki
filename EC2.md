## Difference between EBS and SSD

SSD are faster but also ephemeral so you can't detach if from an instance and attach it to another. These are available to more powerful instances. Ephemeral storage doesn't need to go over the network. 

EBS are more flexible - you can detach and attach it from different instances (it stays even after instance termination), although they are a bit slower. It is more purported for general purposes. Once attached, you can create a file system on top of these volumes, run a database, i.e. use them as a block storage. 

