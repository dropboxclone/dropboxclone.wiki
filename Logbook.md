#Discussion's Logbook
Discussions that took place during building the program while @ INSA are summarized.  
(All future will also be logged here instead of the [blog](http://dropboxclone.blogspot.in/))

##Discussion 1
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

##Discussion 6
Until this point we weren't testing frequently using multiple machines. We started to test the notification and messaging services on a Windows peer connected to a Ubuntu peer. We discovered another major issue - incorrect handling of Path. All along we had no distinction between the local (file system) path and the shared memory path, and assumed that all paths are delimited by `/`. These assumptions hold good on Linux (Posix) machine but not on windows. We had to add a lot of code to handle this subtle issue (But as a result we also ended up adding  a lot of junk code, and the repository seriously requires a good cleanup).

##Discussion 7
###Echo Problem
Previously to avoid infinite loop we had used a simple trick (on message not edit local file if its the same as the cloud version). But this fix wasn't foolproof. It caused some errors which were only visible while adding/editing large files (> 1 Mb).  
**Issue** Suppose you copy a big file into the shared directory. This process takes some significant amount of time, and triggers a lot of WatchDir notification. For each WatchDir notification we update the cloud version and send message to the peers. Now a peer on receiving a message downloads file from cloud, and triggers its own message. The original sender would receive this message. Now if the file being transferred was small, OS would have completed the file editing process by the time we receive this message, and this message would have no further effect.  
But since the file is big OS hasn't finished moving the file, and in the middle of that we receive this message. We compare it the cloud version, and it will be different since some new changes have been made by the OS which haven't been yet updated on the cloud. Thus we revert back to some previous state, and OS is not able to do its job of correctly copying the file.  
Eventually every peer has the same copy of the file, but this is very different from the original file. In some cases it may be truncated or even corrupted. This essentially occurs due to a premature echo of the message send by the initial peer. And so we refer to this problem as the "echo problem".   

##Discussion 8
###Solution to Echo Problem
We describe a simple solution for the problem. We create a Set of paths called `dontWatch` set, which contains a set of path which will be ignored by the `WatchDir` serivce (`WatchDir` will test every notification if it is contained in the `dontWatch` set, and if yes it will not send message about this event to other peers).  
Now initially the `dontWatch` set is empty (we essentially want to track all paths), but as soon as we receive a message before starting any processing in the `onMessage` method we put the path received in the message in this `dontWatch` set, and just before returning from the `onMessage` method we remove this path from the set.  
```Java
public class MsgAction implements MessageListener<...>{
    public void onMessage(Message<...> msg){
        //add path contained in msg to dontWatch
        //business logic
        //remove path from dontWatch
    }
}
```
The idea is to basically ignore `WatchDir` notification for the paths in the `message` while it is being downloaded from the cloud, thus not triggering any echo messages.   

##Discussion 9
To expose add/delete functionality via REST API.
###Spring or Spark?
Hazelcast has an inbuilt interface to Spring.  
On the other hand Spark is a less complex HTTP service framework.  
Looking at some of the example code on [Spark website](http://sparkjava.com/) we realized, it amazingly simple and easy to use. So we decided to use Spark.

##Discussion 10
###Echo problem continues...
By the solution described in [Discussion 8](https://github.com/dropboxclone/dropboxclone/wiki/Logbook#solution-to-echo-problem) the echo problem was reduced a lot. But still in some rare occasions we got echo and corruption of incoming file, especially those coming via the web-interface.  
**Reason** Although we added path to `dontWatch` list while editing, there can be some delay between editing and corresponding watch notification. Also there can be some gap between consecutive messages (about the same file), during this gap if watch notification is triggered it will trigger an echo message since the file path is not in the `dontWatch` set during this period.  
And this seeming unlikely situation does happen reasonably often (to get noticed) in practice.  
One solution to this is, there should be any of these gap periods between messages when path is not in `dontWatch`. We may be tempted to think that this can be achieved by not removing path at the end `onMessage` but at the start of next `onMessage`. But this is not good, because if there is no subsequent message (atleast for some significant amount of time then this path will not be watched and all edits made by users/OS will go unnoticed).  
**Our solution** We proposed that at the end of each `onMessage` don't out right remove path from `dontWatch` set. But instead set a timer of some time (large enough time to pass any impending `WatchDir` notification) say 200 ms to do that. In this way if there is no message for the same path in the immediate future, we don't block notification for this path for too long.  
But if there is an immediate message (with the same path within 200ms) it first stops the timer (so that path is not removed), continues it own job and at the end sets a timer like before.  
This solutions seems ok and we haven't seen any counter case yet. [[see in code](https://github.com/dropboxclone/dropboxclone/blob/0.1.0/src/main/java/dfs/MsgAction.java#L110-L158)]