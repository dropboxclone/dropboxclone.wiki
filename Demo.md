#Screenshots of [v0.1.0](https://github.com/dropboxclone/dropboxclone/releases/tag/0.1.0)

##Starting the program
![starting](https://www.dropbox.com/s/7zn9qv0yx39ojpk/invoke.png?raw=1)
Simply navigate to the directory that you want to share in the terminal and then run `java -jar <location of jar file>` from there.

###Terminal logs after starting up
[v0.1.0](https://github.com/dropboxclone/dropboxclone/releases/tag/0.1.0) outputs a lot of terminal logs (from Hazelcast, Spark, WatchDir service, Messaging service). These logs are very helpful while debugging and make sure to include them while reporting any [issues](https://github.com/dropboxclone/dropboxclone/issues).  
![starting up logs](https://www.dropbox.com/s/7mg2tkt8oemqrg5/start_logs.png?raw=1)
(In windows while starting up a lot of Hazelcast exceptions are logged in the console. This seems to be an issue with hazelcast. Anyways it doesn't seem to affect the program)

##Accessing Web Interface
Open `localhost:4567` (will work only from the computer running the program) or open `<IP-address of computer running program>:4567` (will work from any device connected to the same network as the computer running the program).  

![accessing web-interface (@localhost) from chrome](https://www.dropbox.com/s/96dqbx8x7sy1vjm/fileList.png?raw=1)  

![accessing web-interface from firefox](https://www.dropbox.com/s/78zpbwnajqy31bi/filesList-firefox.png?raw=1)  

<img src="https://www.dropbox.com/s/03woycwspbqso66/filesList_Android_1.png?raw=1" width="50%" alt="acessing web-interface from android">

###File Upload
![file uploading in web-interface](https://www.dropbox.com/s/6qh1ytkn1hu0w9k/file_upload.png?raw=1)  
uploaded file now visible in files list
![uploaded file](https://www.dropbox.com/s/mgwfzt75hohyttk/uploaded_file.png?raw=1)

###Delete Files
![delete files](https://www.dropbox.com/s/32qofns3eqn3mk1/delete_files.png?raw=1)

##Music
Mp3 files are indexed along with their metadata. So you can search for your favorite songs/artists.  
Searching with no inputs displays all songs in the directory:
![mp3 files list](https://www.dropbox.com/s/qfv0wabmdv7l6cu/music.png?raw=1)  
###Search for songs
![songs search](https://www.dropbox.com/s/mat0vfycgv8alxb/music_search.png?raw=1)
###Streaming music to devices
You can stream the music directory to your phones (or other devices).
<img src="https://www.dropbox.com/s/l3xsssncz6j8and/music_streaming.png?raw=1" width="50%" alt="streaming music to Android">
