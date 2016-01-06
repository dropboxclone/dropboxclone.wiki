#Discussion's Logbook
Discussions that took place during building the program while @ INSA are summarized.  
(All future will also be logged here instead of the blog)

#Discussion 1
###Deciding on tools
For the basic service we need to some kind of peer to peer network service. After some searching and discussions with the instructor it is clear that [Hazelcast](https://hazelcast.org/) is a pretty simple yet powerful solutions.
####Hazelcast features:
* Automatic peer discovery via multicast
* Distributed Memory in form of IMaps.
* Broadcast messages to all peers.  

Clearly hazelcast takes care of a lot of our worries. 
 
####Very High Level Idea / RoadMap
* Make a data structure to represent the file-system and share to all other peers via hazelcast distributed memory.
* On load: 
 - look at the dist. file list. 
 - Get all unavailable files from peers.
 - Then list extra all files with us to dist. file list.
 - Finally send msg to peers saying that new files have been added (and they are to initiate file download from this).
* Once loaded:
 - Look file system for add/delete/modify files. Convey the same to peers and file list.
 - Listen for corresponding messages from peers.
* Expose add/deleting files via web interface.  

Adding web-interface should not be very difficult. We'll first focus on the basic service and once done worry about web-interface.

##Discussion 2
We implemented a very crude version of the distributed data structure to share the file.  [[Source](https://github.com/dropboxclone/dropboxclone/tree/bf9e5d7c2bc466b6c6388dbb26f7889e81a270ab). Details are documented in [README](https://github.com/dropboxclone/dropboxclone/blob/bf9e5d7c2bc466b6c6388dbb26f7889e81a270ab/README.md).]
###How to get missing files?
Our cluster contains several nodes and a shared file list. All nodes entering the cluster will have access to the shared file list.  
As discussed before, node will get files that are present in the shared list but not in the local file system from its peers. But from which peer exactly?
*Idea* Pick any peer at random and demand file from it. If it has the file, well and good. Else it does the same thing - i.e. - picks somebody else.  
Sounds easy? But there are corner cases:
* New peer picked should not pick previously picked peers.
* What happens if nobody has the file (file got deleted in between) ? - Infinite loop