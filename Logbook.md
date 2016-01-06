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
We implemented a very basic version of the distributed data structure to share the file list.  [[Source](https://github.com/dropboxclone/dropboxclone/tree/bf9e5d7c2bc466b6c6388dbb26f7889e81a270ab). Details are documented in [README](https://github.com/dropboxclone/dropboxclone/blob/bf9e5d7c2bc466b6c6388dbb26f7889e81a270ab/README.md). Important to note that the list contains only the name of the file and not the contents themselves]
###How to get missing files?
Our cluster contains several nodes and a shared file list. All nodes entering the cluster will have access to the shared file list.  
As discussed before, a node will get files that are present in the shared list but not in the local file system from its peers. But from which peer exactly?
*Idea* Pick any peer at random and demand file from it. If it has the file, well and good. Else it does the same thing - i.e. - picks somebody else.  
Sounds easy? But there are corner cases:
* New peer picked should not pick previously picked peers.
* What happens if nobody has the file (file got deleted in between) ? - Infinite loop

##Discussion 3
###Roadblock
It requires significant work to get missing files from the peers, and to ensure everybody has the same version all the time and every thing is correctly synced. Some non-trivial algorithm/technique needs to be applied.
###Solution
We have a way to share data with all peers simultaneously : Hazelcast [`IMap`](http://docs.hazelcast.org/docs/3.5/javadoc/com/hazelcast/core/IMap.html) - this was used to share the file list.  
And we had imposed the condition the file list should not contain the file contents. But why? - No fundamental restriction.
**So share the file contents as well in the distributed data structure**. This solves a lot of our problems:
* On initial connect:
 * Get everything from the shared memory.
 * **In case Conflicts?** 
   * **Simple Strategy** : Version in the cloud (shared memory) is correct.  
    * Overwrite local files in case of conflict.
 * Add any extra files to shared memory.
   * Send message to peers, specifying file location in shared memory.
    * On message, peers directly retrieve this extra file from shared memory. *Everybody synced!* 

We implemented this simple idea. [Source: [sharing branch](https://github.com/dropboxclone/dropboxclone/tree/sharing). [README](https://github.com/dropboxclone/dropboxclone/blob/sharing/README.md)]. We also made a [video](https://youtu.be/n-lrRLQGPTw) demonstrating this basic sharing on initial connect operation. (We did not implemented the messaging part yet. So files are synced from the cloud and new files are added, but peers are not notified. So they the old peers fall out of sync. But any new peer will download the "correct" version from the cloud. Also changes to the file system need are not tracked so after any change in the local files are not synced).  
So we need to add two more services - **messaging** and **directory watching**.

##Discussion 4
###Messaging
Sending broadcast messages to all nodes is really simple using Hazelcast [`ITopic`](http://docs.hazelcast.org/docs/3.5/javadoc/com/hazelcast/core/ITopic.html). All subscribe to some common topic and add messageListener on that topic to react to any incoming messages. We had played around a bit on messaging between peers in this [repo](https://github.com/dropboxclone/messaging_demo).
###Directory Watch
Java7+ has a [`WatchService`](https://docs.oracle.com/javase/7/docs/api/java/nio/file/WatchService.html) API to track a given directory. It was initially difficult to figure out how to exactly use this API, but going through the code in this [tutorial](https://docs.oracle.com/javase/tutorial/essential/io/notification.html) made stuff very clear. (*Declaration*: We have almost copied the code with some modifications and adding glues to integrate with our program).  

After adding these two service we wired up everything. The Watch Service triggers messages to other nodes about the change, and on receiving message from others we update our local copy of the file.  

We were in the [messaging branch](https://github.com/dropboxclone/dropboxclone/tree/messaging) at this stage.

##Discussion 5
After debugging the minor issues we faced one major issue - While adding/editing a file the connected peers go into a infinite loop.  
**Issue** Suppose some edit is made on one peer, its WatchDir triggers msg to other peer(s). Other peers on receiving a msg edit their file and thus trigger WatchDir on them, which then send msg to other peer(s) ,and this cycle continues infinitely.  
**Solution** The issue arises because WatchDir triggers Msg trigger WatchDir triggers Msg triggers ... One easy solution is that once a msg has triggered WatchDir it will not trigger any more msgs. But mapping WatchDir events and msgs reliably all the time is not an easy problem (lot of reasons for this - for example one edit msg may trigger n (n>=1) number of WatchDir events).  
Another easy solution that came to mind is that - on receiving msg, don't blindly copy from shared memory (which will trigger WatchDir). First check if the cloud version and the local version are the same, and if so don't touch the local version (thus not triggering any further WatchDir notifications).  [comparing files can be efficiently done using hashing, but at present we haven't implemented that in code].  
It can be clearly seen that we will not get caught in an infinite loop in this case. (Although this solution will cause a major problem of "echo" that we will describe later).    